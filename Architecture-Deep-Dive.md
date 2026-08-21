# 5. 架构详解 / Architecture Deep-Dive

## 数据流

```text
V4L2 capture
  └─ dequeue DMABUF（MJPG 压缩帧）
       ↓ fd + bytes_used
MPP MJPEG decoder
  └─ decode(fd, bytes_used) → NV12 MppBuffer
       ↓ MppBuffer（底层硬件缓冲）
MPP H.264 encoder
  └─ encode(NV12) → MppPacket（Annex-B）
       ↓ packet pos/length
TCP streamer
  └─ send_all() → 单客户端 :5001
```

## 主循环

1. `V4L2MjpegCapture::dequeue()` 取出一帧 DMABUF。
2. `MjpegDecoder::decode()` 将 MJPG 交给 MPP，得到 NV12 `MppBuffer`。
3. `H264Encoder::encode()` 交给 MPP，得到 H.264 `MppPacket`。
4. `tcp_stream_push()` 直接发送 packet 数据，发送后释放 packet。
5. `capture.queue(frame)` 把 V4L2 buffer 归还驱动。
6. 每 2 秒打印 captured/decoded/encoded/fps/errors。

## 零拷贝边界

- 摄像头到 MPP：通过 DMABUF fd，不做 JPEG 到 CPU 图像的解压。
- MPP 解码到编码：通过 MppBuffer 交接，不生成 OpenCV 图像。
- 编码到 TCP：直接发送 MppPacket 的位置和长度。
- TCP 发送本身是网络字节传输，不是板内图像拷贝。

## TCP 单客户端模型

```text
accept thread:
  poll(listen_fd)
  accept(new_client)
  close(old_client)  ← 如果存在
  g_client = new_client
  send cached SPS/PPS

main thread:
  tcp_stream_push(packet)
  send_all(g_client, packet)
  失败则 close(g_client)
```

这是**主动设计的单客户端服务**：单摄像头调试视频通常只需要一个 ffplay 或一个 Qt 客户端，后连接者替换旧连接，避免无界客户端队列。

## SPS/PPS 缓存

编码器输出的 H.264 Annex-B packet 中会出现 NAL type 7（SPS）和 type 8（PPS）。服务启动后首次找到它们就缓存到 512 字节数组。新客户端接入时先发送参数集，再发送后续 packet，因此中途连接也能初始化解码器。

## 资源释放

```text
SIGINT/SIGTERM
  → g_stop=true
  → 主循环退出
  → tcp_stream_close()
  → encoder.close()
  → decoder.close()
  → capture.stop()
```

错误路径同样按逆序释放已初始化资源，避免摄像头 fd、MPP context、TCP socket 泄漏。

**上一页**：[4. 服务部署](Service-Deployment) | **下一页**：[6. 性能调优](Performance-Tuning)
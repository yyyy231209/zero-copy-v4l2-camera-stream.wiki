# 9. 协议与客户端 / Protocol and Client

## TCP 协议

服务端监听 TCP 5001，直接发送 H.264 Annex-B NAL 数据：

- 无自定义包头。
- 无帧长度字段。
- 无时间戳。
- 无音频和容器。
- NALU 以 Annex-B start code 分隔。
- 新客户端连接后先收到缓存 SPS/PPS。

因此客户端不能把一次 `readyRead()` 或一次 `recv()` 当成一帧。必须使用 H.264 parser 拼接 TCP 字节流。

## ffplay

```bash
ffplay -fflags nobuffer -flags low_delay -framedrop \
  -f h264 tcp://<BOARD_IP>:5001
```

## FFmpeg API

典型解码流程：

```cpp
AVCodecParserContext* parser = av_parser_init(AV_CODEC_ID_H264);
const AVCodec* codec = avcodec_find_decoder(AV_CODEC_ID_H264);
AVCodecContext* ctx = avcodec_alloc_context3(codec);
ctx->flags |= AV_CODEC_FLAG_LOW_DELAY;
avcodec_open2(ctx, codec, nullptr);

// 每次 TCP read：
int used = av_parser_parse2(parser, ctx,
                            &packet->data, &packet->size,
                            input, input_size,
                            AV_NOPTS_VALUE, AV_NOPTS_VALUE, 0);
if (packet->size > 0)
    avcodec_send_packet(ctx, packet);
while (avcodec_receive_frame(ctx, frame) == 0) {
    // frame 是解码后的 1280×720 YUV 图像
}
```

实际 Qt 客户端还需要：

1. TCP `readyRead()` 只负责把字节追加到 parser 输入。
2. 解码工作放入独立 QThread，不能阻塞 GUI 线程。
3. GUI 只保留最新帧，丢弃积压旧帧，避免延迟无限增长。
4. YUV 转 BGRA/RGB 后创建 QImage，并保证内存生命周期有效。
5. 断线后用 QTimer 退避重连，不要忙循环。

## Qt 客户端接入

伪代码：

```cpp
connect(socket, &QTcpSocket::readyRead, decoder,
        &H264DecoderWorker::readBytes);
connect(decoder, &H264DecoderWorker::frameReady,
        view, &VideoView::presentLatest);

socket->connectToHost(boardIp, 5001);
```

不要同时让 ffplay 和 Qt 客户端连接 5001：本服务是**单客户端替换模式**，后连接者会替换旧连接。

## ffprobe

```bash
ffprobe -v error -f h264 \
  -show_entries stream=codec_name,profile,width,height,r_frame_rate,avg_frame_rate \
  -of default=noprint_wrappers=1 \
  tcp://<BOARD_IP>:5001
```

预期：

```text
codec_name=h264
profile=High
width=1280
height=720
```

## 与三路客户端系统的关系

| 端口 | 来源 | 内容 |
|---|---|---|
| 5000 | 全景+NPU 集成服务 | 2256×336 裸 H.264 全景检测画面 |
| **5001** | 本服务 | **1280×720 裸 H.264 单摄像头** |
| 5003 | 集成服务 | UDP `FPS=xx.x, detected=n` 状态 |

Qt 客户端可以创建两个 H.264 decoder worker：一个连接 5000，一个连接 5001；再创建一个 QUdpSocket 接收 5003。

## 网络排查

```powershell
Test-NetConnection <BOARD_IP> -Port 5001
```

如果端口通但无画面：检查 SPS/PPS、客户端是否被替换、PC parser 是否正确处理拆包和粘包。

**上一页**：[8. API 参考](API-Reference) | **回首页**：[Home](Home)
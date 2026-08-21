# 8. API 参考 / API Reference

## V4L2MjpegCapture

头文件：`include/v4l2_capture.h`

```cpp
class V4L2MjpegCapture {
public:
    int open_device(const std::string &path, int width = 1280,
                    int height = 720, int fps = 30);
    int start();
    int dequeue(MjpegDmaFrame** frame);
    int queue(MjpegDmaFrame* frame);
    void stop() noexcept;
    int width() const noexcept;
    int height() const noexcept;
    int fps() const noexcept;
    bool auto_exposure_enabled() const noexcept;
    bool auto_gain_enabled() const noexcept;
    int set_auto_controls();
};
```

生命周期：`open_device → start → dequeue/queue 循环 → stop`。

`MjpegDmaFrame` 的 fd 属于 V4L2 capture，只有 `queue(frame)` 后驱动才能复用这个槽位；在 queue 前不能覆盖或关闭 fd。

## MjpegDecoder

头文件：`include/mpp_decode.h`

```cpp
class MjpegDecoder {
public:
    int init(int width, int height);
    int decode(int mjpg_fd, std::size_t bytes_used, MppBuffer* output);
    void close() noexcept;
};
```

`decode()` 成功时返回一个 NV12 `MppBuffer`。调用方把它交给编码器；编码器使用完后必须 `mpp_buffer_put()`。

## H264Encoder

头文件：`include/mpp_encode.h`

```cpp
class H264Encoder {
public:
    int init(int width, int height, int fps, int bps);
    int encode(MppBuffer nv12);
    MppPacket take_packet();
    void close() noexcept;
};
```

- `encode()` 输入必须是 NV12、尺寸与 `init()` 一致。
- `take_packet()` 返回 H.264 Annex-B `MppPacket`，没有输出时返回 nullptr。
- 调用方用完 packet 必须 `mpp_packet_deinit(&packet)`；本项目的 TCP 层会接管并释放。

## TCP 推流接口

头文件：`include/tcp_stream.h`

```cpp
int tcp_stream_init(int port);
int tcp_stream_push(MppPacket packet);
void tcp_stream_close() noexcept;
```

### 所有权

- `tcp_stream_push(packet)` 成功或失败后，本实现都会负责 `mpp_packet_deinit`。
- 调用者不能在调用后再次 deinit 同一个 packet。
- 未初始化、空 packet 或 TCP 已关闭时返回负错误码。

### 线程约束

- `tcp_stream_init`/`tcp_stream_push`/`tcp_stream_close` 由主线程顺序调用。
- accept 在内部线程运行。
- 全局 mutex 保护 listener/client/参数集状态。

## DMA 分配接口

头文件：`include/dma_alloc.h`

```cpp
int dma_buf_alloc(const char *heap_path, std::size_t size, int *fd, void **va);
void dma_buf_free(std::size_t size, int *fd, void *va) noexcept;
```

`heap_path` 指定 dma-heap 节点（如 `/dev/dma_heap/system-uncached`）。分配返回 fd + mmap 地址；失败路径必须关闭 heap fd、dma fd 和 mmap。释放时先 `munmap`，再 `close`。

## 主程序参数

```text
v4l2_camera_stream [DEVICE=/dev/video29] [TCP_PORT=5001] [FRAME_LIMIT=0]
```

- `FRAME_LIMIT=0`：无限运行。
- `FRAME_LIMIT>0`：编码指定帧数后退出，适合自动验收。
- 参数非法返回 2；初始化阶段错误返回 3~7；帧数/错误验收失败返回 10。

## 运行状态输出

```text
V4L2_CAMERA_STREAM_RUNNING device=... format=1280x720 MJPG fps=30 tcp_port=5001 auto_exposure=1 auto_gain=0
V4L2_CAMERA_PROGRESS captured=... decoded=... encoded=... fps=... errors=...
V4L2_CAMERA_STREAM_STOPPED captured=... decoded=... encoded=... fps=... errors=...
```

这些行适合 systemd journal、自动化测试和 Qt 客户端故障报告解析。

**上一页**：[7. 常见问题](FAQ-and-Troubleshooting) | **下一页**：[9. 协议与客户端](Protocol-and-Client)
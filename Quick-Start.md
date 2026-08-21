# 1. 快速开始 / Quick Start

> 目标：15 分钟内在 RK3588 上看到单摄像头画面。

## 前置条件

- RK3588 开发板，aarch64 Linux
- 支持 MJPG 的 USB 摄像头
- MPP 官方源码已编译安装
- PC 与开发板在同一局域网，PC 安装 ffplay

## 1. 检查设备

```bash
ls /dev/video*
v4l2-ctl --device=/dev/video29 --list-formats-ext
```

需要看到 MJPG 和 1280×720。`/dev/video29` 只是当前设备示例，实际节点可能不同。

## 2. 编译

```bash
git clone https://github.com/yyyy231209/zero-copy-v4l2-camera-stream.git
cd zero-copy-v4l2-camera-stream
make -j4
```

成功产物：`build/v4l2_camera_stream`。

## 3. 运行

```bash
# 无限运行，默认 5001
sudo ./build/v4l2_camera_stream /dev/video29 5001

# 300 帧回归验证
sudo ./build/v4l2_camera_stream /dev/video29 5001 300
```

启动日志应包含：

```text
V4L2_CAMERA_STREAM_RUNNING device=/dev/video29 format=1280x720 MJPG fps=30 tcp_port=5001
```

## 4. PC 播放

Windows CMD、Linux Shell 均可：

```bash
ffplay -fflags nobuffer -flags low_delay -framedrop \
  -f h264 tcp://<BOARD_IP>:5001
```

保存为 MP4（不重新编码）：

```bash
ffmpeg -f h264 -i tcp://<BOARD_IP>:5001 -c copy v4l2_camera.mp4
```

## 5. 连接行为

端口 5001 只保留一个客户端。运行 ffplay 后不要再同时运行 Qt 客户端；后连接的程序会替换前一个。

**上一页**：[Home](Home) | **下一页**：[2. 硬件准备](Hardware-Setup)
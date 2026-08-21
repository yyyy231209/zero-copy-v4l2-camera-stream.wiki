# 7. 常见问题 / FAQ & Troubleshooting

## Q: `/dev/video29` 不存在

`video29` 只是历史设备节点示例，不是固定要求。

```bash
ls /dev/video*
ls -l /dev/v4l/by-path/
v4l2-ctl --list-devices
```

选择实际支持 MJPG 1280×720 的节点：

```bash
v4l2-ctl --device=/dev/videoN --list-formats-ext
```

生产部署请使用 `/dev/v4l/by-path` 或 udev 别名。

## Q: V4L2 open failed

```bash
# 检查设备权限
ls -l /dev/videoN
# 检查是否被占用
fuser -v /dev/videoN
# 检查内核日志
dmesg | tail -50
```

服务默认需要访问 V4L2 和 DMA-heap；调试时可用 `sudo`，生产应配置专用服务用户权限，而不是长期依赖 root。

## Q: 编译找不到 `rockchip/rk_mpi.h`

MPP 的头文件没有安装或安装路径不在 `/usr/local/include`。重新执行 MPP 安装步骤，并确认：

```bash
find /usr/local/include -path '*rockchip/rk_mpi.h'
find /usr/include -path '*rockchip/rk_mpi.h'
```

## Q: MPP decoder/encoder init failed

常见原因：

1. 板子不是 RK3588 或 Rockchip MPP 驱动未加载。
2. MPP runtime 与头文件版本不一致。
3. 已有其他程序占用过多 VPU 资源。
4. 输入摄像头格式不是 MJPG。

先关闭其他媒体程序，再用 `v4l2-ctl` 确认格式。

## Q: ffplay 黑屏或无法解码

```bash
ffplay -fflags nobuffer -flags low_delay -framedrop \
  -f h264 tcp://<BOARD_IP>:5001
```

检查：

- 是否连接到了正确的端口 5001。
- 是否有新客户端替换了你的连接。
- 服务端是否打印 `V4L2_CAMERA_STREAM_RUNNING`。
- H.264 是否包含 SPS/PPS；本服务会在新客户端连接时补发缓存参数集。

## Q: Qt 客户端一连接，ffplay 就断了

这是设计行为：端口 5001 是**单客户端替换模式**。后连接者会关闭旧连接。调试单摄像头时只保留一个 ffplay 或 Qt 客户端。

## Q: 输出 FPS 不是 30

```bash
v4l2-ctl --device=/dev/videoN \
  --get-fmt-video
v4l2-ctl --device=/dev/videoN --list-formats-ext
```

确认摄像头实际 MJPG 1280×720@30。然后查看程序的 `V4L2_CAMERA_PROGRESS`：

- captured 增长但 decoded 不增长：MPP 解码或输入损坏。
- decoded 增长但 encoded 不增长：MPP 编码问题。
- encoded 正常但 PC 卡顿：网络或 PC 解码问题。

## Q: 内存或 fd 持续增长

服务关闭顺序是 TCP → encoder → decoder → capture。确认进程确实收到 SIGTERM，而不是被强杀：

```bash
cat /proc/$(pidof v4l2_camera_stream)/fd/ | wc -l
cat /proc/$(pidof v4l2_camera_stream)/status | grep VmRSS
```

如果服务重复启动，检查旧进程和旧 socket：

```bash
ps aux | grep v4l2_camera_stream
ss -ltnp | grep 5001
```

## Q: 如何报告问题？

请附：

- 开发板型号和系统/内核版本。
- 摄像头真实设备路径和 `v4l2-ctl --list-formats-ext` 输出。
- MPP 版本。
- 完整 `V4L2_CAMERA_*` 日志。
- PC 端 ffplay/ffprobe 错误。
- 是否同时连接了多个客户端。

**上一页**：[6. 性能调优](Performance-Tuning) | **下一页**：[8. API 参考](API-Reference)
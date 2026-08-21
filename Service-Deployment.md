# 4. 服务部署 / Service Deployment

## systemd 单元示例

将以下内容保存为 `/etc/systemd/system/v4l2-camera-stream.service`，按实际路径修改：

```ini
[Unit]
Description=RK3588 Fifth Camera H264 Stream
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=root
WorkingDirectory=/opt/v4l2-camera-stream
ExecStart=/opt/v4l2-camera-stream/build/v4l2_camera_stream /dev/v4l/by-path/<stable-camera-path> 5001
Restart=on-failure
RestartSec=2

[Install]
WantedBy=multi-user.target
```

启用：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now v4l2-camera-stream.service
sudo systemctl status v4l2-camera-stream.service
```

查看日志：

```bash
journalctl -u v4l2-camera-stream.service -f
```

## 生产部署注意事项

- 不要把 `/dev/video29` 写死到 systemd；使用 `/dev/v4l/by-path` 或 udev 别名。
- 先用 `v4l2-ctl` 验证格式，再启动服务。
- `Restart=on-failure` 只解决进程退出，不会解决摄像头硬件断开；硬件断开应配合 udev/设备监控。
- 服务监听 5001，防火墙只开放给监控网段。
- 单客户端替换是设计行为，不是异常。

## systemd 停止顺序

```bash
sudo systemctl stop v4l2-camera-stream.service
sudo systemctl disable v4l2-camera-stream.service
```

程序收到 SIGTERM 后按顺序关闭 TCP、编码器、解码器和 V4L2 capture。

**上一页**：[3. 软件环境](Software-Setup) | **下一页**：[5. 架构详解](Architecture-Deep-Dive)
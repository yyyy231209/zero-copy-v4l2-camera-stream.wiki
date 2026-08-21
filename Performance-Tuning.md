# 6. 性能调优 / Performance Tuning

## 实测基准 / Baseline

| 指标 | 目标/实测 |
|---|---|
| 输入 | MJPG 1280×720@30 |
| 输出 | H.264 1280×720@30 |
| 长时间编码 FPS | 约 30.02 FPS |
| 错误数 | 0（稳定运行时）|
| 目标码率 | 4,000,000 bit/s CBR |
| GOP | 60 帧（约 2 秒）|
| Profile/Level | High / 4.0 |
| 客户端 | 1 个（后连接者替换前者）|

## 延迟路径

```text
摄像头曝光
  → USB/V4L2 dequeue
  → MPP MJPG 解码
  → MPP H.264 编码
  → TCP send
  → PC parser/decoder
  → 显示
```

本服务不在 CPU 上构造 `cv::Mat`，也不保存中间 JPEG，因此板端 CPU 主要负责控制流和 socket 发送。

## 调优参数

### 1. 码率

修改 `src/mpp_encode.cpp` 的初始化参数：

```cpp
encoder.init(1280, 720, 30, 4 * 1000 * 1000);
```

| 码率 | 适用场景 | 代价 |
|---|---|---|
| 2 Mbps | Wi-Fi/弱网 | 细节损失更多 |
| 4 Mbps | 默认 | 画质/带宽平衡 |
| 6 Mbps | 有线局域网 | 带宽更高 |

### 2. GOP

编码器配置通常按 `fps * 2` 设置 GOP 60。GOP 越小，客户端中途连接恢复越快，但 I 帧更多、码率和编码负担更高。

### 3. TCP 客户端

单客户端模式不应改成无界多客户端。若需要多个显示端，建议在服务外增加转发器；不要让采集/编码主循环同步等待多个慢客户端。

### 4. 摄像头格式

优先使用 MJPG，不要直接使用 YUYV 1280×720@30：YUYV 的 USB 带宽和传输压力显著更高。

## 监控命令

```bash
# 进程/线程 CPU
 top -H -p $(pidof v4l2_camera_stream)

# 内存
cat /proc/$(pidof v4l2_camera_stream)/status | grep VmRSS

# 温度
cat /sys/class/thermal/thermal_zone0/temp

# 网络端口
ss -ltnp | grep 5001
```

## 性能异常排查

- FPS 低：检查摄像头是否真的输出 MJPG 1280×720@30。
- errors 增加：检查 USB 供电、MPP 驱动和 V4L2 dequeue 日志。
- PC 卡顿：检查网络丢包、PC 解码缓冲和是否有旧客户端未断开。
- 运行一段时间降速：检查 RK3588 散热和 NPU/VPU 温度。

**上一页**：[5. 架构详解](Architecture-Deep-Dive) | **下一页**：[7. 常见问题](FAQ-and-Troubleshooting)
# RK3588 单摄像头推流服务

数据链路：单路 USB 摄像头 → V4L2 DMABUF → MPP MJPG 解码 → MPP H.264 编码 → TCP 5001。

## 项目定位

独立于四路全景和 NPU 检测运行的服务，把单摄像头画面推送给 PC 端监控软件（ffplay / [panorama-detect-monitor](https://github.com/yyyy231209/panorama-detect-monitor)）。不修改全景主链路，不依赖 OpenCV、RGA 或 OpenCL。

## 页面

| 页面 | 内容 |
|---|---|
| [快速开始](Quick-Start) | 下载、编译、运行和 ffplay 验证 |
| [硬件准备](Hardware-Setup) | 摄像头、RK3588 与 USB 供电 |
| [软件环境](Software-Setup) | MPP、V4L2 与 DMA-heap |
| [服务部署](Service-Deployment) | systemd、设备路径和自动重启 |
| [架构详解](Architecture-Deep-Dive) | V4L2 → MPP → TCP 数据流和所有权 |
| [性能调优](Performance-Tuning) | FPS、码率、GOP 与延迟 |
| [常见问题](FAQ-and-Troubleshooting) | 无画面、设备占用和连接替换 |
| [API 参考](API-Reference) | V4L2、解码、编码与 TCP 接口 |
| [协议与客户端](Protocol-and-Client) | H.264 Annex-B、SPS/PPS、Qt 与 ffplay 接入 |

## 实现要点

- 零拷贝路径：V4L2 DMABUF → MPP buffer → H.264 packet
- 硬件编解码：RK3588 VPU 完成 MJPG 解码和 H.264 编码
- 单客户端替换：端口 5001 后连接者替换旧客户端
- SPS/PPS 补发：中途连接也能初始化 H.264 解码器
- 自动曝光/增益：设备支持时启动阶段设置并回读

## 默认参数

| 参数 | 默认值 |
|---|---|
| 设备 | `/dev/video29`（仅示例，生产不要写死）|
| 输入 | MJPG 1280×720@30 |
| TCP 端口 | 5001 |
| 编码 | H.264 High Profile / Level 4.0 / CABAC |
| 码率 | 4 Mbps CBR |
| GOP | 60 帧（约 2 秒）|

## 相关项目

- [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch)：四路全景，TCP 5000
- [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference)：三核 NPU 检测
- [zero-copy-panorama-npu-pipeline](https://github.com/yyyy231209/zero-copy-panorama-npu-pipeline)：全景+NPU 集成
- [panorama-detect-monitor](https://github.com/yyyy231209/panorama-detect-monitor)：PC 端 Qt 监控客户端（配套项目）


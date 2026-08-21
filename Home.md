# RK3588 单摄像头推流服务 · Wiki

> **Single-Camera H.264 Streaming Service on Rockchip RK3588**
> 单路 USB 摄像头 → V4L2 DMABUF → MPP MJPG 解码 → MPP H.264 编码 → TCP 5001

## 🚀 项目定位 / Overview

这是一个与四路全景和 NPU 检测**并行运行**的独立服务，用于把单摄像头画面推送给 PC 端监控软件（ffplay / [panorama-detect-monitor](https://github.com/yyyy231209/panorama-detect-monitor)）。它不修改全景主链路，也不依赖 OpenCV、RGA 或 OpenCL。

## 📖 Wiki 导航 / Navigation

| 页面 | 内容 |
|---|---|
| [1. 快速开始](Quick-Start) | 下载、编译、运行、ffplay 验证 |
| [2. 硬件准备](Hardware-Setup) | 摄像头、RK3588、USB 供电 |
| [3. 软件环境](Software-Setup) | MPP、V4L2、DMA-heap |
| [4. 服务部署](Service-Deployment) | systemd、设备路径、自动重启 |
| [5. 架构详解](Architecture-Deep-Dive) | V4L2→MPP→TCP 数据流和所有权 |
| [6. 性能调优](Performance-Tuning) | FPS、码率、GOP、延迟 |
| [7. 常见问题](FAQ-and-Troubleshooting) | 无画面、设备占用、连接替换 |
| [8. API 参考](API-Reference) | V4L2/解码/编码/TCP 接口 |
| [9. 协议与客户端](Protocol-and-Client) | H.264 Annex-B、SPS/PPS、Qt/ffplay 接入 |

## ✨ 核心特性 / Highlights

- **零拷贝路径**：V4L2 DMABUF → MPP buffer → H.264 packet
- **硬件编解码**：RK3588 VPU 完成 MJPG 解码和 H.264 编码
- **单客户端替换**：端口 5001 后连接者替换旧客户端
- **SPS/PPS 补发**：中途连接也能初始化 H.264 解码器
- **自动曝光/增益**：设备支持时启动阶段设置并回读

## 📊 默认参数 / Defaults

| 参数 | 默认值 |
|---|---|
| 设备 | `/dev/video29`（仅示例，生产不要写死）|
| 输入 | MJPG 1280×720@30 |
| TCP 端口 | 5001 |
| 编码 | H.264 High Profile / Level 4.0 / CABAC |
| 码率 | 4 Mbps CBR |
| GOP | 60 帧（约 2 秒）|

## 🔗 相关项目 / Related Projects

- [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch)：四路全景，TCP 5000
- [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference)：三核 NPU 检测
- [zero-copy-panorama-npu-pipeline](https://github.com/yyyy231209/zero-copy-panorama-npu-pipeline)：全景+NPU 集成
- [panorama-detect-monitor](https://github.com/yyyy231209/panorama-detect-monitor)：PC 端 Qt 监控客户端（配套项目）

**下一步**：[1. 快速开始](Quick-Start)

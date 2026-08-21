# 3. 软件环境 / Software Setup

## 系统依赖

```bash
sudo apt-get update
sudo apt-get install -y build-essential v4l-utils
```

核心库只有 MPP：

| 依赖 | 用途 |
|---|---|
| V4L2 | 摄像头采集、DMABUF 队列 |
| Rockchip MPP | MJPG 硬解和 H.264 硬编 |
| Linux dma-heap | NV12 缓冲分配 |
| POSIX socket | TCP 推流 |
| pthread/std::thread | accept 线程 |

本项目**不依赖** OpenCV、RGA、OpenCL、RKNN。

## MPP 自编译

```bash
cd ~
git clone -b develop https://github.com/rockchip-linux/mpp.git
cd mpp
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr/local ..
make -j$(nproc)
sudo make install
sudo ldconfig
```

验证：

```bash
ls /usr/local/lib/librockchip_mpp.so*
ldconfig -p | grep rockchip_mpp
```

## dma-heap

```bash
ls /dev/dma_heap/
```

本服务的分配器优先使用平台提供的 uncached heap；不同 Rockchip BSP 名称可能不同。若板端没有可用 dma-heap，检查内核配置 `CONFIG_DMABUF_HEAPS` 和 CMA heap。

## 编译器

Makefile 使用：

```text
-std=c++17 -Wall -Wextra -Wpedantic -pthread
```

**上一页**：[2. 硬件准备](Hardware-Setup) | **下一页**：[4. 服务部署](Service-Deployment)
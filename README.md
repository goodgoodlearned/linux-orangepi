# A733 VIN 驱动 NV12M / NV21M 色度行步长修复

> 本文的实机日志、部署参数与测试结论来自本次实验记录；文档整理未重新执行开发板上的硬件验证。

## 1. 项目简介

本项目基于 Orange Pi Zero 3W（全志 A733）Linux BSP，针对 IMX219 摄像头采集 NV12 图像时出现的色斑、色度错位问题，通过 V4L2 格式协商、VB2 缓冲区管理及 VIN DMA 驱动源码分析，定位并修复色度平面 stride 计算错误。

修复后实现 1080P NV12 原生图像采集与 H.264 硬件编码 RTP 推流，消除 BGR 到 NV12 的 CPU 软件颜色空间转换环节。

## 2. 开发环境

| 项目 | 配置 |
| --- | --- |
| 开发板 | Orange Pi Zero 3W |
| SoC | Allwinner A733 |
| 摄像头 | Sony IMX219 |
| 操作系统 | Debian 11 Bullseye |
| Linux 内核 | 5.15.147-sun60iw2 |
| BSP 基础分支 | `orange-pi-5.15-sun60iw2` |
| 开发分支 | `a733-vin-yuv-fix` |
| 交叉编译工具链 | Arm GNU Toolchain 11.2-2022.02 |
| 交叉编译架构 | AArch64 |
| 视频设备 | `/dev/video8` |
| 测试分辨率 | 1920 × 1080 |
| 协商帧率 | 30 FPS |
| 多媒体框架 | GStreamer |
| 硬件编码器 | OMX H.264 Encoder |

## 3. 问题描述

原厂 VIN 驱动输出 NV12 图像时，画面存在明显色斑及色度异常，而 BGR 格式能够正常采集。修改前采用以下视频处理链路：

```text
IMX219 → MIPI CSI → ISP → VIN DMA → BGR888
    → videoconvert (CPU) → NV12 → VPU H.264 → RTP/UDP
```

该方案虽然能够正常推流，但引入额外的软件颜色格式转换和内存访问开销。

## 4. 问题定位与原因分析

### 4.1 V4L2 格式协商分析

通过 GStreamer 调试日志分析实际协商的 V4L2 像素格式及平面参数：

```bash
GST_DEBUG="v4l2*:6" gst-launch-1.0 -e -v \
    v4l2src device=/dev/video8 \
    io-mode=2 en-awisp=1 en-largemode=0 num-buffers=30 \
    ! "video/x-raw,format=NV12,width=1920,height=1080,framerate=30/1" \
    ! jpegenc ! multifilesink location="test_%02d.jpg" \
    2>&1 | tee ~/vin_test.log

grep -Ei "stride|sizeimage" ~/vin_test.log
```

实际协商格式为 NM12，即 `V4L2_PIX_FMT_NV12M`。原驱动返回：

```text
Y  stride 1920, sizeimage 2073600
UV stride  960, sizeimage 1036800
Got sizeimage 3110400
```

其中 UV 平面的 stride 存在异常。

### 4.2 NV12 图像存储结构分析

NV12 属于 YUV420 半平面格式，Y 平面保存亮度信息，UV 平面交错保存 U、V 色度信息；NV12M 为其多平面版本。

```text
Y Plane:
Y0  Y1  Y2  Y3  Y4  Y5  ...
Y0  Y1  Y2  Y3  Y4  Y5  ...
...

UV Plane:
U0  V0  U1  V1  U2  V2  ...
U0  V0  U1  V1  U2  V2  ...
...
```

对于本次 1920 × 1080 紧密排列的有效图像：

| 参数 | Y Plane | UV Plane |
| --- | ---: | ---: |
| 每行字节数 | 1920 | 1920 |
| 行数 | 1080 | 540 |
| 有效数据大小（Bytes） | 2073600 | 1036800 |

UV 平面每行包含 960 组 U/V 数据，每组占两个字节，因此实际行步长应为 1920 字节，而不是 960 字节。

### 4.3 驱动源码分析

源码路径：[bsp/drivers/vin/vin-video/vin_video.c](bsp/drivers/vin/vin-video/vin_video.c)。

原驱动采用如下方式计算各平面的 bytesperline：

```c
bytesperline = width * depth[i] / 8;
```

对于 NV12M，该计算将色度平面的平均存储位深用于物理行步长计算，导致 UV stride 被错误计算为图像宽度的一半。

进一步分析 VIN DMA 配置发现，NV12/NV21 半平面格式的硬件色度行步长配置与亮度行步长一致。因此 DMA 配置与 V4L2 返回给用户空间的 stride 描述不一致，导致 GStreamer 错误解析色度数据。

## 5. 驱动修复方案

### 5.1 修改 queue_setup()

修正驱动内部保存的色度平面行步长：

```c
/* Fix chroma stride for semi-planar YUV420 formats */
if (cap->frame.fmt.fourcc == V4L2_PIX_FMT_NV12M ||
    cap->frame.fmt.fourcc == V4L2_PIX_FMT_NV21M) {
    cap->frame.bytesperline[1] = cap->frame.bytesperline[0];
}
```

### 5.2 修改 __vin_set_fmt()

修正 V4L2 格式协商返回给用户空间的色度行步长：

```c
/* Fix chroma stride for semi-planar YUV420 formats */
if (i == 1 &&
    (cap->frame.fmt.fourcc == V4L2_PIX_FMT_NV12M ||
     cap->frame.fmt.fourcc == V4L2_PIX_FMT_NV21M)) {
    pixm->plane_fmt[i].bytesperline = pixm->plane_fmt[0].bytesperline;
}
```

本次修改仅修正 NV12M/NV21M 的 stride 描述，不改变 DMA 硬件配置、像素位深、sizeimage 及缓冲区分配算法。

修复提交：[499d262](https://github.com/goodgoodlearned/linux-orangepi/commit/499d26204f0a9392c78003367162a822898b78ae)。

## 6. 内核模块编译

在开发板导出当前运行内核的配置：

```bash
zcat /proc/config.gz > board.config
```

将配置文件复制至 Ubuntu 编译主机的内核源码目录，并确保交叉编译工具链已加入 PATH。

```bash
export ARCH=arm64
export CROSS_COMPILE=aarch64-none-linux-gnu-
export LOCALVERSION=-sun60iw2

cp board.config .config
make olddefconfig
make modules_prepare
make M=bsp/drivers/vin modules -j$(nproc)
```

生成的内核模块：`bsp/drivers/vin/vin_v4l2.ko`。

检查模块版本：

```bash
modinfo bsp/drivers/vin/vin_v4l2.ko
```

本次实验编译环境缺少完整的 `Module.symvers`，通过 vermagic、未定义符号对比、未修改版模块开机加载及实际采集进行验证。这些检查不能替代完整 ABI 验证，正式部署建议采用匹配的完整内核构建产物。

## 7. 驱动部署

首次替换前备份原厂模块，确认备份有效，并准备串口或离线存储恢复手段。若已经替换过模块，不要将当前模块误作原厂备份。

```bash
VIN_PATH=/lib/modules/$(uname -r)/kernel/bsp/drivers/vin/vin_v4l2.ko

mkdir -p ~/vin_backup/vin
# 仅在当前文件为原厂模块且尚未备份时执行复制
test -e ~/vin_backup/vin/vin_v4l2.ko || \
    cp "$VIN_PATH" ~/vin_backup/vin/vin_v4l2.ko
```

检查启动使用的 initramfs 是否包含 VIN 模块：

```bash
sudo lsinitramfs /boot/initrd.img-$(uname -r) \
    | grep -E "vin_v4l2|vin_io"
```

如果启动镜像包含旧模块，需要先按对应 BSP 启动流程更新启动镜像。确认修复模块与运行内核匹配后，安装驱动：

```bash
sudo install -m 644 ~/vin_test/yuv_fix/vin_v4l2.ko "$VIN_PATH"
sudo depmod -a $(uname -r)
sudo modprobe --show-depends vin_v4l2
```

确认模块依赖完整后重启（不进行运行时热卸载和重载）：

```bash
sync
sudo reboot
```

重启后检查模块加载情况：

```bash
cat /sys/module/vin_v4l2/srcversion
lsmod | grep -E "vin|imx219|videobuf2"
sudo dmesg | grep -Ei "vin_v4l2|unknown symbol"
```

本次修复版模块的 srcversion 为 `8C93C5E99D625AE8933D9C7`（其他构建可能不同）。若部署失败，可通过已验证的原厂模块备份恢复，重新执行 depmod 并重启。

## 8. 实验结果

### 8.1 Stride 修复结果

| 参数 | 修改前 | 修改后 |
| --- | ---: | ---: |
| Y stride (Bytes) | 1920 | 1920 |
| UV stride (Bytes) | 960 | 1920 |
| Y sizeimage (Bytes) | 2073600 | 2073600 |
| UV sizeimage (Bytes) | 1036800 | 1036800 |
| 总 sizeimage (Bytes) | 3110400 | 3110400 |
| 稳定输出阶段图像色斑 | 存在 | 消失 |
| NV12 图像采集 | 色度异常 | 稳定帧正常 |
| 原生 NV12 H.264 编码及 RTP 推流 | — | 通过验证 |

修改后 GStreamer 格式协商日志：

```text
stride 1920, sizeimage 2073600
stride 1920, sizeimage 1036800
Got sizeimage 3110400
```

表中 sizeimage 为格式协商返回值，不等同于实际 DMA 缓冲区分配长度。

### 8.2 修复前后实机图像对比

| 修复前 | 修复后 |
| :---: | :---: |
| ![修复前的 NV12 图像](docs/nv12_before.webp) | ![修复后的 NV12 图像](docs/nv12_after.webp) |
| 明显紫色色带、色块及色度错位 | 稳定输出画面颜色正常，未见此前的明显色带 |

以上为修复前后不同场景的实机图像，用于定性展示色度异常修复效果，并非同场景的定量画质对比。

### 8.3 NV12 直接硬件编码与 RTP 推流

```bash
gst-launch-1.0 -e -v \
    v4l2src device=/dev/video8 \
    io-mode=2 en-awisp=1 en-largemode=0 \
    ! "video/x-raw,format=NV12,width=1920,height=1080,framerate=30/1" \
    ! identity drop-allocation=true \
    ! omxh264videoenc \
    ! h264parse \
    ! rtph264pay config-interval=1 pt=96 mtu=1400 \
    ! udpsink host=RECEIVER_IP port=5000 sync=false async=false
```

将 `RECEIVER_IP` 替换为视频接收端地址。运行环境需要厂商提供的 AWISP 和 OMX GStreamer 插件。

修复后视频链路：

```text
IMX219 → MIPI CSI → ISP → VIN DMA → NV12
    → VPU H.264 → RTP/UDP
```

实机验证 NV12 抓拍及直接硬件编码推流正常，无需使用 videoconvert 进行软件颜色空间转换。当前链路不等同于 DMA-BUF 零拷贝。

### 8.4 理论性能优化

在 1920 × 1080、30 FPS 条件下：

| 指标 | BGR888 | NV12 |
| --- | ---: | ---: |
| 每像素有效数据量 | 3 Bytes | 1.5 Bytes |
| 单帧有效数据量 | 6.22 MB | 3.11 MB |
| 理论有效图像数据量 | 186.62 MB/s | 93.31 MB/s |
| CPU 软件颜色转换 | 需要 | 不需要 |

理论有效图像数据量减少约 50%，同时去除软件颜色格式转换环节。上述为理论计算，不代表实测 CPU 占用率或总内存带宽下降幅度。

## 9. 相关链接与说明

- [Orange Pi 官方 Linux BSP](https://github.com/orangepi-xunlong/linux-orangepi)
- [A733 VIN 驱动修复分支](https://github.com/goodgoodlearned/linux-orangepi/tree/a733-vin-yuv-fix)
- [VIN stride 修复提交](https://github.com/goodgoodlearned/linux-orangepi/commit/499d26204f0a9392c78003367162a822898b78ae)

本次补丁覆盖 NV12M 和 NV21M，已完成 NV12M 的实机验证，NV21M 尚未单独验证。相关内核及驱动源码遵循原仓库和对应源码文件的许可证声明。

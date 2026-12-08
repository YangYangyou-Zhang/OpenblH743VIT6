# OpenblH743VIT6 — STM32H743 飞控

基于 **STM32H743VIT6** 的定制飞控（Board ID 18848），支持 PX4、ArduPilot、Betaflight 和 INAV。
仓库包含硬件设计（原理图、PCB、BOM、Gerber）、结构模型、参数配置和预编译固件。

硬件工程同时发布在 **立创开源硬件平台（OSHWHub）**：
[OpenblH743VIT6 飞控板](https://oshwhub.com/yangyangyou/project_nuqtfxty)。

[English](README.md)

## 接口图

| VIT6 正面 | VIT6 背面 |
|---|---|
| [![VIT6 正面](PPT/annotated/H743VIT6_top_preview.webp)](PPT/annotated/H743VIT6_top_annotated.png) | [![VIT6 背面](PPT/annotated/H743VIT6_back_preview.webp)](PPT/annotated/H743VIT6_back_annotated.png) |
| **MINI 正面** | **MINI 背面** |
| [![MINI 正面](PPT/annotated/H743MINI_top_preview.webp)](PPT/annotated/H743MINI_top_annotated.png) | [![MINI 背面](PPT/annotated/H743MINI_back_preview.webp)](PPT/annotated/H743MINI_back_annotated.png) |

点击图片查看原图。接口与串口对应表：
[interface_map_en.md](PPT/interface_map_en.md) · [接口说明](PPT/interface_map_zh.md)。

## 特性

- STM32H743VIT6，**Board ID 18848**；ArduPilot 目标使用 **APM bootloader**，PX4 目标使用本板的 **PX4 bootloader**，两者都占 `0x08000000`
- 板载两路 MPU6500；三个 IMU 片选位置（PB12 / PD7 / PD5）都兼容 **ICM-42605 / ICM-42688-P**
- SPL06 气压计、QMC5883P 罗盘、AT7456E OSD、microSD、CAN/UAVCAN、USB
- DShot + 电调遥测，可选 INA238 电流计
- PX4 固件带固定翼/VTOL 支持、状态 LED 和完整串口映射
- 提供 PX4、ArduPilot（Copter/Plane）、Betaflight、INAV 预编译固件

## 硬件

| 项目 | 说明 |
|---|---|
| MCU | STM32H743VIT6（Cortex-M7），Board ID 18848 |
| IMU0 / IMU1 | 2× MPU6500（SPI2 CS PB12 / SPI3 CS PD7）；两个位置也兼容 ICM-42605 / ICM-42688-P |
| 可选 IMU2 | SPI3 CS PD5 —— MPU6500 或 ICM-42605 / ICM-42688-P |
| 气压计 | SPL06（I2C，0x76/0x77 自动扫描） |
| 罗盘 | QMC5883P（I2C1，0x2C），支持外接罗盘 |
| OSD | AT7456E（SPI1，CS PC4） |
| 存储 | microSD（SDMMC1） |
| CAN | UAVCAN / DroneCAN，PB8(RX) / PB9(TX) |
| 遥控输入 | USART6（PX4 `ttyS5`） |
| GPS | USART1（GPS1）、USART3（GPS2） |
| 遥测 | USART2（TEL1）、UART4（TEL2）、UART8（TEL3）、UART7（URT6） |
| PWM | 12 路（参数存 flash 的变体为 10 路，PB0 改为无源蜂鸣器） |
| 电池 | PC0（电压）/ PC1（电流）ADC；可选 INA238 |
| 安全开关 | PB2 |

硬件设计文件同时包含 **VIT6** 和 **MINI** 两块板；本仓库的固件板级移植与预编译目标以 VIT6 命名。
完整的**立创EDA专业版**工程（VIT6 + MINI）为
`Circuit_diagram电路图/ProPrj_OpenblH743飞控板星火计划_2026-11-04.epro2`，可直接用立创EDA专业版打开。
硬件设计已在 [立创开源硬件平台](https://oshwhub.com/yangyangyou/project_nuqtfxty) 发布，可在线查看原理图和 PCB。

## 固件

| 系列 | 版本 | 目标 | 说明 |
|---|---|---|---|
| PX4 | v1.18.0 | `openbl_h743_default`、`openbl_h743_dds`、`openbl_h743fp_default`、`openbl_h743fp_dds` | `default` = CAN/UAVCAN，`dds` = uXRCE-DDS；`h743` = 参数存 SD 卡，`h743fp` = 参数存内部 flash；`openbl_h743fp_default` 不支持应用内更新引导 |
| ArduPilot | Copter 4.7.3 / Plane 4.7.3 | `arducopter`、`arduplane`、bootloader | 板级 hwdef 在 `firmware固件/src编译源代码资料/APM/` |
| Betaflight | 4.5.3 | 单一目标 | 配置在 `firmware固件/src编译源代码资料/Betafight/` |
| INAV | 9.0.1 | 单一目标 | 配置在 `firmware固件/src编译源代码资料/INAV/` |

预编译固件以 **[GitHub Releases](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases)** 发布（镜像：[Gitee 发行版](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases)）。固件二进制不入 git，各版本下载索引见 [`firmware固件/built已编译固件/README.md`](firmware固件/built已编译固件/README.md)。

PX4 有三种文件：`.px4` 只含应用（QGC 烧录）；`.hex` 与 `*-merged.bin` 都含 `0x08000000` 的引导
和 `0x08020000` 的应用（用 ST-Link/OpenOCD，合并 BIN 的写入地址是 `0x08000000`）。单独的
`openblh743_bootloader_1.18.0.bin`、`openblh743fp_bootloader_1.18.0.bin` 是两套引导本体。

> **Bootloader 注意**：ArduPilot 使用 **APM bootloader**；PX4 使用**本板专用的 PX4 bootloader**。
> 因此刷 PX4 合并镜像会替换 APM bootloader，切回 ArduPilot 前需要重新烧回 APM bootloader。
> Betaflight 和 INAV 从 `0x08000000` 直接链接，会覆盖当时安装的引导。
>
> **SD 与 FP 的引导不能互换。** 两者都报板号 `18848`，但 FP 引导把正常应用更新限制在 1–14 扇区，
> 以保留最后 128 KiB（`0x081E0000`–`0x081FFFFF`）给参数。不要用板号或文件大小判断引导类型。

### PX4 v1.18.0（2026-11-27）

- 四个目标全部基于官方 [PX4 v1.18.0 正式版标签](https://github.com/PX4/PX4-Autopilot/releases/tag/v1.18.0)
  （`935addf1d6`）重新编译，ARM GCC 10.2.1。这是 Openbl 定制构建，不是上游为本板发布的成品。
- `openbl_h743fp_default` 需要 1,850,524 B，而应用区只有 1,835,008 B，超出 15,516 B。只在这一
  目标上去掉应用内引导更新（`bl_update` / `SYS_BL_UPDATE`），释放 40,640 B，余 25,124 B。
  CAN、飞控、传感器与陀螺仪 FFT 均保留，其合并 HEX 仍含 FP 引导。
- 新增两块板各自的引导（均为 41,264 B）；FP 引导把正常应用更新限制在 1–14 扇区。
- H7 引导改为擦除前对**整个目标扇区**做空白检查；上游原先只检查一个 32 字节编程页，可能跳过
  实际有数据的扇区。
- VL53L1X 保留下视 20 ms 轮询 / 100 ms 预算 / 110 ms 测量间隔，并传入 v1.18 的质量字段；
  ICM-42605 仍兼容 `WHO_AM_I` `0x47`；uXRCE-DDS 仍为 v2。
- 应用大小：`default` 1,850,392 B、`dds` 1,764,792 B、`fp_dds` 1,768,684 B、
  `fp_default` 1,809,884 B。
- **台架状态：** 板卡作者已把四个应用和两套引导实际烧录到硬件并反馈正常（2026-11-27）。这是
  板卡作者的反馈，不是本仓库内的独立台架记录；新板仍需复核 QGC 更新、参数持久化和 ST-Link 恢复。

## 仓库结构

| 路径 | 说明 |
|---|---|
| [`Circuit_diagram电路图/`](Circuit_diagram电路图/) | 原理图（PDF）、PCB Gerber、BOM、坐标文件、立创EDA专业版工程（VIT6 与 MINI） |
| [`STL图纸/`](STL图纸/) | 结构件 3D 模型与钢网框 |
| [`firmware固件/built已编译固件/`](firmware固件/built已编译固件/) | 固件下载索引——二进制以 [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases) / [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases) Releases 发布，不入 git |
| [`firmware固件/src编译源代码资料/`](firmware固件/src编译源代码资料/) | PX4 板级源码、ArduPilot hwdef、Betaflight/INAV 配置、编译说明 |
| [`param参数/`](param参数/) | INA238（DPM238）电流计的 SD 卡参数包 |
| [`PPT/`](PPT/) | 接口映射文档与四张标注图 |
| `LICENSE`、`LICENSE-HARDWARE`、`NOTICE.md` | 许可与第三方声明 |

## 文档

| 文档 | English | 中文 |
|---|---|---|
| PX4 板级（参数存 SD） | [`readme.md`](firmware固件/src编译源代码资料/PX4/openblh743/readme.md) | [`readme_zh.md`](firmware固件/src编译源代码资料/PX4/openblh743/readme_zh.md) |
| PX4 参数存 flash 变体 | [`readme.md`](firmware固件/src编译源代码资料/PX4/openblh743fp/readme.md) | [`readme_zh.md`](firmware固件/src编译源代码资料/PX4/openblh743fp/readme_zh.md) |
| GPIO / 引脚参考 | [`gpio.md`](firmware固件/src编译源代码资料/PX4/openblh743/gpio.md) | [`gpio_zh.md`](firmware固件/src编译源代码资料/PX4/openblh743/gpio_zh.md) |
| ArduPilot 移植 | [`readme.md`](firmware固件/src编译源代码资料/APM/readme.md) | [`readme_zh.md`](firmware固件/src编译源代码资料/APM/readme_zh.md) |
| Betaflight target（VIT6） | [`README.md`](firmware固件/src编译源代码资料/Betafight/OpenblH743VIT6/README.md) | [`README_zh.md`](firmware固件/src编译源代码资料/Betafight/OpenblH743VIT6/README_zh.md) |
| Betaflight 编译说明 | [`how_to_build_en.txt`](firmware固件/src编译源代码资料/Betafight/how_to_build_en.txt) | [`编译方法.txt`](firmware固件/src编译源代码资料/Betafight/编译方法.txt) |
| INAV target（VIT6） | [`README_en.md`](firmware固件/src编译源代码资料/INAV/OpenblH743VIT6/README_en.md) | [`README.md`](firmware固件/src编译源代码资料/INAV/OpenblH743VIT6/README.md) |
| INAV 编译说明 | [`how_to_build_en.txt`](firmware固件/src编译源代码资料/INAV/how_to_build_en.txt) | [`编译方法.txt`](firmware固件/src编译源代码资料/INAV/编译方法.txt) |
| INA238 / DPM238 配置 | [`INSTRUCTIONS_EN.txt`](param参数/OpenblH743_DPM238_SD_px4/INSTRUCTIONS_EN.txt) | [`使用说明.txt`](param参数/OpenblH743_DPM238_SD_px4/使用说明.txt) |
| 接口映射（VIT6 / MINI） | [`interface_map_en.md`](PPT/interface_map_en.md) | [`interface_map_zh.md`](PPT/interface_map_zh.md) |

## 从源码编译

**PX4** —— 使用 PX4 Autopilot 源码树，把本仓库的 `boards/openbl/h743` 和
`boards/openbl/h743fp` 复制到 `boards/openbl/`，用 GCC 10.2.1
（`arm-none-eabi-10-2020-q4-major`）编译；GCC 13.x 生成的 H7 代码无法启动。

```bash
make openbl_h743_default
make openbl_h743_dds
make openbl_h743fp_default
make openbl_h743fp_dds
```

PX4 板级文档里记录了裁剪项、flash 预算、对 PX4 公共代码的本地补丁（`shared_src/`）
以及合并 hex 的步骤。

**ArduPilot**

```bash
./waf configure --board OpenblH743VIT6
./waf copter     # 或：./waf plane
```

bootloader 编译和产物说明见 ArduPilot 文档。

**Betaflight / INAV** —— 见对应源码目录下的编译说明。

## 注意事项

- **参数存储**：`openbl_h743_*` 参数存 SD 卡；`openbl_h743fp_*` 参数存最后一个 128 KB flash
  扇区，无 SD 卡也能保存参数（飞行日志仍需要 SD 卡）。
- **空速**：参考机型没有空速计；VTOL 前转换按姿态/时间完成，TECS 在无空速模式下运行。
  固定翼飞行前建议加空速管。
- **精确着陆**：保留了着陆目标估计器，供后续机载电脑（MAVLink `LANDING_TARGET`）或 IRLock
  使用；仓库内未包含目标传感器。
- **SPI2** 在本板修订上为轮询模式（DMA 流冲突）；SPI3 使用 DMA。
- **ICM-42605 驱动兼容性**：本地补丁同时接受 ICM-42688-P（WHO_AM_I `0x47`），以
  ICM-42605 兼容模式运行（16-bit FIFO、复位默认滤波）。飞行前请先台架验证传感器数据。

## 许可

本仓库同时包含原创内容和第三方内容，完整声明见 [`NOTICE.md`](NOTICE.md)。

- **原创内容** —— 硬件设计文件、结构模型、参数配置以及自行编写的固件代码：
  **CC BY-NC-SA 4.0**（署名-非商业性使用-相同方式共享），见 [`LICENSE`](LICENSE) 和
  [`LICENSE-HARDWARE`](LICENSE-HARDWARE)。商业使用需事先取得作者书面授权。
- **PX4 衍生**固件与源码：**BSD-3-Clause**（© PX4 Development Team）。
- **ArduPilot / Betaflight / INAV 衍生**内容：**GPL-3.0**，遵循各自原始许可。
- 第三方文件保留其原始版权头和许可。

## 作者

**洋洋柚**

- Gitee：[@zhangyangyangyou](https://gitee.com/zhangyangyangyou)
- GitHub：[@YangYangyou-Zhang](https://github.com/YangYangyou-Zhang)
- 立创开源硬件平台：[OpenblH743VIT6](https://oshwhub.com/yangyangyou/project_nuqtfxty)
- B站 / 抖音：洋洋柚Y

联系方式与权威的许可/署名声明以 [`NOTICE.md`](NOTICE.md) 为准。


> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/betaflight-4.5.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/betaflight-4.5.3)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# Betaflight 4.5.3 — OpenblH743VIT6 (STM32H743VIT6, 2 MB flash) — flash / 烧录说明

The `.hex` is a **whole-chip image** linked from `0x08000000` (no separate bootloader is required).
`.hex` 是从 `0x08000000` 链接的整片镜像，**不需要单独的 bootloader**。

## Build / 构建

| Item | Value |
|---|---|
| Betaflight | 4.5.3 |
| Target | OpenblH743VIT6 |
| Compiler | GCC 10.2.1 |
| Build date | 2026-12-09 |
| Hex SHA256 | `bb37b4544f5555956e60a7431d4f370f011c54e278e9a8dfab63ee23c8155ebd` |
| Flash usage | 531,583 B / 1,792 KB (28.97%) |

## What changed / 改动

- SD card (SDMMC1, 4-bit SDIO) is enabled. The previous build left `USE_SDCARD` disabled because the target was missing `SDIO_DEVICE` and the SDIO pin defines; on STM32H7 Betaflight forces `sdcard_mode = SDIO`, so `sdioHardware` stayed `NULL` and `SD_Init()` dereferenced it during boot. The target now defines `SDIO_DEVICE = SDIODEV_1`, `SDIO_USE_4BIT`, and `CK/CMD/D0-D3 = PC12/PD2/PC8-PC11`.
- Blackbox defaults to the SD card (`blackbox_device = SDCARD`). A real `.BFL` log was generated on the bench.
- OSD defaults are fixed for the onboard analog AT7456E: `vcd_video_system = AUTO` and `osd_displayport_device = MAX7456`. Betaflight's `USE_OSD_HD` default otherwise selects the MSP displayport and the HD video system, which makes the MAX7456 invisible.
- LED mapping follows the hardware: `LED0 = PE2` (red) is the status/heartbeat LED and `LED1 = PE3` (green) is the GPS/activity LED. The MINI board has only the red LED populated, so the single LED now blinks as the system-alive indicator; on the VIT6 board the green LED keeps its normal GPS/activity blink.
- SPL06 barometer and QMC5883P compass still come from the local patches under `firmware固件/src编译源代码资料/Betafight/patches/`; they target Betaflight 4.5.3 only.

- 已启用 SD 卡（SDMMC1，4-bit SDIO）。旧固件因为没有定义 `SDIO_DEVICE` 和 SDIO 引脚，只能保持 `USE_SDCARD` 关闭；STM32H7 上只要定义了 `USE_SDCARD_SDIO`，Betaflight 就会强制 `sdcard_mode = SDIO`，此时 `sdioHardware` 为 `NULL`，启动时 `SD_Init()` 解引用它导致卡死。现在目标里已定义 `SDIO_DEVICE = SDIODEV_1`、`SDIO_USE_4BIT`，以及 `CK/CMD/D0-D3 = PC12/PD2/PC8-PC11`。
- 黑盒默认写入 SD 卡（`blackbox_device = SDCARD`），实板已生成真实的 `.BFL` 日志。
- OSD 默认值已按板载模拟 AT7456E 固定：`vcd_video_system = AUTO`、`osd_displayport_device = MAX7456`。Betaflight 的 `USE_OSD_HD` 默认会选 MSP displayport 和 HD 视频制式，导致 MAX7456 不被识别。
- LED 映射按硬件改为 `LED0 = PE2`（红灯，状态/心跳）和 `LED1 = PE3`（绿灯，GPS/活动）。MINI 版只焊了红灯，现在这颗唯一的灯会作为系统存活指示慢闪；VIT6 上绿灯仍按原来的 GPS/活动频率闪烁。
- SPL06 气压计和 QMC5883P 罗盘仍依赖 `firmware固件/src编译源代码资料/Betafight/patches/` 下的本地补丁，仅适用于 Betaflight 4.5.3。

## Flash / 烧录

- **Betaflight Configurator / INAV Configurator**: open *Firmware Flasher*, load the `.hex`, enter DFU mode (hold BOOT0 while plugging USB), flash with "full chip erase".
- **STM32CubeProgrammer** (ST-Link or DFU):
  ```bash
  STM32_Programmer_CLI.exe -c port=USB1 -e all
  STM32_Programmer_CLI.exe -w <firmware>.hex -v
  ```

## Verification / 验证状态

- `status` reports `SD card: 'SL08G', 7,761,920 kB` and `Filesystem: Ready`; `blackbox_device = SDCARD`.
- With `blackbox_mode = ALWAYS`, the card generated `LOGS/LOG00001.BFL` (1,572,864 B, standard Blackbox header) — SD write path verified.
- `status` reports `OSD: MAX7456 (30 x 13)`; `vcd_video_system = AUTO` and `osd_displayport_device = MAX7456` are compiled-in defaults.
- Sensors: `GYRO=MPU6500, ACC=MPU6500, BARO=SPL06, MAG=QMC5883P`; both gyros detected.
- The board owner confirmed the red LED (PE2) blinks normally as the status LED.
- No flight test or full sensor calibration was performed; GPS was not enabled during the bench test.

- `status` 显示 `SD card: 'SL08G', 7,761,920 kB`、`Filesystem: Ready`，`blackbox_device = SDCARD`。
- 将 `blackbox_mode` 设为 `ALWAYS` 后，卡上生成 `LOGS/LOG00001.BFL`（1,572,864 B，标准 Blackbox 文件头），SD 写入链路已验证。
- `status` 显示 `OSD: MAX7456 (30 x 13)`；`vcd_video_system = AUTO`、`osd_displayport_device = MAX7456` 已固化为默认值。
- 传感器：`GYRO=MPU6500, ACC=MPU6500, BARO=SPL06, MAG=QMC5883P`，双陀螺均识别。
- 板主已确认红灯（PE2）作为状态灯正常闪烁。
- 未做飞行测试和完整传感器校准；台架测试时未接 GPS。

## Notes / 注意

- Flashing this image overwrites any installed APM/PX4 bootloader. To return to ArduPilot/PX4, reflash the corresponding bootloader first.
- 烧录此镜像会覆盖已安装的 APM/PX4 引导；切回 ArduPilot/PX4 前需先烧回对应引导。
- After a full-chip flash, run `defaults` + `save` once in the CLI so the compiled-in target defaults (IMU orientation, LED mapping, SD/OSD settings) are applied.
- 整片擦除烧录后，建议在 CLI 执行一次 `defaults` + `save`，让目标内置的默认值（IMU 方向、LED 映射、SD/OSD 设置）生效。
- The SD card must be FAT32. The bench card was an 8 GB `SL08G`; `Filesystem: Ready` is the expected state before blackbox logging.
- SD 卡必须是 FAT32；台架使用 8 GB `SL08G`，黑盒记录前应看到 `Filesystem: Ready`。
- 12 PWM outputs; PD15 (PWM8) and PE6 (PWM10) have no timer DMA and cannot use DShot. PB0/PB1 are PWM11/12, not a buzzer. CAN is not enabled.
- 12 路 PWM，其中 PD15（PWM8）和 PE6（PWM10）没有定时器 DMA，不能使用 DShot；PB0/PB1 是 PWM11/12，不是蜂鸣器；未启用 CAN。

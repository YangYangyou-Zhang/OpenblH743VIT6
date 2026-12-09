> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/inav-9.0.1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/inav-9.0.1)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# INAV 9.0.1 — OpenblH743VIT6 (STM32H743VIT6, 2 MB flash) — flash / 烧录说明

The `.hex` is a **whole-chip image** linked from `0x08000000` (no separate bootloader is required).
`.hex` 是从 `0x08000000` 链接的整片镜像，**不需要单独的 bootloader**。

## Build / 构建

| Item | Value |
|---|---|
| INAV | 9.0.1 (upstream `d44f2cf6`) |
| Target | OpenblH743VIT6 |
| Compiler | GCC 13.2.1 |
| Build date | 2026-12-09 |
| Hex size | 1,858,857 B |
| Hex SHA256 | `aa312b9c2406bcb33188a05bd68fcc19c70efd2eb911496b8da89ec676b9355b` |
| Flash usage | 659,867 B / 1,792 KB (35.96%) |

## What changed / 改动

- Blackbox defaults to the SD card (`ENABLE_BLACKBOX_LOGGING_ON_SDCARD_BY_DEFAULT`).
- LED mapping follows the hardware: `LED0 = PE2` (red) is the status/heartbeat LED and `LED1 = PE3` (green) is the GPS/activity LED. The MINI board has only the red LED populated, so the single LED blinks as the system-alive indicator; on the VIT6 board the green LED keeps its normal GPS/activity blink.
- OSD uses the onboard AT7456E on SPI1 (CS PC4); INAV's default `osd_video_system = AUTO` already selects it, so no extra OSD setting is required.

- 黑盒默认写入 SD 卡（`ENABLE_BLACKBOX_LOGGING_ON_SDCARD_BY_DEFAULT`）。
- LED 映射按硬件改为 `LED0 = PE2`（红灯，状态/心跳）和 `LED1 = PE3`（绿灯，GPS/活动）。MINI 版只焊了红灯，现在这颗唯一的灯会作为系统存活指示慢闪；VIT6 上绿灯仍按原来的 GPS/活动频率闪烁。
- OSD 使用 SPI1 上的板载 AT7456E（CS PC4）；INAV 默认 `osd_video_system = AUTO` 就会选中它，不需要额外设置。

## Flash / 烧录

- **Betaflight Configurator / INAV Configurator**: open *Firmware Flasher*, load the `.hex`, enter DFU mode (hold BOOT0 while plugging USB), flash with "full chip erase".
- **STM32CubeProgrammer** (ST-Link or DFU):
  ```bash
  STM32_Programmer_CLI.exe -c port=USB1 -e all
  STM32_Programmer_CLI.exe -w <firmware>.hex -v
  ```

## Verification / 验证状态

- `version` reports `INAV/OpenblH743VIT6 9.0.1 (d44f2cf6)`, GCC 13.2.1.
- Sensors: `GYRO=MPU6500, ACC=MPU6500, BARO=SPL06, MAG=QMC5883P`; `status` reports all OK.
- SD card: `SD card: 'SL08G', 7,761,920 kB`, `Filesystem: Ready`; `blackbox_device = SDCARD`.
- OSD: `OSD: MAX7456 [30 x 16]`.
- The board owner confirmed the red LED (PE2) blinks normally as the status LED.
- Generating an actual blackbox file was not separately verified; no flight test was performed.

- `version` 为 `INAV/OpenblH743VIT6 9.0.1 (d44f2cf6)`，GCC 13.2.1。
- 传感器：`GYRO=MPU6500, ACC=MPU6500, BARO=SPL06, MAG=QMC5883P`，`status` 均为 OK。
- SD 卡：`SD card: 'SL08G', 7,761,920 kB`、`Filesystem: Ready`，`blackbox_device = SDCARD`。
- OSD：`OSD: MAX7456 [30 x 16]`。
- 板主已确认红灯（PE2）作为状态灯正常闪烁。
- 实际黑盒日志文件的生成未单独核对；未做飞行测试。

## Notes / 注意

- Flashing this image overwrites any installed APM/PX4 bootloader. To return to ArduPilot/PX4, reflash the corresponding bootloader first.
- 烧录此镜像会覆盖已安装的 APM/PX4 引导；切回 ArduPilot/PX4 前需先烧回对应引导。
- Only one IMU is active at a time (`MAX_GYRO_COUNT=1`); switch with `gyro_to_use = 0` (SPI2) or `1` (SPI3).
- 同一时刻只使用一个 IMU（`MAX_GYRO_COUNT=1`），用 `gyro_to_use = 0`（SPI2）或 `1`（SPI3）切换。
- SD/blackbox: the blackbox device defaults to **SDCARD**. On the bench, an 8 GB card mounts with `Filesystem: Ready` and `blackbox_device = SDCARD`; the board owner's test reported no issues.
- SD/黑盒：黑盒设备默认 **SDCARD**。实板检查中 8 GB 卡挂载为 `Filesystem: Ready`，`blackbox_device = SDCARD`；板主测试反馈无问题。
- 12 PWM outputs; PD15 (PWM8) and PE6 (PWM10) cannot use DShot; PB0/PB1 are PWM11/12, not a buzzer. CAN is not enabled. ESC telemetry and 4-way BLHeli are enabled.
- 12 路 PWM，PD15（PWM8）和 PE6（PWM10）不能 DShot；PB0/PB1 是 PWM11/12，不是蜂鸣器；未启用 CAN；已启用电调遥测和 4-way BLHeli。

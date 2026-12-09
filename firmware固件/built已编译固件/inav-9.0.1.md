> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/inav-9.0.1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/inav-9.0.1)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# INAV 9.0.1 — OpenblH743VIT6 (STM32H743VIT6, 2 MB flash) — flash / 烧录说明

The `.hex` is a **whole-chip image** linked from `0x08000000` (no separate bootloader is required).
`.hex` 是从 `0x08000000` 链接的整片镜像，**不需要单独的 bootloader**。

## Flash / 烧录

- **Betaflight Configurator / INAV Configurator**: open *Firmware Flasher*, load the `.hex`, enter DFU mode (hold BOOT0 while plugging USB), flash with "full chip erase".
- **STM32CubeProgrammer** (ST-Link or DFU):
  ```bash
  STM32_Programmer_CLI.exe -c port=USB1 -e all
  STM32_Programmer_CLI.exe -w <firmware>.hex -v
  ```

## Notes / 注意

- Flashing this image overwrites any installed APM/PX4 bootloader. To return to ArduPilot/PX4, reflash the corresponding bootloader first.
- 烧录会覆盖已安装的 APM/PX4 引导；切回 ArduPilot/PX4 前需先烧回对应引导。
- Only one IMU is active at a time (`MAX_GYRO_COUNT=1`); switch with `gyro_to_use = 0` (SPI2) or `1` (SPI3).
- 同一时刻只使用一个 IMU（`MAX_GYRO_COUNT=1`），用 `gyro_to_use = 0`（SPI2）或 `1`（SPI3）切换。
- SD/blackbox: SDIO is enabled and slowed to normal speed, but SD mounting and blackbox logging have **not been bench-verified** on this target. The released 9.0.1 image still defaults to the SERIAL blackbox device; set `blackbox_device = SDCARD` to try the card.
- SD/黑盒：SDIO 已启用并降速，但**尚未在实板验证**挂载和日志写入。已发布的 9.0.1 默认黑盒设备仍是 SERIAL，需要手动 `set blackbox_device = SDCARD` 再试。
- 12 PWM outputs; PD15 (PWM8) and PE6 (PWM10) cannot use DShot; PB0/PB1 are PWM11/12, not a buzzer. CAN is not enabled. ESC telemetry and 4-way BLHeli are enabled.
- 12 路 PWM，PD15（PWM8）和 PE6（PWM10）不能 DShot；PB0/PB1 是 PWM11/12，不是蜂鸣器；未启用 CAN；已启用电调遥测和 4-way BLHeli。

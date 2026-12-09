> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/betaflight-4.5.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/betaflight-4.5.3)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# Betaflight 4.5.3 — OpenblH743VIT6 (STM32H743VIT6, 2 MB flash) — flash / 烧录说明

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
- **SD card / blackbox is disabled** in this target: enabling SDMMC1 hangs initialization and blocks USB enumeration. There is no onboard flash either, so blackbox logging is unavailable.
- **SD 卡 / 黑盒已禁用**：开启 SDMMC1 会卡在初始化并挡住 USB 枚举；板上也没有 flash，因此无法记录黑盒日志。
- The SPL06 barometer and QMC5883P compass are supported by the local patches under `firmware固件/src编译源代码资料/Betafight/patches/`; they target Betaflight 4.5.3 only.
- SPL06 气压计和 QMC5883P 罗盘依赖 `firmware固件/src编译源代码资料/Betafight/patches/` 下的本地补丁，仅适用于 Betaflight 4.5.3。
- 12 PWM outputs; PD15 (PWM8) and PE6 (PWM10) have no timer DMA and cannot use DShot. PB0/PB1 are PWM11/12, not a buzzer. CAN is not enabled.
- 12 路 PWM，其中 PD15（PWM8）和 PE6（PWM10）没有定时器 DMA，不能使用 DShot；PB0/PB1 是 PWM11/12，不是蜂鸣器；未启用 CAN。

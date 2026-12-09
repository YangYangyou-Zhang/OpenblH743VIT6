> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/betaflight-4.5.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/betaflight-4.5.3)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# Betaflight 4.5.3 — OpenblH743VIT6 / OpenblH743FP (STM32H743VIT6, 2 MB flash, board ID 18848) — flash / 烧录说明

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

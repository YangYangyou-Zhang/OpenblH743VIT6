> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/apm-4.7.1)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# ArduPilot 4.7.1 — OpenblH743VIT6 / OpenblH743FP (STM32H743VIT6, 2 MB flash, board ID 18848) — flash / 烧录说明

Flash layout: APM bootloader `0x08000000` (128 KB region), application `0x08020000`, APJ board ID 18848.

## Files / 文件

| File | Contents |
|---|---|
| `APM/AP_Bootloader.hex` | ArduPilot bootloader, write at `0x08000000` |
| `APM/arducopter.apj`, `APM/arduplane.apj` | Applications for Mission Planner / QGC (require the APM bootloader) |
| `APM/*_with_bl.hex` | **Combined image**: bootloader + application, write at `0x08000000` |


## Flash / 烧录

1. **Application only** — Mission Planner / QGroundControl: *Install Firmware → Custom .apj*, select `arducopter.apj` or `arduplane.apj`. The APM bootloader must be installed.
2. **Whole chip** — STM32CubeProgrammer via ST-Link or DFU:
   ```bash
   STM32_Programmer_CLI.exe -c port=USB1 -e all
   STM32_Programmer_CLI.exe -w APM/arducopter_with_bl.hex -v
   ```
3. **Bootloader only** — `STM32_Programmer_CLI.exe -w APM/AP_Bootloader.hex -v`.

## Notes / 注意

- PX4 uses its own board-specific bootloader: flashing a PX4 image replaces `AP_Bootloader`. Reflash `AP_Bootloader.hex` before returning to ArduPilot.
- Betaflight/INAV images are linked from `0x08000000` and overwrite whichever bootloader is installed.

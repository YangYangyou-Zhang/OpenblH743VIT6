> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.17.0-alpha1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/px4-v1.17.0-alpha1)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# PX4 vv1.17.0-alpha1 — OpenblH743VIT6 / OpenblH743FP (STM32H743VIT6, 2 MB flash, board ID 18848) — flash / 烧录说明

Flash layout: bootloader `0x08000000` (128 KB region), application `0x08020000`.

## Files / 文件

| File | Contents |
|---|---|
| `openblh743_default_1.17.0-alpha1.hex` / `openblh743_dds_1.17.0-alpha1.hex` | **Combined image**: bootloader + application, write at `0x08000000` / 二合一镜像 |
| `openblh743fp_default_1.17.0-alpha1.hex` / `openblh743fp_dds_1.17.0-alpha1.hex` | Same, FP variant (parameters in internal flash) / FP 变体 |
| `*.px4` | Application only, for QGroundControl (bootloader must already be installed) |
| `openblh743_bootloader.bin` / `.hex` | Standalone bootloader extracted from this package's combined image (version-matched) |

## Flash / 烧录

1. **Whole chip (recommended)** — STM32CubeProgrammer via ST-Link or DFU:
   ```bash
   STM32_Programmer_CLI.exe -c port=USB1 -e all
   STM32_Programmer_CLI.exe -w openblh743_default_1.17.0-alpha1.hex -v
   ```
   The combined `.hex` contains the bootloader (`0x08000000`) and the application (`0x08020000`).
2. **Application only** — QGroundControl: *Vehicle Setup → Firmware → Custom firmware file*, select the `.px4`.
   Requires a PX4 bootloader already on the board.

## Notes / 注意

- In the 1.17 packages the SD (`h743`) and FP (`h743fp`) variants share **one** bootloader. From v1.18 the two loaders differ (the FP loader reserves the last 128 KB for parameters) and **must not be mixed**.
- Flashing a PX4 image replaces the ArduPilot bootloader. Reflash `AP_Bootloader.hex` (see the APM package) before returning to ArduPilot.
- Betaflight/INAV images are linked from `0x08000000` and overwrite whichever bootloader is installed.

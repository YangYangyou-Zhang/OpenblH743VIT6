> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.18.0) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/px4-v1.18.0)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# PX4 v1.18.0 — OpenblH743VIT6 / OpenblH743FP — flash / 烧录说明

Flash layout: bootloader `0x08000000` (128 KB region), application `0x08020000`.

## Files / 文件

| File | Contents |
|---|---|
| `openblh743_bootloader_1.18.0.bin` | PX4 bootloader for the SD-parameter variant (`h743`) |
| `openblh743fp_bootloader_1.18.0.bin` | PX4 bootloader for the flash-parameter variant (`h743fp`) |
| `openblh743_{default,dds}_1.18.0-merged.bin` / `.hex` | **Combined image**: bootloader + application, write at `0x08000000` |
| `openblh743fp_{default,dds}_1.18.0-merged.bin` / `.hex` | Same, FP variant |
| `*.px4` | Application only, for QGroundControl (bootloader must already be installed) |

## Flash / 烧录

1. **Whole chip (recommended)** — STM32CubeProgrammer via ST-Link or DFU:
   ```bash
   STM32_Programmer_CLI.exe -c port=USB1 -e all
   STM32_Programmer_CLI.exe -w openblh743_default_1.18.0-merged.bin 0x08000000 -v
   ```
   (or write the `.hex` directly; both contain bootloader + application)
2. **Bootloader only**:
   ```bash
   STM32_Programmer_CLI.exe -c port=USB1 -w openblh743_bootloader_1.18.0.bin 0x08000000 -v
   ```
3. **Application only** — QGroundControl: *Vehicle Setup → Firmware → Custom firmware file*, select the `.px4`.

## Notes / 注意

- **SD and FP loaders are not interchangeable.** Both report board ID 18848, but the FP loader limits normal application updates to sectors 1–14 to keep the last 128 KB (`0x081E0000`–`0x081FFFFF`) for parameters. Pick the loader that matches the application variant.
- Flashing a PX4 image replaces the ArduPilot bootloader; reflash `AP_Bootloader.hex` before returning to ArduPilot.
- Betaflight/INAV images overwrite whichever bootloader is installed.

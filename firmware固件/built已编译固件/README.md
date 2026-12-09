# 已编译固件 / Compiled firmware

所有已编译固件（PX4 / ArduPilot / Betaflight / INAV）通过 GitHub 与 Gitee 的 Release 发布，本目录保存各版本发布包的说明（描述、烧录方法、注意事项）。固件文件本身不存放在仓库。
All compiled firmware (PX4 / ArduPilot / Betaflight / INAV) is published via GitHub and Gitee Releases; this directory keeps the per-version release descriptions (flash methods, notes). Firmware files are not stored in the repository.

## 版本说明 / Version notes

| 版本 / Version | 说明 / Description | Release |
|---|---|---|
| PX4 v1.18.0 | [px4-v1.18.0.md](px4-v1.18.0.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.18.0) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/px4-v1.18.0) |
| PX4 v1.17.0 | [px4-v1.17.0.md](px4-v1.17.0.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.17.0) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/px4-v1.17.0) |
| PX4 v1.17.0-alpha1 | [px4-v1.17.0-alpha1.md](px4-v1.17.0-alpha1.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.17.0-alpha1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/px4-v1.17.0-alpha1) |
| ArduPilot 4.7.3 + OpenDroneID | [apm-4.7.3.md](apm-4.7.3.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/apm-4.7.3) |
| ArduPilot 4.7.1 | [apm-4.7.1.md](apm-4.7.1.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/apm-4.7.1) |
| Betaflight 4.5.3 | [betaflight-4.5.3.md](betaflight-4.5.3.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/betaflight-4.5.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/betaflight-4.5.3) |
| INAV 9.0.1 | [inav-9.0.1.md](inav-9.0.1.md) | [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/inav-9.0.1) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/inav-9.0.1) |

## 烧录方式 / Flashing method

- 单一 `.hex` 整片镜像（APM 的 `_with_bl.hex`、BF/INAV 的 hex、PX4 的 combined/merged `.hex`）可以直接用 **INAV Configurator 或 Betaflight Configurator 的 Firmware Flasher** 整片擦除烧录，不需要手动指定地址。
- 需要指定地址的 `.bin`（PX4 merged `.bin`、bootloader `.bin` 写 `0x08000000`；APM 应用写 `0x08020000`）用 **STM32CubeProgrammer 或 ST-Link** 按地址写入。
- **PX4**：先烧录 bootloader（combined/bootloader hex 可用 configurator，bin 用 STM32CubeProgrammer/ST-Link），然后用 **QGroundControl** 写入 `.px4` 应用。
- A single whole-chip `.hex` (APM `_with_bl.hex`, BF/INAV hex, PX4 combined/merged `.hex`) can be flashed directly with the **INAV or Betaflight Configurator Firmware Flasher** (full chip erase) — no manual addresses.
- Separate `.bin` files with explicit addresses (PX4 merged `.bin`, bootloader `.bin` at `0x08000000`; APM application at `0x08020000`) need **STM32CubeProgrammer or ST-Link**.
- **PX4**: flash the bootloader first (combined/bootloader hex with the configurator, bin with STM32CubeProgrammer/ST-Link), then use **QGroundControl** to write the `.px4` application.

每个 Release 包含 ZIP、固件文件和 `SHA256SUMS`；解压后可用 `sha256sum -c` 校验。
Each release contains a ZIP, firmware files and `SHA256SUMS`; verify with `sha256sum -c` after extraction.

源码、板级定义与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。
Sources, board definitions and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).

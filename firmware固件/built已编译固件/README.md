# Firmware downloads / 固件下载

Compiled firmware for the OpenblH743VIT6 board is **not stored in this git repository**.
Every build is published as a release asset, so a clone of this repository contains sources only.

本仓库不存放编译好的固件二进制，克隆本仓库只包含源码。每个版本的固件都作为 Release 附件发布。

| Platform | Releases (GitHub) | Mirror (Gitee) |
|---|---|---|
| All releases | <https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases> | <https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases> |

## Available releases

| Tag | Contents | What to flash |
|---|---|---|
| [`px4-v1.18.0`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.18.0) | PX4 v1.18.0: `default`/`dds` × `openblh743`/`openblh743fp`, each as `.px4` (application), `.hex` and `-merged.bin` (bootloader + application), plus both bootloaders | QGroundControl: `.px4`. ST-Link/OpenOCD: `.hex`, or the merged `.bin` at `0x08000000` |
| [`px4-v1.17.0`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.17.0) | PX4 v1.17.0: `default`/`dds` × `openblh743`/`openblh743fp` as `.px4` and `.hex` | QGroundControl: `.px4` |
| [`px4-v1.17.0-alpha1`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.17.0-alpha1) | PX4 v1.17.0-alpha1: same matrix as above | QGroundControl: `.px4` |
| [`apm-4.7.3`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.3) | ArduPilot Copter/Plane 4.7.3 + OpenDroneID: `.apj`, `.bin`, `_with_bl.hex`, `AP_Bootloader.hex` | Mission Planner / QGC: `.apj`; full chip: `_with_bl.hex` |
| [`apm-4.7.1`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.1) | ArduPilot Copter/Plane 4.7.1: `.apj`, `_with_bl.hex`, `AP_Bootloader.hex` | Mission Planner / QGC: `.apj`; full chip: `_with_bl.hex` |
| [`betaflight-4.5.3`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/betaflight-4.5.3) | Betaflight 4.5.3 target hex | Betaflight Configurator, DFU mode |
| [`inav-9.0.1`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/inav-9.0.1) | INAV 9.0.1 target hex | INAV Configurator, DFU mode |

## 可用版本

| 标签 | 内容 | 烧录方式 |
|---|---|---|
| [`px4-v1.18.0`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.18.0) | PX4 v1.18.0：`default`/`dds` × `openblh743`/`openblh743fp`，每项含 `.px4`（仅应用）、`.hex` 与 `-merged.bin`（引导 + 应用），另含两个引导 | QGC：`.px4`；ST-Link/OpenOCD：`.hex`，或把 merged `.bin` 写到 `0x08000000` |
| [`px4-v1.17.0`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.17.0) | PX4 v1.17.0：`default`/`dds` × `openblh743`/`openblh743fp`，`.px4` 与 `.hex` | QGC：`.px4` |
| [`px4-v1.17.0-alpha1`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/px4-v1.17.0-alpha1) | PX4 v1.17.0-alpha1：同上矩阵 | QGC：`.px4` |
| [`apm-4.7.3`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.3) | ArduPilot Copter/Plane 4.7.3 + OpenDroneID：`.apj`、`.bin`、`_with_bl.hex`、`AP_Bootloader.hex` | Mission Planner / QGC：`.apj`；整片烧录：`_with_bl.hex` |
| [`apm-4.7.1`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.1) | ArduPilot Copter/Plane 4.7.1：`.apj`、`_with_bl.hex`、`AP_Bootloader.hex` | Mission Planner / QGC：`.apj`；整片烧录：`_with_bl.hex` |
| [`betaflight-4.5.3`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/betaflight-4.5.3) | Betaflight 4.5.3 目标 hex | Betaflight Configurator，DFU 模式 |
| [`inav-9.0.1`](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/inav-9.0.1) | INAV 9.0.1 目标 hex | INAV Configurator，DFU 模式 |

Each release also carries a `SHA256SUMS` asset; verify a download with `sha256sum -c SHA256SUMS`.
每个 Release 另附 `SHA256SUMS`，可用 `sha256sum -c SHA256SUMS` 校验。

Sources, board definitions and build notes remain in [`../src编译源代码资料/`](../src编译源代码资料/).
源码、板级定义与编译说明仍在 [`../src编译源代码资料/`](../src编译源代码资料/)。

> 发布页 / Release: [GitHub](https://github.com/YangYangyou-Zhang/OpenblH743VIT6/releases/tag/apm-4.7.3) · [Gitee](https://gitee.com/zhangyangyangyou/OpenblH743VIT6/releases/tag/apm-4.7.3)
>
> 本文件描述该版本发布包的内容、烧录方法与注意事项；固件文件不存放在本仓库，请从 Release 下载。文中文件路径均相对于 Release ZIP 的解压目录。
> This document describes the release package, its flashing method and notes. The firmware files are not stored in this repository — download them from the release. All file paths are relative to the extracted release ZIP.

---

# OpenblH743VIT6 — ArduPilot 4.7.3 + OpenDroneID

## What changed / 改动

- `AP_OPENDRONEID_ENABLED 1` added to the board `hwdef.dat`.
- ArduCopter and ArduPlane are both built with the OpenDroneID subsystem.
- Built from the upstream stable `Copter-4.7.3` / `Plane-4.7.3` release (commit `d9c5097c`, 2026-11-14). The previous build was 4.7.1 (`dbe79216`).
- No PWM, buzzer, or ADC changes: PB0 is still `TIM3_CH3` passive buzzer; the board still exposes 11 PWM outputs. No 12th PWM and no analog airspeed/RSSI were added.
- Runtime OpenDroneID is still disabled by default (`DID_ENABLE=0`).

- 板级 `hwdef.dat` 增加 `AP_OPENDRONEID_ENABLED 1`。
- ArduCopter / ArduPlane 均已编入 OpenDroneID 子系统。
- 基于上游稳定版 `Copter-4.7.3` / `Plane-4.7.3`（提交 `d9c5097c`，2026-11-14）构建；上一版为 4.7.1（`dbe79216`）。
- 未改动 PWM、蜂鸣器或 ADC：PB0 仍是 `TIM3_CH3` 无源蜂鸣器，仍为 11 路 PWM；没有增加第 12 路 PWM、模拟空速或 RSSI。
- 运行时仍默认关闭（`DID_ENABLE=0`）。

## Build identity / 构建信息

| Item | Value |
|---|---|
| Board | OpenblH743VIT6 (STM32H743VIT6, 2 MB flash) |
| ArduPilot | Copter / Plane 4.7.3 |
| APJ board ID | 18848 |
| Git identity | `d9c5097c` |
| Compiler | GCC 10.2.1 |
| Build date | 2026-12-08 |

Flash usage / flash 占用:

| Vehicle | Text (B) | Data (B) | BSS (B) | Total flash (B) | Free (B) |
|---|---|---|---|---|---|
| ArduCopter | 1,521,584 | 4,624 | 131,036 | 1,526,208 | 177,716 |
| ArduPlane | 1,516,432 | 4,540 | 130,044 | 1,520,972 | 182,952 |

## Enable Remote ID / 启用远程 ID

OpenDroneID requires an external Remote ID transponder; this board has no onboard Remote ID radio.
Two transports are supported: MAVLink serial or DroneCAN.

OpenDroneID 需要外置 Remote ID 转发器，本板没有 Remote ID 射频。支持 MAVLink 串口或 DroneCAN 两种连接方式。

### Option A — MAVLink transponder / MAVLink 转发器

1. Wire the transponder to a free UART.
2. Set that UART to MAVLink2, e.g. UART4:
   - `SERIAL4_PROTOCOL=2`
   - `SERIAL4_BAUD=57` (57 = 57600; BlueMark DroneBeacon uses 9600, i.e. `SERIAL4_BAUD=9`)
3. Point OpenDroneID at the same serial port:
   - `DID_ENABLE=1`
   - `DID_MAVPORT=4` (UART4 = SERIAL4)

`DID_MAVPORT` accepts `0..6` (SERIAL0..SERIAL6). UART8 is SERIAL7 and is therefore not selectable here.
Reboot the flight controller after changing `DID_ENABLE`, `DID_MAVPORT`, or `DID_CANDRIVER`.

`DID_MAVPORT` 可选 `0..6`（SERIAL0..SERIAL6）。UART8 是 SERIAL7，不在可选范围内。
修改 `DID_ENABLE`、`DID_MAVPORT` 或 `DID_CANDRIVER` 后需重启飞控。

### Option B — DroneCAN transponder / DroneCAN 转发器

- `DID_ENABLE=1`
- `DID_CANDRIVER=1` (CAN1)
- Enable CAN1 as DroneCAN:
  - `CAN_P1_DRIVER=1`
  - `CAN_D1_PROTOCOL=1`

Both the transponder and the flight controller must be on the same CAN bus, with proper 120 Ω termination.
转发器与飞控需接在同一 CAN 总线，并保证 120 Ω 终端电阻。

### Optional parameters / 可选参数

- `DID_OPTIONS=1` — enable OpenDroneID pre-arm checks. Also supports bit 1 (`2`, allow non-GPS position) and bit 2 (`4`, lock UAS ID on first BasicID received).
- `DID_BARO_ACC=<metres>` — override barometer vertical accuracy; `-1` uses the barometer default.
- `DID_OPTIONS=1` — 启用 OpenDroneID 解锁前检查；位 1（`2`）允许无 GPS 位置，位 2（`4`）在收到首个 BasicID 后锁定 UAS ID。
- `DID_BARO_ACC=<米>` — 覆盖气压计垂直精度；`-1` 使用气压计默认值。

The UAS ID is normally supplied by the transponder. `DID_OPTIONS=4` stores the first received BasicID so it can be reused on later boots.
UAS ID 通常由转发器提供；`DID_OPTIONS=4` 会保存首次收到的 BasicID，供后续启动复用。

ArduPilot OpenDroneID documentation: <https://ardupilot.org/copter/docs/common-opendroneid.html>
ArduPilot OpenDroneID 文档：<https://ardupilot.org/copter/docs/common-opendroneid.html>

## Files / 文件

| File | Use |
|---|---|
| `APM/arducopter.apj` | ArduCopter for Mission Planner / QGC |
| `APM/arduplane.apj` | ArduPlane for Mission Planner / QGC |
| `APM/arducopter_with_bl.hex` | ArduCopter + bootloader, ST-LINK full-chip flash |
| `APM/arduplane_with_bl.hex` | ArduPlane + bootloader, ST-LINK full-chip flash |
| `APM/AP_Bootloader.hex` | APM bootloader for ST-LINK (same bootloader embedded in the `_with_bl.hex` images) |
| `APM/arducopter.bin` / `APM/arduplane.bin` | Raw application images (debug / direct flash) |

## Verification status / 验证状态

- Build completed for Copter and Plane with GCC 10.2.1.
- Version strings in the images: `ArduCopter V4.7.3 (d9c5097c)` and `ArduPlane V4.7.3 (d9c5097c)`.
- `AP_OpenDroneID::*` symbols and OpenDroneID strings are present in both images.
- APJ board ID verified as 18848.
- Both images were flashed on the board: Copter and Plane boot, both IMUs, compass, barometer and battery monitor are detected, and SD mounting/logging was verified on the Plane build.
- Accelerometer/compass calibration and flight testing were not performed; Remote ID operation with a physical transponder is unverified.

- Copter / Plane 均使用 GCC 10.2.1 编译成功。
- 镜像内版本串为 `ArduCopter V4.7.3 (d9c5097c)` / `ArduPlane V4.7.3 (d9c5097c)`。
- 两个镜像均含 `AP_OpenDroneID::*` 符号和 OpenDroneID 字符串。
- APJ 板 ID 已核对为 18848。
- 两个镜像均已在实板烧录：Copter / Plane 均能启动，双 IMU、罗盘、气压计、电池监测均能识别，Plane 版本已验证 SD 挂载与日志写入。
- 未做加速度计/罗盘校准，未飞行；与实体转发器的 Remote ID 通联未验证。

## Flash / 烧录

Flash layout: APM bootloader `0x08000000` (128 KB region), application `0x08020000`, APJ board ID 18848.

| File | Contents |
|---|---|
| `APM/AP_Bootloader.hex` | ArduPilot bootloader, write at `0x08000000` |
| `APM/arducopter.apj`, `APM/arduplane.apj` | Applications for Mission Planner / QGC (require the APM bootloader) |
| `APM/arducopter.bin` / `arduplane.bin` | Application as raw binary (application only) |
| `APM/*_with_bl.hex` | Combined image: bootloader + application, write at `0x08000000` |

- **Application only**: Mission Planner / QGC → *Install Firmware → Custom .apj*（需已装 APM 引导）。
- **Whole chip**: `STM32_Programmer_CLI.exe -c port=USB1 -e all` 后 `-w APM/arducopter_with_bl.hex -v`。
- **Bootloader only**: `-w APM/AP_Bootloader.hex -v`。
- 烧录 PX4 镜像会替换 APM 引导，切回前先烧回 `AP_Bootloader.hex`；BF/INAV 镜像会覆盖引导。

---

© 2026 洋洋柚 (@zhangyangyangyou) · OpenblH743VIT6

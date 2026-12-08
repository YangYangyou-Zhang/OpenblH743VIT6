# OpenblH743VIT6 飞控

基于 STM32H743VIT6 的 ArduPilot 飞控硬件定义。
固件版本：**ArduPilot Copter-4.7.3 / Plane-4.7.3**

## 硬件配置

| 特性 | 详情 |
|---------|--------|
| MCU | STM32H743VIT6 |
| IMU0 | MPU6500 @ SPI2, ROTATION_ROLL_180 |
| IMU1 | MPU6500 @ SPI3, ROTATION_ROLL_180 |
| 气压计 | BMP280 / SPL06 @ I2C1 (0x76, 0x77) |
| OSD | AT7456E @ SPI1 |
| 存储 | microSD @ SDMMC1 |
| 串口 0 | USB OTG1 |
| 串口 1 | USART1 (GPS0) |
| 串口 2 | USART2 (MSP DisplayPort) |
| 串口 3 | USART3 (GPS1) |
| 串口 4 | UART4 (MAVLink2, 460 baud) |
| 串口 5 | USART6 (RCIN) |
| 串口 6 | UART7 (ESC 遥测) |
| 串口 7 | UART8 (MAVLink2, 460 baud) |
| CAN | CAN1 @ PB8/PB9 |
| PWM 输出 | 11（TIM1 CH1-4, TIM4 CH1-4, TIM15 CH1-2, TIM3 CH4） |
| RGB LED | PE2(R) / PE3(G) / PE4(B) |
| 蜂鸣器（无源） | PB0 TIM3_CH3 ALARM (ToneAlarm) |
| 安全开关 | PB2（默认禁用，按下锁定） |
| 罗盘 | I2C2 (I2C:0)，自动探测（IST8310 等） |
| 远程 ID | OpenDroneID（已编译，MAVLink / DroneCAN 外置转发器，默认关闭） |

### OpenDroneID（远程 ID）

板级 hwdef 已定义 `AP_OPENDRONEID_ENABLED 1`，Copter / Plane 固件均包含 OpenDroneID 子系统。运行时默认关闭（`DID_ENABLE=0`）。本板没有 Remote ID 射频，需要外置转发器。

**MAVLink 转发器**（例如 BlueMark DroneBeacon、ArduRemoteID）：

- 将转发器接到空闲串口，并把该串口设为 MAVLink2。
- 以 UART4 为例：`SERIAL4_PROTOCOL=2`，`SERIAL4_BAUD` 按转发器要求设置（57600 写作 `57`，9600 写作 `9`）。
- `DID_ENABLE=1`，`DID_MAVPORT=4`（UART4 对应 SERIAL4）。
- `DID_MAVPORT` 仅支持 `0..6`（SERIAL0..SERIAL6）；UART8 是 SERIAL7，不能用于此参数。
- 修改 `DID_ENABLE`、`DID_MAVPORT` 或 `DID_CANDRIVER` 后需重启飞控。

**DroneCAN 转发器**：

- `DID_ENABLE=1`，`DID_CANDRIVER=1`（CAN1）。
- 启用 CAN1：`CAN_P1_DRIVER=1`，`CAN_D1_PROTOCOL=1`。
- 转发器与飞控接在同一 CAN 总线，并保证 120 Ω 终端电阻。

可选参数：

- `DID_OPTIONS=1` 启用解锁前检查；位 1（`2`）允许无 GPS 位置；位 2（`4`）在收到首个 BasicID 后锁定 UAS ID。
- `DID_BARO_ACC=<米>` 覆盖气压计垂直精度；`-1` 使用气压计默认值。

UAS ID 通常由转发器提供；`DID_OPTIONS=4` 会把首次收到的 BasicID 保存下来，供后续启动复用。

参考：<https://ardupilot.org/copter/docs/common-opendroneid.html>

> 说明：已发布的 `apm-4.7.1` Release 是启用 OpenDroneID 之前的构建；包含本功能的 4.7.3 构建目前为本地测试包，尚未发布。

## 电池 ADC

- 分压电阻：51k / 1k（scale = 52.0）
- 电压检测：PC0 (ADC1_IN10, pin 10)
- 电流检测：PC1 (ADC1_IN11, pin 11)

### ADC 偏移校准

STM32H743 ADC 在未接电池时有约 1.78V 的偏移。由于这个非线性偏移，需要从读数中减去一个固定值。

由于 ArduPilot 的 hwdef 层不提供电压偏移参数（只有乘法 scale），可以：

- 烧录后用 Mission Planner 的电池校准页面校准
- 或者若需要精确读数又不想用地面站校准，则在模拟量源码中添加偏移

预期校准：`BATT_VOLT_OFFSET = 1.78`

## 编译要求

- GCC 10.2.1（`gcc-arm-none-eabi-10-2020-q4-major`）
- Python 3.x 及所需包
- GCC 13.x 生成的 STM32H7 代码无法启动——请勿使用

## 编译命令

```bash
# 设置 GCC 10 路径
export PATH=/path/to/gcc-arm-none-eabi-10-2020-q4-major/bin:$PATH

# 编译 bootloader
./waf distclean
./waf configure --board OpenblH743VIT6 --bootloader
./waf clean
./waf bootloader

# 编译 ArduCopter
./waf configure --board OpenblH743VIT6
./waf copter

# 编译 ArduPlane
./waf plane
```

## 输出文件

| 文件 | 用途 |
|------|-----|
| `AP_Bootloader.hex` | ST-LINK 用的 bootloader |
| `arducopter_with_bl.hex` | ArduCopter + bootloader（ST-LINK） |
| `arducopter.apj` | ArduCopter（Mission Planner 更新） |
| `arduplane_with_bl.hex` | ArduPlane + bootloader（ST-LINK） |
| `arduplane.apj` | ArduPlane（Mission Planner 更新） |

## 烧录

### 首次（ST-LINK）
使用 STM32CubeProgrammer 烧录 `arducopter_with_bl.hex` 或 `arduplane_with_bl.hex`。

### 通过地面站更新
通过 Mission Planner 固件更新页面上传 `arducopter.apj` 或 `arduplane.apj`。

---

© 2026 洋洋柚 (@zhangyangyangyou) · OpenblH743VIT6

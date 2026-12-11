# ESP32-S3 BLE 桌面屏与自动对时方案

> 长久以来，智能家居的屏幕品类都需要 220V 预留电，且大多数都是控制端而非指示屏，笔者需要卫生间是否有人的指示牌以及 NAS 的监控屏，顺便给小米温湿度计 Pro 对时，并且需要灵活摆位，故有了这个项目。

## 目录
  - [简介](#简介)
  - [功能](#功能)
    - [NAS 状态监控屏 (秒秒测 MHO-C401 刷 PVVX 固件)](#nas-状态监控屏-秒秒测-mho-c401-刷-pvvx-固件)
    - [卫生间指示牌 (小米温湿度计 3 刷 PVVX 固件)](#卫生间指示牌-小米温湿度计-3-刷-pvvx-固件)
    - [小米温湿度计 Pro 自动对时 (原厂固件)](#小米温湿度计-pro-自动对时-原厂固件)
  - [硬件](#硬件)
  - [节点分配](#节点分配)
  - [目录结构](#目录结构)
  - [快速开始](#快速开始)
    - [配置 secrets.yaml](#配置-secretsyaml)
    - [修改 MAC 地址](#修改-mac-地址)
    - [编译烧录](#编译烧录)
    - [接入 Home Assistant](#接入-home-assistant)
  - [HA 自动化参考](#ha-自动化参考)
    - [卫生间人来亮屏](#卫生间人来亮屏)
    - [卫生间离开灭屏](#卫生间离开灭屏)
    - [小米温湿度计 Pro 每日对时](#小米温湿度计-pro-每日对时)
    - [NAS 监控自动更新](#nas-监控自动更新)
  - [协议与踩坑记录](#协议与踩坑记录)
    - [PVVX 固件对时](#pvvx-固件对时)
    - [PVVX 固件亮屏 / 灭屏](#pvvx-固件亮屏--灭屏)
    - [小米温湿度计 Pro 对时](#小米温湿度计-pro-对时)
    - [读配置的 Notify 要过滤](#读配置的-notify-要过滤)
    - [一台 PVVX 固件的温湿度计只能被一个 BLE 中心连接](#一台-pvvx-固件的温湿度计只能被一个-ble-中心连接)
    - [不建议加 MQTT / 连接通知自动化](#不建议加-mqtt--连接通知自动化)
  - [故障排查](#故障排查)
    - [屏幕连不上 / 日志有 rsn 0x3e](#屏幕连不上--日志有-rsn-0x3e)
    - [广播间隔又变回 2500ms](#广播间隔又变回-2500ms)
    - [屏幕变 °F / 时间显示 12345](#屏幕变-f--时间显示-12345)
    - [时间差 8 小时](#时间差-8-小时)
    - [对时按钮按了没反应](#对时按钮按了没反应)
    - [BLE 偶尔丢连接](#ble-偶尔丢连接)
    - [Web 和 ESP 同时连](#web-和-esp-同时连)
  - [局限](#局限)
    - [显示能力有限](#显示能力有限)
    - [为什么用亮 / 灭屏表达状态](#为什么用亮--灭屏表达状态)
    - [部署边界](#部署边界)
  - [设计取舍](#设计取舍)
  - [致谢](#致谢)
  - [License](#license)


## 简介

用 ESP32-S3 做 BLE 中心，通过 ESPHome 控制两类桌面屏：

- **刷了 PVVX (ATC\_MiThermometer) 固件的小米温湿度计 3 / 秒秒测 MHO-C401**：当指示灯牌用，可以远程亮屏、灭屏、对时，也能把 NAS 状态推上屏幕。
- **小米温湿度计 Pro (LYWSD02MMC)**：不刷固件，走原厂 BLE 时间特征值校时。这个设备走时容易漂，时间久了会越做越快，所以做了按钮和 HA 定时对时自动化。

> **小米温湿度计 Pro 刷 PVVX 固件需要拆机接线** (USB-TTL / 测试点)，不是 OTA，也不像 MHO-C401 那样有现成的网页刷机路径。故本项目保留小米温湿度计 Pro 原厂固件，不建议为了对时去拆机。

所有逻辑都在 YAML 里，没有自定义组件。实测环境：

```text
ESPHome 2026.11.x
ESP-IDF
PVVX 固件 5.8 / 5.9
```

> 屏幕型号、固件版本、MAC 地址和 HA 实体都可能不同，请按自己的设备修改。

---

## 功能

### NAS 状态监控屏 (秒秒测 MHO-C401 刷 PVVX 固件)

从 Home Assistant 读取三个值，写到屏幕上：

- 大数字：阵列中硬盘温度最大值 `sensor.disk_max_temperature`
- 小数字：ZFS 池使用率 `sensor.zfs_used`
- 笑脸 / 哭脸 + 括号：ZFS 池健康状态 `binary_sensor.zfs_status`
- 附带 `°C`、`%` 单位
- 电池百分比、PVVX 固件广播间隔读取
- 可手动 `Apply 1000ms Config`、`Read PVVX Config`

BLE 连上后先等 5 秒，确认 HA 实体有值再刷新；同时暴露服务：

```text
esphome.<节点名>_update_display_nas
```

### 卫生间指示牌 (小米温湿度计 3 刷 PVVX 固件)

> 配合米家人在传感器电池版

- 人来 → 亮屏
- 离开 → 灭屏
- BLE 连上 3 秒后自动对时
- 电池百分比、PVVX 固件广播间隔读取
- 可手动 `Time SYNC`、`Apply 1000ms Config`、`Read PVVX Config`

亮 / 灭屏是两个 12 字节的 BLE 写包，HA 里按人在传感器状态调用对应按钮即可。

### 小米温湿度计 Pro 自动对时 (原厂固件)

小米温湿度计 Pro 原厂固件写时间特征值 `EBE0CCB7`，格式：

```text
uint32_le(UTC epoch) + int8(timezone_hours)
```

时区填 `8`(Asia/Shanghai)。

- 手动：HA 里的 `Time SYNC` 按钮
- 自动：BLE 连上后自动执行，也可用 HA 自动化每天补一次
- 调试：`Set Wrong Time` 按钮，故意写慢 1 小时，用来确认同步链路是否真的生效
- 电池百分比

---

## 硬件

> 选择原则：显示屏使用墨水屏。有人亮屏，无人灭屏的指示牌，选择 LCD 屏。墨水屏特性，不适合灭屏场景。

- ESP32-S3 N16R8 × 3(ESP-IDF，16MB Flash)
- NAS 监控屏 秒秒测 **MHO-C401** (小米生态链)× 1，刷 PVVX 固件
- 主卫 / 次卫是否有人指示牌：小米温湿度计 3 (型号 `MJWSD05MMC`，小米)× 2，刷 PVVX 固件
- 小米温湿度计 Pro (LYWSD02MMC)× 2：主卧、次卧，原厂固件

三台 ESP32-S3 分担，不要一台硬扛；BLE 连接槽、天线和 Wi-Fi 共存都会吃不消。

---

## 节点分配

| 配置文件                   | 位置 | 挂载的 role                    |
| ---------------------- | -- | --------------------------- |
| `esp32-s3-keting.yaml` | 客厅 | `nas` + `ciwei`             |
| `esp32-s3-zhuwo.yaml`  | 主卧 | `zhuwei` + `wenshiduji_pro` |
| `esp32-s3-ciwo.yaml`   | 次卧 | `wenshiduji_pro`            |

一台 ESP32 可以同时带多个 role。BLE 按物理距离就近分配，比堆在一台机器上稳定很多。

---

## 目录结构

```text
.
├── common/
│   └── base.yaml              # WiFi / API / OTA / HA 时间 / BLE 扫描
├── hardware/
│   └── s3.yaml                # ESP32-S3 N16R8，ESP-IDF
├── roles/
│   ├── nas.yaml               # NAS 监控屏：BLE + 显示 + HA 实体 + 刷新服务
│   ├── zhuwei.yaml            # 主卫是否有人指示牌：BLE + 亮灭屏 + 对时 + 电池
│   ├── ciwei.yaml             # 次卫是否有人指示牌：同上
│   └── wenshiduji_pro.yaml    # 小米温湿度计 Pro：原厂 BLE 对时
├── esp32-s3-keting.yaml       # 客厅 ESP32-S3
├── esp32-s3-zhuwo.yaml        # 主卧 ESP32-S3
├── esp32-s3-ciwo.yaml         # 次卧 ESP32-S3
└── secrets.yaml.example       # secrets.yaml 模版
```

ESPHome 的 `packages` 是合并语义：同名 list (`ble_client`、`sensor`、`button` 等) 会追加而不是覆盖，所以每个 role 可以各自声明设备，互不干扰。

---

## 快速开始

### 配置 secrets.yaml

```bash
cp secrets.yaml.example secrets.yaml
```

填入 WiFi、API encryption key、OTA 密码等。生成 API key：

```bash
openssl rand -base64 32
```

### 修改 MAC 地址

修改每个主配置里的 Mac 地址：

```yaml
nas_mac: "AA:BB:CC:DD:EE:03"
zhuwei_mac: "AA:BB:CC:DD:EE:01"
ciwei_mac: "AA:BB:CC:DD:EE:02"
wenshiduji_pro_mac: "AA:BB:CC:DD:EE:04"
```

`wenshiduji_pro_name` 只是实体名前缀，可以写中文。

### 编译烧录

```bash
esphome run esp32-s3-zhuwo.yaml
esphome run esp32-s3-keting.yaml
esphome run esp32-s3-ciwo.yaml
```

第一次请使用 USB 刷入，之后用 OTA 无线更新。

### 接入 Home Assistant

设备启动后通常会被自动发现；如果没有：

```text
设置 → 设备与服务 → 添加集成 → ESPHome
```

填入设备 IP / 主机名和 API encryption key。

---

## HA 自动化参考

### 卫生间人来亮屏

```yaml
alias: 主卫人来亮屏
mode: single
triggers:
  - trigger: state
    entity_id: binary_sensor.zhuwei_motion
    to: "on"
actions:
  - action: button.press
    target:
      entity_id: button.zhuwei_time_sync
  - action: button.press
    target:
      entity_id: button.zhuwei_xiaomi_3_display_on
```

> `Time SYNC` 可选：BLE 连上后本来就会自动对时；自动化里再按一次可以确保刚唤醒时也校正。

### 卫生间离开灭屏

```yaml
alias: 主卫离开灭屏
mode: single
triggers:
  - trigger: state
    entity_id: binary_sensor.zhuwei_motion
    to: "off"
    for: "00:02:00"
actions:
  - action: button.press
    target:
      entity_id: button.zhuwei_xiaomi_3_display_off
```

### 小米温湿度计 Pro 每日对时

```yaml
alias: 温湿度计 Pro 每日对时
triggers:
  - trigger: time
    at: '03:00:00'
actions:
  - action: button.press
    data: {}
    target:
      entity_id:
        - button.ci_wo_esp32_s3_ciwo_ci_wo_xiao_mi_wen_shi_du_ji_pro_time_sync
        - button.zhu_wo_esp32_s3_zhuwo_zhu_wo_xiao_mi_wen_shi_du_ji_pro_time_sync
mode: single
```

### NAS 监控自动更新

```yaml
alias: NAS中控屏更新
description: ''
triggers:
  - trigger: state
    entity_id:
      - sensor.disk_max_temperature
  - trigger: state
    entity_id:
      - binary_sensor.zfs_status
  - trigger: state
    entity_id:
      - sensor.zfs_used
conditions: []
actions:
  - action: esphome.esp32_s3_keting_update_display_nas
    data: {}
mode: single
```

实体名以自己设备生成的为准。中文名会转成拼音，建议在 ESPHome 里给按钮加英文 `name`，或直接在 HA 开发者工具里搜 `Time SYNC`。

---

## 协议与踩坑记录

以下都是实际抓包调出来的，换固件版本可能不同。

### PVVX 固件对时

```text
0x23 + uint32_le(local_unix_timestamp)
```

必须是**本地时间**。代码里用：

```cpp
struct tm local_tm = time_now.to_c_tm();
time_t local_timestamp = mktime(&local_tm);
```

直接传 `time_now.timestamp` (UTC) 会差 8 小时。

### PVVX 固件亮屏 / 灭屏

`1F10 / 1F1F`：

```text
亮：55 85 10 0A 06 10 08 A9 31 63 08 5A
灭：55 85 90 0A 06 10 08 A9 31 63 08 5A
```

只差一个字节：

```text
0x10 → 0x90
```

**关键：这是 `0x55` 整包配置写入，不是 “只改屏幕位”。**

包里的 `0x10` 是广播间隔 (本项目诊断 sensor 按 `x[6]` 解析，具体偏移以实际抓包为准)：

```text
0x10 = 16 × 62.5 = 1000ms
0x28 = 40 × 62.5 = 2500ms
0x3C = 60 × 62.5 = 3750ms
```

如果亮灭包用的是旧的 2500ms 快照，按一次亮灭就会把 1000ms 写回 2500ms，连接立刻变慢、`133` 变多。

所以：

- 当前包已固定 `1000ms`；
- 以后用 Web 改了任何参数，必须重新抓一次 `0x55`，更新亮灭包；
- 不要抓 `0x33` 测量通知当配置。

### 小米温湿度计 Pro 对时

`EBE0CCB7`：

```text
uint32_le(utc_epoch) + int8(timezone_hours)
```

和 PVVX 固件的对时完全不是一套：PVVX 固件要本地时间戳，小米温湿度计 Pro 要 UTC + 时区字节，不可以混用。

### 读配置的 Notify 要过滤

写 `0x55` 读 PVVX 固件配置，Notify 会回 `0x55` 开头的数据包。但同一个特征值也会推 `0x33` 开头的测量通知。lambda 里不判断首字节，广播间隔 / 电池实体会跳变，甚至把测量包写回配置。

```cpp
if (x.size() < 7 || x[0] != 0x55) return NAN;
return x[6] * 62.5f;
```

> 字段偏移以实际固件 / 抓包为准；升级 PVVX 固件版本后需要重新确认。

### 一台 PVVX 固件的温湿度计只能被一个 BLE 中心连接

两个控制器抢同一个 MAC 地址，表现就是随机连不上。分 MAC 地址、分节点，别叠加在一起。

### 不建议加 MQTT / 连接通知自动化

ESP32-S3 的 Wi-Fi/BLE 共享受限。MQTT 会在启动时建立额外 TCP 连接，和 BLE 抢射频；连接通知还要额外的 API/MQTT 调用，收益不大。

HA 里能看到实体可用性即可，稳定比通知重要。

---

## 故障排查

### 屏幕连不上 / 日志有 `rsn 0x3e`

`0x3e` 是 BLE 链路层连接建立失败，不是 ESPHome 崩溃。常见原因：

- 广播间隔不是 1000ms；
- 设备被手机 App 或另一台 ESP32 占用；
- 距离 / 遮挡，RSSI 太差；
- 一台 ESP32 同时连了 3 个以上 BLE；
- 设备不在广播。

先看 `PVVX Advertising Interval` 是不是 1000ms。

### 广播间隔又变回 2500ms

亮灭屏抓包带上了 2500ms 的广播间隔，用当前包，或按一次 `Apply 1000ms Config`，再 `Read PVVX Config` 确认。

### 屏幕变 °F / 时间显示 12345

写入了错误的整包配置，或把 `0x33` 测量包写回去了。

处理：

```text
按一次正确的 Display ON
→ 不行就拔电池 10 秒
→ 装回后按 Time SYNC
→ 再按 Display ON
```

还不行就用 Web 恢复温度单位 / 显示模式，再重新抓 `0x55` 更新包。

### 时间差 8 小时

检查是否误用了 UTC。PVVX 固件用本地时间，小米温湿度计 Pro 的原厂固件用 UTC + 时区偏移。

### 对时按钮按了没反应

先用 `Set Wrong Time` 故意写慢一小时，看屏幕有没有变：

- 有变化：链路是通的，问题在 HA 自动化 / 实体名；
- 没变化：BLE 没连上，或写特征值失败。

### BLE 偶尔丢连接

BLE 扫描占空比保持：

```yaml
interval: 120ms
window: 90ms
active: false
```

别为了省电降到 `320ms / 30ms`，常连接场景下反而更不稳。信号差优先挪位置。

### Web 和 ESP 同时连

PVVX 固件只允许一个 BLE 中心连接。改 Web 前先断开 ESP，否则 Web 读不到，ESP 也会 `133`。

---

## 局限

> 这不是一块通用文字显示屏，也不是“有人 / 无人”文字牌。

### 显示能力有限

- 秒秒测 MHO-C401 / 小米温湿度计3 刷 PVVX 固件后，屏幕按段码、数字和图标显示，`不是任意中文文本屏`。
- NAS 监控屏能显示温度、百分比、笑脸 / 哭脸等，但不能随便显示自定义文字。
- 小米温湿度计 Pro 使用原厂固件，`不能自定义显示内容`，只做对时和电量读取。

### 为什么用亮 / 灭屏表达状态

这是有意为之，不是功能缺失：

```text
有人 → 亮屏
无人 → 灭屏
```

相比在小屏上显示“有人 / 无人”：

- 远距离更容易识别；
- 不依赖文字大小和角度；
- LCD 亮灭响应快，没有刷新延迟；
- 不需要额外 UI 逻辑。

所以本项目的取舍是：

```text
用屏幕的亮 / 灭做指示牌，而不是用文字描述状态
```

### 部署边界

- 同一台 PVVX 固件设备只能被一个 BLE 中心连接；
- NAS 数据依赖 HA 实体，HA 不可用时屏幕不更新；
- 本项目不是全电池供电方案，ESP32-S3 需要稳定的 5V 供电，温湿度计用纽扣电池供电。

---

## 设计取舍

- **按房间拆分 3 台 S3**：每台最多 2 个 BLE 常连接，比一台全包稳定很多。
- **不用 MQTT / Web Server**：减少 Wi-Fi 和 BLE 抢射频，减少启动负担。
- **固定亮灭包**：配置基本不变时最简单；改 Web 后必须重抓包。
- **不做连接通知**：收益低，额外调用会影响 BLE。
- **保留 Fallback 热点**：确保 Wi-Fi 配错时还能抢救。

## 致谢

- [ESPHome](https://esphome.io/)
- [PVVX ATC\_MiThermometer](https://github.com/pvvx/ATC_MiThermometer)
- 小米温湿度计 3 (MJWSD05MMC)/ 秒秒测 MHO-C401 / 小米温湿度计 Pro (LYWSD02MMC) 社区资料

## License

MIT。第三方固件 (PVVX)、小米原厂固件版权归各自作者所有，本仓库不包含固件。

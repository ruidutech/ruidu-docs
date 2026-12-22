# 设备 API

## 注册与保活

### 设备注册

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/register`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "", // 设备序列号
    "data": {
      "device_type": "", // 设备类型
      "manufacturer": "", // 制造商
      "model": "", // 型号
      "hardware_version": "", // 固件版本
      "software_version": "" // 软件版本
    }
  }
  ```

### 设备注册 ACK

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/register/ack`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "data": {
      "registration_status": "registered", // pending | registered | rejected
      "device_id": "uuid-456",
      "site_id": "uuid-123"
    }
  }
  ```

### 心跳

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/heartbeat`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "device_type": "", // 设备类型
      "base_mode": "", // 当前模式
      "device_state": "", // 当前状态
      "initialization_state": "initialized", // 初始化状态（initialized = 位姿就绪，点云与环境匹配）
      // 组件负载（组件清单 + 各组件状态）
      "components": {
        "gps.main": { "id": 220, "status": "rtk_fixed" },
        "camera.gimbal": { "id": 106, "status": "ok" },
        "camera.rear": { "id": 101, "status": "ok" },
        "lidar.main": { "id": 50, "status": "ok" },
        ...
      }
    }
  }
  ```

- **字段说明**
  - `initialization_state`: 初始化状态。`initialized` 表示当前设备位姿已就绪（激光雷达点云与环境匹配，具备任务执行前提）。仅在 [部署环境同步](#部署环境同步) 的 `coordinate_frame = map`（本地地图模式）下有意义；wgs84 模式的定位状态看 GPS 组件的 [GPS状态](#gps状态)。未携带时视为未知（如旧固件）。取值见 [初始化状态](#初始化状态)
  - `components`: 组件负载表。**key 为 `"{component_type}.{component_name}"` 点分复合键**（如 `camera.front` / `camera.gimbal` / `gps.main` / `imu.main`，取值见 [Component ID 分配规范](../design/component-id.md) 的 type / name 字段）
    - 键由分配表注册保证**全员唯一**（name 单独不唯一，如 `main` 有主控/激光雷达/IMU/GPS 四个），是**不透明寻址标识**：身份解析不拆键反推 type/name，以 value.id 为权威
    - 未知组件 key 约定为 `other.component_{id}`
    - value 为对象：
      - `id`: 组件 ID，遵循 [MAVLink Component ID](https://mavlink.io/en/messages/common.html#MAV_COMPONENT) 标准（摄像头 `100`-`106`、激光雷达 `50`-`51`、毫米波雷达 `60`-`67`、灯光 `70`-`79`、`IMU 200`、`GPS 220` 等）。**`id` 为权威标识**，平台解析以 value.id 为准，不依赖 key
      - `status`: 组件状态。通用取值见 [传感器状态](#传感器状态)（`not_present` / `ok` / `emergency`）；GPS 专用取值见 [GPS状态](#gps状态)（`rtk_fixed` 等）
      - 其他字段：组件可按需扩展（如电量、信号强度等）

- **接口说明**
  - 心跳保持轻量，仅包含高频变更的设备状态信息
  - **组件清单以心跳为准**：平台从 `components` 提取组件清单写入 `device_components` 表（仅在清单变化时落库）
  - 未携带 `components` 字段时（如旧固件），平台维持该设备现有组件清单不变
  - 平台对设备的能力判断（如有哪几路摄像头可推流）均基于该清单

### 模式设置

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = set_mode`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "DEVICE-001",
    "data": {
      "type": "set_mode",
      "base_mode": ""
    }
  }
  ```
- **字段说明**
  - `base_mode`: 目标模式，平台按模式状态机校验合法迁移后下发
- **字典参考**
  - [base_mode](#设备控制模式)
- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见 [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）
- **接口说明**
  - ack 仅表达受理结果，实际生效模式以[心跳](#心跳) `base_mode` 上报为准
- **Mavlink 参考**
  - [MAV_CMD_DO_SET_MODE](https://mavlink.io/en/messages/common.html#MAV_CMD_DO_SET_MODE)

### 位姿

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/pose`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "position": {
        "x": 3.52, // X 轴坐标（米）
        "y": -1.75, // Y 轴坐标（米）
        "z": 0.12 // Z 轴坐标（米）
      },
      "orientation": {
        "x": 0.0, // 四元数 X 分量
        "y": 0.0, // 四元数 Y 分量
        "z": 0.38, // 四元数 Z 分量
        "w": 0.92 // 四元数 W 分量（实部）
      }
    }
  }
  ```

### 速度

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/velocity`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "linear": {
        "x": 0.5, // X 轴线速度（m/s）
        "y": 0.0, // Y 轴线速度（m/s）
        "z": 0.0 // Z 轴线速度（m/s）
      },
      "angular": {
        "x": 0.0, // X 轴角速度（rad/s）
        "y": 0.0, // Y 轴角速度（rad/s）
        "z": 0.3 // Z 轴角速度（rad/s）
      }
    }
  }
  ```

### 全局定位

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/gps`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "latitude": 22.9921234, // 纬度
      "longitude": 113.891234, // 经度
      "altitude": 140.0, // 海拔
      "heading": 90.0, // 航向，相对于北向的角度
      "satellites_visible": 16 // 可见卫星数
    }
  }
  ```

### 电池

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/battery`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "temperature": 25.0, // 温度
      "voltage": 3700, // 电压，mV
      "current_battery": 15000, // 当前电流，mA
      "battery_remaining": 80.0, // 剩余电量，百分比
      "charge_status": "ok" // 当前状态
    }
  }
  ```

## 手动控制

### 移动

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/cmd_vel`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "x": 100.0, // 前后方向速度，x 轴线速度
      "y": -90.0, // 左右方向，y 轴线速度
      "z": 0, // 无人机：油门；无人车：角速度
      "r": 0 // 偏航，无人机预留
    }
  }
  ```

### 急停

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/terminate`
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {}
  }
  ```

### 充电设置

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = set_charging`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "DEVICE-001",
    "data": {
      "type": "set_charging",
      "on": true,          // 期望充电状态（必填）
      "target_soc": 80     // 目标电量百分比（0-100），可选
    }
  }
  ```

- **字段说明**

  - `on`: 期望充电状态，`true` = 开启充电 / `false` = 停止充电
  - `target_soc`: 目标电量（State of Charge，百分比 0-100），充至该值后设备自动停止充电。仅 `on = true` 时有效，**部分更新语义**：携带 = 设置/更新目标（充电中可改），缺省 = 空闲启动则为持续充电、不自动退出（区别于 `100`：后者充满即自动停止），充电中则保持现目标
  - `on = false` 时 `target_soc` 必须缺省，否则设备回执 `denied`

- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见 [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）

  | result        | 设备侧场景                          |
  | ------------- | ----------------------------------- |
  | accepted      | 校验通过（充电桩对接正常），已按命令进入/退出充电 |
  | temp_rejected | 充电桩暂时不可用，可退避重试        |
  | denied        | 参数不合法（如 `on = false` 携带 `target_soc`）或当前状态不允许充电（如不在充电位） |
  | failed        | 充电启动/停止失败（message 携带原因）|
  | unsupported   | 固件不支持充电控制                  |

- **接口说明**

  - **期望状态语义**：命令声明期望充电状态，`accepted` 即受理生效；实际充电进程（进行中/目标达成/故障）经[电池](#电池)上报感知
  - 天然幂等（QoS 1 可能重复投递）：收到与当前一致的目标态 → 忽略但仍须回执 `accepted`
  - 参数语义与任务 waypoint 动作 `set_charging` 一致（见[任务执行](./mission.md)）

### 车灯设置

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = set_light`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "DEVICE-001",
    "data": {
      "type": "set_light",
      "component_id": 70,   // 目标灯组件 ID（必填）
      "on": true,           // 开关，可选
      "beam": "high",       // 远近光，可选
      "brightness": 80,     // 亮度 0-100，可选
      "mode": "steady"      // 工作模式，可选
    }
  }
  ```

- **字段说明**

  - `component_id`: 目标灯组件 ID，取值见 [Component ID 分配规范](../design/component-id.md) 灯光段（`70`-`79`），当前 `70` = 前大灯
  - `on`: 开（`true`）/ 关（`false`）
  - `beam`: 远近光，`high` = 远光 / `low` = 近光（仅大灯支持）
  - `brightness`: 亮度，百分比 `0`-`100`，设备映射到实际调光范围
  - `mode`: 工作模式，`steady` = 常亮 / `strobe` = 爆闪
  - **部分更新语义**：`on` / `beam` / `brightness` / `mode` 均可选，**缺省字段设备保持现状**；四者须至少携带一项（全缺省为非法命令）

- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见 [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）

  | result        | 设备侧场景                          |
  | ------------- | ----------------------------------- |
  | accepted      | 参数校验通过，灯已按命令设置        |
  | denied        | 参数不合法（brightness 超范围、缺省全部控制字段等） |
  | unsupported   | 固件不支持车灯控制 / `component_id` 非灯组件 / 该灯不支持 `beam` 等字段 |
  | failed        | 设置失败（message 携带原因）        |

- **接口说明**

  - 设置类命令无长执行过程，`accepted` 即已生效；回执仅表达受理结果，如需观测实际灯态以设备状态上报为准（灯态上报通道当前版本未定义，预留）
  - 幂等（QoS 1 可能重复投递）：收到与当前状态相同的设置 → 忽略但仍须回执 `accepted`
  - 转向灯、示宽灯等其他灯光由设备端自主控制，不经本命令

### 播放语音

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = play_voice`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "DEVICE-001",
    "data": {
      "type": "play_voice",
      "key": "warn_obstacle_01", // 或 "text": "前方施工，请绕行"（二选一）
      "volume": 80 // 音量 0-100，可选，缺省用设备默认
    }
  }
  ```

- **字段说明**

  - `key` / `text` **恰好其二一**，同时携带或均缺省为非法命令：
    - `key`: 语音 key，播放设备本地已同步的语音文件（清单共识与分发见 [voice.md](./voice.md)）
    - `text`: 实时播报文本，设备端实时 TTS 播放，**需设备具备 TTS 能力**（平台不合成，原样透传）
  - `volume`: 音量，百分比 `0`-`100`，缺省用设备默认

- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见 [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）

  | result        | 设备侧场景                          |
  | ------------- | ----------------------------------- |
  | accepted      | 参数校验通过，已开始播放            |
  | denied        | 参数不合法（key/text 同时携带或均缺省、volume 超范围等） |
  | unsupported   | 固件不支持播放语音，或 `text` 模式但设备无 TTS 能力 |
  | failed        | 播放启动失败（message 携带原因）    |

- **接口说明**

  - ack 仅表达受理结果，无播放进度状态流；播放失败经事件 `1103` 上报
  - `key` 模式下本地文件缺失的降级策略（内置兜底音/忽略）见 [voice.md](./voice.md)「播放与降级」
  - 与任务 waypoint 动作 `play_voice` 同一词表，参数语义一致（见[任务执行](./mission.md)）

## 设备管理

### 重启组件

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = reboot`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "type": "reboot", // [!code ++] 新增 2026-12-22（设备端实现）：重启指定组件
      "component_id": 106 // [!code ++] 新增 2026-12-22（设备端实现）：目标组件 ID（必填，106 = 云台摄像头）
    }
  }
  ```

- **字段说明**

  - `component_id`: 目标组件 ID（必填），取值见 [Component ID 分配规范](../design/component-id.md)（如 `106` = 云台摄像头）。一次重启一个组件；`0` 是 MAVLink 广播 id（`MAV_COMP_ID_ALL`），不是合法取值，缺省或为 `0` 均回执 `denied`

- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见 [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）

  | result        | 设备侧场景                              |
  | ------------- | --------------------------------------- |
  | accepted      | 已受理，组件开始重启                    |
  | in_progress   | 该组件上一次重启尚未完成（不重复触发）  |
  | temp_rejected | 当前状态不允许重启，可重试              |
  | denied        | 参数不合法（`component_id` 缺省或为 0） |
  | unsupported   | 组件不存在，或固件不支持重启该组件      |
  | failed        | 重启失败（message 携带原因）            |

- **接口说明**

  - 恢复类动作，非常规控制。如云台被手动扳动后回中位置异常，重启云台摄像头（`106`）使其重新建立零位
  - 设备**先回执再重启**：回执仅表达受理，不等重启完成；重启期间该组件功能中断，完成后自行恢复
  - 组件是否存在、是否支持重启由设备判断，不支持的回执 `unsupported`

- **Mavlink 参考**
  - [MAV_CMD_PREFLIGHT_REBOOT_SHUTDOWN](https://mavlink.io/en/messages/common.html#MAV_CMD_PREFLIGHT_REBOOT_SHUTDOWN)

## 部署环境同步

### 平台下发环境/配置信息

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/profile/desired`
- **接口方向**: 平台 -> 设备
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    // 所有配置项都为可选，选择性下发需要修改的配置项即可
    "data": {
      "site_id?": "uuid-site-001",
      "coordinate_frame?": "map", // map | wgs84
      "map_id?": "uuid-map-id-111", // frame=wgs84 时为世界区域图 ID；纯世界地图（无区域）时与 map_version 均为 null
      "map_version?": 1
    }
  }
  ```
- **接口说明**
  - 用于设备的部署环境初始化或变更配置，包括站点绑定等信息，通常需要谨慎对待
  - MQTT Retain 开启，确保设备在重启后能够立即获取到最新的配置信息
  - 示例场景：平台下达指令：“你去 X 站点，用 Y 地图”

### 设备上报环境/配置信息

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/profile/report`
- **接口方向**: 设备 -> 平台
- **上报时机**: 变更时发布（非周期上报）
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    // 数据结构和 `profile/desired` 相同
    "data": {
      "site_id": "uuid-site-001",
      "coordinate_frame": "map", // map | wgs84
      "map_id?": "uuid-map-id-111",
      "map_version?": 1
    }
  }
  ```

- **接口说明**
  - 参考 ROS2 TRANSIENT_LOCAL QoS 模式：在变更时发布，Retain 确保新订阅者能获取最新状态
  - 与心跳解耦，避免高频上报低频变更数据
  - 示例场景：设备上报：“我已在 X 站点就绪，当前使用 Y 地图”

## 字典定义

### 设备准入状态

admission_status

| value    | name     | desc               |
| -------- | -------- | ------------------ |
| pending  | PENDING  | 待确认             |
| approved | APPROVED | 准入通过           |
| rejected | REJECTED | 不予准入，拒绝接入 |

### 设备类型

device_type

| value              | name               | desc         |
| ------------------ | ------------------ | ------------ |
| generic            | GENERIC            | 通用飞行器   |
| ground_rover       | GROUND_ROVER       | 地面无人车   |
| surfaceboat        | SURFACE_BOAT       | 水面无人船   |
| gimbal             | GIMBAL             | 云台         |
| onboard_controller | ONBOARD_CONTROLLER | 智能从属设备 |

### 设备控制模式

base_mode

| value        | name         | desc                                   |
| ------------ | ------------ | -------------------------------------- |
| manual_input | MANUAL_INPUT | 手动控制                               |
| guided       | GUIDED       | 任务执行模式（接收地面站控制指令）     |
| auto         | AUTO         | 自动模式（根据上传航点自动执行）       |
| safety_armed | SAFETY_ARMED | 已安全解锁（随时可进行控制或任务执行） |
| mapping      | MAPPING      | 建图模式                               |

### 设备状态

device_state

| value     | name      | desc                            |
| --------- | --------- | ------------------------------- |
| uninit    | UNINIT    | 系统未初始化（刚上电）          |
| boot      | BOOT      | 正在启动                        |
| standby   | STANDBY   | 就绪                            |
| active    | ACTIVE    | 运行中                          |
| critical  | CRITICAL  | 出现严重异常                    |
| emergency | EMERGENCY | 严重故障（进入 fail-safe 模式） |
| estop     | ESTOP     | 急停按钮按下（物理急停，禁止移动操作） |
| poweroff  | POWEROFF  | 正在断电或关闭系统              |

### 电池状态

charge_status

| value    | name     | desc   |
| -------- | -------- | ------ |
| ok       | OK       | 正常   |
| low      | LOW      | 低电量 |
| critical | CRITICAL | 故障   |

### 传感器类型

| value          | name           | desc             |
| -------------- | -------------- | ---------------- |
| gps            | GPS            | GPS 传感器       |
| camera         | CAMERA         | 摄像头           |
| lidar          | LIDAR          | 激光雷达         |
| imu            | IMU            | 惯性测量单元     |
| ultrasonic     | ULTRASONIC     | 超声波传感器     |
| temperature    | TEMPERATURE    | 温度传感器       |
| humidity       | HUMIDITY       | 湿度传感器       |
| custom_sensors | CUSTOM_SENSORS | 自定义传感器列表 |

### 传感器状态

sensors_load_status

| value       | name        | desc   |
| ----------- | ----------- | ------ |
| not_present | NOT_PRESENT | 不存在 |
| ok          | OK          | 正常   |
| emergency   | EMERGENCY   | 故障   |

### GPS状态

gps_status，对齐 sensor_msgs/NavSatStatus 语义：

| value            | name             | num | desc                                    |
| ---------------- | ---------------- | --- | --------------------------------------- |
| not_present      | NOT_PRESENT      | -   | 无消息、超时：GPS 数据源缺失或离线      |
| no_fix           | NO_FIX           | 0   | GPS 在线，但当前未得到定位解            |
| standalone_fix   | STANDALONE_FIX   | 1   | 非差分普通定位                          |
| differential_fix | DIFFERENTIAL_FIX | 2   | 差分定位                                |
| rtk_fixed        | RTK_FIXED        | 4   | RTK 固定解，可用于 RTK 建锚点和重定位   |
| rtk_float        | RTK_FLOAT        | 5   | RTK 浮点解，仅用于展示和诊断            |
| estimated        | ESTIMATED        | 6   | 接收机正在估算位置，不可用于 RTK 重定位 |

### 初始化状态

initialization_state，与 Autoware AD API 的 [localization/initialization_state](https://tier4.github.io/autoware-documentation/latest/design/autoware-interfaces/ad-api/features/localization/) 对齐：

| value         | name          | desc                                                 |
| ------------- | ------------- | ---------------------------------------------------- |
| uninitialized | UNINITIALIZED | 未初始化（上电后尚未获得初始位姿）                   |
| initializing  | INITIALIZING  | 初始化中（重定位进行中，点云匹配尚未收敛）           |
| initialized   | INITIALIZED   | 已初始化（点云与环境匹配，位姿就绪，具备任务执行前提） |

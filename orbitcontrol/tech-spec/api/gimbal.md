# 云台相关 API

## 云台控制（包括相机）

### 云台方向控制

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/gimbal`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "pitch": -30.0, // 俯仰角，根据控制模式，分别表示速度值或者具体角度
      "yaw": 90.0, // 偏航角
      "flag": "speed" // 控制模式
    }
  }
  ```

  > flag 参考 [云台控制模式](#云台控制模式)

### 上报云台姿态

收到 [请求消息推送](./common.md#请求消息推送) 后进行上报。

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/gimbal_pose`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "component_id": "1", // 云台设备ID，1-6 或者其他字符串标识
      "pitch": -30.0, // 俯仰角
      "yaw": 90.0, // 偏航角
      "zoom": -76.0, // zoom 位置
      "focus": 50.0 // focus 位置
    }
  }
  ```

### 开始抓拍

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/start_capture`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "interval": 2.0, // 抓拍间隔，0表示只拍一张
      "numbers": 5, // 抓拍张数，0表示无限制
      "passthrough?": "casv:task:125:pt:3:n:2" // [!code ++] 新增 2026-12-18（设备端实现）：外部关联值
    }
  }
  ```

- **字段说明**

  - `passthrough`（可选）：调用方提供的外部关联值，≤ 255 字符，平台与设备均不解析、不改写。本次抓拍产生的每个文件上传时在 [`media_upload/req`](./mission.md#媒体文件上传请求) 的 `passthrough` 原样回传开始时收到的值；未携带则上传时省略

### 结束抓拍

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/stop_capture`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {}
  }
  ```

### 抓拍状态

- **接口方向**: 设备 -> 平台
- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/capture_status`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789", // 与开始抓拍的 msg_id 保持一致
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "status": 0 // 0-停止；1-开始（进行中）
    }
  }
  ```

### 开始录像

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/start_record`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "duration_seconds": 1, // 录像时长，单位秒，0 表示一直录像，直到收到 `stop_record` 消息
      "passthrough?": "casv:task:125:pt:3:n:2" // [!code ++] 新增 2026-12-18（设备端实现）：外部关联值
    }
  }
  ```

- **字段说明**

  - `passthrough`（可选）：语义同「开始抓拍」。本次录像产生的全部文件（多路摄像头、分片）回传开始时收到的值；`stop_record` 不携带

### 结束录像

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/stop_record`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {}
  }
  ```

### 录像状态

- **接口方向**: 设备 -> 平台
- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/record_status`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789", // 与开始录像的 msg_id 保持一致
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "status": 0 // 0-停止；1-开始（进行中）
    }
  }
  ```

### 调整焦距

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/zoom`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      // -1..1，正数：zoom in/narrow，负数：zoom out/wide，0：停止
      "zoom_value": 1,
      "zoom_type": "zoom_type_continuous"
    }
  }
  ```

  > zoom_type 参考 [调焦模式](#调焦模式)

### 对焦

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/focus`
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      // 焦距，focus+/focus-，0表示停止，自动模式下忽略
      "focus_value": 1,
      "focus_type": "focus_type_continuous"
    }
  }
  ```

  > focus_type 参考 [对焦模式](#对焦模式)

### 日夜模式设置（IR-cut）

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = set_ir_cut`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "type": "set_ir_cut", // [!code ++] 新增 2026-12-10（设备端实现）：日夜模式设置命令
      "ir_cut_type": "ir_cut_type_switch" // [!code ++] 新增 2026-12-10（设备端实现）：设置模式，当前仅 switch（翻转）
    }
  }
  ```

- **字段说明**

  - `ir_cut_type`: 设置模式，取值见 [IR-cut 设置模式](#ir-cut-设置模式)；当前仅 `ir_cut_type_switch`（日↔夜翻转），绝对模式（day/night/auto）预留字典扩展

- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见 [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）

  | result      | 设备侧场景                   |
  | ----------- | ---------------------------- |
  | accepted    | IR-cut 滤光片已翻转          |
  | unsupported | 固件不支持日夜模式控制       |
  | failed      | 翻转失败（message 携带原因） |

- **接口说明**

  - 无模式状态读回：回执仅表达受理，实际效果以视频画面为准
  - 翻转非幂等：同 `msg_id` 的重复投递（QoS 1）设备须去重，不得重复执行

### 电子透雾设置

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = set_defog`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "type": "set_defog", // [!code ++] 新增 2026-12-10（设备端实现）：电子透雾设置命令
      "defog_value": 16, // [!code ++] 新增 2026-12-10（设备端实现）：step=调整量（非零，-32..32）；absolute=目标等级（0-255）
      "defog_type": "defog_type_step" // [!code ++] 新增 2026-12-10（设备端实现）：设置模式 step / absolute
    }
  }
  ```

- **字段说明**

  - `defog_type`: 设置模式，取值见 [透雾设置模式](#透雾设置模式)
  - `defog_type_step`: 相对调整。设备读取当前透雾值 + `defog_value`，钳位 `0`-`255` 后按绝对值写入；`defog_value` 非零且绝对值 ≤ 32
  - `defog_type_absolute`: 绝对设置。`defog_value` 为目标等级 `0`-`255`；设备默认值 `32`，恢复默认 = `absolute 32`

- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见 [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）

  | result      | 设备侧场景                                          |
  | ----------- | --------------------------------------------------- |
  | accepted    | 透雾值已按命令写入                                  |
  | denied      | 参数不合法（absolute 超 0-255、step 为 0 或超范围） |
  | unsupported | 固件不支持电子透雾                                  |
  | failed      | 写入失败（message 携带原因）                        |

- **接口说明**

  - 设备仅支持绝对值写入；step 模式的当前值解析在设备端完成，平台无当前值读回通道、不持有透雾状态
  - absolute 幂等（重复写入同值忽略但仍回执 `accepted`）；step 非幂等，同 `msg_id` 的重复投递（QoS 1）设备须去重

### 重启云台

云台重启走统一命令通道的 `reboot` 命令（见[重启组件](./device.md#重启组件)，`component_id = 106`）。云台被手动扳动后，回中（[云台方向控制](#云台方向控制)的 `reset`）位置异常时使用，重启后云台重新建立零位。

### 开始推流 / 结束推流

视频推流信令（含多路摄像头）已移至 [视频流相关 API](./stream.md)。

## 字典定义

### 云台控制模式

| value | name  | desc     |
| ----- | ----- | -------- |
| speed | SPEED | 速度模式 |
| angle | ANGLE | 角度目标 |
| reset | RESET | 回中     |

### 调焦模式

| value                  | name                   | desc                       |
| ---------------------- | ---------------------- | -------------------------- |
| zoom_type_step         | ZOOM_TYPE_STEP         | 调整指定步长               |
| zoom_type_continuous   | ZOOM_TYPE_CONTINUOUS   | 连续调焦，默认方式         |
| zoom_type_focal_length | ZOOM_TYPE_FOCAL_LENGTH | 指定焦距，1x / 2x / 4x ... |

### 对焦模式

| value                 | name                  | desc               |
| --------------------- | --------------------- | ------------------ |
| focus_type_step       | FOCUS_TYPE_STEP       | 按指定步长         |
| focus_type_continuous | FOCUS_TYPE_CONTINUOUS | 连续调整，默认方式 |
| focus_type_auto       | FOCUS_TYPE_AUTO       | 自动               |

### IR-cut 设置模式

| value              | name               | desc                        |
| ------------------ | ------------------ | --------------------------- |
| ir_cut_type_switch | IR_CUT_TYPE_SWITCH | 翻转（日↔夜），当前唯一取值 |

### 透雾设置模式

| value               | name                | desc                                   |
| ------------------- | ------------------- | -------------------------------------- |
| defog_type_step     | DEFOG_TYPE_STEP     | 按指定步长相对调整（设备端解析当前值） |
| defog_type_absolute | DEFOG_TYPE_ABSOLUTE | 绝对目标值（0-255，设备默认 32）       |

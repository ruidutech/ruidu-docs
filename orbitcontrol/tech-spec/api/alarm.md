# 警报上报

## 消息格式

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/alarm`
- **QoS**: 1（AtLeastOnce，警报不可丢）
- **请求参数**
  ```json
  {
    "msg_id": "uuid-801",
    "timestamp": 1757403900000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191", // 设备序列号
    "data": {
      "alarm_type": "person_fallen", // 警报类型（必填，开放词表）
      "alarm_id": "uuid-301", // 告警关联键（可选，设备生成 UUID，同场次复用同值；直接作为平台告警 ID）
      "confidence": 0.87, // 算法置信度 [0,1]（可选）
      "media_id": "uuid-xxx" // 识别截图媒体 ID（可选）
    }
  }
  ```

## 字段说明

| 字段 | 必填 | 说明 |
| ---- | ---- | ---- |
| `alarm_type` | 是 | 警报类型，开放词表：上报预设类型之外的新类型原样上报，平台原样存储展示 |
| `alarm_id` | 否 | 设备生成的关联键 UUID：同一场次的告警与其证据媒体（截图 / 环状缓冲 clip）复用同值；**平台直接将其作为该警报的主键 `id`**，后续 `media_upload/req.alarm_id` 同值的上传即以此关联（无需反查、不依赖时序）。存在时必须是合法 UUID，否则消息被拒绝 |
| `confidence` | 否 | 识别算法置信度，取值 [0,1]，超出范围消息被拒绝 |
| `media_id` | 否 | 关联的识别截图（媒体上传流程完成后分配的 ID） |
| 其他字段 | 否 | 原样保留进警报上下文（如上游事件号 `external_event_id`） |

### zone_occupied 扩展字段

`zone_occupied`（禁占区占用，zone_monitor 监视产生）除通用字段外平铺携带以下扩展字段——2026-11-26 补登：车端已实现上报（`alarm_report.hpp`），平台「前往警报位置」取证派发消费 `centroid` / `zone` / `map_id`。坐标均为**地图局部系**（米）：取证派发以 `centroid` 为准，GPS 位置仅作地图层展示锚点。

  ```json
  "data": {
    "alarm_type": "zone_occupied",
    "alarm_id": "uuid-302",
    "source": "zone_monitor",       // ← 补登（车端已实现）：告警来源标识
    "event": "appear",              // ← 补登（车端已实现）：检测事件类型（appear；clear 不上报）
    "zone": "z-003",                // ← 补登（车端已实现）：禁占区区域标识（路网 GeoJSON Polygon properties.id）
    "zone_type": "keepout",         // ← 补登（车端已实现）：区域类别
    "stamp": 1757403900.5,          // ← 补登（车端已实现）：事件时间（Unix 秒）
    "centroid": [12.4, -3.7, 0.8],  // ← 补登（车端已实现）：侵占簇质心（地图局部系 [x, y, z]）
    "point_count": 35,              // ← 补登（车端已实现）：侵占簇点数
    "persist_seconds": 60.0,        // ← 补登（车端已实现）：判定持续时长（秒）
    "contour": [[12.1, -3.5], [12.8, -3.4]], // ← 补登（车端已实现）：侵占目标 2D 凸包顶点（地图局部系 [x, y]）
    "map_id": "uuid-923",           // ← 补登（车端已实现）：当前部署地图 ID（定位上下文未就绪时省略）
    "map_version": 1,               // ← 补登（车端已实现）：当前部署地图版本（未就绪时省略）
    "evidence_pose": {              // ← 新增 2026-11-27（车端实现）：推荐取证位（地图局部系）
      "x": 10.9, "y": -2.8, "yaw": 1.86  // 平台「前往警报位置」派车优先采用；缺失时平台回退静态地图环扫选点（2026-12-04 平台实现）
    }
  }
  ```

| 字段 | 必填 | 说明 |
| ---- | ---- | ---- |
| `source` | 否 | 告警来源标识（`zone_monitor`） |
| `event` | 否 | 检测事件类型（`appear`；`clear` 不上报，由平台人工处置） |
| `zone` | 否 | 禁占区区域标识 = 路网 GeoJSON 中 Polygon feature 的 `properties.id`；zone 多边形不随报文携带，前端按此值从平台路网数据反查 |
| `zone_type` | 否 | 区域类别（如 `keepout`） |
| `stamp` | 否 | 事件时间（Unix 秒，含小数） |
| `centroid` | 否 | 侵占簇质心，地图局部系 `[x, y, z]`（米） |
| `point_count` | 否 | 侵占簇点数 |
| `persist_seconds` | 否 | 判定持续时长（秒） |
| `contour` | 否 | 侵占目标轮廓（最大簇 2D 凸包顶点，地图局部系 `[x, y]`） |
| `map_id` | 否 | 当前部署地图 ID（取自设备 profile actual 缓存，未就绪时整个字段省略） |
| `map_version` | 否 | 当前部署地图版本（同上，未就绪时省略） |
| `evidence_pose` | 否 | 推荐取证位 `{x, y, yaw}`（地图局部系，米/弧度；yaw 朝向告警质心）。设备告警时刻结合先验点云与车身位置计算：距侵入簇轮廓有间隙且净空圆盘无先验回波的最近候选点。未命中或车身位姿未知时省略——平台派车取证回退**静态地图环形扫描**选点（先验栅格 + 路网参考，设备实时感知仍优于平台静态数据），故推荐设备尽量携带 |

## 预设类型词表

| alarm_type | 中文 | 默认严重度 |
| ---------- | ---- | ---------- |
| `fire_lane_blocked` | 消防占道 | warning |
| `access_anomaly` | 门禁异常 | warning |
| `person_fallen` | 人员倒地 | critical |
| `zone_occupied` | 禁占区占用 | warning |
| `crowd_gathering` | 人群聚集 | warning |
| `garbage_observed` | 垃圾满溢 | warning |

## 平台处理规则

- **站点归属**：警报归属于设备绑定的站点，设备须已在平台注册并绑定站点，否则消息被忽略
- **去重冷却**：同站点同类型 60 秒窗口内重复上报只产生一条警报（多设备同时识别同一事件时自动抑制）
- **瞬时事件**：识别即上报，无恢复信号；处置（resolve）由平台侧人工完成
- **位置**：警报位置取设备最新上报的 GPS，无需在消息中携带
- **证据关联**：`alarm_id` 即平台告警 `id`，后续同值 `alarm_id` 的媒体上传（截图先传、clip 在续录完成后传）直接落到该警报名下，关联不依赖消息时序（媒体先到亦可关联）；警报被冷却抑制时媒体照常落库，仅悬空引用（不展示于任何告警详情）；同 `alarm_id` 重复上报越过冷却窗按幂等抑制，不产生新警报

## 与 event 通道的分界

安防警报不走 `device/:serial_number/event`（该通道仅承载设备健康告警，见 [events.md](./events.md)），不占用 event code 区段。

第三方系统（火警主机/门禁控制器等）不走本 MQTT 通道，经平台告警源 token 走 HTTP 上报（`POST /alarms/report`），与本文共用同一上报信封，见开放平台文档「警报上报」。

# 路网相关

> 路网（Route Graph）指导导航系统按虚拟路径移动：节点（路经点/充电点/出入点/
> 停靠点）+ 有向边（限速/代价/动作）+ 区域（禁行区/缓行区）。

## 分发模型

路网是**地图版本的配套 GeoJSON 文件**（`file_type=route_graph`），与 map_version
严格 1:1，**文件即真相**（云端不存路网关系表）。版本绑定、bump 规则、
`map/sync` 广播、`map/download/req` md5 差异下载等分发机制见
[map.md](./map.md)。

设备侧处理要求：

- 下载后校验文件 md5；解析 GeoJSON 并自检 `map_id`/`map_version`/`map_origin`/
  `map_resolution` 与当前加载地图一致，不一致不得激活
- 坐标均为 local map 坐标（米/弧度），文件不声明 crs

## 文件格式（route_graph，GeoJSON）

格式兼容 ROS2 Nav2 官方路网组件 nav2_route 的图文件加载插件
`nav2_route::GeoJsonGraphFileLoader`：满足本规范的文件可被 nav2_route 直接加载；
设备当前 ROS1 栈按本规范自解析，未来切换 nav2_route 零迁移。

### 顶层结构

```json
{
  "type": "FeatureCollection",
  "name": "route_graph",
  "schema_version": 1,
  "map_id": "uuid-map-id",
  "map_version": 3,
  "map_origin": [-10.5, 3.25, 1.5708],
  "map_resolution": 0.05,
  "features": []
}
```

| 字段 | 类型 | 说明 |
| ---- | ---- | ---- |
| `schema_version` | uint32 | 文件格式版本，当前为 1；格式演进时递增 |
| `map_id` | string | 所属地图（设备校验与当前加载地图一致） |
| `map_version` | int32 | 绑定的地图版本号 |
| `map_origin` | float64[3] | 绑定版本的 origin 快照 [x, y, yaw]（一致性自检） |
| `map_resolution` | float32 | 绑定版本的分辨率快照 |
| `features` | Feature[] | 节点/边/区域集合，按 `geometry.type` 分类（见下） |

### feature 分类规则

| `geometry.type` | 含义 |
| --------------- | ---- |
| `Point` | 节点 |
| `LineString` / `MultiLineString` | 边（严格有向，双向 = 两条边） |
| `Polygon` / `MultiPolygon` | 区域（nav2_route 加载时忽略） |

### 节点（Point）

```json
{
  "type": "Feature",
  "properties": {
    "id": 2,
    "frame": "map",
    "metadata": { "class": "charger", "name": "1 号充电桩", "yaw": 1.5708 },
    "operations": {
      "charge": { "type": "charge", "trigger": "NODE", "metadata": { "service_name": "/dock_charge" } }
    }
  },
  "geometry": { "type": "Point", "coordinates": [5.0, 2.0] }
}
```

| 字段 | 位置 | 说明 |
| ---- | ---- | ---- |
| `id` | properties | uint32，全文件唯一（含边/区域），必填 |
| `frame` | properties | 坐标系，可选，缺省为地图 frame |
| `coordinates` | geometry | `[x, y]` 或 `[x, y, z]`（z 为高度，无人机场景；地面机器人省略）。轴序恒为 x=东向、y=北向：本地栅格图为米制（ROS ENU）；wgs84 地图为 `[经度, 纬度]`（GeoJSON RFC 7946 顺序） |
| `metadata.class` | properties | 语义分类：`waypoint` / `charger` / `portal` / `dock`，开放扩展 |
| `metadata.name` | properties | 人类可读名称，可选（如出入点「东门」「西门」）；供平台界面与运维识别，设备侧可忽略 |
| `metadata.yaw` | properties | 朝向（弧度），可选；纯路经点省略。语义 yaw：0=东向，逆时针为正（即 atan2(dy, dx)），两个坐标帧通用。出入点上另有 `entry_yaw` / `exit_yaw`，与它同值（见 `portal`）；出入点上的 `yaw` 只是遗留字段，仍只读 `yaw` 的旧代码照常可用 |
| `metadata.entry_yaw` | properties | 出入点入方向（弧度）：驶入本图时的车头朝向；仅 `in` / `both` 出入点携带，与 `yaw` 相同 |
| `metadata.exit_yaw` | properties | 出入点出方向（弧度）：驶离本图时在出入点的到达朝向；`out` 出入点恒有（与 `yaw` 相同），`both` 出入点可选（缺省为入方向 + 180°） |
| `metadata.direction` | properties | 出入点使用方向：`in` 入 / `out` 出 / `both` 出入，可选（仅出入点，缺省 `both`） |
| `operations` | properties | 动作集，可选（见"operations 约定"） |

- `charger`：充电点（yaw 为入位朝向）
- `portal`：出入点。跨图连接端点：经平台 `map_links` 与其他图的出入点配对（节点对引用，出入点节点由平台原样带到连接端后下发）。两个朝向各管一个方向，**新版代码以 `entry_yaw` / `exit_yaw` 为准**：入方向 `entry_yaw` = 驶入本图时的车头朝向（`in` / `both` 有，切图后 init_pose 用）；出方向 `exit_yaw` = 驶离本图时在出入点的到达朝向（`out` 恒有；`both` 未配置为入方向 + 180°）。入 / 出入点的 `entry_yaw`、出点的 `exit_yaw` 与遗留字段 `yaw` 是同一个值，文件里都写。只带 `yaw` 的存量文件不用改写：平台读取时按同一规则补算，保存后即带上 `entry_yaw` / `exit_yaw`。使用方向约束所建连接的通行方向：`in` 只能作驶入端、`out` 只能作驶离端、`both` 不限。`direction` / `entry_yaw` / `exit_yaw` 只对出入点生效，其他 class 的节点带了也不处理；入点不得带 `exit_yaw`、出点不得带 `entry_yaw`。同图多个出入点靠 `metadata.name` 区分（东门/西门）。下发形态见 map.md「map_links 语义」
- `dock`：停靠点（yaw 为停靠朝向）

出入点示例（出入点，出方向为入方向 + 90°）：

```json
{
  "type": "Feature",
  "properties": {
    "id": 3,
    // ← 新增 2026-12-29（出入点方向）：direction（使用方向，缺省 both）、entry_yaw（入方向，= yaw）、
    // exit_yaw（出方向；出入点单独配置时才有，这里为入方向 + 90°）
    // yaw 不变（出入点上是遗留字段），旧代码照读；新版代码读 entry_yaw / exit_yaw
    // 平台实现（字段写入与补齐），设备实现（驶离侧到达朝向改读连接端的出方向，见 map.md）
    "metadata": { "class": "portal", "name": "1 号梯", "yaw": 1.5708, "entry_yaw": 1.5708, "direction": "both", "exit_yaw": 3.1416 }
  },
  "geometry": { "type": "Point", "coordinates": [8.0, 2.0] }
}
```

### 边（LineString）

```json
{
  "type": "Feature",
  "properties": {
    "id": 10,
    "startid": 1,
    "endid": 2,
    "cost": 6.0,
    "overridable": false,
    "metadata": { "speed_limit": 50 },
    "operations": {
      "open_door": { "type": "open_door", "trigger": "ON_ENTER", "metadata": { "door_id": 54, "service_name": "/open_door" } }
    }
  },
  "geometry": { "type": "LineString", "coordinates": [[1.0, 2.0], [5.0, 2.0]] }
}
```

| 字段 | 位置 | 说明 |
| ---- | ---- | ---- |
| `id` | properties | uint32，全文件唯一，必填 |
| `startid` / `endid` | properties | 起点/终点节点 id（端点不得相同），必填 |
| `cost` | float32 | 固定通行代价，可选 |
| `overridable` | bool | 是否允许规划器覆盖 cost，可选 |
| `metadata.speed_limit` | properties | 限速百分比 0–100（缺省 100 = 不限速） |
| `metadata.abs_speed_limit` | properties | 绝对限速 m/s；与 speed_limit 二选一 |
| `metadata.geometry_type` | properties | `line` / `bezier`，可选（缺省 line） |
| `metadata.control_points` | properties | bezier 控制点（扁平 [c1x,c1y,c2x,c2y]） |
| `metadata.blocked` | properties | 封禁标记（规划时跳过），可选 |
| `coordinates` | geometry | `[start, end]` 端点（或 bezier 采样折线），仅供可视化 |

- 边**严格有向**（startid → endid）；双向通行写两条反向边
- 任意复杂曲线走向优先通过增加中间 waypoint 节点 + 多段边表达

### 区域（Polygon）

```json
{
  "type": "Feature",
  "properties": { "id": 20, "zone_type": "keepout", "metadata": {} },
  "geometry": { "type": "Polygon", "coordinates": [[[8.0, 8.0], [9.0, 8.0], [9.0, 9.0], [8.0, 9.0], [8.0, 8.0]]] }
}
```

| 字段 | 位置 | 说明 |
| ---- | ---- | ---- |
| `id` | properties | uint32，全文件唯一 |
| `zone_type` | properties | `keepout` / `slow_down` |
| `speed_limit` | properties | 仅 slow_down：`{ "percentage": true, "value": 50 }`（percentage=true 为相对最大速度百分比，false 为绝对值 m/s） |
| `metadata` | properties | 扩展属性 |
| `coordinates` | geometry | Polygon 环（首尾闭合，顶点数 ≥ 4） |

- `keepout`：禁行区，规划与行驶均不得进入；设备端栅格化进 costmap
- `slow_down`：缓行区，区内按 speed_limit 限速
- 圆形区域不落文件：编辑端多边形化（32 顶点）写入，原始参数存
  `metadata: { "shape": "circle", "center": [x, y], "radius": r }` 供回读还原

### operations 约定

```json
"<操作名>": {
  "type": "<动作类型>",
  "trigger": "NODE | ON_ENTER | ON_EXIT",
  "metadata": { "service_name": "/xxx", "...": "..." }
}
```

| 字段 | 说明 |
| ---- | ---- |
| `type` | 动作类型，开放扩展（`charge` / `open_door` / `stop` / `take_picture` / ...），设备端按 type 分发执行 |
| `trigger` | 触发时机：`NODE`（到达节点，仅节点）/ `ON_ENTER`（进入边）/ `ON_EXIT`（离开边） |
| `metadata.service_name` | 触发调用的服务名（推荐提供） |
| 其余 `metadata.*` | 动作参数，任意嵌套 |

### metadata 标准 key

| key | 位置 | 说明 |
| --- | ---- | ---- |
| `speed_limit` | 边 | 限速百分比 0–100 |
| `abs_speed_limit` | 边 | 绝对限速 m/s |
| `penalty` | 节点/边 | 代价惩罚 |
| `class` | 节点 | 语义分类 |
| `name` | 节点 | 人类可读名称 |
| `yaw` | 节点 | 朝向（弧度）；出入点上只是遗留字段，= 按使用方向对应的 `entry_yaw` / `exit_yaw` |
| `entry_yaw` | 节点 | 出入点入方向（弧度，`in` / `both` 出入点） |
| `exit_yaw` | 节点 | 出入点出方向（弧度；`out` 恒有，`both` 仅单独配置时） |
| `direction` | 节点 | 出入点使用方向（`in` / `out` / `both`） |
| `service_name` | operation | 触发服务名 |
| `geometry_type` / `control_points` | 边 | 曲线参数 |
| `blocked` | 边 | 封禁标记 |
| `shape` / `center` / `radius` | 区域 | 圆形区域原始参数 |

新增 metadata key 需登记入本表，避免语义冲突。

## 完整示例

```json
{
  "type": "FeatureCollection",
  "name": "route_graph",
  "schema_version": 1,
  "map_id": "3f6b2c1e-8a4d-4e5f-9b0a-1c2d3e4f5a6b",
  "map_version": 37,
  "map_origin": [-10.5, 3.25, 1.5708],
  "map_resolution": 0.05,
  "features": [
    {
      "type": "Feature",
      "properties": { "id": 1, "metadata": { "class": "waypoint" } },
      "geometry": { "type": "Point", "coordinates": [1.0, 2.0] }
    },
    {
      "type": "Feature",
      "properties": {
        "id": 2,
        "metadata": { "class": "charger", "name": "1 号充电桩", "yaw": 1.5708 },
        "operations": {
          "charge": { "type": "charge", "trigger": "NODE", "metadata": { "service_name": "/dock_charge" } }
        }
      },
      "geometry": { "type": "Point", "coordinates": [5.0, 2.0] }
    },
    {
      "type": "Feature",
      "properties": { "id": 3, "metadata": { "class": "waypoint" } },
      "geometry": { "type": "Point", "coordinates": [5.0, 8.0] }
    },
    {
      "type": "Feature",
      "properties": {
        "id": 10,
        "startid": 1,
        "endid": 2,
        "metadata": {
          "speed_limit": 50,
          "geometry_type": "bezier",
          "control_points": [2.0, 1.0, 4.0, 1.0]
        },
        "operations": {
          "open_door": { "type": "open_door", "trigger": "ON_ENTER", "metadata": { "door_id": 54, "service_name": "/open_door" } }
        }
      },
      "geometry": { "type": "LineString", "coordinates": [[1.0, 2.0], [5.0, 2.0]] }
    },
    {
      "type": "Feature",
      "properties": { "id": 11, "startid": 2, "endid": 1 },
      "geometry": { "type": "LineString", "coordinates": [[5.0, 2.0], [1.0, 2.0]] }
    },
    {
      "type": "Feature",
      "properties": { "id": 12, "startid": 2, "endid": 3, "cost": 6.0, "overridable": false },
      "geometry": { "type": "LineString", "coordinates": [[5.0, 2.0], [5.0, 8.0]] }
    },
    {
      "type": "Feature",
      "properties": { "id": 20, "zone_type": "keepout" },
      "geometry": { "type": "Polygon", "coordinates": [[[8.0, 8.0], [9.0, 8.0], [9.0, 9.0], [8.0, 9.0], [8.0, 8.0]]] }
    },
    {
      "type": "Feature",
      "properties": {
        "id": 21,
        "zone_type": "slow_down",
        "speed_limit": { "percentage": true, "value": 30 },
        "metadata": { "shape": "circle", "center": [3.0, 5.0], "radius": 1.5 }
      },
      "geometry": {
        "type": "Polygon",
        "coordinates": [[[4.5, 5.0], [4.39, 5.29], [4.06, 5.56], [3.6, 5.77], [3.0, 5.93], "...", [4.39, 4.71], [4.5, 5.0]]]
      }
    }
  ]
}
```

说明：

- 节点 1↔2 为双向通行（id 10 / 11 两条边），节点 2→3 为单向
- id 21 为圆形缓行区多边形化结果（顶点省略示意，实际 32 顶点闭合），
  原始圆参数在 metadata 中
- 上例可被 `nav2_route::GeoJsonGraphFileLoader` 直接加载（Polygon 区域与
  顶层扩展字段被忽略）

## 历史变更

- **2026-12-29**：出入点新增 `metadata.direction`（使用方向 `in` / `out` / `both`，
  缺省 `both`）与 `metadata.entry_yaw` / `metadata.exit_yaw`（入 / 出方向：驶入本图时的
  车头朝向、驶离本图时在出入点的到达朝向；与 `metadata.yaw` 同值，出入点
  未配置的出方向取入方向 + 180°）。`metadata.yaw` 不变，出入点上只是遗留字段，旧代码照读；
  新版代码以 `entry_yaw` / `exit_yaw` 为准。只带 `yaw` 的存量文件不用改写，保存后即带上
  入 / 出方向。平台实现（字段写入与补齐），设备实现（驶离侧到达朝向改读连接端的
  出方向，见 map.md「map_links 语义」）
- **2026-08**：路网由 ROS2 `set_route_graph` service 下发（CDR 消息，
  fire-and-forget）改为地图版本配套文件分发，ROS2 接口废弃；
  文件格式由自定义 JSON 重构为 GeoJSON（schema_version 保持 1，
  格式尚未与设备对接，无兼容包袱），兼容 nav2_route `GeoJsonGraphFileLoader`

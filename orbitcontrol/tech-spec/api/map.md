# 导航相关

## 地图

地图文件流转采用「MQTT 协商 + presigned URL + HTTP 传输」模式，分上行与下行：

- **上传（upload）**：建图设备在平台保存地图后，将建图产物（pgm/pcd/datum/info 等）
  直传对象存储；png 预览图在建图期间已通过 ROS2 topic 上报，不在本流程内
- **同步（sync）**：平台向设备投递站点地图版本清单（不含文件），设备比对本地版本
- **下载（download）**：设备对滞后的地图发起下载请求，平台返回各文件的 presigned URL，
  设备通过 HTTP 拉取地图文件（**下载是唯一的文件分发路径**）

版本语义：版本号为 **map bundle 修订号**——任何配套文件变更（重新建图、
云端编辑 png、编辑/删除路网 route_graph）都会使版本号 +1；未变化的文件新版本
直接复用，不重复上传（存储去重），设备按 md5 比对跳过下载（下载去重）。
route_graph 的格式与编辑 API 见 [route.md](./route.md)。

云端编辑 png 经 `PUT /v1/maps/{id}/image` 保存（请求体为 png 二进制，宽高须与
地图元数据一致）：仅替换预览图（pgm 等未变文件平移引用），版本 +1 后设备按
md5 差异重下 png。

**地图状态门控**（平台 `maps.map_status`，显式状态机）：`save_map` / `reupload_map`
命令后地图进入 `awaiting_upload`（等待设备上传），**仅此状态平台受理 upload/req**
（其余状态不发放上传地址——设备不能任由主动上传）；upload/done 全部成功后置
`ready`（可进同步清单）。云端图片编辑为后台任务：进行中 `processing`、失败
`failed`，两者版本均为最后成功版，仍在清单中正常下发。

```mermaid
sequenceDiagram
    participant U as 用户(Web)
    participant C as 云平台
    participant D as 建图设备
    participant O as 同站点设备

    Note over U,D: 建图保存与文件上传
    U->>C: POST /devices/{id}/save_map
    C->>D: ROS2 /save_map {map_id}
    D->>D: 落盘建图产物（pgm/pcd/datum 等）
    D->>C: device/{sn}/map/upload/req {map_id, files}
    C->>D: device/{sn}/map/upload/resp {version, upload_urls}
    D->>C: HTTP PUT（presigned URL，直传对象存储）
    D->>C: device/{sn}/map/upload/done {results}
    C->>C: 校验文件并登记（HEAD 对象存储），生成 yaml

    Note over C,O: 分发触发方式一：手动同步（广播）
    U->>C: POST /maps/sync {site_id, force_update}
    C->>O: site/{site_id}/map/sync（版本清单）

    Note over C,O: 分发触发方式二：设备主动查询（单播）
    O->>C: device/{sn}/map/sync/req
    C->>O: device/{sn}/map/sync/resp（同一份清单，相同 msg_id）

    Note over C,O: 统一下载流程
    O->>O: 比对本地版本，筛选滞后的 map_id
    O->>C: device/{sn}/map/download/req {map_id, version?}
    C->>O: device/{sn}/map/download/resp {files: [{file_type, url}]}
    O->>C: HTTP GET（presigned URL，全部文件下载到同一目录）
```

### 地图上传请求

设备收到 `/save_map` 或 `reupload_map` 命令并完成本地产物落盘后，声明待上传的
文件类型与文件名，请求上传地址。设备无需知晓平台侧版本号，由平台在响应中告知。

**门控**：仅地图处于 `awaiting_upload` 状态时受理（见开头「地图状态门控」）；
其余状态平台不响应（设备按超时重试，地图进入等待状态后自然恢复）。

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/map/upload/req`
- **接口方向**: 设备 -> 平台
- **请求参数**

  ```json
  {
    "msg_id": "uuid-300",
    "timestamp": 1757403776000,
    "serial_number": "RDU2511TR500A0832",
    "data": {
      "map_id": "uuid-map-id",
      "files": [
        { "file_type": "pgm", "filename": "map.pgm" },
        { "file_type": "pcd", "filename": "scan.pcd.gz" },
        { "file_type": "datum" }
      ]
    }
  }
  ```

  - `files`：待上传的文件类型与文件名清单
    - `file_type`：文件类型，见文末「地图文件说明」
    - `filename`：设备本地文件名（可选）。提供则使用设备文件名，缺省则由平台生成 `{version_id}.{ext}`
  - 设备按自身能力声明：无点云定位能力的设备可不声明 `pcd`；
    仅 `align_wgs84=true` 建图产生 `datum`；`info` 为设备端特有文件，按需声明；
    `route_graph` 由平台编辑，不在声明范围内

### 地图上传响应

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/map/upload/resp`
- **接口方向**: 平台 -> 设备（单播）
- **响应参数**

  ```json
  {
    "msg_id": "uuid-300",
    "timestamp": 1757403776000,
    "serial_number": "RDU2511TR500A0832",
    "data": {
      "map_id": "uuid-map-id",
      "version": 3,
      "files": [
        {
          "file_type": "pgm",
          "filename": "map.pgm",
          "upload_url": "http://minio/.../map.pgm?X-Amz-Signature=..."
        },
        {
          "file_type": "pcd",
          "filename": "scan.pcd.gz",
          "upload_url": "http://minio/.../scan.pcd.gz?X-Amz-Signature=..."
        },
        {
          "file_type": "datum",
          "filename": "xxx.datum.yaml",
          "upload_url": "http://minio/.../xxx.datum.yaml?X-Amz-Signature=..."
        }
      ],
      "expire_at": 1757407376
    }
  }
  ```

设备须在 `expire_at` 前对每个文件执行 HTTP PUT 上传（请求体为文件原始字节，
pcd 为 gzip 压缩后字节）。上传失败或 URL 过期的文件，重新发起 upload/req 获取新地址。

### 地图上传完成通知

全部文件上传结束后（含部分失败），设备通知平台收尾校验。

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/map/upload/done`
- **接口方向**: 设备 -> 平台
- **请求参数**

  ```json
  {
    "msg_id": "uuid-301",
    "timestamp": 1757403776000,
    "serial_number": "RDU2511TR500A0832",
    "data": {
      "map_id": "uuid-map-id",
      "version": 3,
      "results": [
        { "file_type": "pgm", "filename": "map.pgm", "success": true },
        {
          "file_type": "pcd",
          "filename": "scan.pcd.gz",
          "success": false,
          "message": "连接中断，稍后重试"
        }
      ]
    }
  }
  ```

平台逐文件校验（HEAD 对象存储确认文件就绪），以实际 size/ETag 登记文件清单，
并反写版本元数据（yaml 解析 → metadata，png IHDR → 宽高）。全部上传成功后
地图状态置 `ready`（恢复进同步清单）；存在失败或缺失文件时状态保持
`awaiting_upload`（平台侧告警），设备重传完成后再次发送本通知
（done 始终为全量结果）。

站点同步不在本流程触发：由管理端调用 `POST /maps/sync` 手动广播
（见「地图同步广播」）。

### 地图重传

运维修复入口（区别于建图保存 `save_map`）：要求持有该地图的设备将本地文件
重新上传平台。适用场景：`save_map` 后设备未完成上传（地图滞留
`awaiting_upload`）、平台侧文件缺失等。

- **触发方式**: 管理端 `POST /v1/devices/{id}/reupload_map`，请求体 `{ "map_id": "uuid" }`
- **协议类型**: MQTT（统一命令通道，与 `save_map` 的 ROS2 路径不同）
- **接口地址**: `device/:serial_number/command`（`data.type = reupload_map`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**
  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "DEVICE-001",
    "data": {
      "type": "reupload_map",
      "map_id": "uuid-map-id"
    }
  }
  ```

- **回执**: `device/:serial_number/command_ack`（`msg_id` 回显，格式见
  [MQTT 协议规范](./mqtt_convention.md)的 command_ack 章节）

  | result        | 设备侧场景                          |
  | ------------- | ----------------------------------- |
  | accepted      | 本地存在该地图，开始上传流程        |
  | denied        | 参数不合法（map_id 缺失等）        |
  | unsupported   | 固件不支持重传                      |
  | temp_rejected | 设备忙（正在建图/上传中），稍后可重试 |
  | failed        | 本地不存在该地图或读取失败（message 携带原因） |

- **流程说明**

  1. 平台先将地图置 `awaiting_upload`：此前为 `ready/failed` 时 bump 占位新版本
     （旧版本文件平移引用，设备重传的文件覆盖同类型记录，route_graph 等设备
     不持有的类型保持引用），随后下发命令
  2. 设备受理后按「地图上传请求」流程声明本地实有文件并上传，upload/done
     全部成功后平台置 `ready`，地图恢复进同步清单（版本号已 +1，设备按
     差异重新对齐）
  3. **未受理自动回滚**：命令未受理（回执 denied/failed/超时）时平台回滚占位
     版本——上一版本元数据拷入当前版本、状态恢复 `ready`，地图不留滞留
     `awaiting_upload`（版本号不回退，文件 md5 全同，设备无感知）
  4. 幂等重入：地图已在 `awaiting_upload` 时平台仅重发命令（不重复 bump 版本）；
     云端图片编辑进行中（`processing`）时拒绝重传

> **滞留恢复**：`save_map` 后设备一直未完成上传时，地图停留在
> `awaiting_upload`（前端徽标可见，不进同步清单）——恢复入口即本接口：
> 待设备上线后重传；设备本地也无该地图文件时删除地图重建。

### 地图同步广播

- **协议类型**: MQTT
- **接口地址**: `site/:site_id/map/sync`
- **接口方向**: 平台 -> 设备（站点广播）
- **触发方式**: 管理端调用 `POST /maps/sync`（站点级，一次覆盖该站点全部地图）
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "data": {
      // 站点内所有可下发地图的当前版本清单
      // （不含 awaiting_upload 的地图：save_map/reupload_map 后设备上传未完成，
      // 占位版本暂不下发，upload/done 全部成功后自动回归清单；
      // 云端图片编辑 processing/failed 以最后成功版本留在清单正常下发）
      // 设备本地无此 map_id、或版本号不一致，都需要下载更新
      // kind：地图种类（map=本地栅格图 / wgs84=世界地图区域），
      // 设备按种类走不同处理逻辑（wgs84 图无 pgm/png 等栅格文件，仅携带 map_info.json）
      "versions": [
        { "map_id": "uuid-map-id-1", "version": 3, "kind": "map" },
        { "map_id": "uuid-map-id-2", "version": 1, "kind": "wgs84" }
      ],
      // ← 新增 2026-11-24（跨图导航）：站点图间连接（map_links）全量快照，语义见下文
      "map_links": {
        // ← 变更 2026-12-30（版本锚）：updated_at 换成 etag（links 内容的 SHA-256 前 16 字节），
        // 与本地缓存不等即整节全量替换
        // 平台实现（按内容计算），设备实现（比对字段改名）
        "etag": "0lgOl8bbF-sIRRsrYlox9w",
        "links": [
          {
            "id": "uuid-link-1",
            "map_a": "uuid-map-id-1", // 连接端点 A（通行方向见 direction）
            "map_b": "uuid-map-id-2",
            // ← 新增 2026-12-10（方向）：通行方向，相对 map_a/map_b 端点
            // bidirectional = 双向 / a_to_b = 仅 map_a→map_b / b_to_a = 仅 map_b→map_a
            // 平台实现（字段下发），设备实现（规划按方向过滤）
            "direction": "bidirectional",
            // ← 新增 2026-11-25（D12 双存）：出入点路网节点 id（node_a 随 map_a 端）；
            // 设备可忽略，保留供将来可达性校验
            "node_a": 7,
            "node_b": 3,
            // ← 变更 2026-12-30（出入点方向）：pose_x 即该端的出入点节点，
            // 在 { x, y, yaw } 上增加 entry_yaw / exit_yaw（入 / 出方向）、direction（该出入点的
            // 使用方向 in / out / both）、name（节点名称，可缺省）
            // yaw = 出入点上的遗留字段，保留给旧代码；新版代码以 entry_yaw / exit_yaw 为准
            // entry_yaw = 入方向（驶入图 x 时的车头朝向，切图后 init_pose 用），仅 in / both 端携带
            // exit_yaw = 出方向（驶离图 x 时在出入点的到达朝向），仅 out / both 端携带，
            //   出入点未单独配置出方向时不带（缺省 = 入方向 + 180°）
            // 平台实现（字段下发），设备实现（驶离侧到达朝向改读 exit_yaw，缺省取入方向 + 180°）
            "pose_a": { "x": 12.5, "y": -3.0, "yaw": 3.14, "entry_yaw": 3.14, "direction": "both", "name": "1 号梯" }, // portal 在 map_a 局部坐标
            "pose_b": { "x": -40.2, "y": 8.8, "yaw": 0.0, "entry_yaw": 0.0, "exit_yaw": 3.14, "direction": "both" }, // portal 在 map_b 局部坐标
            "enabled": true // false = 不参与规划
          }
        ]
      },
      // 默认 false
      // true 表示强制全量重新下载：忽略本地 md5 比对，拉取版本全部文件并覆盖本地
      // （用于本地文件损坏、md5 列表失常等异常修复，不含任何任务调度语义）
      "force_update": false
    }
  }
  ```

### 地图同步查询（设备主动对齐）

设备可在任意时机（建议上线/重连后）主动查询所属站点的地图版本清单，
不依赖可能错过的广播。

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/map/sync/req`
- **接口方向**: 设备 -> 平台
- **请求参数**: 无 data

  ```json
  {
    "msg_id": "uuid-100",
    "timestamp": 1757403776000,
    "serial_number": "RDU2511TR500A0832"
  }
  ```

### 地图同步查询响应

响应投递到设备自身 topic，payload 结构与广播**完全一致**。

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/map/sync/resp`
- **接口方向**: 平台 -> 设备（单播）
- **响应参数**: 同「地图同步广播」，其中 `force_update` 恒为 `false`

**广播与查询响应的区分**（同一 payload 结构，两个来源）：

| 维度         | 广播                      | 查询响应                          |
| ------------ | ------------------------- | --------------------------------- |
| 到达 topic   | `site/{site_id}/map/sync` | `device/{sn}/map/sync/resp`       |
| msg_id       | 新消息 ID                 | 复用设备请求的 msg_id，可精确配对 |
| force_update | 可能为 true               | 恒为 false                        |

设备应按到达 topic 分流行为：广播且 `force_update=true` 时忽略本地 md5 比对，
全量重新下载该设备相关的地图文件并覆盖本地；查询响应用于静默对齐，
`force_update` 恒为 false，按常规「版本比对 + 差异下载」处理。

**map_links 语义**：

- portal 即路网节点 class=`portal`（出入点，见 route.md）；成对出现于两张图的局部
  坐标系（`pose_a`/`pose_b`）。`pose_x` 是该端出入点节点的副本，供设备直接
  检索、不必解析路网文件：创建连接时取一次，之后平台每次保存路网都把它同步为
  节点当前值（位置、入 / 出方向、使用方向、名称全部跟随）。节点删除时平台级联
  删除该连接并重播清单；`enabled=false` 的连接不参与跨图规划
- `direction` 为通行方向（相对 `map_a`/`map_b` 端点）：`bidirectional` 双向 /
  `a_to_b` 仅 map_a→map_b / `b_to_a` 仅 map_b→map_a；跨图规划按有向边检索，
  单向连接的反向视为无连接。通行方向须与两端出入点的使用方向（route.md
  `metadata.direction`）匹配：驶离端为 `out` / `both`、驶入端为 `in` / `both`
  （双向连接两端均须为 `both`）——设备侧无需校验，平台保证
- 连接拓扑约束：**一个出入点对每张对侧图至多一条连接**（同一物理通道在对侧图
  唯一成像）；单节点可连多张图（多层电梯同门连多层），同一对图可有多条连接
  （不同物理门各自配对）——设备侧无需校验，平台保证
- `pose_x` 与路网文件里的出入点节点是同一组字段：`x` / `y` 为节点坐标，
  `direction` 为该出入点的使用方向（`in` / `out` / `both`，与连接的通行方向
  `direction` 是两个字段、含义不同），`name` 为节点名称（可缺省）。朝向方面：
  `yaw` 是出入点上的遗留字段，取值同路网文件，保留给旧代码；**新版代码以
  `entry_yaw` / `exit_yaw` 为准**，按该端出入点的使用方向携带：入点端只有
  `entry_yaw`、出点端只有 `exit_yaw`、出入点端必有 `entry_yaw`，`exit_yaw` 仅在
  单独配置了出方向时携带（未配置 = 入方向 + 180°，与路网文件一致，平台不展开）
  - **驶入图 x**：切图后 init_pose 取 `pose_x` 的 `x` / `y` / `entry_yaw`（驶入时的车头朝向）
  - **驶离图 x**：导航到出入点的到达朝向取 `pose_x.exit_yaw`；出入点端未带
    `exit_yaw` 时取 `entry_yaw + 180°`
  标定口径：每个出入点标定一次，入 / 出入点取驶入本图当口的位姿，出点取驶离
  朝向；入方向不得由驶离朝向反推（反置约 180°，属 scan-match 发散高危种子）
- `etag` 为版本锚：`links` 序列化（JSON）后的 SHA-256 取前 16 字节（URL-safe base64，
  无填充），由内容决定——连接增删改、保存路网同步连接端后都会变，设备不需要解析它；
  与本地缓存**不等**即**整节全量替换**（快照式，无增量）；与 `versions` 的比对
  **互相独立**——map_links 变化不触发地图文件下载，地图版本变化不影响 map_links
- 平台增删改连接后重播本清单；设备错过广播时经「地图同步查询」对齐自愈
- 跨多图（A→B→C）的链路检索在设备侧全量快照上进行

**地图版本语义约定**：版本升级为编辑语义（路网变更、地图细节编辑），
**不改变 origin 与 resolution**，图局部坐标跨版本稳定；**重新扫图 = 新地图**
（新 map_id，不走版本升级）。引用图局部坐标的数据（任务航点、map_links portal、
区域监视先验）因此无需版本钉扎，携带 `map_version` 仅作新鲜度校验。

### 地图删除

管理端调用 `DELETE /api/v1/maps/{id}` 删除地图（软删除）后，平台自动向站点广播
最新版本清单（`site/{site_id}/map/sync`，`force_update=false`），被删地图不再
出现在清单中；引用该图的 map_links 连接由平台级联清理，`links` 中同步消失。
设备按文末「清单外地图处理」策略清理本地副本；错过广播的设备
在下次主动查询清单时亦可对齐。

### 地图下载请求

设备比对清单后，对每个滞后的 map_id 分别发起下载请求。

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/map/download/req`
- **接口方向**: 设备 -> 平台
- **请求参数**

  ```json
  {
    "msg_id": "uuid-200",
    "timestamp": 1757403776000,
    "serial_number": "RDU2511TR500A0832",
    "data": {
      "map_id": "uuid-map-id",
      "version": 3 // 可选，缺省表示下载当前最新版本
    }
  }
  ```

### 地图下载响应

- **协议类型**: MQTT
- **接口地址**: `device/:serial_number/map/download/resp`
- **接口方向**: 平台 -> 设备
- **响应参数**

  ```json
  {
    "msg_id": "uuid-200", // 复用请求的 msg_id
    "timestamp": 1757403776000,
    "serial_number": "RDU2511TR500A0832",
    "data": {
      "map_id": "uuid-map-id",
      "version": 3, // 实际准备的版本（req 缺省时为当前最新版本）
      "files": [
        {
          "file_type": "yaml",
          "filename": "map.yaml",
          "url": "http://minio/...?X-Amz-Signature=...",
          "size": 128,
          "md5": "d41d8cd9..."
        },
        {
          "file_type": "pgm",
          "filename": "map.pgm",
          "url": "http://minio/...",
          "size": 1048576,
          "md5": "..."
        },
        {
          "file_type": "png",
          "filename": "map.png",
          "url": "http://minio/...",
          "size": 102400,
          "md5": "..."
        },
        {
          "file_type": "pcd",
          "filename": "scan.pcd.gz",
          "url": "http://minio/...",
          "size": 52428800,
          "md5": "..."
        },
        {
          "file_type": "datum",
          "filename": "map.datum.yaml",
          "url": "http://minio/...",
          "size": 96,
          "md5": "..."
        },
        {
          "file_type": "info",
          "filename": "map_info.json",
          "url": "http://minio/...",
          "size": 512,
          "md5": "..."
        },
        {
          "file_type": "route_graph",
          "filename": "route_graph.geojson",
          "url": "http://minio/...",
          "size": 8192,
          "md5": "..."
        }
      ],
      "expire_at": 1757407376 // URL 过期时间，Unix 时间戳（秒）
    }
  }
  ```

`files` 按该版本**实际已就绪**的文件返回。地图保存后设备文件异步补齐
（见「地图上传」），下载设备发现必需文件缺失时，应延迟后重新发起
download/req（建议指数退避）。

### 地图文件说明

设备需在 `expire_at` 前通过 HTTP GET 下载 files 列表中的**全部文件**并保存到**同一目录**：

| 文件                             | file_type     | 来源                                       | 用意                                                                                           | 必需性              |
| -------------------------------- | ------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------- | ------------------- |
| `{filename}.pgm`                 | `pgm`         | 设备上传                                   | ROS map_server 栅格地图；地图编辑的源文件                                                      | 必需                |
| `{filename}.yaml`                | `yaml`        | 设备上传                                   | ROS map_server 标准元数据文件，与 pgm 同 basename                                              | 必需                |
| `{filename}.png`                 | `png`         | 平台保存（建图期间设备经 ROS2 topic 上报） | Web 展示预览                                                                                   | 必需                |
| `{filename}.pcd.gz`               | `pcd`         | 设备上传                                   | 三维点云（gzip 压缩），设备端定位；下载后解压为 `{filename}.pcd`                                | 视设备能力          |
| `{filename}.datum.yaml`          | `datum`       | 设备上传                                   | WGS84 与 local map 原点的对应关系，格式见 [navigation.md](../ros_msgs/navigation.md#datum-yaml) | 仅 align_wgs84 建图 |
| `{filename}.map_info.json`       | `info`        | 设备上传 / 平台生成（wgs84 区域图）        | 地图补充信息；本地地图内容由设备自定义，wgs84 区域图由平台生成（见下文示例），随版本透传给同站点其他设备 | 视设备能力          |
| `route_graph.geojson`            | `route_graph` | 云端编辑                                   | 路网（节点/边/区域），格式见 [route.md](./route.md)                                            | 可选                |

**文件命名**：
- 文件名由设备上传时决定，响应中 `files[].filename` 即实际存储/下载使用的文件名
- 若设备未提供 `filename`，平台生成固定格式：`{version_id}.{ext}`（如 `01234567-89ab-cdef-0123-456789abcdef.pgm`）
- `route_graph` 特殊处理：文件名固定为 `route_graph.geojson`
- 平台生成的 `info`（wgs84 区域图）文件名固定为 `map_info.json`

**存储路径**：`tenants/{tenant_id}/maps/{version_id}/{filename}`
- 不同版本通过 `{version_id}` 子目录隔离，避免文件覆盖

yaml 内容示例（阈值参数为 ROS 标准默认值）：

```yaml
image: map.pgm  # 相对路径，yaml 与地图文件须放同一目录（文件名与上传的 pgm 一致）
resolution: 0.05
origin: [-10.5, 3.25, 1.5708]
negate: 0
occupied_thresh: 0.65
free_thresh: 0.196
mode: trinary
```

设备上传 yaml 时，`image` 字段必须与同版本上传的 pgm/png 文件名一致。

datum.yaml 的格式定义与示例见 [navigation.md](../ros_msgs/navigation.md#datum-yaml)，
仅 `align_wgs84=true` 建图的地图包含此文件。

map_info.json 的来源按地图种类区分：本地栅格图（kind=map）由设备生成上传，
内容由设备自定义，平台不解析、随版本透传；wgs84 区域图由平台在创建站点时
生成，站点坐标变化时 bump 版本刷新。平台生成的内容示例：

```json
{"x": 0.0, "y": 0.0, "id": "2026-08-17-09-39-58", "yaw": 0.0, "area": 0.0, "name": "0198c7d2-3abf-7cc3-9d2e-5f6a7b8c9d0e", "time": "2026-08-17 09:39:58", "type": "wgs84", "range": "0", "width": 100000, "height": 100000, "latitude": "23.150054569", "sub_type": null, "longitude": "113.0191812281667", "resolution": 0.05}
```

- `id` / `time`：版本创建时间（格式分别为 `YYYY-MM-DD-HH-MM-SS` / `YYYY-MM-DD HH:MM:SS`）
- `name`：地图 ID（maps 表 id）
- `type`：固定 `wgs84`
- `latitude` / `longitude`：站点坐标（区域中心），字符串形式
- `resolution`：固定 `0.05`（米/像素）
- `width` / `height`：区域像素数（bbox 跨度折算米数 / 分辨率，如 5000m / 0.05 = 100000）
- 其余本地栅格相关字段（`x` / `y` / `yaw` / `area` / `range` / `sub_type`）：置初始值

**文件校验**：响应中携带各文件的 `size` 与 `md5`（hex）。设备先与本地文件比对 md5，
一致的文件跳过下载（如路网编辑后仅需重下 geojson 文件，未变化的 pcd 可跳过）；
下载完成后再用 md5 校验内容完整性。同一 (map_id, version) 的文件内容不变、md5 稳定
（任何文件变更都会产生新版本号）。

**清单外地图处理**：设备本地存在、但同步清单中不包含的地图（如云端已删除），
由设备端策略处理（建议清理）。注意：清理不得波及设备自身建图/上传中的地图
（save_map / reupload_map 已告知 map_id，属正常的 `awaiting_upload` 状态，
上传完成后会重新进清单）。

## 单点导航

### goto

业务语义的单点导航命令，统一命令通道的原生跨图入口。与 ROS 原生
`navigate_to_pose`（[ros_msgs/navigation.md](../ros_msgs/navigation.md)，本机 ROS2 通道、仅当前图）
分层：`goto` 携带目标地图，跨图展开由设备端完成。

- **协议类型**: MQTT（统一命令通道）
- **接口地址**: `device/:serial_number/command`（`data.type = goto`）
- **接口方向**: 平台 -> 设备
- **QoS**: 1
- **请求参数**

  ```json
  {
    "msg_id": "uuid-789",
    "timestamp": 1757403776000, // Unix 时间戳（毫秒）
    "serial_number": "sn-191",
    "data": {
      "type": "goto",
      "map_id": "uuid-map-2", // ← 新增 2026-11-24（跨图导航）：目标图；省略 = 当前图（同图直达）
      "map_version": 3, // ← 新增 2026-11-24：新鲜度校验，与设备本地已装版本不一致回执 rejected
      "x": 12.5, // 目标位置，map 系局部坐标（米）
      "y": -8.3,
      "z": 15.0, // ← 新增 2026-11-25：可选高度（米，相对地图原点/起飞点），无人机预留；地面机器人忽略
      "yaw": 1.57, // 航向角（弧度），0 = 正东（x 正方向），逆时针为正
      "speed": 0.8 // 可选，行进速度（米/秒）
    }
  }
  ```

- **回执**: `device/:serial_number/command_ack`（`type = goto`）——受理语义：
  过渡序列已构建并启动；执行进度经位姿上报（map_pose 携带图归属）与切图事件跟踪，
  终态不进回执

- **跨图执行**（`map_id` ≠ 设备当前图）：设备按同步清单 `map_links` 自动展开
  过渡序列——行驶至当前图 portal → 切换地图 → portal 固定位姿重定位 →
  行驶至目标点；多图链路（A→B→C）在全量连接快照上检索、逐对展开

- **回执 rejected 的失败面**：目标图未安装（设备本地无此图）；`map_version`
  与本地已装版本不一致；无可用连接（enabled 的 map_links 缺失、方向不可达
  或 portal 不可达）

::: tip 变更 2026-11-24（跨图导航）
新增命令，设备端实现（过渡序列展开）、平台透传目标图。goto 与任务航点共用
同一套跨图展开（相邻航点跨图行为见 [mission.md](./mission.md#任务下发)），
map_links 随[地图同步广播](#地图同步广播) 分发。
:::

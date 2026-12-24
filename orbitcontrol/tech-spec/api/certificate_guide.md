# 设备证书接入指引

设备与平台之间的 Zenoh 连接使用双向 TLS，每台设备持有一张自己的证书，私钥只在设备上。接口字段见[设备证书相关](./certificate.md)，本文说明设备在整个生命周期里怎么用这两个接口：首次登记、续期、换环境，以及出错时怎么处理。平台侧已上线，设备端待实现。

## 与旧方式的区别

| | 旧方式 | 现在 |
| --- | --- | --- |
| 私钥 | 随证书文件由平台方提供 | 设备自己生成，不离开设备 |
| 取得证书 | 人工签发后把文件拷到设备 | 设备凭一次性令牌向平台登记 |
| 有效期 | 3 年 | 90 天 |
| 到期 | 人工更换 | 设备自行续期 |
| CA | 各环境共用一套 | 每个环境一套 |

设备要做的只有两件事：没有可用证书时登记，证书临近到期时续期。平台不通过 MQTT 下发任何与证书有关的消息，也不要求设备上报安装结果。

## 流程

首次登记：

```mermaid
sequenceDiagram
    participant U as 平台用户
    participant P as 云平台
    participant D as 设备
    participant Z as Zenoh 路由

    U->>P: 设备详情页生成登记令牌
    U->>D: 转交令牌（24 小时有效，只能用一次）
    D->>D: 生成私钥与证书请求
    D->>P: POST /api/v1/certificates/enroll
    P-->>D: 设备证书与 CA 链
    D->>D: 校验、安装，重启 Zenoh 进程
    D->>Z: 双向 TLS 连接
```

续期：

```mermaid
sequenceDiagram
    participant D as 设备
    participant P as 云平台

    Note over D: 证书临近到期
    D->>D: 生成新的私钥与证书请求
    D->>D: 用当前私钥给证书请求签名
    D->>P: POST /api/v1/certificates/renew
    P-->>D: 新的设备证书与 CA 链
    D->>D: 校验、安装，重启 Zenoh 进程
```

## 设备端要做的事

### 首次登记

前提：

- 设备已在平台建档，设备上配置的序列号与平台一致。证书请求（CSR）里的 CN（证书的名称）必须是这个序列号，否则平台返回 400
- 平台用户在设备详情页的「Zenoh 证书」卡片点「首次接入」，生成登记令牌并转交到设备。令牌 24 小时有效、只能使用一次；为同一台设备再次生成时，此前未使用的令牌作废
- 设备能通过平台域名访问 HTTPS，并按域名校验平台的 TLS 证书

步骤：

1. 生成本机私钥（EC P-256）和证书请求（PKCS#10、PEM 编码）。证书请求的签名算法须为 ecdsa-with-SHA256，CN 为设备序列号。证书请求里的 SAN（证书的备用名称）不起作用，平台会按序列号写入
2. 调用[首次登记](./certificate.md#首次登记)接口
3. 校验响应：
   - 设备证书的 CN 和 SAN 是本机序列号
   - 证书里的公钥与本机私钥配对
   - 证书能用返回的 CA 链验证通过
   - 证书的 SHA-256 指纹与响应的 `fingerprint_sha256` 一致
4. 安装证书，重启 Zenoh 进程

### 证书文件与 Zenoh 配置的对应

| Zenoh 的 TLS 配置项 | 内容 | 来自 |
| --- | --- | --- |
| `root_ca_certificate` | `ca_chain_pem`：根证书与中间证书，用来校验路由 | 登记响应 |
| `connect_certificate` | `certificate_pem`：设备证书与中间证书 | 登记响应 |
| `connect_private_key` | 设备自己生成的私钥 | 本机 |

Zenoh 进程在启动时读取证书文件。运行中替换文件不影响已有连接，重启进程后才生效。

### 续期

续期的时机由设备决定。平台不发送续期通知，只在设备的最新证书剩余不足 10 天仍未续期时产生告警。

不要等到证书过期之后才续期：过期的证书只能续期一次，那一次的响应如果没有送达，就只能用令牌重新登记。

每次续期：

1. 生成新的私钥和证书请求，要求与登记相同
2. 用**当前证书对应的私钥**，对证书请求的 PEM 文本签名。被签名的是 `csr_pem` 字符串原样的 UTF-8 字节；签名是 DER 编码，再做 base64 编码
3. 调用[续期](./certificate.md#续期)接口，`current_certificate_pem` 只放设备证书本身
4. 校验并安装新证书，重启 Zenoh 进程

续期成功后，旧证书在到期前仍能连接 Zenoh，也仍可用来续期。新证书安装失败、回滚到旧证书的设备，可以再次续期。

::: warning 签名被拒绝（401）的两种常见原因
- 被签名的文本与发送的 `csr_pem` 不完全一致，例如签名时去掉了末尾的换行
- 签名不是 DER 编码（而是 64 字节的 `r||s` 原始格式），或者 base64 里带换行、丢了结尾的 `=`
:::

### 换环境与重新登记

- 每个平台环境有自己的 CA，证书和 CA 链不能跨环境使用。设备在每个环境各登记一次，切换环境时连同证书和 CA 链一起切换
- 以下情形要用令牌重新登记：换了环境、设备重置或私钥丢失、证书被吊销、续期返回 403。平台用户在设备详情页点「重新登记」生成令牌，之后的步骤与首次登记相同
- 旧方式签发的证书，由平台运维补录进台账之后可以直接续期，不需要令牌。接入新流程时先续期一次，私钥就换成了设备自己生成的。不在台账里的，按重新登记处理

### 由设备端决定的部分

证书与私钥的存放位置和权限、续期的触发时机与失败重试、替换文件和重启 Zenoh 进程的方式、安装失败时的回滚，都由设备端按自己的架构决定。

需要守住的只有两条：私钥不出设备，不写日志、不进版本库；装到设备上的，必须是平台刚刚签发的那张证书。

## 出错处理

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| 登记返回 400 | 证书请求无法解析，签名算法或公钥曲线不符合要求，或 CN 不是该设备的序列号 | 核对证书请求的生成参数。此时令牌没有被使用，改正后用同一个令牌重试 |
| 登记返回 401 | 令牌无效、已使用或已过期 | 请平台用户重新生成令牌 |
| 登记超时或返回 5xx | 令牌在签发之前就已被标记为使用，同一个令牌不能再试 | 重新生成令牌后再登记 |
| 续期返回 400 | 同登记返回 400 | 同登记返回 400 |
| 续期返回 401 | 签名与当前证书对不上，或当前证书不在平台台账里 | 核对签名用的私钥和被签名的文本。不在台账里的，用令牌重新登记 |
| 续期返回 403 | 当前证书已被吊销，或已过期且不是该设备最新的一张 | 用令牌重新登记 |
| 续期超时或返回 5xx | 平台可能已经签发成功，只是响应没有送达 | 用同样的材料重试。若当前证书在首次请求时已过期，重试会得到 403，改用令牌重新登记 |
| 装上证书后 Zenoh 连不上 | 证书、私钥、CA 链不配套，或不是本环境签发的 | 用响应里的指纹逐项核对，确认用的是本环境的证书 |

## 参考命令

下面用 OpenSSL、curl 和 jq 把登记和续期各走一遍，用于实现之前先验证材料和接口。设备端可以用任何等价的方式。把 `<平台域名>`、`<设备序列号>`、`<登记令牌>` 换成实际值。

首次登记与校验：

```sh
PLATFORM=https://<平台域名>
SN=<设备序列号>
TOKEN=<登记令牌>

# 私钥（EC P-256）与证书请求（CN 为设备序列号）
openssl ecparam -name prime256v1 -genkey -noout -out device.key
openssl req -new -key device.key -sha256 -subj "/CN=${SN}" -out device.csr

curl -sS -X POST "${PLATFORM}/api/v1/certificates/enroll" \
  -H 'Content-Type: application/json' \
  -d "$(jq -n --arg token "${TOKEN}" --rawfile csr device.csr '{token: $token, csr_pem: $csr}')" \
  -o enroll.json -w 'HTTP %{http_code}\n'

# 拆出证书文件
jq -r .certificate_pem enroll.json > device.crt    # 设备证书 + 中间证书
jq -r .ca_chain_pem enroll.json > ca-chain.crt      # 根证书 + 中间证书

# 校验：第一条输出 device.crt: OK，subject 里的 CN 是设备序列号；
# 后两对命令，每对的两条输出应一致
openssl verify -CAfile ca-chain.crt device.crt
openssl x509 -in device.crt -noout -subject
openssl x509 -in device.crt -noout -pubkey | openssl md5
openssl pkey -in device.key -pubout | openssl md5
jq -r .fingerprint_sha256 enroll.json
openssl x509 -in device.crt -noout -fingerprint -sha256 | sed 's/.*=//; s/://g' | tr 'A-F' 'a-f'
```

续期，接着上面的 shell 执行（沿用 `PLATFORM` 与 `SN`）。响应与登记相同，校验方法也相同，把其中的 `device.key` 换成 `device-new.key`：

```sh
# 新的私钥与证书请求
openssl ecparam -name prime256v1 -genkey -noout -out device-new.key
openssl req -new -key device-new.key -sha256 -subj "/CN=${SN}" -out device-new.csr

# 用当前私钥对证书请求的 PEM 文本签名（DER 编码），base64 后去掉换行
openssl dgst -sha256 -sign device.key -out renew.sig device-new.csr
SIGNATURE=$(base64 < renew.sig | tr -d '\n')

# 当前证书只取设备证书本身
openssl x509 -in device.crt -out device-current.crt

curl -sS -X POST "${PLATFORM}/api/v1/certificates/renew" \
  -H 'Content-Type: application/json' \
  -d "$(jq -n --rawfile csr device-new.csr --rawfile cert device-current.crt --arg signature "${SIGNATURE}" '{csr_pem: $csr, current_certificate_pem: $cert, signature: $signature}')" \
  -o renew.json -w 'HTTP %{http_code}\n'
```

请求失败时，输出文件里是平台的错误响应，`message` 字段可供排查。

## 联调清单

实现完成后，在测试环境按顺序验证：

1. 登记后 Zenoh 握手成功。设备详情页的「Zenoh 证书」显示「生效中」，指纹与设备上的一致
2. 续期后旧证书仍能连接；换上新证书并重启后也能连接。详情页里新证书「生效中」，旧的显示「已被替换」
3. 同一个令牌再次登记，返回 401
4. 在详情页吊销当前证书后续期，返回 403；重新登记后恢复
5. 切换到另一个环境，用该环境登记的证书连接成功

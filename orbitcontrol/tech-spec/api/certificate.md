# 设备证书相关 API

设备证书用于设备与平台之间的 TLS 双向认证，私钥只在设备上保存。证书由设备发起申请：设备生成私钥与 CSR，经 HTTPS 提交给平台，平台签发后返回证书与 CA 链。证书有效期 90 天，到期前由设备自行续期。

::: tip 新增 2026-12-16（设备证书）
新增 HTTPS 接口[首次登记](#首次登记)、[续期](#续期)。平台侧与设备端均待实现。
:::

## 通用约定

- **接口基址**: `https://<平台域名>`。平台的 TLS 证书由公共 CA 签发，设备按域名校验
- **首次登记的凭证**: 一次性令牌，在平台设备详情页生成，24 小时有效、只能使用一次
- **CSR**: PKCS#10 格式，PEM 编码；私钥算法 EC P-256；CSR 的 CN 必须为设备序列号
- **签发的证书**: CN 为设备序列号，SAN 为 `DNS:<设备序列号>`
- **签名**: ECDSA-SHA256，DER 编码后 base64 编码
- **指纹**: 证书 DER 内容的 SHA-256，小写十六进制，无分隔符
- **时间**: Unix 时间戳（毫秒）
- **错误响应**: 平台 REST 统一格式，见下

  ```json
  {
    "code": 401, // 与 HTTP 状态码一致
    "success": false,
    "message": "invalid enrollment token" // 英文说明，仅供排查
  }
  ```

## 首次登记

- **协议类型**: HTTPS
- **接口地址**: `POST /api/v1/certificates/enroll`
- **接口方向**: 设备 -> 平台
- **Content-Type**: `application/json`
- **请求参数**

  ```json
  {
    "token": "<一次性令牌>", // 取自平台设备详情页
    "csr_pem": "-----BEGIN CERTIFICATE REQUEST-----\n...\n-----END CERTIFICATE REQUEST-----\n" // 设备生成的 CSR
  }
  ```

- **成功响应**（HTTP 200）

  ```json
  {
    "certificate_pem": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n", // 设备证书与中间证书
    "ca_chain_pem": "-----BEGIN CERTIFICATE-----\n...\n", // 根证书与中间证书，用于校验对端
    "not_after": 1805720220000, // 设备证书的到期时间
    "fingerprint_sha256": "<设备证书的 SHA-256 指纹>"
  }
  ```

- **错误码**

  | HTTP 状态码 | 说明 |
  | ----------- | ---- |
  | 400 | CSR 无法解析，或 CN 不是该设备的序列号 |
  | 401 | 令牌无效、已使用或已过期。请求超时后重试也会得到此结果，需重新获取令牌 |

## 续期

- **协议类型**: HTTPS
- **接口地址**: `POST /api/v1/certificates/renew`
- **接口方向**: 设备 -> 平台
- **Content-Type**: `application/json`
- **请求参数**

  ```json
  {
    "csr_pem": "-----BEGIN CERTIFICATE REQUEST-----\n...\n-----END CERTIFICATE REQUEST-----\n", // 新私钥对应的 CSR
    "current_certificate_pem": "-----BEGIN CERTIFICATE-----\n...\n-----END CERTIFICATE-----\n", // 设备当前使用的证书，仅设备证书本身
    "signature": "<base64>" // 用当前证书对应的私钥，对 csr_pem 字符串的 UTF-8 字节做的签名
  }
  ```

- **成功响应**: 同[首次登记](#首次登记)
- **接口说明**
  - 当前证书须在平台台账里（旧方式手工签发的证书，由平台运维补录进台账），并满足：未被吊销，且仍在有效期内，或是该设备最新签发的一张证书
  - 证书过期后，只要它仍是最新签发的一张，就仍可续期
  - 续期成功后，旧证书在到期前仍可用于续期
- **错误码**

  | HTTP 状态码 | 说明 |
  | ----------- | ---- |
  | 400 | CSR 无法解析，或 CN 不是该设备的序列号 |
  | 401 | 签名无效，或当前证书不在平台台账里 |
  | 403 | 当前证书已被吊销，或已过期且不是最新签发的一张；需重新[首次登记](#首次登记) |

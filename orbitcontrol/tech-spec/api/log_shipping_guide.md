# 设备日志接入指引

设备把运行日志写到本地文件，由阿里云日志服务 SLS 的采集器 LoongCollector 上传到平台方的日志服务，供远程查看和定位问题。

## 分工

| 事项                                      | 设备端       | 平台侧   |
| ----------------------------------------- | ------------ | -------- |
| 按约定格式写日志文件                      | 做           | —        |
| 安装并运行采集器，写入标识                | 做           | —        |
| 在日志服务里建 Logstore、机器组和采集规则 | —            | 做       |
| 确认设备已连上、日志已到达                | 产生几条日志 | 确认结果 |

设备上不需要阿里云的访问密钥，平台方通过标识认领设备。

## 日志要求

- 每行一个 JSON 对象，字段平铺，不要嵌套。堆栈等带换行的内容放进一个字段里，不能跨行
- 一个组件的日志写在一个目录下，文件名用固定前缀，按大小或按天切分

必带字段：

| 字段        | 说明                                                                          |
| ----------- | ----------------------------------------------------------------------------- |
| `sn`        | 设备序列号，与设备在平台上建档的序列号一致；多台设备的日志汇入同一个 Logstore |
| `env`       | 连接的平台环境，如 `develop`、`demo`；设备切换环境后，按这个字段区分          |
| `timestamp` | 日志产生时间，ISO 8601 格式，带时区                                           |
| `level`     | `DEBUG`、`INFO`、`WARN`、`ERROR` 之一                                         |
| `message`   | 日志正文                                                                      |

其余字段按需添加，例如任务 ID、请求 ID。示例：

```json
{
  "sn": "RDU000000000001",
  "env": "develop",
  "timestamp": "2026-12-28T02:41:53.286897Z",
  "level": "INFO",
  "message": "Task started",
  "task_id": "t-001"
}
```

## 设备端要做的事

### 前提

- 系统在采集器支持范围内。x86-64：Debian 8 到 12、Ubuntu 14.04 到 24.04 等，glibc 2.6 及以上，CPU 支持 `sse4_2` 和 `avx`；ARM64：Debian 11.2 和 12.2、Ubuntu 20.04、22.04、24.04，CPU 为 ARMv8.2-A 及以上
- 出方向可以访问 80 和 443 端口，能解析日志服务的公网域名
- 已从平台方拿到主账号 ID 和自定义标识，见[需要平台配合的事](#需要平台配合的事)

### 安装采集器

```sh
mkdir -p /tmp/loongcollector-install && cd /tmp/loongcollector-install
curl -sL -o loongcollector.sh https://aliyun-observability-release-cn-hangzhou.oss-cn-hangzhou.aliyuncs.com/loongcollector/linux64/latest/loongcollector.sh
chmod +x loongcollector.sh
./loongcollector.sh install cn-hangzhou-internet

# 输出 active 表示采集器在运行
systemctl is-active loongcollectord
```

地域参数 `cn-hangzhou` 是平台方日志服务所在的地域（杭州），后缀 `-internet` 表示走公网。

### 写入标识

```sh
# 主账号 ID：标明日志发往哪个阿里云账号，文件名就是 ID，没有扩展名
mkdir -p /etc/ilogtail/users
touch /etc/ilogtail/users/<sls_aliuid>

# 自定义标识：平台方按它把设备归入机器组，内容以平台方给的为准
echo "<machine_group_id>" > /etc/ilogtail/user_defined_id
```

### 确认在采集

```sh
# 列出正在监听的日志目录
cat /etc/ilogtail/inotify_watcher_dirs
```

标识写对后，列表里会出现平台方配置的日志目录。此时让组件写几条新日志，由平台方在日志服务里确认收到。

## 需要平台配合的事

| 阶段   | 设备端提供                                          | 平台侧完成                                      |
| ------ | --------------------------------------------------- | ----------------------------------------------- |
| 接入前 | 设备的 CPU 架构和系统版本、组件名、日志目录和文件名 | 确认设备在支持范围内，确定采集哪些文件          |
| 安装前 | —                                                   | 给出主账号 ID 和自定义标识                      |
| 安装后 | 按约定产生几条日志                                  | 建好 Logstore、机器组和采集规则，确认日志已到达 |

一台设备可以只写一个自定义标识，平台方把同一个标识下的设备放进同一个机器组，后续新增设备不需要再改平台配置。

## 资源与流量

- 采集器是常驻进程，随系统启动，空闲时也占用内存。平台侧在 x86-64 服务器上实测约 45 MB，设备上的占用以实测为准
- 日志产生后持续上传，不是按需上传。上传前会压缩，压缩后的大小通常是原始大小的 10% 到 20%
- 流量随日志量增长，只把需要远程查看的日志写进被采集的文件

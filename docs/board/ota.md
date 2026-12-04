# OTA 接口与固件发布（小智 AI 后台）

本文讲两件事：

1. 设备是怎么通过 OTA 地址拿到“连哪个后台”和“要不要升级”的；
2. 在小智 AI 后台（`xiaozhi-esp32-server` 全模块）里，怎么上传并发布一版新固件。

> **先记住：本批设备的 USB 口只供电，不能串口烧录。** 所有固件升级都走这里说的 OTA 流程；`merged-binary.bin` 只用于售后维修或研发整片恢复，不要上传到 OTA。

---

## 1. 设备请求

设备每次开机（以及部分版本在运行中）会向配网页面里配置的 OTA 地址发 `POST` 请求。请求头包含：

| 请求头 | 含义 |
| --- | --- |
| `Device-Id` | 设备 MAC 地址 |
| `Client-Id` | 设备 UUID |
| `User-Agent` | `板型名/固件版本`，例如 `meijing-xinsi/2.0.4` |
| `Accept-Language` | 语言，例如 `zh-CN` |
| `Activation-Version` | 激活协议版本 |

请求体示例：

```json
{
  "application": {
    "version": "2.0.4",
    "name": "meijing-xinsi"
  },
  "board": {
    "type": "meijing-xinsi"
  },
  "mac_address": "<设备MAC>"
}
```

其中 `board.type` 很关键：后台就是用它来匹配固件类型的。本板固定为 `meijing-xinsi`。

---

## 2. 小智后台返回什么

全模块部署的 OTA 接口是：

```text
http://<服务器IP>:8002/xiaozhi/ota/
```

正常返回示例：

```json
{
  "server_time": {
    "timestamp": 1794281143292,
    "timezone_offset": 480
  },
  "firmware": {
    "version": "2.0.5",
    "url": "http://192.168.1.100:8002/xiaozhi/otaMag/download/8f3c..."
  },
  "websocket": {
    "url": "ws://192.168.1.100:8000/xiaozhi/v1/",
    "token": ""
  }
}
```

字段说明：

| 字段 | 是否必有 | 说明 |
| --- | --- | --- |
| `server_time.timestamp` | 否 | 毫秒时间戳，用于校准设备时间 |
| `server_time.timezone_offset` | 否 | 时区偏移，单位分钟 |
| `activation` | 否 | 设备未绑定时返回激活码信息 |
| `firmware.version` | 是 | 后台当前给该板型的最新版本 |
| `firmware.url` | 是 | 固件下载地址；没有更高版本时是一个无效占位地址 |
| `websocket.url` | 是 | 对话服务地址，`ws://` 或 `wss://` |
| `websocket.token` | 否 | 后台开启鉴权时返回，设备会放进 `Authorization: Bearer ...` |

> 小智后台的 OTA 响应里没有单独的 `firmware.force` 或 `websocket.version` 字段。设备是否使用 BinaryProtocol2，以设备自己的 `Protocol-Version: 2` 和 NVS 配置为准。

### 2.1 固件什么时候下发

后台按下面规则决定是否下发新固件：

1. 用设备上报的 `board.type`（`meijing-xinsi`）在固件表里查 **最近更新的一条** 记录；
2. 比较这条记录的版本号和设备当前版本；
3. 只有 **后台版本 > 设备版本** 时，才返回可下载的 `firmware.url`；
4. 否则返回设备当前版本 + 无效下载地址，设备不升级。

因此有两个容易踩的坑：

- **固件类型必须完全一致**：类型写成 `meijing-xinsi`，不能写成 `meijing-xinsi-2.0.5` 或 `ESP32-S3`；
- **同一类型只取最近更新的一条**：如果你后上传了一个旧版本，它会变成“最新记录”，设备反而收不到升级。发布前先确认列表里最新那条就是你要推的版本。

---

## 3. 在智控台实现 OTA（全模块）

### 3.1 准备新固件

1. 当前仓库版本是 `2.0.4`，下面以发布 `2.0.5` 为例。修改根目录 `CMakeLists.txt`：

   ```cmake
   set(PROJECT_VER "2.0.5")
   ```

   版本号必须是 `x.y.z` 且每段都是数字；每次发布都要比设备当前版本高。

2. 编译：

   ```bash
   idf.py set-target esp32s3
   idf.py build
   ```

3. 取 `build/xiaozhi.bin`。**只上传这个文件**，不要上传 `build/merged-binary.bin`。

### 3.2 上传到「固件管理」

1. 登录智控台：`http://<服务器IP>:8002`。
2. 顶部菜单进入 **「OTA 管理」→「固件管理」**。
3. 点 **「新增」**。
4. 按下表填写：

   | 字段 | 填什么 | 注意 |
   | --- | --- | --- |
   | 固件名称 | `meijing-xinsi-2.0.5` | 板子 + 版本号，方便识别 |
   | 固件类型 | `meijing-xinsi` | 必须和设备上报的 `board.type` 一致 |
   | 版本号 | `2.0.5` | 必须和 `PROJECT_VER` 一致，格式 `x.y.z` |
   | 固件文件 | `xiaozhi.bin` | 只能 `.bin`，不超过 100 MB |
   | 备注 | 例如“修复唤醒词中断” | 便于回滚和排查 |

5. 点保存。当前智控台没有单独的“发布”开关，**新增记录后即参与 OTA 匹配**。

> 如果「固件类型」下拉里没有 `meijing-xinsi`，用超级管理员进入智控台 **「字典管理」**，找到 `FIRMWARE_TYPE`，新增一项：
>
> - 字典标签：`meijing-xinsi`
> - 字典值：`meijing-xinsi`
>
> 字典值必须和固件上报的板型完全一致，大小写、连字符都不能改。

### 3.3 让设备检查更新

1. 确认设备的「自定义 OTA 地址」就是 `http://<服务器IP>:8002/xiaozhi/ota/`。
2. 设备断电重启。
3. 设备开机请求 OTA，后台返回更高的版本和下载地址。
4. 设备下载固件、校验、写入备用分区并重启。
5. 重启后设备上报的 `application.version` 应该变成 `2.0.5`。

### 3.4 用 curl 验证后台有没有下发

```bash
curl -X POST 'http://<服务器IP>:8002/xiaozhi/ota/' \
  -H 'Content-Type: application/json' \
  -H 'Device-Id: <设备MAC>' \
  -H 'Client-Id: <任意UUID>' \
  -d '{"application":{"version":"2.0.4","name":"meijing-xinsi"},"board":{"type":"meijing-xinsi"},"mac_address":"<设备MAC>"}'
```

看返回里的：

- `firmware.version` 是不是 `2.0.5`；
- `firmware.url` 是不是可访问的 `http://<服务器IP>:8002/xiaozhi/otaMag/download/...`；
- `websocket.url` 是不是 `ws://<服务器IP>:8000/xiaozhi/v1/`。

> `firmware.url` 的域名来自后台参数 `server.ota`。如果 `server.ota` 填错（例如少了 `/ota/`），下载地址会拼错，设备会下载失败。

---

## 4. 版本一致性自查

OTA 出问题绝大多数不是设备端，而是「后台登记版本」和「实际文件」不一致。按下面顺序核对：

1. 请求 OTA 接口，记录返回的 `firmware.version` 和 `firmware.url`；
2. 直接下载 `firmware.url` 指向的文件；
3. 读取文件内嵌版本，和本地构建产物比对：

   ```bash
   python -c "d=open('xiaozhi.bin','rb').read(256); i=d.find(b'2.0.'); print(d[i:i+5].decode())"
   ```

4. 同时比对 MD5：

   ```bash
   md5sum xiaozhi.bin
   ```

只有下面三者一致，OTA 才可靠：

```text
智控台固件管理里的版本号
= CMakeLists.txt 的 PROJECT_VER
= xiaozhi.bin 内嵌版本
```

**典型故障**：后台登记 `2.0.5`，但下载地址里的文件实际是 `2.0.4`。设备升级后运行 2.0.4，下次开机又发现 2.0.5 更新，于是无限重复升级。

---

## 5. 单模块部署的 OTA（可选）

如果你用的是“最简安装 / 单模块部署”（只有 `xiaozhi-server`，没有智控台），固件不走「固件管理」，而是直接放文件：

1. 在 `xiaozhi-server` 下创建 `data/bin/`；
2. 把 `xiaozhi.bin` 按 `{板型}_{版本号}.bin` 命名放进去，例如：

   ```text
   data/bin/meijing-xinsi_2.0.5.bin
   ```

3. 确认 `data/.config.yaml` 的 `server.vision_explain` 是设备能访问的地址，例如：

   ```yaml
   server:
     vision_explain: http://192.168.1.100:8003/mcp/vision/explain
   ```

4. 单模块 OTA 地址以 server 启动日志为准，通常是：

   ```text
   http://<服务器IP>:8003/xiaozhi/ota/
   ```

5. 固件目录有缓存，默认 30 秒；换文件后等半分钟或重启 server。

单模块的详细规则以官方 [ota-upgrade-guide.md](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/ota-upgrade-guide.md) 为准。

---

## 6. 本地联调：OTA mock 服务

仓库提供 `tools/ota_mock_server.py`，只依赖 Python 标准库，用来在没有后台时验证“设备能不能请求 OTA、能不能下载固件”：

```bash
python3 tools/ota_mock_server.py \
  --firmware build/xiaozhi.bin \
  --version 2.0.5 \
  --port 8000 \
  --ws ws://192.168.1.10:8000/ws/xiaozhi/v1/
```

配网页面填：

```text
http://<电脑局域网 IP>:8000/xiaozhi/ota/
```

设备需要和电脑在同一局域网，防火墙放行 8000 端口。这个服务只处理 OTA 和固件下载，不提供 ASR / LLM / TTS。

---

## 7. 常见故障

| 现象 | 优先检查 |
| --- | --- |
| OTA 不触发 | 设备配网的 OTA 地址是否保存成功；`server.ota` 是否配置；设备是否断电重启 |
| OTA 返回的版本一直是旧版 | 固件类型是否 `meijing-xinsi`；列表里最近更新的是不是你要推的版本 |
| 上传固件后没有记录 | 文件是否超过 100 MB；是否 `.bin`；保存时是否报错 |
| 设备下载失败 | `firmware.url` 是否可达；`server.ota` 是否以 `/ota/` 结尾；防火墙 / 端口是否放行 |
| 升级后还是旧功能 | 上传的是不是 `xiaozhi.bin`；后台版本、文件内嵌版本、`PROJECT_VER` 是否一致 |
| 设备反复升级 | 后台登记版本高于文件实际版本；按第 4 节核对 MD5 并替换文件 |
| 升级后卡在“连接中” | 新固件可能带旧的后台地址或旧绑定流程；确认 OTA 地址和 `server.websocket` 正确 |
| 想回滚 | OTA 不支持降级；用旧代码 + 更高版本号重新打包，或通过调试串口整片烧录 |

---

## 8. 安全提醒

- 固件下载地址不要长期暴露在公网；必须公网访问时加鉴权和访问控制。
- 不要在固件备注里写 API Key、Wi-Fi 密码、设备 MAC 等敏感信息。
- 后台 `server.ota` 和 `server.websocket` 尽量使用内网地址或 VPN；公网部署必须开启 `server.auth.enabled`。

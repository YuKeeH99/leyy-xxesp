# 接入后台：从设备端 OTA 地址到小智 AI 后台

设备本身只负责唤醒、录音、Opus 编解码、显示和 OTA。语音识别（ASR）、大模型（LLM）、语音合成（TTS）都在后台完成。没有后台，设备能配网、能升级，但不会对话。

先记住三句话：

1. **本批设备的 USB 口只供电，不能串口烧录，也不能用 `idf.py flash` / esptool。**
2. **设备端只有一个后台入口：配网页面的「自定义 OTA 地址」。** 换后台就是换这个地址。
3. **WebSocket 地址不单独配置**，由 OTA 接口返回；固件升级也由同一个 OTA 接口下发。

本文按“先接通、再深入”的顺序写：

- 第 1 节：5 分钟把设备接到一套后台（不需要串口）。
- 第 2 节：在本机 / NAS / 服务器上用 Docker 自建小智 AI 后台。
- 第 3 节：ASR / LLM / TTS 模型配置。
- 第 4 节：用智控台实现固件 OTA。
- 第 5 节：设备侧细节、兼容点和排查。

文中的 `<服务器IP>`、`<APPID>`、`<TOKEN>`、`<API_KEY>` 都需要替换成你自己的值。

> **官方文档优先**：小智后台更新较快，完整部署步骤以官方为准。
> [官方仓库](https://github.com/xinnan-tech/xiaozhi-esp32-server) ·
> [全模块 Docker 部署（推荐）](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment_all.md) ·
> [最简 Docker 部署](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment.md) ·
> [常见问题](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/FAQ.md) ·
> [Releases](https://github.com/xinnan-tech/xiaozhi-esp32-server/releases)
>
> 本文只补充本设备的差异项和踩坑记录，不复制官方全文；官方文档和本文冲突时，以官方为准（本设备兼容补丁除外）。

---

## 0. 先理解链路

```text
手机连 MJ-XXXX
    ↓
打开 http://192.168.4.1
    ↓
「高级选项」填 OTA 地址，保存到 NVS 的 wifi/ota_url
    ↓
设备联网后 POST 这个 OTA 地址
    ↓
后台返回 websocket.url（对话地址）+ firmware（可选，新固件）
    ↓
设备连 WebSocket 对话；有新固件则下载、升级、重启
```

由此可以推出三个结论：

| 你想换什么 | 要改哪里 | 设备要不要动 |
| --- | --- | --- |
| 换一整套后台 | 改设备配网页面的「自定义 OTA 地址」 | 要，保存后断电重启 |
| 只换对话服务地址 | 改后台 `server.websocket` | 不用，下次开机 OTA 自动拿新地址 |
| 升级固件 | 在后台「固件管理」上传 `xiaozhi.bin` | 不用配网，断电重启即可 |

---

## 1. 5 分钟接通（不用串口）

### 1.1 先准备一套后台

二选一：

**A. 用现成的后台**

本仓库按“卖家不提供后台”来写，现成路线是 **小智官方后台（`xiaozhi.me`）**：

- OTA 地址通常是：

  ```text
  https://api.tenclass.net/xiaozhi/ota/
  ```

- 注册 / 登录 `https://xiaozhi.me`，按控制台提示添加设备、创建智能体；
- 设备首次联网会播报激活码 / 设备码，按控制台提示绑定。

> 官方后台的功能和资费以 `xiaozhi.me` 页面为准。本仓库的自定义显示、雷达、消息推送等功能，是否能全部使用取决于官方后台支持程度；只想先跑通对话，用官方后台最省事。
>
> 另外，固件里消息推送、二维码、设备上下线接口的 `base_url` 写死在 `main/application.h`，默认指向一个固定服务地址。如果这个地址不可用，用官方后台时这些扩展功能可能失败，但基础语音对话不受影响；要完全使用这些功能，需要改 `base_url` 后重新编译。

**B. 现在自建一套**

按本文第 2 节部署全模块 Docker，或者在服务器上执行官方一键脚本。部署完必须先做三件事：

1. 智控台「参数管理」里 `server.ota` 填 `http://<服务器IP>:8002/xiaozhi/ota/`；
2. `server.websocket` 填 `ws://<服务器IP>:8000/xiaozhi/v1/`；
3. 确认设备能访问这两个地址（同一局域网，或端口已放行）。

> 不要填 `127.0.0.1`、`localhost`。它们指的是设备自己，不是你的服务器。

### 1.2 设备侧：写入 OTA 地址

这是本批设备**唯一**的后台配置入口，全程不需要串口。

1. 设备上电。连不上 Wi-Fi 时约 60 秒会自动进入配网；也可以**长按「音量−」键（GPIO46）**立即进入。
2. 手机 / 电脑连接热点 `MJ-XXXX`（无密码）。
3. 浏览器打开 `http://192.168.4.1`。
4. 点顶部 **「高级选项」**。
5. 在 **「自定义 OTA 地址」** 填入后台 OTA 地址：

   - 小智官方后台：`https://api.tenclass.net/xiaozhi/ota/`
   - 自建后台：`http://192.168.1.100:8002/xiaozhi/ota/`

6. 点 **「保存」**。页面提示保存成功即可，值会写入设备 NVS（`wifi` 命名空间的 `ota_url`）。
7. 回到 **「Wi-Fi」** 标签，填 2.4 GHz Wi-Fi 名称和密码，点「连接」。
8. **手动断电重启**。保存操作不会自动重启。

重启后设备会：

1. 连接 Wi-Fi；
2. 用上面配置的地址请求 OTA 接口；
3. 解析接口返回的 `websocket` 配置；
4. 用该 WebSocket 地址建立对话连接。

> 如果只是换后台的 WebSocket 地址，不用重新配网：改后台 `server.websocket`，设备下次开机做 OTA 检查时会拿到新地址。只有 OTA 地址本身变了，才需要重新进配网页面。

### 1.3 绑定设备

**用小智官方后台：**

1. 设备联网并请求 OTA。
2. 设备首次绑定会播报激活码 / 设备码。
3. 登录 `https://xiaozhi.me`，按控制台提示添加设备。
4. 创建或绑定智能体。
5. 说唤醒词（发货版本默认「你好小新」），设备进入对话。

**用自建后台：**

1. 设备联网并请求 OTA 后，后台日志会出现设备 `device-id`（就是设备 MAC）。
2. 登录智控台 `http://<服务器IP>:8002`。
3. 在「设备管理」里添加 / 绑定该 MAC。
4. 创建智能体，选好 ASR / LLM / TTS 和音色，绑定到设备。
5. 说唤醒词（发货版本默认「你好小新」），设备进入对话。

### 1.4 验证顺序

- **OTA 通**：设备能拿到 `ws://<服务器IP>:8000/xiaozhi/v1/`，server 日志出现设备 `device-id`。
- **WebSocket 通**：server 日志出现 `收到hello消息`。
- **音频到服务端**：说话时 server 日志出现二进制音频包。
- **ASR 出文字**：日志出现「识别到文本」。
- **LLM 出回答**：日志出现「大模型收到用户消息」，随后有 LLM 文本。
- **TTS 出音频**：日志出现「句子语音生成成功」，设备开始播放。

手工测试 OTA 接口：

```bash
curl -X POST 'http://<服务器IP>:8002/xiaozhi/ota/' \
  -H 'Content-Type: application/json' \
  -H 'Device-Id: <设备MAC>' \
  -H 'Client-Id: <任意UUID>' \
  -d '{"application":{"version":"2.0.4","name":"meijing-xinsi"},"board":{"type":"meijing-xinsi"},"mac_address":"<设备MAC>"}'
```

返回里必须有 `websocket.url`；如果后台已上传新固件，还会带 `firmware.version` 和 `firmware.url`。字段说明见 [OTA 接口协议](ota.md)。

---

## 2. 自建小智 AI 后台（全模块 Docker）

> 下面的镜像、目录和参数是给本设备用的最小改动版。第一次部署请先按官方 [全模块 Docker 部署](https://github.com/xinnan-tech/xiaozhi-esp32-server/blob/main/docs/Deployment_all.md) 走一遍，再套用本文的差异项。

### 2.1 组件与端口

| 组件 | 作用 | 端口 |
| --- | --- | --- |
| `xiaozhi-esp32-server` | WebSocket、ASR / LLM / TTS 编排 | `8000`（WS）、`8003`（HTTP） |
| `xiaozhi-esp32-server-web` | 智控台 + OTA 接口 + 固件管理 | `8002` |
| `xiaozhi-esp32-server-db` | MySQL，保存设备、智能体、模型配置 | 内部 `3306` |
| `xiaozhi-esp32-server-redis` | 配置缓存 | 内部 `6379` |

上游项目：[xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)（MIT License）。

### 2.2 镜像

国内网络拉取 Docker Hub 容易失败，可以用镜像站：

```yaml
services:
  xiaozhi-esp32-server:
    image: ghcr.nju.edu.cn/xinnan-tech/xiaozhi-esp32-server:server_latest
  xiaozhi-esp32-server-web:
    image: ghcr.nju.edu.cn/xinnan-tech/xiaozhi-esp32-server:web_latest
  xiaozhi-esp32-server-db:
    image: docker.m.daocloud.io/library/mysql:8.0
  xiaozhi-esp32-server-redis:
    image: docker.m.daocloud.io/library/redis:7.4
```

能直连时，把地址换回 `ghcr.io/...` 和 `mysql:8.0` / `redis:7.4` 即可。

### 2.3 必需文件 `data/.config.yaml`

server 启动时会读取这个文件，缺少会直接报 `找不到 data/.config.yaml`：

```yaml
manager-api:
  url: http://xiaozhi-esp32-server-web:8002/xiaozhi
  secret: <与智控台 server.secret 一致>
```

`secret` 不是登录密码，是 server 和智控台之间的内部凭证。两边的值必须一致。

### 2.4 启动

编排文件以上游仓库的 `docker-compose_all.yml` 为基础，把镜像和挂载按本文改好，再启动：

```bash
docker compose -f docker-compose_all.yml up -d
docker compose -f docker-compose_all.yml ps
```

常用操作：

```bash
# 只看 server 日志
docker compose -f docker-compose_all.yml logs -f xiaozhi-esp32-server

# 改完配置后重启 server
docker compose -f docker-compose_all.yml restart xiaozhi-esp32-server

# 停止整套服务（数据在 ./mysql/data 和 ./data，不会丢）
docker compose -f docker-compose_all.yml down
```

启动后：

- 智控台：`http://<服务器IP>:8002`
- OTA：`http://<服务器IP>:8002/xiaozhi/ota/`
- WebSocket：`ws://<服务器IP>:8000/xiaozhi/v1/`

首次进入智控台，按上游初始化流程创建管理员，然后在「参数管理」里确认下面几项：

| 参数 | 示例值 | 说明 |
| --- | --- | --- |
| `server.secret` | 随机 UUID | 必须和 `data/.config.yaml` 一致 |
| `server.websocket` | `ws://<服务器IP>:8000/xiaozhi/v1/` | OTA 返回给设备的 WS 地址 |
| `server.ota` | `http://<服务器IP>:8002/xiaozhi/ota/` | 设备检查升级的地址，也是你要填到设备配网页面的地址 |
| `server.fronted_url` | `http://<服务器IP>:8002` | 智控台对外地址 |
| `server.auth.enabled` | 局域网测试可 `false` | 公网部署必须开启 |

> 局域网测试时，`<服务器IP>` 必须是设备能访问到的地址，不要填 `127.0.0.1`。

### 2.5 配置顺序

1. 先在智控台配置好 ASR / LLM / TTS 模型（见下一节）。
2. 设备配网，把 `server.ota` 的地址填进「自定义 OTA 地址」。
3. 设备重启，请求 OTA，拿到 `websocket.url` 并连接。
4. 在智控台「设备管理」添加 / 绑定设备 MAC。
5. 创建智能体，选好模型和音色，绑定到设备。

设备 MAC 可以在配网页面、路由器后台或 server 日志的 `device-id` 里看到。

---

## 3. 模型配置

所有模型都在智控台「模型配置」里维护。每种模型的 `configJson` 必须包含 `"type"`，否则保存或调用时会报空指针 / 类型不支持。

用智控台保存会自动刷新配置缓存；如果直接改数据库，改完要重启 server，或清掉 Redis 里的 `model:data:<模型ID>`、`sys:params` 等键，否则新配置不会生效。

### 3.1 ASR：豆包流式识别

```json
{
  "type": "doubao_stream",
  "appid": "<APPID>",
  "access_token": "<TOKEN>",
  "resource_id": "volc.bigasr.sauc.duration",
  "end_window_size": 200
}
```

需要在火山引擎控制台开通「流式语音识别」。如果提示 `requested resource not granted`，先确认对应资源已开通。

### 3.2 LLM：火山方舟 / MiniMax

火山方舟（推荐，首字延迟低）：

```json
{
  "type": "openai",
  "base_url": "https://ark.cn-beijing.volces.com/api/v3",
  "model_name": "deepseek-v4-1-flash-261017",
  "api_key": "<ARK_API_KEY>",
  "temperature": 0.7,
  "max_tokens": 1024
}
```

MiniMax（OpenAI 兼容）：

```json
{
  "type": "openai",
  "base_url": "https://api.minimax.cn/v1",
  "model_name": "<模型名>",
  "api_key": "<MINIMAX_API_KEY>",
  "temperature": 0.7,
  "max_tokens": 1024
}
```

模型名以你账号实际可用的为准。方舟可以在控制台「模型广场」查看，或调用 `GET /api/v3/models` 列出。

### 3.3 TTS：豆包语音合成 2.0

```json
{
  "type": "huoshan_double_stream",
  "ws_url": "wss://openspeech.bytedance.com/api/v3/tts/bidirection",
  "appid": "<APPID>",
  "access_token": "<TOKEN>",
  "resource_id": "seed-tts-2.0",
  "speaker": "zh_female_vv_uranus_bigtts",
  "output_dir": "tmp/",
  "enable_ws_reuse": true
}
```

三个容易漏的点：

1. `ws_url` 必填。缺了会报 `None isn't a valid URI: scheme isn't ws or wss`。
2. `resource_id` 为 `seed-tts-2.0` 时，`speaker` 必须用 2.0 音色（`*_uranus_bigtts`）。用 1.0 的 `*_moon_bigtts` 会报 `55000000`。
3. 用自定义 TTS 模型时，`ai_tts_voice` 表里要有对应音色记录，否则智控台会报「音色获取失败」。音色的 `tts_voice` 必须和 `speaker` 一致。

常用 2.0 音色：

| 名称 | speaker |
| --- | --- |
| Vivi | `zh_female_vv_uranus_bigtts` |
| 小何 | `zh_female_xiaohe_uranus_bigtts` |
| 灿灿 | `zh_female_cancan_uranus_bigtts` |
| 苏菲 | `zh_female_sophie_uranus_bigtts` |
| 清新女声 | `zh_female_qingxinnvsheng_uranus_bigtts` |

---

## 4. 用智控台实现固件 OTA

这一节只说“怎么在自己的小智后台发布一版新固件，让设备通过 OTA 升级”。完整字段、单模块部署和排查见 [OTA 接口协议](ota.md)。

### 4.1 版本号与产物

1. 修改根目录 `CMakeLists.txt`：

   ```cmake
   set(PROJECT_VER "2.0.5")
   ```

   每次发布必须递增，格式 `x.y.z`。

2. 编译：

   ```bash
   idf.py set-target esp32s3
   idf.py build
   ```

3. 取 `build/xiaozhi.bin`。**不要上传 `merged-binary.bin`。**

### 4.2 在智控台新增固件

1. 登录智控台 `http://<服务器IP>:8002`。
2. 顶部菜单进入 **「OTA 管理」→「固件管理」**。
3. 点 **「新增」**，填写：
   - 固件名称：`meijing-xinsi-2.0.5`（板子 + 版本号）
   - 固件类型：`meijing-xinsi`（必须和设备上报的 `board.type` 完全一致）
   - 版本号：`2.0.5`（必须和 `PROJECT_VER` 一致）
   - 固件文件：上传 `xiaozhi.bin`
   - 备注：可写改动点，便于回滚识别
4. 保存。当前智控台没有单独的“发布”开关，新增记录后即参与 OTA 匹配。

> 如果「固件类型」下拉里没有 `meijing-xinsi`，到智控台「字典管理」的 `FIRMWARE_TYPE` 里增加一项，字典值必须是 `meijing-xinsi`。类型不一致，设备永远不会收到这个固件。

### 4.3 设备端触发升级

1. 确认设备「自定义 OTA 地址」指向这台后台。
2. 设备断电重启。
3. 设备开机请求 OTA，后台返回更高的 `firmware.version` 和 `firmware.url`。
4. 设备下载、校验、写入备用分区并重启。
5. 重启后版本号变为新版本。

### 4.4 发布前自查

只有这三者一致，OTA 才可靠：

```text
智控台固件管理里的版本号
= CMakeLists.txt 的 PROJECT_VER
= xiaozhi.bin 内嵌版本
```

设备反复升级、升级后还是旧功能、卡在升级界面，优先按 [OTA 接口协议](ota.md) 的「版本一致性自查」核对文件和 MD5。

### 4.5 回滚

OTA 只支持版本号变大的升级，不支持降级。回滚有两种方式：

- 用旧代码重新编译，把 `PROJECT_VER` 设成比当前更高的版本，再按上面流程上传；
- 通过调试串口整片烧录旧版 `merged-binary.bin`（仅维修 / 研发，本批设备普通用户没有可用串口）。

---

## 5. 设备侧补充与使用

### 5.1 地址优先级

1. 优先使用 NVS 中保存的 `wifi/ota_url`（配网页面「自定义 OTA 地址」）；
2. 如果为空，回退到编译时的 `CONFIG_OTA_URL`。

仓库编译时的默认地址是 `https://databerrypi.com/xiaozhi/ota/`，**这个地址不保证可用**。请务必在配网页面填入小智官方后台或你自建后台的 OTA 地址，不要依赖默认值。

把「自定义 OTA 地址」清空并保存，设备会回到这个默认值；由于默认值不保证可用，不建议清空。

### 5.2 没有串口怎么排查

本批设备没有可用串口，所以不要按“串口日志”教程操作。可用手段：

- 配网页面是否能打开、保存后字段是否还在；
- 路由器后台是否能看见设备联网；
- 后台日志里的 `device-id`、OTA 请求记录、WebSocket hello；
- 设备屏幕显示的联网 / 升级状态；
- 用电脑 `curl` 直接请求 OTA 地址，确认接口返回 `websocket`。

### 5.3 兼容点一：WebSocket BinaryProtocol2 的 16 字节头

设备握手时会带：

```text
Protocol-Version: 2
```

hello 消息里也会写 `"version": 2`。这时设备发送和期望接收的二进制音频帧都不是裸 Opus，而是带 16 字节头：

| 偏移 | 长度 | 字段 | 说明 |
| --- | --- | --- | --- |
| 0 | 2 | version | 固定为 2，大端 |
| 2 | 2 | type | 0 = Opus |
| 4 | 4 | reserved | 保留 |
| 8 | 4 | timestamp | 毫秒，大端 |
| 12 | 4 | payload_size | 后面的 Opus 长度，大端 |
| 16 | N | payload | Opus 数据 |

上游 server 默认把整帧当裸 Opus 解码，结果就是：**日志能看到二进制包，但 ASR 永远没有文字**。反过来，服务端下行音频如果不补头，设备也会把前 16 字节当头部解析，声音会异常。

两种解决方式：

- **推荐**：给 server 打补丁，上行剥头、下行补头。补丁见 [服务端补丁](patches/README.md)。
- 或者让设备改用协议 1。设备版本来自 NVS / OTA 配置，不是服务端 hello 里的 `"version": 1`。这条路需要改固件或设备配置，已发货设备不建议。

> 注意：本固件不会用服务端 hello 里的 `"version": 1` 来切换二进制帧格式。设备是否使用 BinaryProtocol2，看的是请求头 `Protocol-Version` 和 NVS 里的 `websocket.version`。

### 5.4 兼容点二：输出采样率必须是 16 kHz

本板音频 codec 的输入和输出都是 16 kHz，见 [config.h](../../main/boards/meijing-xinsi/config.h)：

```c
#define AUDIO_INPUT_SAMPLE_RATE  16000
#define AUDIO_OUTPUT_SAMPLE_RATE 16000
```

服务端 TTS 的编码采样率由 `config.yaml` 的 `xiaozhi.audio_params.sample_rate` 决定，默认是 24 kHz；本板 codec 固定 16 kHz。如果两边不一致，设备就要做 24k → 16k 重采样。固件会打警告：

```text
Server sample rate 24000 does not match device output sample rate 16000,
resampling may cause distortion
```

听感就是发闷、发怪、语速不对。把 server 的 `config.yaml` 改成：

```yaml
xiaozhi:
  audio_params:
    sample_rate: 16000
```

注意：这个值来自 server 的 `config.yaml`，不是智控台「参数管理」里的 `xiaozhi` 参数。改完重启 server，新的 WebSocket 连接才会生效。

### 5.5 兼容点三：TTS 2.0 音色不能用 1.0 的

`seed-tts-2.0` 资源配 `zh_female_wanwanxiaohe_moon_bigtts` 这类 1.0 音色，握手能成功，但一合成音频就返回：

```text
errorCode: 55000000
```

换成 `*_uranus_bigtts` 的 2.0 音色即可。

---

### 5.6 使用与调用

**语音对话**：唤醒词唤醒 → 说话 → 设备上传音频 → 后台 ASR / LLM / TTS → 设备播放。多轮对话直接继续说；长时间没有语音会按 `close_connection_no_voice_time` 自动结束。

**设备控制（MCP）**：后台可以通过 MCP 调用设备工具，发货固件暴露了：

| 工具 | 作用 |
| --- | --- |
| `self.get_device_status` | 读取音量、屏幕、网络等状态 |
| `self.audio_speaker.set_volume` | 设置音量 |
| `self.screen.set_brightness` | 设置屏幕亮度 |
| `self.screen.set_theme` | 切换主题 |
| `self.chat.exit` / `退出聊天` | 退出当前会话 |
| `self.get_device_number` | 读取设备编号 |

工具注册和协议见 [MCP 用法](../mcp-usage.md) 和 [MCP 协议](../mcp-protocol.md)。

**客服角色 / 知识库**：在智控台编辑智能体的 `prompt`，写清角色、业务范围、回答风格；版本支持知识库时，上传产品资料并绑定到智能体，用户问产品问题会优先走知识库。

**后台接口**：

- OTA：`POST http://<服务器IP>:8002/xiaozhi/ota/`
- WebSocket：`ws://<服务器IP>:8000/xiaozhi/v1/`
- 视觉 / 图片：`http://<服务器IP>:8003`（启用视觉时）
- 协议细节见 [WebSocket 协议](../websocket.md)

**固件 OTA**：改 `CMakeLists.txt` 的 `PROJECT_VER` → 编译出 `build/xiaozhi.bin` → 在智控台「OTA 管理 → 固件管理」新增并上传 → 设备断电重启检查更新。完整步骤见 [OTA 接口协议](ota.md)。

### 5.7 其他注意事项

- **本批设备的 USB 口只供电，不能当串口传数据**。升级和调试以 OTA 为主；需要串口时用板上的调试口（如果引出）。
- Wi-Fi 只支持 **2.4 GHz**，不支持 5 GHz。
- 设备必须能访问 `<服务器IP>` 的 8000 / 8002 端口；`127.0.0.1`、`localhost` 不行。
- 路由器开启 **AP 隔离** 或把设备放到访客网络时，设备能上网但访问不到内网服务器，OTA 和 WebSocket 都会失败。
- 如果 8000 / 8002 被占用，改 compose 的端口映射后，要同步改 `server.websocket`、`server.ota`、`server.fronted_url`，否则设备会连到旧地址。
- 局域网用 HTTP 即可；公网建议用受信任的 HTTPS 证书。自签名证书在部分固件配置下会校验失败，先在局域网用 HTTP 验证。
- 4G 模式需要能访问后台的 APN 和地址；跨运营商或公网时确认端口没有被封。
- 不要把 8000 / 8002 直接暴露到公网；必须暴露时开启 `server.auth.enabled`，并加反向代理和访问控制。
- OTA 版本号只增不减；不要用 `1.0.0` 之类的占位版本，否则设备会反复升级。

---

## 6. 服务端补丁

补丁目录：[`docs/board/patches/`](patches/README.md)

| 文件 | 作用 |
| --- | --- |
| `connection.py` | 上行二进制帧识别并剥离 16 字节 BinaryProtocol2 头 |
| `sendAudioHandle.py` | 下行 Opus 音频按 `Protocol-Version: 2` 补 16 字节头 |
| `helloHandle.py` | hello 回包告知真实输出采样率，而不是设备上报的麦克风采样率 |

把三个文件放到 compose 同级的 `patches/` 目录，然后在 server 服务里挂载：

```yaml
services:
  xiaozhi-esp32-server:
    volumes:
      - ./patches/connection.py:/opt/xiaozhi-esp32-server/core/connection.py
      - ./patches/sendAudioHandle.py:/opt/xiaozhi-esp32-server/core/handle/sendAudioHandle.py
      - ./patches/helloHandle.py:/opt/xiaozhi-esp32-server/core/handle/helloHandle.py
```

重启：

```bash
docker compose -f docker-compose_all.yml up -d xiaozhi-esp32-server
```

补丁基于上游 `server_latest`（2026-11 时为 `0.9.8`）验证。上游升级后如果文件结构变化，以补丁说明里的改动点为准重新合并。

---

## 7. 联调顺序

1. **OTA 通**：设备能拿到 `ws://<服务器IP>:8000/xiaozhi/v1/`，server 日志出现设备 `device-id`。
2. **音频到服务端**：说话时 server 日志出现二进制音频包。
3. **ASR 出文字**：日志出现「识别到文本」。
4. **LLM 出回答**：日志出现「大模型收到用户消息」，随后有 LLM 文本。
5. **TTS 出音频**：日志出现「句子语音生成成功」，设备开始播放。
6. **声音正常**：无重采样警告，语速和音调正常。
7. **OTA 升级**：智控台固件管理有更高版本，设备重启后版本变化。

## 8. 排查表

| 现象 | 优先检查 |
| --- | --- |
| 找不到串口 / 烧录失败 | 本批设备没有可用串口，这是正常现象；走配网 + OTA，不要接 USB-TTL 或跑 esptool |
| 配网页面打不开 | 连 `MJ-XXXX`，手动输入 `http://192.168.4.1`，保持该 Wi-Fi 连接 |
| 填了 OTA 地址仍连旧后台 | 是否点保存、是否断电重启、字段是否还在；地址是否是设备可访问的 IP |
| server 启动报找不到 `data/.config.yaml` | 补 `data/.config.yaml`，secret 与智控台一致 |
| OTA 返回 500 | 请求体是否带 `application.version` 等必填字段 |
| 设备连不上 WS | `server.websocket` 是否是可访问的局域网 IP，端口 8000 是否放行 |
| 有二进制音频包但无 ASR 文本 | 是否打 BinaryProtocol2 补丁；音频帧是否带 16 字节头 |
| ASR 有文字但 TTS 报 `55000000` | `resource_id` 和 `speaker` 是否同为 2.0 |
| TTS 报 `None isn't a valid URI` | TTS 配置是否缺 `ws_url` |
| 智控台报「音色获取失败」 | `ai_tts_voice` 是否有对应音色记录 |
| 有声音但发闷 / 语速不对 | 服务端输出采样率是否和 codec 一致（本板 16 kHz） |
| 模型保存报空指针 | `configJson` 是否包含 `"type"` |
| OTA 不触发 | 版本号是否递增；固件类型是否等于 `meijing-xinsi`；是否上传了 `xiaozhi.bin` |
| 设备反复升级 | 后台登记版本高于文件内嵌版本；核对 MD5 并替换文件 |
| 回复延迟高 | LLM 首字延迟；可换更快的模型，ASR / TTS 通常不是瓶颈 |

## 9. 安全提醒

- 不要把 `api_key`、`access_token`、`server.secret`、设备 MAC、内网 IP 提交到仓库或截图里。
- 公网部署必须开启 `server.auth.enabled`，并给智控台加 HTTPS 和访问控制。
- 本地测试用的 MySQL 默认密码、Redis 无密码只适合局域网；上线前改掉。
- 设备 OTA 地址和 WebSocket 地址尽量用内网或 VPN，不要直接把 8000 / 8002 暴露到公网。

# 接入后台：官方小智 / 本地自建

设备本身只负责唤醒、录音、Opus 编解码、显示和 OTA。语音识别（ASR）、大模型（LLM）、语音合成（TTS）都在后台完成。没有后台，设备能配网、能升级，但不会对话。

本文给两条路线：

- **方案 A**：直接使用现成的小智后台，适合只想让设备跑起来的人。
- **方案 B**：在本机 / NAS 上用 Docker 自建一套，适合想自己掌控模型、密钥和数据的人。

文中的 `<服务器IP>`、`<APPID>`、`<TOKEN>`、`<API_KEY>` 都需要替换成你自己的值。

---

## 方案 A：使用现成的小智后台

1. 在后台创建设备，拿到 OTA 地址。
2. 设备连接热点 `MJ-XXXX`，打开 `http://192.168.4.1`。
3. 在「高级选项 → 自定义 OTA 地址」填入后台提供的 OTA 地址，例如：

   ```text
   https://your-server.example.com/xiaozhi/ota/
   ```

4. 回到 Wi-Fi 页面连接路由器，断电重启。

OTA 接口会返回 WebSocket 地址、版本和固件下载地址，设备之后都按这个地址连接。接口字段见 [OTA 接口协议](ota.md)。

---

## 方案 B：本地 Docker 自建

### 组件与端口

| 组件 | 作用 | 端口 |
| --- | --- | --- |
| `xiaozhi-esp32-server` | WebSocket、ASR / LLM / TTS 编排 | `8000`（WS）、`8003`（HTTP） |
| `xiaozhi-esp32-server-web` | 智控台 + OTA 接口 | `8002` |
| `xiaozhi-esp32-server-db` | MySQL，保存设备、智能体、模型配置 | 内部 `3306` |
| `xiaozhi-esp32-server-redis` | 配置缓存 | 内部 `6379` |

上游项目：[xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)（MIT License）。

### 镜像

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

### 必需文件 `data/.config.yaml`

server 启动时会读取这个文件，缺少会直接报 `找不到 data/.config.yaml`：

```yaml
manager-api:
  url: http://xiaozhi-esp32-server-web:8002/xiaozhi
  secret: <与智控台 server.secret 一致>
```

`secret` 不是登录密码，是 server 和智控台之间的内部凭证。两边的值必须一致。

### 启动

编排文件以上游仓库的 `docker-compose_all.yml` 为基础，把镜像和挂载按本文改好，再启动：

```bash
docker compose -f docker-compose_all.yml up -d
docker compose -f docker-compose_all.yml ps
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
| `server.ota` | `http://<服务器IP>:8002/xiaozhi/ota/` | 设备检查升级的地址 |
| `server.fronted_url` | `http://<服务器IP>:8002` | 智控台对外地址 |
| `server.auth.enabled` | 局域网测试可 `false` | 公网部署必须开启 |

> 局域网测试时，`<服务器IP>` 必须是设备能访问到的地址，不要填 `127.0.0.1`。

### 绑定设备

1. 设备通过 OTA 拿到 WebSocket 地址并连接。
2. 在智控台「设备管理」里添加设备 MAC，或按首次连接提示绑定。
3. 创建智能体，选择 ASR、LLM、TTS 模型和音色。
4. 把智能体绑定到设备。

设备 MAC 可以在配网页面、路由器后台或 server 日志的 `device-id` 里看到。

---

## 模型配置

所有模型都在智控台「模型配置」里维护。每种模型的 `configJson` 必须包含 `"type"`，否则保存或调用时会报空指针 / 类型不支持。

### ASR：豆包流式识别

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

### LLM：火山方舟 / MiniMax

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

### TTS：豆包语音合成 2.0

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

## 本设备必须处理的三个兼容点

### 1. WebSocket BinaryProtocol2 的 16 字节头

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

### 2. 输出采样率必须是 16 kHz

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

### 3. TTS 2.0 音色不能用 1.0 的

`seed-tts-2.0` 资源配 `zh_female_wanwanxiaohe_moon_bigtts` 这类 1.0 音色，握手能成功，但一合成音频就返回：

```text
errorCode: 55000000
```

换成 `*_uranus_bigtts` 的 2.0 音色即可。

---

## 服务端补丁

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

## 联调顺序

1. **OTA 通**：设备能拿到 `ws://<服务器IP>:8000/xiaozhi/v1/`，server 日志出现设备 `device-id`。
2. **音频到服务端**：说话时 server 日志出现二进制音频包。
3. **ASR 出文字**：日志出现「识别到文本」。
4. **LLM 出回答**：日志出现「大模型收到用户消息」，随后有 LLM 文本。
5. **TTS 出音频**：日志出现「句子语音生成成功」，设备开始播放。
6. **声音正常**：无重采样警告，语速和音调正常。

## 排查表

| 现象 | 优先检查 |
| --- | --- |
| server 启动报找不到 `data/.config.yaml` | 补 `data/.config.yaml`，secret 与智控台一致 |
| OTA 返回 500 | 请求体是否带 `application.version` 等必填字段 |
| 设备连不上 WS | `server.websocket` 是否是可访问的局域网 IP，端口 8000 是否放行 |
| 有二进制音频包但无 ASR 文本 | 是否打 BinaryProtocol2 补丁；音频帧是否带 16 字节头 |
| ASR 有文字但 TTS 报 `55000000` | `resource_id` 和 `speaker` 是否同为 2.0 |
| TTS 报 `None isn't a valid URI` | TTS 配置是否缺 `ws_url` |
| 智控台报「音色获取失败」 | `ai_tts_voice` 是否有对应音色记录 |
| 有声音但发闷 / 语速不对 | 服务端输出采样率是否和 codec 一致（本板 16 kHz） |
| 模型保存报空指针 | `configJson` 是否包含 `"type"` |
| 回复延迟高 | LLM 首字延迟；可换更快的模型，ASR / TTS 通常不是瓶颈 |

## 安全提醒

- 不要把 `api_key`、`access_token`、`server.secret`、设备 MAC、内网 IP 提交到仓库或截图里。
- 公网部署必须开启 `server.auth.enabled`，并给智控台加 HTTPS 和访问控制。
- 本地测试用的 MySQL 默认密码、Redis 无密码只适合局域网；上线前改掉。
- 设备 OTA 地址和 WebSocket 地址尽量用内网或 VPN，不要直接把 8000 / 8002 暴露到公网。

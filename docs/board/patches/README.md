# 小智服务端兼容补丁

本目录是给 [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) 用的三个补丁文件，解决本设备的两类兼容问题：

1. 设备使用 WebSocket **BinaryProtocol2**（`Protocol-Version: 2`），二进制音频帧带 16 字节头，上游 server 默认按裸 Opus 处理。
2. server hello 会把设备上报的**麦克风采样率**当成**输出采样率**回给设备，导致 24k / 16k 不一致。

上游项目采用 MIT License，版权归 `xinnan-tech` 所有。本目录文件基于上游 `server_latest`（2026-11 时为 `0.9.8`）修改，保留原文件结构和版权声明，仅用于兼容本设备。

---

## 文件说明

### `connection.py`

位置：`/opt/xiaozhi-esp32-server/core/connection.py`

改动点在 `ConnectionHandler._route_message` 的 `isinstance(message, bytes)` 分支。

上游逻辑：

```python
pcm_frame = self._decode_opus_packet(message)
```

改后逻辑：

```python
audio_payload = message
if len(message) > 16:
    pkt_version = int.from_bytes(message[0:2], "big")
    pkt_type = int.from_bytes(message[2:4], "big")
    payload_size = int.from_bytes(message[12:16], "big")
    if pkt_version == 2 and pkt_type == 0 and payload_size == len(message) - 16:
        audio_payload = message[16:]

pcm_frame = self._decode_opus_packet(audio_payload)
```

作用：识别 BinaryProtocol2 帧并剥离 16 字节头，再交给 Opus 解码。只有三个字段同时匹配才剥，避免误伤裸 Opus 包。

### `sendAudioHandle.py`

位置：`/opt/xiaozhi-esp32-server/core/handle/sendAudioHandle.py`

改动点在 `_do_send_audio` 的非 MQTT 分支。

上游逻辑：

```python
await conn.websocket.send(opus_packet)
```

改后逻辑：

```python
packet = opus_packet
if str(conn.headers.get("protocol-version", "1")) == "2":
    header = bytearray(16)
    header[0:2] = (2).to_bytes(2, "big")   # version
    header[2:4] = (0).to_bytes(2, "big")   # type: OPUS
    header[12:16] = len(opus_packet).to_bytes(4, "big")
    packet = bytes(header) + bytes(opus_packet)
await conn.websocket.send(packet)
```

作用：设备用协议 2 时，下行 TTS / 音乐 / 提示音都补 16 字节头，设备才能按 BinaryProtocol2 解析。

### `helloHandle.py`

位置：`/opt/xiaozhi-esp32-server/core/handle/helloHandle.py`

改动点在 `handleHelloMessage`。

上游逻辑：

```python
conn.welcome_msg["audio_params"] = audio_params
```

改后逻辑：

```python
audio_params = dict(audio_params)
audio_params["sample_rate"] = conn.sample_rate
conn.welcome_msg["audio_params"] = audio_params
```

作用：设备 hello 里的 `sample_rate` 是麦克风采样率，不是扬声器输出采样率。回包要告诉设备服务端 TTS 的真实采样率，否则设备会按错误采样率播放。

> 本板 codec 的输入和输出都是 16 kHz，所以还需要把 server 的 `xiaozhi.audio_params.sample_rate` 改成 `16000`。这个改动在 `config.yaml` 或智控台参数里做，不在本目录的 Python 补丁里。

---

## 用法

1. 把本目录的三个 `.py` 文件放到 `docker-compose_all.yml` 同级的 `patches/` 目录。
2. 在 server 服务下增加挂载：

   ```yaml
   services:
     xiaozhi-esp32-server:
       volumes:
         - ./patches/connection.py:/opt/xiaozhi-esp32-server/core/connection.py
         - ./patches/sendAudioHandle.py:/opt/xiaozhi-esp32-server/core/handle/sendAudioHandle.py
         - ./patches/helloHandle.py:/opt/xiaozhi-esp32-server/core/handle/helloHandle.py
   ```

3. 重启 server：

   ```bash
   docker compose -f docker-compose_all.yml up -d xiaozhi-esp32-server
   ```

4. 确认补丁生效：

   ```bash
   docker exec xiaozhi-esp32-server grep -n "BinaryProtocol2" /opt/xiaozhi-esp32-server/core/connection.py
   docker exec xiaozhi-esp32-server grep -n "protocol-version" /opt/xiaozhi-esp32-server/core/handle/sendAudioHandle.py
   ```

   设备说话后，server 日志应出现一次：

   ```text
   检测到 BinaryProtocol2 音频包，已剥离16字节头: 128 -> 112 bytes
   ```

   随后应出现「识别到文本」。

## 升级注意

- 这三个文件是**整文件替换**，不是 `git apply` 的 diff。上游改动较大时，不要直接覆盖，按上面的改动点手动合并。
- 升级镜像后，先确认 `core/connection.py`、`core/handle/sendAudioHandle.py`、`core/handle/helloHandle.py` 是否还存在、路由结构是否变化。
- 如果设备改用协议 1，本目录补丁可以全部去掉；但已发货设备的 NVS 里可能保存了 `websocket.version=2`，不要仅凭服务端 hello 的 `"version": 1` 判断。

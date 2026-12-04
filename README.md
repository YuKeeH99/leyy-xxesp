# 小新 · AI 桌面客服搭子（ESP32-S3）

一个能听、能说、会看表情的桌面 AI 语音机器人固件。

主控 ESP32-S3，支持 Wi-Fi 和 ML307 Cat.1 4G 双网络，板载 1.28 寸 LCD、OLED、ES8311 / ES7210 音频和 2410D 毫米波雷达。设备通过 Wi-Fi 或 4G 连接后台，完成语音唤醒、录音上传、云端 ASR / LLM / TTS、音频播放、表情显示和 OTA 升级。

> **本仓库定位**：完整可编译的 ESP32-S3 固件 + 板级适配 + 开发文档。
> 买到硬件的用户可以直接使用预编译固件；想二次开发的用户可以在本仓库改显示、语音、联网、雷达和 OTA。

> **本批设备没有可用串口**：USB 口只供电，不能当串口烧录，也不能用 `idf.py flash` / esptool 刷机。换后台、升级固件都走 **配网页面 → 自定义 OTA 地址**，不需要拆机或接 USB-TTL。

> 在线路书：<https://yukeeh99.github.io/leyy-xxesp/>

> 卖家已确认：本仓库对应发货版本 2.0.4，固件、源码、板级配置、文档和校验值已核对。

## 先选一条路线

| 你想做什么 | 走哪条路 | 需要串口吗 |
| --- | --- | --- |
| 只想让设备能对话 | 用卖家提供的后台：上电 → 配网 → 填卖家 OTA 地址 → 绑定设备 | 不需要 |
| 想用自己的后台 | 自建小智 AI 后台：部署 `xiaozhi-esp32-server` → 配网填 `http://<服务器IP>:8002/xiaozhi/ota/` → 绑定设备 | 不需要 |
| 想改代码 / 发新固件 | 本地编译 → 在智控台「OTA 管理 → 固件管理」上传 `xiaozhi.bin` → 设备重启升级 | 不需要 |

核心只有一句话：**设备只保存一个后台地址，就是 OTA 地址。** WebSocket 地址、固件版本和下载地址都由 OTA 接口返回，不需要在设备上单独配置。

## 它能做什么

| 能力 | 现在就能用 | 你可以自己扩展 |
| --- | --- | --- |
| **语音对话** | 唤醒词唤醒，录音上传，云端 ASR + LLM + TTS，Opus 播放 | 换唤醒词、换音色、接自己的 ASR / LLM / TTS |
| **双网络** | Wi-Fi 和 ML307 Cat.1 4G 自动切换 | 改 APN、改网络优先级、加 MQTT |
| **显示** | 128×128 LCD 表情 / 时钟，128×32 OLED 状态 | 改 UI、加页面、换字体、换表情 |
| **雷达** | 2410D 人体存在检测，影响休眠和问候 | 改检测距离、加自动亮屏 / 休眠逻辑 |
| **配网** | `MJ-XXXX` 热点 + `http://192.168.4.1` 页面 | 改页面、加自定义字段、改 OTA 地址 |
| **OTA** | 双分区 OTA，后台返回版本和 WebSocket 地址 | 接自己的 OTA 服务、加灰度 / 强制升级 |
| **MCP** | 设备端 MCP 工具，可通过后台控制音量、灯、GPIO | 加自己的 MCP 工具 |
| **工厂测试** | 按键进入工厂测试模式 | 加产测项、改测试流程 |

## 硬件规格

| 项目 | 参数 |
| --- | --- |
| 主控 | ESP32-S3，双核 240 MHz，Xtensa LX7 |
| Flash / PSRAM | 16 MB Flash / 8 MB Octal PSRAM |
| 无线 | Wi-Fi 2.4 GHz + ML307 Cat.1 4G |
| 主屏 | NV3023 128×128 LCD（SPI3） |
| 副屏 | SSD1306 OLED 128×32（I2C） |
| 音频 | ES8311 DAC + ES7210 ADC（含 AEC 回采） |
| 雷达 | 海凌科 2410D（UART2，115200） |
| 按键 | BOOT / 音量+（GPIO0）、音量−（GPIO46） |

完整引脚表见 [硬件说明](docs/board/hardware.md)。

## 第一次使用（开箱到能对话，不用串口）

> 发货设备已经烧好固件，正常使用不需要刷机。`merged-binary.bin` 只用于售后维修或研发整片恢复，普通用户用不到。

### 1. 上电

- 用 5V/2A 的 USB 电源供电，等屏幕亮起。
- Wi-Fi 只支持 **2.4 GHz**，不支持 5 GHz。
- 4G 需要可用的 Cat.1 流量卡；卡型、APN 和资费以卖家和运营商说明为准。第一次使用建议先用 Wi-Fi 配网。

### 2. 准备后台 OTA 地址

先确认你要连哪套后台，拿到它的 **OTA 检查地址**：

| 后台 | OTA 地址 |
| --- | --- |
| 卖家提供的后台 | 向卖家索取，通常形如 `http://<服务器IP或域名>:8002/xiaozhi/ota/` |
| 自己部署的小智 AI 后台 | `http://<服务器IP>:8002/xiaozhi/ota/` |
| 只做 OTA 联调 | `http://<电脑局域网IP>:8000/xiaozhi/ota/`（使用仓库的 mock 服务时） |

自建后台的完整步骤见 [接入后台](docs/board/backend.md)。先把后台跑起来，再回来给设备填地址。

> 地址必须是设备能访问到的地址。`127.0.0.1`、`localhost` 只指设备自己，不能用。

### 3. 配网并写入 OTA 地址

1. 设备连不上 Wi-Fi 会自动进入配网（约 1 分钟）；也可以**长按「音量−」**立即进入。
2. 手机或电脑连接热点 `MJ-XXXX`（无密码）。
3. 浏览器打开 `http://192.168.4.1`。
4. 点顶部 **「高级选项」**，在 **「自定义 OTA 地址」** 填入第 2 步拿到的地址，点 **「保存」**。
5. 回到 **「Wi-Fi」** 页，填 2.4 GHz Wi-Fi 名称和密码，点「连接」。
6. **手动断电重启**。保存操作不会自动重启。

重启后设备会请求 OTA，拿到 WebSocket 地址并连接后台。

### 4. 绑定设备并开始对话

- **自建后台**：登录智控台 `http://<服务器IP>:8002`，在「设备管理」里绑定设备 MAC，创建智能体并绑定。
- **卖家后台**：把设备 MAC 发给卖家，或按卖家提供的绑定页面操作。
- 设备 MAC 可以在配网页面、路由器后台或后台日志的 `device-id` 里看到。
- 绑定后说唤醒词「你好小新」，听到提示后说话。
- 多轮对话直接继续说；长时间没说话会自动结束。

### 按键

| 按键 | 操作 | 功能 |
| --- | --- | --- |
| 音量+ / BOOT（GPIO0） | 短按 | 音量 +10 |
| 音量+ / BOOT（GPIO0） | 长按 | 待机时长按进入 / 退出工厂测试模式 |
| 音量−（GPIO46） | 短按 | 音量 −10 |
| 音量−（GPIO46） | 长按 | Wi-Fi 配网；4G 模式下先切回 Wi-Fi，再长按一次进入配网 |

### 常用配置

| 想做什么 | 怎么做 |
| --- | --- |
| 换一套后台 | 长按「音量−」进配网 →「高级选项 → 自定义 OTA 地址」填新地址 → 保存 → 断电重启 |
| 只换 WebSocket 地址 | 不用动设备：改后台 `server.websocket`，设备下次开机 OTA 后生效 |
| 升级固件 | 在智控台「OTA 管理 → 固件管理」上传 `xiaozhi.bin`，设备断电重启 |
| 重新配网 | 长按「音量−」，连 `MJ-XXXX`，打开 `192.168.4.1` |
| 恢复默认 OTA 地址 | 清空「自定义 OTA 地址」并保存（会回到编译时的卖家默认地址） |
| 调音量 | 短按「音量+ / 音量−」 |
| 硬件自检 | 长按「音量+」进入工厂测试，再长按退出 |
| 查看设备 MAC | 配网页面、路由器后台、后台日志 `device-id` |
| 换智能体 / 解绑设备 | 智控台「设备管理」里重新绑定 |

详细字段和优先级见 [配网与 OTA 地址](docs/board/provisioning.md)。

## 换后台 / 自建后台（不用串口）

设备端没有“服务器地址”输入框，只有 OTA 地址。换后台的本质就是：

```text
配网页面写入 OTA 地址
        ↓
设备开机 POST 这个地址
        ↓
后台返回 websocket.url + firmware
        ↓
设备连 WebSocket 对话 / 按返回的版本升级
```

### 用卖家后台

1. 向卖家确认 OTA 地址和绑定方式。
2. 按「第一次使用」第 3 步写入 OTA 地址。
3. 重启后在卖家后台绑定设备。

### 自建小智 AI 后台

推荐使用 [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) 的全模块 Docker 部署。最短流程：

1. 在服务器上部署 `xiaozhi-esp32-server`，确认智控台 `http://<服务器IP>:8002` 能打开。
2. 在智控台「参数管理」配置：
   - `server.ota` = `http://<服务器IP>:8002/xiaozhi/ota/`
   - `server.websocket` = `ws://<服务器IP>:8000/xiaozhi/v1/`
3. 给设备配网，把上面的 `server.ota` 地址填进「自定义 OTA 地址」。
4. 设备重启后，智控台「设备管理」会出现设备 MAC，绑定它并创建智能体。
5. 说「你好小新」验证对话。

完整的 Docker 部署、模型配置、协议兼容和排错见 [接入后台](docs/board/backend.md)。

## 用后台实现固件 OTA

> 这一节是“发布新固件”的流程，普通用户升级现成固件也走同一套后台。**不需要串口，不需要 esptool。**

### 1. 改版本号并编译

当前仓库版本是 `2.0.4`，下面以发布 `2.0.5` 为例。修改根目录 `CMakeLists.txt`：

```cmake
set(PROJECT_VER "2.0.5")
```

版本号必须比设备当前版本高，格式为 `x.y.z`。然后编译：

```bash
idf.py set-target esp32s3
idf.py build
```

产物：

| 文件 | 用途 |
| --- | --- |
| `build/xiaozhi.bin` | **OTA 只上传这个** |
| `build/merged-binary.bin` | 整片恢复用，不要上传到 OTA |

### 2. 在智控台新增固件

1. 登录智控台 `http://<服务器IP>:8002`。
2. 顶部菜单进入 **「OTA 管理」→「固件管理」**。
3. 点 **「新增」**，填写：
   - 固件名称：`meijing-xinsi-2.0.5`（板子 + 版本号，便于识别）
   - 固件类型：`meijing-xinsi`（必须和设备上报的板型完全一致）
   - 版本号：`2.0.5`（必须和 `PROJECT_VER` 一致）
   - 固件文件：上传 `xiaozhi.bin`
4. 保存。当前智控台没有单独的“发布”开关，新增记录后即参与 OTA 匹配。

> 如果「固件类型」下拉里没有 `meijing-xinsi`，到智控台「字典管理」的 `FIRMWARE_TYPE` 里增加一项，字典值必须是 `meijing-xinsi`。类型不一致，设备永远不会收到这个固件。

### 3. 让设备升级

1. 确认设备的「自定义 OTA 地址」指向这台后台。
2. 设备断电重启，开机时会请求 OTA。
3. 后台返回新版本后，设备下载、校验、写入备用分区并重启。
4. 重启后后台日志里设备上报的 `application.version` 应变为 `2.0.5`。

### 4. 验证是否真的升级

- 智控台「固件管理」里记录的版本号 = `CMakeLists.txt` 的 `PROJECT_VER` = `xiaozhi.bin` 内嵌版本。
- 设备重启后上报的 `application.version` 是新版本。
- 若设备反复升级，说明后台登记的版本高于文件实际版本，按 [OTA 接口协议](docs/board/ota.md) 核对文件和 MD5。

### 5. 回滚

OTA 只支持“版本号变大”的升级，不支持降级。需要回滚时：

- 用旧代码重新编译，但把 `PROJECT_VER` 设成比当前更高的版本（例如当前 2.0.5，回滚包用 2.0.6），再按上面的流程上传；或
- 通过调试串口整片烧录旧版 `merged-binary.bin`（仅维修/研发，普通用户不具备条件）。

详细接口字段、单模块部署的 OTA 目录规则和排查表见 [OTA 接口协议](docs/board/ota.md)。

## 自己编译（想开发）

```bash
# 1. 安装并激活 ESP-IDF 5.5.1
. $HOME/esp/esp-idf/export.sh

# 2. 编译
idf.py set-target esp32s3
idf.py build
```

仓库已附带验证过的 `sdkconfig`，默认板型 `meijing-xinsi`。如果 `set-target` 覆盖了配置，进入 `idf.py menuconfig` 选择：

```text
Xiaozhi Assistant → Board Type → 美好憧憬科技ESP32-S3开发板(新思版)
```

首次编译会从 ESP-IDF 组件仓库下载约 470 MB 依赖，需要联网。

产物在 `build/`：`xiaozhi.bin` 用于后台 OTA；`merged-binary.bin` 只用于整片恢复。

> **不要尝试 `idf.py -p COMx flash` 或 esptool**：本批设备的 USB 口只供电，没有可用串口。整片烧录需要板上的调试串口 / USB-TTL，属于售后维修或研发操作，不是普通用户流程。

## 卡住了先看这里

| 现象 | 检查方法 |
| --- | --- |
| 找不到串口 / 烧录失败 | **这是正常的**。本批 USB 只供电，不支持串口烧录；请走配网 + OTA，不要按串口教程操作 |
| 配网页面打不开 | 确认连的是 `MJ-XXXX`；手动输入 `http://192.168.4.1`；手机提示「无互联网」时选择保持连接 |
| 填了 OTA 地址但还连旧后台 | 确认点过「保存」并断电重启；回到「高级选项」看字段是否还在；地址必须是设备能访问的 IP/域名 |
| 设备不回应 | 后台是否在运行、设备是否绑定智能体；说唤醒词「你好小新」；看后台日志有没有 hello |
| 有音频但识别不出 | 设备 `Protocol-Version=2` 时，服务端要打 BinaryProtocol2 补丁，见 [接入后台](docs/board/backend.md) |
| 声音发闷 / 语速不对 | 服务端输出采样率改成 16k，和设备 codec 一致，见 [接入后台](docs/board/backend.md) |
| OTA 不触发 | 版本号是否递增；固件类型是否等于 `meijing-xinsi`；`server.ota` 是否配置；下载地址是否可达 |
| 升级后还是旧功能 | 是否上传了 `xiaozhi.bin`；后台版本和文件内嵌版本是否一致 |
| 设备反复升级 | 后台登记版本高于实际文件版本，核对 MD5 并替换文件 |
| 设备反复重启 | 多为显示或内存异常；有调试口时看 `task_wdt` 日志，否则联系售后 |

更多问题见 [常见问题](docs/board/faq.md)。

## 仓库里有什么

```text
.
├── CMakeLists.txt
├── sdkconfig                  # 本板验证过的编译配置
├── partitions/v1/16m.csv      # 16MB Flash 分区表
├── main/
│   ├── boards/meijing-xinsi/  # 引脚、显示、音频、雷达初始化
│   ├── display/               # LCD / OLED / 时钟 / GIF 表情
│   ├── audio_codecs/          # ES8311 / ES7210
│   ├── radar/                 # 2410D 雷达驱动
│   ├── protocols/             # WebSocket / MQTT
│   └── ota.cc                 # OTA 逻辑
├── scripts/                   # 语言资源、发布、图片转换工具
└── docs/board/                # 本板开发文档
```

**不在仓库里的**：`build/`、`managed_components/`（首次编译自动下载）、真实 Wi-Fi 密码、设备 NVS 备份、量产工具。

## 二次开发：改什么从哪里下手

| 想改什么 | 文件位置 |
| --- | --- |
| 引脚、外设 | `main/boards/meijing-xinsi/config.h` |
| 板级初始化 | `main/boards/meijing-xinsi/meijing_xinsi_board.cc` |
| 显示、表情、时钟 | `main/display/`、`main/gif/` |
| 音频编解码 | `main/audio_codecs/` |
| 雷达 | `main/radar/` |
| OTA | `main/ota.cc` |
| 配网页面 | `managed_components/78__esp-wifi-connect/` |
| OTA / 后台地址 | [配网「高级选项」](docs/board/provisioning.md) |
| 后台 / 模型配置 | [接入后台](docs/board/backend.md) |
| MCP 工具 | [MCP 用法](docs/mcp-usage.md) |
| 设备绑定 / 二维码接口 | `main/application.h` 的 `base_url` |

## 文档

| 文档 | 内容 |
| --- | --- |
| [硬件说明](docs/board/hardware.md) | 外设、引脚、分区表 |
| [编译与 OTA 发布](docs/board/build.md) | 环境、编译、产物、后台 OTA 发布（含“为什么不能串口烧录”） |
| [配网与 OTA 地址](docs/board/provisioning.md) | 换后台的唯一入口、地址优先级、恢复默认 |
| [OTA 接口协议](docs/board/ota.md) | 小智后台固件管理、接口字段、版本一致性、单模块部署 |
| [接入后台](docs/board/backend.md) | 自建小智 AI 后台、设备侧 OTA 配置、ASR / LLM / TTS、协议兼容 |
| [服务端补丁](docs/board/patches/README.md) | BinaryProtocol2 与采样率兼容补丁 |
| [常见问题](docs/board/faq.md) | 没有串口怎么升级、OTA 不触发、配网打不开等 |
| [构建环境](docs/board/verified-build.md) | 构建环境、版本、发货核对项 |

## 版本

当前固件版本：`2.0.4`（见 `CMakeLists.txt` 的 `PROJECT_VER`）。

## 许可与合规

本项目基于 [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)（MIT License）二次开发，保留上游版权声明。本仓库新增的板级适配和业务代码同样以 MIT License 发布，详见 [LICENSE](LICENSE)。

- 第三方组件（ESP-IDF、ESP-SR、LVGL、Opus 等）遵循各自许可，详见 [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md)。商用前请逐项确认。
- ESP32-S3、ESP-IDF、ESP-SR 等名称和商标归 Espressif 及相关权利人所有；本项目与 Espressif 无隶属关系，也不代表其官方背书。
- 产品外观、结构、图片、GIF、字体、唤醒词、提示音等素材由卖家确认已获授权；买家二次开发或再分发时需自行确认授权。
- 设备涉及无线电发射，销售和使用需遵守当地无线电管理、入网认证和数据合规要求。

## 致谢

- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)：开源小智 AI 固件
- [ESP-IDF](https://github.com/espressif/esp-idf)
- [LVGL](https://lvgl.io/)
- [ESP-SR](https://github.com/espressif/esp-sr)
- [Opus](https://opus-codec.org/)

## 免责声明

本仓库按“现状”提供，不构成对二次开发、改装或特定用途的保证，也不构成法律意见。因错误烧录、改装、第三方授权或无线电合规问题造成的损失，作者不承担责任。

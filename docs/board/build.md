# 编译、产物与 OTA 发布

> **本批设备的 USB 口只供电，不能当串口用。**
> 所以本文没有“`idf.py flash` 烧录”这一步。正常升级走后台 OTA；整片烧录只用于售后维修或研发，需要板上的调试串口 / USB-TTL。

## 1. 环境准备

- ESP-IDF **5.5.1**（5.4 及以上一般也可）
- Python 3.8+
- Windows / Linux / macOS 均可，Linux 编译更快

安装并激活 IDF：

```bash
# Windows（PowerShell）
C:\Espressif\frameworks\esp-idf-v5.5\export.ps1

# Linux / macOS / WSL
. $HOME/esp/esp-idf/export.sh
```

## 2. 获取源码并选择板型

```bash
git clone https://github.com/YuKeeH99/leyy-xxesp.git
cd leyy-xxesp
idf.py set-target esp32s3
idf.py menuconfig
```

在 `Xiaozhi Assistant` → `Board Type` 中选择：

```text
美好憧憬科技ESP32-S3开发板(新思版)
```

对应配置项为 `CONFIG_BOARD_TYPE_MEIJING_XINSI`。

仓库已经附带验证过的 `sdkconfig`，默认板型就是 `meijing-xinsi`。如果 `set-target` 覆盖了配置，重新执行一次 `menuconfig` 即可。

## 3. 编译

```bash
idf.py build
```

首次编译会从 ESP-IDF 组件仓库下载依赖（约 470 MB），需要联网。依赖版本记录在 `dependencies.lock`，一般不需要手动改。

## 4. 编译产物

| 产物 | 路径 | 用途 |
| --- | --- | --- |
| 应用镜像 | `build/xiaozhi.bin` | **OTA 上传用这个** |
| 合并镜像 | `build/merged-binary.bin` | 售后维修 / 研发整片恢复用（需要调试口） |
| 发布包 | `releases/v<版本>_meijing-xinsi.zip` | 内含 `merged-binary.bin`，适合整片恢复 |

> OTA 只能上传 `xiaozhi.bin`（纯应用镜像）。上传 `merged-binary.bin` 会导致升级失败或设备无法启动。

## 5. 一键发布

```bash
python scripts/release.py meijing-xinsi
```

成功后产物位于：

```text
releases/v<版本号>_meijing-xinsi.zip
```

## 6. 修改版本号

当前仓库版本是 `2.0.4`，下面以 `2.0.5` 为例。版本号在根目录 `CMakeLists.txt`：

```cmake
set(PROJECT_VER "2.0.5")
```

**每次发布 OTA 前必须递增**，格式 `x.y.z`，每段都是数字，否则设备比较版本后不会升级。

## 7. 发布 OTA（不用串口）

1. 编译得到 `build/xiaozhi.bin`；
2. 登录小智 AI 后台智控台 `http://<服务器IP>:8002`；
3. 进入 **「OTA 管理」→「固件管理」→「新增」**；
4. 固件类型填 `meijing-xinsi`，版本号填 `2.0.5`，上传 `xiaozhi.bin`；
5. 保存后，设备断电重启，开机请求 OTA 即可升级。

完整字段和版本一致性自查见 [OTA 接口协议](ota.md)；设备端 OTA 地址配置见 [配网与 OTA 地址](provisioning.md)。

## 8. 售后维修：整片恢复（仅调试口）

只有设备无法启动、且板上有调试串口 / USB-TTL 时才需要这一步。普通用户不要操作。

```bash
python -m esptool --chip esp32s3 -p <调试串口> -b 460800 \
  write_flash 0x0 build/merged-binary.bin
```

> 再次强调：本批设备的 USB 口只供电，不能直接用 USB 烧录。上面的 `<调试串口>` 指的是板上引出的调试口，不是 USB 口。

## 9. 调试日志（仅调试口）

如果板子引出了调试串口：

- 波特率：115200 8N1
- 启动日志中可以看到固件版本、板型、网络连接和 OTA 检查过程：

```text
Ota: Current version: 2.0.5
Ota: Current is the latest version
```

没有调试口时，用配网页面、后台日志和设备屏幕状态排查，不要反复尝试 USB 串口。

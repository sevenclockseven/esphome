# ESPHome 设备配置仓库

这是用于 ESPHome 的配置文件集合，用于管理并部署不同的设备固件。该仓库包含一个用于电能监测的设备配置以及其他设备的示例配置。

**包含的文件**

- [power-monitor.yml](power-monitor.yml)  — 电能监测设备的主配置。
- [esp-switch.yml](esp-switch.yml)    — 开关设备示例配置。
- [esp32-ble.yml](esp32-ble.yml)      — ESP32 BLE 相关示例。
- [secrets.yaml](secrets.yaml)        — 存放敏感信息（请替换为真实值）。

**简介**

`power-monitor.yml` 针对 ESP-01/01S（ESP8266）配置了 PZEM 电表、UART、固定 IP、API 加密、OTA、以及一个简单的 web_server。为安全性，明文密码已替换为 `!secret` 引用，实际密码请在 `secrets.yaml` 中设置。

**快速开始（在本机已安装 esphome CLI）**

1. 编辑 `secrets.yaml`，填写 `wifi_ssid`、`wifi_password`、`api_encryption_key`、`ota_password`、`ap_password` 等。
2. 检查配置语法：

```bash
esphome config power-monitor.yml
```

3. 编译并通过 USB/串口或 OTA 上传：

```bash
esphome run power-monitor.yml
```

或在 ESPhome Dashboard 中导入并上传。

**已做的优化（摘要）**

- 将明文密钥移入 `secrets.yaml`，在配置里使用 `!secret`。
- 修正 `web_server` 的缩进问题。
- 将功率单位从 `Wh` 改为 `W`，并把 `uptime` 更新间隔从 `1s` 调整为 `60s`，以减少设备负载。

**注意事项**

- 该配置面向 ESP-01/01S（仅 1MB Flash），某些高级功能或大库可能导致空间不足。
- `logger` 已关闭串口输出（`baud_rate: 0`）以避免与 UART 冲突；调试时可临时打开。
- 如果使用固定 IP，请确保地址与网络无冲突。

如需我进一步：更新 `secrets.yaml` 示例值、运行配置检查（需在你的机器上执行命令），或把改动提交到 Git，请告知。
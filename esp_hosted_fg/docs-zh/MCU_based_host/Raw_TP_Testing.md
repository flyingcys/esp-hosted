# 原始吞吐量测试

- 这是用于测试所需传输层（SPI 或 SDIO）吞吐量的可选功能。
- 启用后，这将绕过 Wi-Fi 流量，直接将虚拟数据流量推送到传输层，以检查当前传输的最大吞吐量。
- 此功能还将帮助您检查传输层是否正确配置。
- 这需要按照以下步骤手动烧录 ESP 固件。

## 测试原始吞吐量的步骤

- 在主机端：
    1. 转到 `esp_hosted_fg/host/stm32/common/stats.h`
	2. 通过将 `TEST_RAW_TP` 值设置为 `1` 来启用原始吞吐量测试功能。
	3. 有两个方向可以测试原始吞吐量，一次只能在一个方向（单工）上测试吞吐量。
	    - ESP 到主机：为此，将 `TEST_RAW_TP__ESP_TO_HOST` 值设置为 1
	    - 主机到 ESP：为此，将 `TEST_RAW_TP__ESP_TO_HOST` 值设置为 0
	4. 再次构建并烧录 ESP 固件。

- 在 ESP 端：
	1. 转到 `esp_hosted_fg/esp/esp_driver/network_adapter/main/stats.h`
	2. 通过将 `TEST_RAW_TP` 值设置为 `1` 来启用原始吞吐量测试功能。
	3. 有两个方向可以测试原始吞吐量，一次只能在一个方向（单工）上测试吞吐量。
	    - ESP 到主机：为此，将 `TEST_RAW_TP__ESP_TO_HOST` 值设置为 1
	    - 主机到 ESP：为此，将 `TEST_RAW_TP__ESP_TO_HOST` 值设置为 0
	4. 再次构建并烧录 ESP 固件。

**注意**
原始吞吐量测试完成后，请恢复这些配置

## 原始吞吐量数据

| ESP32 开发板 | STM32 开发板  | 传输方式  | 发送情况 | 接收情况 |
|:---------:|:------:|:----------:|:---:|:--:|
| ESP32 | STM32F412ZGT6-Nucleo 144  | SDIO | 5.22 Mbps | 5.32 Mbps |
| ESP32/ESP32S2/ESP32S3/ESP32C2/ESP32C3 | STM32F469I-Discovery  | SPI | 2.88 Mbps | 2.28 Mbps |
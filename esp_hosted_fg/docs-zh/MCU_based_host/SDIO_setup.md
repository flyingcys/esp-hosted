# 通过 SDIO 设置 Wi-Fi 连接

| 支持的目标 | ESP32 |
| ----------------- | ----- |

## 1. 设置
### 1.1 硬件设置/连接
* 在此设置中，ESP 板充当 SDIO 外设并为主机提供 Wi-Fi 功能。请如下所述将 ESP 外设连接到 STM32F412ZGT6-Nucleo 144 板的 CN8 扩展连接器。
* STM32F412ZGT6-Nucleo 144 应使用正确的输入功率额定值供电。ESP 外设和 STM32 可以使用 micro-USB/USB-C 电缆通过 USB-Hub 供电。它还用作来自主机的调试日志的 USART 连接。使用 tera term 或 minicom 等串口通信程序来打印日志。
* 即将发布的版本预计将具有：
    * MCU 端的 BT/BLE 协议栈集成
    * MCU 的 ESP32-C6 支持
    * ESP 芯片组充当主机 MCU (ESP<-->ESP)
    * 开箱即用的 LWIP 集成

#### ESP32 的硬件连接
| STM32 引脚 | ESP32 引脚 | 功能 |
|:----------:|:---------:|:--------:|
| PC8 (pin2) | IO2+[上拉](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/sd_pullup_requirements.html) | DATA0 |
| PC9 (pin4) | IO4+[上拉](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/sd_pullup_requirements.html) | DATA1 |
| PC10 (pin6) | IO12+[上拉](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/sd_pullup_requirements.html) | DATA2 |
| PC11 (pin8) | IO13+[上拉](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/sd_pullup_requirements.html) | DATA3 |
| PC12 (pin10)| IO14 | Clock |
| PD2 (pin12) | IO15+[上拉](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/sd_pullup_requirements.html) | Command |
| GND (pin13) | GND | Ground |
| PG2 (pin14) | EN | Reset ESP |

设置图像在这里。

![alt text](stm32_esp32_sdio_setup.jpg "STM32F412ZGT6-Nucleo 144 作为主机和 ESP32 作为外设的设置")

:warning: 注意：
由于 SDIO 在跳线上面临信号完整性问题，我们强烈建议**设计带有上述连接的 PCB 板**
如果这不可能
 - 使用质量好的极小（小于 5cm）跳线，所有长度相等
 - 将所有可能的地线相互连接以降低噪声
 - 至少在 5 条线上添加 10k 欧姆的外部上拉电阻：CMD、DAT0-4。我们在我们的设置中使用 51k 欧姆电阻。


## 2. ESP 外设固件
可以在 ESP 外设上加载预构建的发布二进制文件，也可以从源代码编译这些文件。以下小节解释了这两种方法。

### 2.1 加载预构建的发布二进制文件
* 从[发布](https://github.com/espressif/esp-hosted/releases)下载预构建的固件二进制文件
* 按照发布 tarball 中的 `readme.txt` 来烧录 ESP 二进制文件
* :warning: 确保使用 `Assets` 文件夹中的 `Source code (zip)` 与关联的发布版本来构建主机。
* Windows 用户可以使用 ESP Flash Programming Tool 来烧录预构建的二进制文件。
* 收集固件日志
    * 使用 minicom 或任何类似的终端仿真器，波特率为 115200，以在 UART 上获取 esp 端日志
```sh
$ minicom -D <serial_port>
```
serial_port 是检测到 ESP 芯片组的设备。例如，/dev/ttyUSB0

### 2.2 源代码编译

确保在 ESP 和主机上都检出/复制了相同的代码库（相同的 git 提交）

##### 设置 ESP-IDF
- **Windows 11 注意事项**：按照[这些说明](/esp_hosted_fg/esp/esp_driver/setup_windows11.md)设置 ESP-IDF 并构建 esp 固件。
- 您可以使用 `setup-idf.sh` 脚本安装 ESP-IDF（运行 `./setup-idf.sh -h` 以获取支持的选项）：
```sh
$ cd esp_hosted_fg/esp/esp_driver
$ ./setup-idf.sh
```
- 一旦安装了 ESP-IDF，使用以下命令设置构建环境
```sh
$ . ./esp-idf/export.sh
```

要删除 `setup-idf.sh` 安装的 ESP-IDF，您可以运行 `./remove-idf.sh` 脚本。

##### 配置、构建和烧录 SDIO ESP 固件
* 设置从机芯片组环境

```sh
$ cd network_adapter
$ rm -rf sdkconfig build
$ idf.py set-target <esp_chipset>
```
对于 SDIO，<esp_chipset> 可以是 `esp32`
* 执行以下命令来配置项目
```sh
$ idf.py menuconfig
```
* 这将打开项目配置窗口。要选择 SDIO 传输接口，请导航到 `Example Configuration ->  Transport layer -> SDIO interface -> select` 并退出 menuconfig。
* 使用以下命令编译和烧录项目。将 <serial_port> 替换为 ESP 外设的串口。
```sh
$ idf.py -p <serial_port> build flash
```
* 使用以下命令收集固件日志
```sh
$ idf.py -p <serial_port> monitor
```

## 3. 检查 SDIO 设置
- 固件日志
成功烧录后，您应该在 ESP 日志中看到以下条目：

```
[   77.877892] Features supported are:
[   77.877901]   * WLAN
[   77.877906]   * BT/BLE
[   77.877911]     - HCI over SDIO
[   77.877916]     - BT/BLE dual mode
```
- 主机日志
如果设置功能正常，您应该从 ESP 芯片组收到 `INIT` 事件

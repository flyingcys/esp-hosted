# 通过 SPI 设置 Wi-Fi 连接
## 1. 设置

| 支持的目标 | ESP32 | ESP32-S2 | ESP32-S3 | ESP32-C2 | ESP32-C3 | ESP32-C6 |
| ----------------- | ----- | -------- | -------- | -------- | -------- | -------- |

### 1.1 硬件设置/连接
* 在此设置中，ESP 板充当 SPI 外设并为主机提供 Wi-Fi 功能。请使用跳线将 ESP 板连接到 STM32F469I 板的 CN12 扩展连接器，如下所述。最好使用小长度电缆以确保信号完整性。
* STM32F469I 应使用正确的输入功率额定值供电。ESP 外设可以使用 micro-USB/USB-C 电缆通过 PC 供电。STM32 可以使用 mini-B 电缆供电。它还用作来自主机的调试日志的 USART 连接。使用 tera term 或 minicom 等串口通信程序来打印日志。
* BT/BLE 支持将在即将发布的版本中添加。

#### ESP32 的硬件连接
| STM32 引脚 | ESP32 引脚 | ESP32-S2/S3 | ESP32-C2/C3/C6 | 功能 |
|:----------:|:---------:|:--------:|:--------:|:--------:|
| PB4 (pin5) | IO19 | IO13 | IO2 | MISO |
| PA5 (pin7) | IO18 | IO12 | IO6 | CLK  |
| PB5 (pin9) | IO23 | IO11 | IO7 | MOSI |
| PA15 (pin11) | IO5 | IO10 | IO10 | CS |
| GND (pin2) | GND | GND | GND | GND |
| PC6 (pin6) | IO2 | IO2 | IO3 | Handshake |
| PC7 (pin8) | IO4 | IO4 | IO4 | Data Ready from ESP |
| PB13 (pin10) | EN | RST | RST | Reset ESP |

SPI 设置示例图像，ESP32-C6 作为从机，STM32 作为主机：
![alt text](stm_esp32_c6_setup.jpg "STM32F469I 作为主机和 ESP32-C6 作为外设的设置")

- 使用质量好的极小（小于 10cm）跳线，所有长度相等
- 可选地，在 CS 线上添加最小 10k 欧姆的外部上拉电阻，以防止总线浮动
- 对于 ESP32-S3，为避免疑问，您可以使用 [UART 端口](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s3/hw-reference/esp32s3/user-guide-devkitc-1.html#description-of-components)供电

## 2. ESP 外设设置

可以在 ESP 外设上加载预构建的发布二进制文件，也可以从源代码编译这些文件。以下小节解释了这两种方法。

### 2.1 加载预构建的发布二进制文件
- 从[发布](https://github.com/espressif/esp-hosted/releases)下载预构建的固件二进制文件
- 按照发布 tarball 中的 `readme.txt` 来烧录 ESP 二进制文件
- :warning: 确保使用 `Assets` 文件夹中的 `Source code (zip)` 与关联的发布版本来构建主机。
- Windows 用户可以使用 ESP Flash Programming Tool 来烧录预构建的二进制文件。
- 收集固件日志
    - 使用 minicom 或任何类似的终端仿真器，波特率为 115200，以在 UART 上获取 esp 端日志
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

##### 配置、构建和烧录 ESP 固件
- 设置从机芯片组环境
```
$ cd network_adapter
$ rm -rf sdkconfig build
$ idf.py set-target <esp_chipset>
```
其中 <esp_chipset> 可以是 "esp32"、"esp32s2"、"esp32s3"、"esp32c2"、"esp32c3"、"esp32c6" 之一

- 执行以下命令来配置项目
```sh
$ idf.py menuconfig
```
- 这将打开项目配置窗口。要选择 SPI 传输接口，请导航到 `Example Configuration ->  Transport layer -> SPI interface -> select` 并退出 menuconfig。

:warning: 对于 ESP32-S2/S3/C2/C3/C6，跳过以下步骤。仅对 ESP32 运行。

- 如果是 ESP32 从机，将 SPI 控制器更改为 VSPI。请导航到 `Example Configuration → SPI Configuration` 并将 `SPI controller to use` 的值更改为 `3`

要在 ESP 外设上构建和烧录应用程序，请运行

```sh
$ idf.py -p <serial_port> build flash
```

- 使用以下命令收集固件日志
```sh
$ idf.py -p <serial_port> monitor
```

## 3. 检查设置

- 固件日志
成功烧录后，您应该在 ESP 日志中看到以下条目：

```
[   77.877892] Features supported are:
[   77.877901]   * WLAN
[   77.877906]   * BT/BLE
[   77.877911]     - HCI over SPI
[   77.877916]     - BT/BLE dual mode
```

- 主机日志
如果设置功能正常，您应该从 ESP 芯片组收到类似上面的 `INIT` 事件

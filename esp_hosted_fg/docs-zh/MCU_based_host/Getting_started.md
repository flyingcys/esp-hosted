# 基于 MCU 主机的入门指南

本节详细介绍控制路径、Wi-Fi 连接和蓝牙/BLE 连接的设置。在继续之前，请确保已完成先决条件[硬件设置和编译](MCU_based_readme.md#2-setup)。

## 1. 控制路径

- 控制路径旨在设置 ESP 端的所有配置。这些配置可能与以下服务相关：
  - 将主机连接到外部 AP（Wi-Fi 路由器）
  - 获取主机连接的外部 AP 的配置
  - 设置 ESP 的最大 Wi-Fi 发射功率
  - 查询 ESP 的当前 Wi-Fi 功率
  - 配置 ESP 芯片组心跳
- 控制路径命令可以被视为建立数据路径之前的第一步
- 这是验证 ESP-Hosted 传输（如 SPI、SDIO）是否正确设置的方法
- [控制路径设计](../common/contrl_path.md#3-design)中解释了整体设计
- 底层的 [Hosted 控制路径库](../common/contrl_path.md#3-design)与平台无关，对于基于 MPU 或 MCU 的解决方案都是通用的。
  - 这使用户能够实现/模仿所有控制路径 API，就像 [Linux C 语言演示应用程序](../common/c_demo.md)一样
  - 一些示例[控制路径 API](../common/ctrl_apis.md)，如连接到站点、启动 softap，作为 [esp_hosted_fg/host/stm32/app/control/control.c](../../host/stm32/app/control/control.c) 的一部分进行演示
  - 其余 API 可以像 Linux 演示应用程序中实现的那样实现 

## 2. Wi-Fi 连接

Wi-Fi 可以配置为 `STATION` 模式、`SOFTAP` 模式或 `STATION+SOFTAP` 模式。
* **STATION 模式**
    - 此模式用于连接到外部 AP，即 Wi-Fi 路由器。考虑智能手机连接到 Wi-Fi 路由器的示例。像智能手机一样，主机作为站点运行，并通过身份验证连接到外部 AP，即 Wi-Fi 路由器。
* **SOFTAP 模式**
    - 此模式恰恰相反，主机在 ESP-Hosted 解决方案的帮助下，指示 ESP 外设创建 Wi-Fi 网络。智能手机等站点可以进行身份验证并连接到它。
* **STATION+SOFTAP 模式**
    - 这是两种模式的组合。在此模式下，主机作为站点运行并连接到外部 AP。同时，主机在 ESP 设备的帮助下可以创建 Wi-Fi 网络。

主机固件使用控制路径和数据路径提供 Wi-Fi 连接。控制路径命令使用 ESP-IDF 的 `protocomm` 层来序列化结构化控制数据，并通过主机（基于 MCU 的主机）和 ESP 外设（ESP32/ESP32-C2/ESP32-C3/ESP32-C6/ESP32-S2/ESP32-S3）之间的 SPI 传输接口进行通信。用户可以使用控制命令来构建应用程序。


### 2.1 使用 STM32 启动项目

#### 2.1.1 支持的硬件
我们已经在 STM32F469I-Discovery 板上测试了 `SPI` 传输项目，在 STM32F412ZGT6-Nucleo 144 板上测试了 `SDIO` 传输项目。如果使用的不是 STM32F469I-Discovery 板和 STM32F412ZGT6-Nucleo 144 板，则需要根据板的需求更改 SDIO、SPI、USART 等外设。

| ESP32 开发板 | STM32 开发板  | 传输方式  |
|:---------:|:------:|:----------:|
| ESP32 | STM32F412ZGT6-Nucleo 144  | SDIO |
| ESP32/S2/S3/C2/C3/C6 | STM32F469I-Discovery  | SPI |

:warning: <code>**注意1：** 对于 SDIO，在选择 ESP 模块时请查看[上拉要求](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/sd_pullup_requirements.html)</code>

#### 2.1.2 执行后续步骤需要 STM32CubeIDE。

* 在 `ESP-Hosted` git 克隆目录之外创建一个 workspace_directory。
* 在 STM32CubeIDE 中浏览并打开 Workspace 目录。打开 STM32CubeIDE 需要几秒钟。
* 从 `Information Center` 选项卡中，从现有的 STM32CubeMX 配置文件（即 ioc 文件选项）中选择 `Start new project`。打开对话框需要几秒钟。在 STM32CubeMX .ioc 文件字段中，从 `</path/to/esp_hosted>/esp_hosted_fg/host/stm32/proj/<transport>` 目录中选择适当的 .ioc 文件。
* 对于 SPI 传输：
```
对于 ESP32 外设：选择 stm_spi_host_v1.ioc 文件
对于 ESP32-C2/ESP32-C3/ESP32-C6/ESP32-S2/ESP32-S3 外设：选择 stm_spi_host_v2.ioc 文件
```
* 对于 SDIO 传输：
```
对于 ESP32 外设：选择 stm_sdio_host.ioc 文件
```
* 选择文件后，单击 `Open` 和 `Finish`。新对话框将作为 Open Associated Perspective 打开，单击 `Yes`。可能需要 2-3 分钟才能打开。
* 关闭 ioc 选项卡，然后关闭 STM32CubeIDE 并单击 `exit`。
* 对于 Linux 和 Mac 开发主机，在终端中运行
```
$ cd </path/to/esp_hosted>/esp_hosted_fg/host/stm32/proj
$ bash ./prepare_project.sh <transport> </path/to/workspace_directory>
```
对于基于 Windows 的系统，打开 "cmd.exe" 或 Windows Power Shell 并运行 -
```
> cd <path\to\esp_hosted>\esp_hosted_fg\host\stm32\proj
> prepare_project.bat <transport> <path\to\workspace_directory>
```
这将把项目配置文件复制到 workspace_directory

* 使用 workspace_directory 作为工作空间重新打开 STM32CubeIDE。
* 如果有，忽略 `Problems` 选项卡下的所有警告。
* 按照下面的[用户配置参数](#22-用户配置参数)部分配置所有构建变量。变量 `CODE_BASE` 应该已经填充。所有参数都是必填的。请注意，配置参数的每次后续更改都需要如下所述的清理构建。
* 从 `menu -> Project` 中取消选中 `Build Automatically`，并将项目清理构建为 `Project menu -> Clean -> clean`。
* 如果尚未连接，请将 STM32 板连接到您的机器。
* 在烧录项目之前，打开 Tera Term 或 minicom 以在项目烧录后查看 STM32 调试日志。
```
$ minicom -D /dev/ttyACM0
```
注意：对于 Linux 使用 /dev/ttyACM0，对于 Mac 使用 /dev/cu.usbmodemXXXXXX，对于 Windows 开发主机使用 COM 端口。使用的波特率为 115200。奇偶校验位配置为 8N1。

* 在 STM32CubeIDE 中，转到 `Project Explorer`，右键单击 `stm_<transport>_host` 项目。然后 `menu -> Run -> Run as -> STM32 Cortex-M C/C++ Application`。这将打开编辑配置框，单击 `OK`。
如果需要调试，也可以选择使用 `Debug as` 选项。

STM32CubeIDE 中 `Console` 选项卡上的预期输出如下：

```
Download in Progress:

File download complete
Time elapsed during download operation: 00:00:02.277

Verifying ...

Download verified successfully

Debugger connection lost.
Shutting down...
```

* tera term 或 minicom 上的预期输出日志将类似于以下内容：

```
+-----------------------------------+-------------------------------------------+
|           Parameters              |             Values                        |
+-----------------------------------+-------------------------------------------+
|      INPUT__OPERATING_MODE        |             STATION+SOFTAP                |
|      INPUT_GET_AP_SCAN_LIST       |             yes                           |
+-----------------------------------+-------------------------------------------+
|            SOFTAP                 |                                           |
+-----------------------------------+-------------------------------------------+
|        INPUT_SOFTAP__SSID         |             ESPWifi                       |
|       INPUT_SOFTAP_PASSWORD       |             ESPWifi@123                   |
|      INPUT_SOFTAP_BANDWIDTH       |             HT40                          |
|       INPUT_SOFTAP_CHANNEL        |             1                             |
|      INPUT_SOFTAP_ENCRYPTION      |             WPA2_PSK                      |
|      INPUT_SOFTAP_MAX_CONN        |             4                             |
|     INPUT_SOFTAP_SSID_HIDDEN      |             no                            |
|       INPUT_SOFTAP_SRC_IP         |             192.168.2.1                   |
|      INPUT_SOFTAP_ARP_DEST_IP     |             192.168.2.22                  |
+-----------------------------------+-------------------------------------------+
|            STATION                |                                           |
+-----------------------------------+-------------------------------------------+
|        INPUT_STATION__SSID        |             MyWifi                        |
|       INPUT_STATION_BSSID         |                                           |
|   INPUT_STATION_IS_WPA3_SUPPORTED |             no                            |
|      INPUT_STATION_PASSWORD       |             MyWifiPass@123                |
|       INPUT_STATION_SRC_IP        |             192.168.1.233                 |
|     INPUT_STATION_ARP_DEST_IP     |             192.168.1.203                 |
+-----------------------------------+-------------------------------------------+
Scanned Neighbouring AP list
+----------------------------------+----------------------+---------+---------+---------------+
|                 SSID             |         BSSID        |   rssi  | channel | Auth mode     |
+----------------------------------+----------------------+---------+---------+---------------+
| MyWifi                           | c4:e9:84:24:8b:14    | -10     | 10      | 3             |
| Jupiter                          | 00:1e:a6:27:f2:70    | -86     | 9       | 3             |
| Saturn                           | d8:47:32:50:e1:62    | -90     | 4       | 3             |
| Pluto                            | d8:47:32:50:79:8e    | -91     | 7       | 4             |
| Mars                             | 98:de:d0:83:8f:36    | -93     | 9       | 4             |
| Venus                            | 60:e3:27:92:82:b0    | -94     | 6       | 3             |
| Mercury                          | 84:1b:5e:3c:c2:46    | -95     | 6       | 4             |
+----------------------------------+----------------------+---------+---------+---------------+
Station mode: ssid: MyWifi passwd MyWifiPass@123
Station's MAC address is 3c:71:bf:9a:c2:44
Connected to MyWifi
SoftAP mode: ssid: ESPWifi passwd ESPWifi@123
SoftAP's MAC address is 3c:71:bf:9a:c2:45
started ESPWifi softAP
```

### 2.2 用户配置参数

主机固件具有基本的用户配置参数。用户需要手动配置这些值。在 `Project Explorer` 选项卡下单击 `stm_<transport>_host`。然后 `menu -> Project -> Properties -> C/C++ Build -> Build Variables -> < select variable> -> Edit -> OK -> Apply`。

构建变量如下：

| 序号 | 参数 | 类型 | 描述 |
|:-------:|:----------|:----:|:----------|
|1| CODE_BASE | 目录路径 | `ESP-Hosted` 克隆目录的绝对路径。 |
|2| INPUT__OPERATING_MODE | 字符串 | 操作模式为 `STATION`、`SOFTAP` 或 `STATION+SOFTAP`。|
|3| INPUT_GET_AP_SCAN_LIST | 字符串 | 获取可用 AP 列表。（"yes" 或 "no"） |
|4| INPUT_SOFTAP__SSID | 字符串 | softAP 的 SSID。例如 "ESPWifi" |
|5| INPUT_SOFTAP_PASSWORD | 字符串 | softAP 的密码。密码长度应为 8~64 字节 ASCII。例如 "ESPWifi@123" |
|6| INPUT_SOFTAP_BANDWIDTH | 字符串 | 设置 ESP softAP 的带宽（HT20 或 HT40） |
|7| INPUT_SOFTAP_CHANNEL | 字符串 | 信道 ID（范围：1 到 11）|
|8| INPUT_SOFTAP_ENCRYPTION | 字符串 | 加密模式。（OPEN、WPA_PSK、WPA2_PSK、WPA_WPA2_PSK） |
|9| INPUT_SOFTAP_MAX_CONN | 字符串 | 可以连接到 ESP softAP 的最大站点数（范围：1 到 10） |
|10| INPUT_SOFTAP_SSID_HIDDEN | 字符串 | SoftAP 是否应广播其 SSID（"yes"：广播 SSID，"no"：不广播 SSID）
|11| INPUT_SOFTAP_SRC_IP | 字符串 | softAP 模式下主机的源 IP（IPv4）地址。 |
|12| INPUT_SOFTAP_ARP_DEST_IP | 字符串 | 连接到主机的站点的目标 IP（IPv4）地址。 |
|13| INPUT_STATION__SSID | 字符串 | 站点的 SSID。例如 "MyWifi" |
|14| INPUT_STATION_BSSID | 字符串 | AP 的 MAC 地址，用于区分 AP，以防多个 AP 具有相同的 SSID。如果 MAC 地址未知，用户可以输入 "" 即空字符串。 |
|15| INPUT_STATION_IS_WPA3_SUPPORTED | 字符串 | AP 上存在的 wpa3 请求者的状态。（"yes"：支持，"no"：不支持） |
|16| INPUT_STATION_PASSWORD | 字符串 | AP 的密码。密码长度应为 8~64 字节 ASCII。例如 "MyWifi@123" |
|17| INPUT_STATION_SRC_IP | 字符串 | 站点模式下主机的源 IP（IPv4）地址。|
|18| INPUT_STATION_ARP_DEST_IP | 字符串 | 主机连接到的 AP 的目标 IP（IPv4）地址。|

#### 注意：
所有字符串参数都应该用双引号括起来。

验证 `menu -> Project -> Properties -> Resource -> Linked Resources -> Path Variables -> CODE_BASE` 中的 `CODE_BASE` 变量是否指向 git 克隆目录。

如果文件夹图标上有警告标志，则表示 STM32CubeIDE 尚未正确配置该变量。在这种情况下，使用 `Edit -> Click On Folder -> <Path/to/esp_hosted> -> Open -> OK` 重新配置它。警告标志现在应该消失了。现在单击 `Apply and Close`。

## 2.3 ARP 测试：

使用最小的网络存根，此项目测试了 arping。
一旦 STM32 和 ESP 外设之间建立连接，就可以为该接口测试 ARP。

### 2.3.1 源自 STM32 的 ARP 请求
对于站点模式，`INPUT_STATION_SRC_IP` 用作 STM32 IPv4 地址，`INPUT_STATION_ARP_DEST_IP` 被视为目标 IPv4 地址。这可以配置为您的机器的 IPv4 地址。
对于 softAP 模式，`INPUT_SOFTAP_SRC_IP` 将用作 STM32 IPv4 地址，`INPUT_SOFTAP_ARP_DEST_IP` 用作目标 IPv4 地址。

**请注意**，
1. 在 softAP 模式下，目前仅支持静态 IPv4 地址。您可以使用您的机器连接到 softAP 并分配静态地址作为 `INPUT_SOFTAP_ARP_DEST_IP`。
2. 配置的 IP 地址位于该接口的同一子网中。

ARP 请求将在 softAP 和站点网络上每秒左右触发一次。接收时显示 ARP 响应。在 minicom 上，通常应打印如下：
```
ARP_RSP_RCVD: XX bytes from 192.168.1.203 (58:a0:23:86:2a:c4)
```

### 2.3.2 来自 STM32 的 ARP 响应
在站点模式下，可以从连接到 `INPUT_STATION__SSID` 的站点触发 ARP 请求。要启动 arping 请求，请使用 ARP 目标作为 `INPUT_STATION_SRC_IP`。例如，
```
sudo arping 192.168.1.233
```
同样，对于 softAP 模式，您需要从 ESP 连接到 Wi-Fi，`INPUT_SOFTAP__SSID`。触发命令，
```
sudo arping 192.168.2.1
```
在 STM32 中收到的 ARP 请求在 minicom 上显示如下：
```
ARP_REQ_RCVD: XX bytes from 192.168.1.205 (a0:88:b4:e5:d5:38)
```
为收到的请求触发 ARP 响应。您应该能够在您的机器上看到 ARP 响应，如下所示：
```
XX bytes from 3c:71:bf:9a:bc:b8 (192.168.1.233): index=0 time=199.144 msec
```

## 2.4 原始吞吐量测试：

有关原始吞吐量，请查看 [Raw_TP_Testing.md](./Raw_TP_Testing.md)

## 3. BT/BLE 连接
蓝牙和 BLE 处理可以轻松移植。移植详细信息可以在 [README.md](../../README.md) 的 [ 1.5.2 MCU 主机](../../README.md#152-mcu-host) 中找到

## 4. OTA 操作

OTA（空中升级）更新执行以下操作。
* 擦除 ESP 的 ota flash 分区
* 从 URL 下载块并将该块写入 flash，逐个写入，直到写入整个二进制文件
* 验证 flash 中完整写入的二进制文件
* 将新写入的 OTA 分区设置为引导分区
* 5 秒后重新启动 ESP

OTA 也可以类似于为 Linux 提供的演示应用程序进行移植。这在 C 和 python 中可用。
有关更多详细信息，请遵循[基于 Linux 的 OTA 更新文档](../Linux_based_host/ota_update.md)。

## 5. MCU 中控制路径 API 的限制
- 异步 API 未在 MCU 中测试，因为在受限的 MCU 环境中难以实现
- OTA 更新不像基于 Linux 的演示应用程序那样直接支持，因为，
  - ESP 二进制文件使用目录结构路径存储在 Linux 中，MCU 中没有这样的路径
  - 空间限制 - MCU 通常是低空间设备
  - 但是，在[基于 Python 的 Linux 应用程序](../Linux_based_host/ota_update.md#python-implementation)中展示了基于分块 HTTP 的 OTA 更新 \
用户可以使用类似的 HTTP 客户端库和分块文件传输来进行 OTA 更新。

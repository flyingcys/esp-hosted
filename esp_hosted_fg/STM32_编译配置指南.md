# STM32 Host 编译配置指南

## 概述

ESP-Hosted 项目的 `host/stm32` 部分是基于 STM32 微控制器的主机端实现，支持通过 SPI 或 SDIO 接口与 ESP 外设进行通信，提供 Wi-Fi 和蓝牙功能。

## 1. 开发环境准备

### 1.1 必需软件

#### 1.1.1 STM32CubeIDE
- 下载并安装最新版本的 STM32CubeIDE
- 官方下载地址：[STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html#get-software)

#### 1.1.2 串口调试工具
- **Linux/Mac**: minicom
  ```bash
  sudo apt install arping   # Ubuntu
  sudo apt install minicom # 串口工具
  ```
- **Windows**: Tera Term

#### 1.1.3 网络测试工具
- **Arping**: 用于测试网络连接
- **Linux**: `sudo apt install arping`
- **Windows**: [下载 arping 工具](https://elifulkerson.com/projects/arp-ping.php)

### 1.2 硬件支持

| ESP32 芯片 | STM32 开发板 | 传输接口 |
|:----------:|:------------:|:--------:|
| ESP32 | STM32F412ZGT6-Nucleo 144 | SDIO |
| ESP32/S2/S3/C2/C3/C6 | STM32F469I-Discovery | SPI |

## 2. 项目结构说明

```
host/stm32/
├── LICENSE                    # 许可证文件
├── app/                       # 应用程序代码
│   ├── app_main.c            # 主应用文件
│   ├── app_main.h
│   ├── app_main_api.c        # API实现
│   ├── app_main_api.h
│   ├── control/              # 控制路径实现
│   └── data/                 # 数据路径实现
├── common/                   # 通用组件
├── driver/                   # 驱动程序
│   └── transport/
│       ├── sdio/            # SDIO传输驱动
│       └── spi/             # SPI传输驱动
├── port/                     # 平台适配层
└── proj/                     # 项目配置文件
    ├── prepare_project.sh    # Linux项目准备脚本
    ├── prepare_project.bat   # Windows项目准备脚本
    ├── sdio/                 # SDIO项目模板
    │   ├── .cproject
    │   ├── .project
    │   └── stm_sdio_host.ioc
    └── spi/                  # SPI项目模板
        ├── .cproject
        ├── .project
        ├── stm_spi_host_v1.ioc  # ESP32专用
        └── stm_spi_host_v2.ioc  # ESP32-C2/C3/C6/S2/S3专用
```

## 3. 编译配置步骤

### 3.1 准备工作

1. **克隆代码仓库**
   ```bash
   git clone --recurse-submodules <esp-hosted-repository-url>
   cd esp-hosted
   git submodule update --init --recursive
   ```

2. **创建工作空间目录**
   ```bash
   mkdir ~/stm32_workspace
   ```

### 3.2 STM32CubeIDE 项目配置

#### 3.2.1 导入 IOC 文件

1. 启动 STM32CubeIDE，选择上面创建的工作空间目录
2. 在 `Information Center` 标签页选择 `Start new project` → `from existing STM32CubeMX configuration file`
3. 根据传输接口和ESP芯片选择对应的 `.ioc` 文件：

   **SPI 传输接口:**
   - ESP32: 选择 `host/stm32/proj/spi/stm_spi_host_v1.ioc`
   - ESP32-C2/C3/C6/S2/S3: 选择 `host/stm32/proj/spi/stm_spi_host_v2.ioc`

   **SDIO 传输接口:**
   - ESP32: 选择 `host/stm32/proj/sdio/stm_sdio_host.ioc`

4. 点击 `Open` 和 `Finish`
5. 关闭 ioc 标签页和 STM32CubeIDE

#### 3.2.2 运行配置脚本

**Linux/Mac:**
```bash
cd /path/to/esp-hosted/esp_hosted_fg/host/stm32/proj
bash ./prepare_project.sh <transport> /path/to/workspace_directory
```

**Windows:**
```cmd
cd <path\to\esp-hosted>\esp_hosted_fg\host\stm32\proj
prepare_project.bat <transport> <path\to\workspace_directory>
```

其中 `<transport>` 可以是 `spi` 或 `sdio`

#### 3.2.3 重新打开项目

1. 重新启动 STM32CubeIDE，选择工作空间目录
2. 忽略 `Problems` 标签页中的所有警告

### 3.3 构建变量配置

在 STM32CubeIDE 中配置构建变量：
`Project Explorer` → 右键点击项目 → `Properties` → `C/C++ Build` → `Build Variables`

#### 3.3.1 必需的构建变量

| 序号 | 参数名 | 类型 | 描述 | 示例值 |
|:----:|:--------|:----:|:-----|:-------|
|1| CODE_BASE | Directory | ESP-Hosted 克隆目录的绝对路径 | /home/user/esp-hosted/esp_hosted_fg |
|2| INPUT__OPERATING_MODE | String | 操作模式 | "STATION+SOFTAP" |
|3| INPUT_GET_AP_SCAN_LIST | String | 获取AP扫描列表 | "yes" |
|4| INPUT_SOFTAP__SSID | String | SoftAP SSID | "ESPWifi" |
|5| INPUT_SOFTAP_PASSWORD | String | SoftAP密码 (8-64字符) | "ESPWifi@123" |
|6| INPUT_SOFTAP_BANDWIDTH | String | SoftAP带宽 | "HT40" |
|7| INPUT_SOFTAP_CHANNEL | String | 信道ID (1-11) | "1" |
|8| INPUT_SOFTAP_ENCRYPTION | String | 加密模式 | "WPA2_PSK" |
|9| INPUT_SOFTAP_MAX_CONN | String | 最大连接数 (1-10) | "4" |
|10| INPUT_SOFTAP_SSID_HIDDEN | String | SSID是否隐藏 | "no" |
|11| INPUT_SOFTAP_SRC_IP | String | Host在SoftAP模式下的IP | "192.168.2.1" |
|12| INPUT_SOFTAP_ARP_DEST_IP | String | SoftAP模式下目标IP | "192.168.2.22" |
|13| INPUT_STATION__SSID | String | 要连接的AP SSID | "MyWifi" |
|14| INPUT_STATION_BSSID | String | AP的MAC地址(可选) | "" |
|15| INPUT_STATION_IS_WPA3_SUPPORTED | String | WPA3支持 | "no" |
|16| INPUT_STATION_PASSWORD | String | AP密码 (8-64字符) | "MyWifiPass@123" |
|17| INPUT_STATION_SRC_IP | String | Host在Station模式下的IP | "192.168.1.233" |
|18| INPUT_STATION_ARP_DEST_IP | String | Station模式下目标IP | "192.168.1.203" |

**注意：** 所有字符串参数都必须用双引号包围。

#### 3.3.2 操作模式说明

- **STATION**: 连接到外部AP（如路由器）
- **SOFTAP**: 创建Wi-Fi热点
- **STATION+SOFTAP**: 同时支持连接外部AP和创建热点

### 3.4 编译和烧录

1. **构建项目**
   - 取消勾选 `Project` → `Build Automatically`
   - 执行清理构建：`Project` → `Clean` → `Clean`

2. **连接STM32开发板**
   - 通过USB连接STM32开发板到PC

3. **打开串口终端**
   ```bash
   minicom -D /dev/ttyACM0  # Linux
   # 波特率：115200，数据位：8N1
   ```

4. **烧录程序**
   - 右键点击项目 → `Run As` → `STM32 Cortex-M C/C++ Application`
   - 点击 `OK` 开始烧录

## 4. 硬件连接

### 4.1 SPI 连接 (STM32F469I + ESP32系列)

| STM32 引脚 | ESP32 | ESP32-S2/S3 | ESP32-C2/C3/C6 | 功能 |
|:----------:|:-----:|:--------:|:--------:|:----:|
| PB4 (pin5) | IO19 | IO13 | IO2 | MISO |
| PA5 (pin7) | IO18 | IO12 | IO6 | CLK |
| PB5 (pin9) | IO23 | IO11 | IO7 | MOSI |
| PA15 (pin11) | IO5 | IO10 | IO10 | CS |
| GND (pin2) | GND | GND | GND | GND |
| PC6 (pin6) | IO2 | IO2 | IO3 | Handshake |
| PC7 (pin8) | IO4 | IO4 | IO4 | Data Ready |
| PB13 (pin10) | EN | RST | RST | Reset |

### 4.2 SDIO 连接 (STM32F412ZGT6 + ESP32)

| STM32 引脚 | ESP32 引脚 | 功能 |
|:----------:|:---------:|:----:|
| PC8 (pin2) | IO2+上拉电阻 | DATA0 |
| PC9 (pin4) | IO4+上拉电阻 | DATA1 |
| PC10 (pin6) | IO12+上拉电阻 | DATA2 |
| PC11 (pin8) | IO13+上拉电阻 | DATA3 |
| PC12 (pin10) | IO14 | CLK |
| PD2 (pin12) | IO15+上拉电阻 | CMD |
| GND (pin13) | GND | GND |
| PG2 (pin14) | EN | Reset |

**注意：** SDIO需要在CMD、DAT0-3线上添加10kΩ上拉电阻。

## 5. ESP 外设固件准备

### 5.1 使用预编译固件

1. 从 [ESP-Hosted Releases](https://github.com/espressif/esp-hosted/releases) 下载预编译固件
2. 按照 `readme.txt` 中的说明烧录ESP固件
3. 使用串口工具查看ESP日志：
   ```bash
   minicom -D /dev/ttyUSB0  # 波特率115200
   ```

### 5.2 从源码编译

1. **设置ESP-IDF环境**
   ```bash
   cd esp_hosted_fg/esp/esp_driver
   ./setup-idf.sh
   source ./esp-idf/export.sh
   ```

2. **配置和编译**
   ```bash
   cd network_adapter
   rm -rf sdkconfig build
   idf.py set-target <esp_chipset>  # esp32, esp32s2, esp32s3, esp32c2, esp32c3, esp32c6
   idf.py menuconfig
   ```

3. **选择传输接口**
   - 在menuconfig中导航到：`Example Configuration` → `Transport layer`
   - 选择 `SPI interface` 或 `SDIO interface`

4. **编译和烧录**
   ```bash
   idf.py -p <serial_port> build flash
   idf.py -p <serial_port> monitor
   ```

## 6. 验证和测试

### 6.1 预期输出

**STM32 串口输出示例：**
```
+-----------------------------------+-------------------------------------------+
|           Parameters              |             Values                        |
+-----------------------------------+-------------------------------------------+
|      INPUT__OPERATING_MODE        |             STATION+SOFTAP                |
|      INPUT_GET_AP_SCAN_LIST       |             yes                           |
+-----------------------------------+-------------------------------------------+
Station mode: ssid: MyWifi passwd MyWifiPass@123
Station's MAC address is 3c:71:bf:9a:c2:44
Connected to MyWifi
SoftAP mode: ssid: ESPWifi passwd ESPWifi@123
SoftAP's MAC address is 3c:71:bf:9a:c2:45
started ESPWifi softAP
```

**ESP 固件日志示例：**
```
[   77.877892] Features supported are:
[   77.877901]   * WLAN
[   77.877906]   * BT/BLE
[   77.877911]     - HCI over SPI/SDIO
[   77.877916]     - BT/BLE dual mode
```

### 6.2 ARP 测试

#### 6.2.1 从STM32发起ARP请求
- Station模式：使用 `INPUT_STATION_SRC_IP` 作为源IP，`INPUT_STATION_ARP_DEST_IP` 作为目标IP
- SoftAP模式：使用 `INPUT_SOFTAP_SRC_IP` 作为源IP，`INPUT_SOFTAP_ARP_DEST_IP` 作为目标IP

#### 6.2.2 响应STM32的ARP请求
**Station模式测试：**
```bash
sudo arping 192.168.1.233
```

**SoftAP模式测试：**
```bash
sudo arping 192.168.2.1
```

## 7. 常见问题和解决方案

### 7.1 编译问题

1. **CODE_BASE变量未正确设置**
   - 检查 `Project Properties` → `Resource` → `Linked Resources` → `Path Variables`
   - 确保 `CODE_BASE` 指向正确的git克隆目录

2. **构建变量缺失**
   - 确保所有必需的构建变量都已正确配置
   - 所有字符串参数必须用双引号包围

### 7.2 硬件连接问题

1. **SPI通信失败**
   - 检查跳线连接是否正确
   - 使用短且质量好的跳线（<10cm）
   - 在CS线上添加10kΩ上拉电阻

2. **SDIO通信失败**
   - 确保在CMD和DAT0-3线上添加了上拉电阻
   - 使用更短的跳线（<5cm）
   - 建议设计PCB板而不是使用跳线

### 7.3 网络配置问题

1. **无法连接到AP**
   - 检查SSID和密码是否正确
   - 确认AP支持的加密方式

2. **IP配置问题**
   - 确保IP地址在正确的子网中
   - Station和SoftAP使用不同的IP段

## 8. 性能优化建议

### 8.1 时钟配置
- 默认时钟为了简化而设置较低
- 基本功能验证后，建议在STM32CubeIDE中调整SPI时钟频率

### 8.2 网络栈集成
- 当前网络栈开放给用户移植
- 未来版本将提供lwip集成示例
- 可参考社区移植示例：[stm32-lwip-esp-hosted](https://github.com/drorgl/stm32-lwip-esp-hosted)

## 9. 限制和注意事项

### 9.1 MCU平台限制
- 异步API在MCU上未经测试
- OTA更新需要HTTP客户端库支持
- 空间受限的MCU设备需要特别注意内存使用

### 9.2 未来计划
- BT/BLE栈集成
- ESP32-C6 MCU支持
- ESP作为Host MCU (ESP<-->ESP)
- 开箱即用的LWIP集成

## 10. 相关文档

- [MCU架构文档](docs/MCU_based_host/MCU_based_architecture.md)
- [SPI设置详细说明](docs/MCU_based_host/SPI_setup.md)  
- [SDIO设置详细说明](docs/MCU_based_host/SDIO_setup.md)
- [控制路径API](docs/common/ctrl_apis.md)
- [原始吞吐量测试](docs/MCU_based_host/Raw_TP_Testing.md)
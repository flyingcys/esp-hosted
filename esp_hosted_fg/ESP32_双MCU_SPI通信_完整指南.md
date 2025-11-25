# ESP32 双MCU SPI通信完整指南

基于 ESP-Hosted 框架的 ESP32-S3 主机 + ESP32-C3 从机 SPI 通信方案

## 目录

- [1. 项目架构概述](#1-项目架构概述)
- [2. 硬件准备与连接](#2-硬件准备与连接)
- [3. 开发环境准备](#3-开发环境准备)
- [4. ESP32-C3 从机固件编译](#4-esp32-c3-从机固件编译)
- [5. ESP32-S3 主机应用编译](#5-esp32-s3-主机应用编译)
- [6. 烧录与测试](#6-烧录与测试)
- [7. 性能优化配置](#7-性能优化配置)
- [8. 故障排除](#8-故障排除)
- [9. 进阶应用](#9-进阶应用)

## 1. 项目架构概述

### 1.1 系统架构

```
┌─────────────────────┐    SPI Full-Duplex    ┌─────────────────────┐
│    ESP32-S3         │ ←─────────────────────→ │    ESP32-C3         │
│   (Host MCU)        │                        │  (Slave/Co-proc)    │
│                     │                        │                     │
│  esp-hosted-mcu     │                        │  esp_hosted_ng      │
│  ┌───────────────┐  │                        │  ┌───────────────┐  │
│  │ Wi-Fi Remote  │  │                        │  │ Wi-Fi Driver  │  │
│  │ BT Remote     │  │                        │  │ BT Controller │  │
│  │ RPC Client    │  │                        │  │ RPC Server    │  │
│  └───────────────┘  │                        │  └───────────────┘  │
│                     │                        │                     │
│  应用层 (iperf等)    │                        │  网络适配器固件      │
└─────────────────────┘                        └─────────────────────┘
```

### 1.2 通信原理

- **控制通道**: 通过 RPC (Remote Procedure Call) 进行 Wi-Fi 和蓝牙控制
- **数据通道**: 网络数据包直接透传，无需序列化
- **传输协议**: SPI Full-Duplex 模式，支持同时收发
- **流控机制**: 通过 Handshake 和 Data Ready 信号进行流控

### 1.3 项目组件说明

#### ESP-Hosted-MCU (主机端)
- 位置: `/home/share/samba/espressif/esp-host/esp-hosted-mcu/`
- 功能: 为 MCU 提供 Wi-Fi 和蓝牙功能
- 支持: ESP32 全系列作为主机

#### ESP-Hosted-NG (从机端)  
- 位置: `/home/share/samba/espressif/esp-host/esp-hosted/esp_hosted_ng/`
- 功能: 网络适配器固件，运行在从机上
- 支持: ESP32, ESP32-S2/S3, ESP32-C2/C3/C5/C6

## 2. 硬件准备与连接

### 2.1 硬件清单

- **主机**: ESP32-S3 开发板 (任意型号)
- **从机**: ESP32-C3 开发板 (任意型号)
- **连接线**: 杜邦线若干 (建议使用高质量短线)
- **电源**: 独立供电或 USB 供电

### 2.2 SPI 接线图

```
ESP32-S3 (Host)           ESP32-C3 (Slave)
─────────────────         ─────────────────
GPIO12 (CLK)      ←────→  GPIO6  (CLK)
GPIO11 (MOSI)     ────→   GPIO7  (MOSI)  
GPIO13 (MISO)     ←────   GPIO2  (MISO)
GPIO10 (CS)       ────→   GPIO10 (CS)
GPIO17 (Handshake)←────   GPIO3  (Handshake)
GPIO4  (DataReady)←────   GPIO4  (DataReady)
GPIO5  (Reset)    ────→   EN/RST (Reset)
GND               ←────→  GND
3.3V              ────→   3.3V
```

### 2.3 接线注意事项

**重要提示**:
- 确保两个设备共地 (GND 连接)
- 使用尽可能短的连线 (< 10cm)
- 避免信号线交叉，减少干扰
- 确保电源稳定供应

**信号完整性**:
- 测试阶段建议使用 5MHz 时钟频率
- 生产环境可逐步提升到最大支持频率
- 必要时可在信号线上串联小电阻 (22-47Ω)

## 3. 开发环境准备

### 3.1 ESP-IDF 安装

选择以下方式之一安装 ESP-IDF:

#### 方法1: 自动安装脚本

**Linux/macOS (bash)**:
```bash
cd /home/share/samba/espressif/esp-host/esp-hosted-mcu
bash docs/setup_esp_idf__latest_stable__linux_macos.sh
```

**Linux/macOS (fish)**:
```fish
cd /home/share/samba/espressif/esp-host/esp-hosted-mcu
fish docs/setup_esp_idf__latest_stable__linux_macos.fish
```

#### 方法2: 手动安装
参考官方文档: [ESP-IDF 快速入门](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/index.html)

### 3.2 环境验证

```bash
# 验证 ESP-IDF 安装
idf.py --version

# 验证串口权限 (Linux)
ls -l /dev/ttyUSB* /dev/ttyACM*
sudo usermod -a -G dialout $USER  # 需要重新登录
```

## 4. ESP32-C3 从机固件编译

### 4.1 创建从机项目

```bash
# 进入工作目录
cd /home/share/samba/espressif/esp-host

# 从模板创建项目
idf.py create-project-from-example "espressif/esp_hosted:slave" esp32c3_slave

# 进入项目目录
cd esp32c3_slave

# 设置目标芯片
idf.py set-target esp32c3
```

### 4.2 从机配置

```bash
# 打开配置菜单
idf.py menuconfig
```

**关键配置路径**:
```
Example Configuration
└── Bus Config in between Host and Co-processor
    └── Transport layer
        └── 选择 "SPI Full-duplex"
            └── SPI Full-duplex Configuration
                ├── SPI mode: 3 (推荐)
                ├── Clock frequency: 5000000 (5MHz, 测试用)
                ├── Enable checksum: Yes (推荐)
                └── GPIO Configuration:
                    ├── CLK GPIO: 6
                    ├── MOSI GPIO: 7  
                    ├── MISO GPIO: 2
                    ├── CS GPIO: 10
                    ├── Handshake GPIO: 3
                    └── Data Ready GPIO: 4
```

### 4.3 从机编译与烧录

```bash
# 编译固件
idf.py build

# 查看从机串口
ls /dev/tty* | grep -E "(USB|ACM)"

# 烧录固件 (替换 /dev/ttyUSB1 为实际串口)
idf.py -p /dev/ttyUSB1 flash

# 查看启动日志
idf.py -p /dev/ttyUSB1 monitor
```

**预期从机启动日志**:
```
I (492) fg_mcu_slave: *********************************************************************
I (501) fg_mcu_slave:                 ESP-Hosted-MCU Slave FW version :: X.Y.Z
I (511) fg_mcu_slave:                 Transport used :: SPI
I (520) fg_mcu_slave: *********************************************************************
I (529) fg_mcu_slave: Supported features are:
I (534) fg_mcu_slave: - WLAN over SPI
I (538) h_bt: - BT/BLE
I (541) h_bt:    - HCI Over SPI
I (545) h_bt:    - BLE only
```

## 5. ESP32-S3 主机应用编译

### 5.1 选择示例应用

我们使用 ESP-IDF 的 iperf 示例作为基础:

```bash
# 复制 iperf 示例到工作目录
cp -r $IDF_PATH/examples/wifi/iperf esp32s3_host
cd esp32s3_host

# 设置目标芯片
idf.py set-target esp32s3
```

### 5.2 添加 ESP-Hosted 组件

```bash
# 添加必要组件
idf.py add-dependency "espressif/esp_wifi_remote"
idf.py add-dependency "espressif/esp_hosted"
```

### 5.3 修改组件配置

编辑 `main/idf_component.yml`，注释掉冲突的组件:

```yaml
# ------- 删除或注释以下块 ---------
# espressif/esp-extconn:
#   version: "~0.1.0"
#   rules:
#     - if: "target in [esp32p4]"
# -----------------------------------
```

### 5.4 主机配置

```bash
# 打开配置菜单
idf.py menuconfig
```

**关键配置路径**:
```
Component config
└── ESP-Hosted config
    ├── Transport layer: SPI Full-duplex
    ├── Slave chipset: ESP32-C3
    └── SPI Configuration
        ├── SPI Clock Freq (MHz): 5 (测试用)
        ├── SPI Mode: 3
        ├── Enable checksum: Yes
        └── GPIO Configuration:
            ├── CLK GPIO: 12
            ├── MOSI GPIO: 11
            ├── MISO GPIO: 13
            ├── CS GPIO: 10
            ├── Handshake GPIO: 17
            ├── Data Ready GPIO: 4
            └── Reset GPIO: 5
```

**Wi-Fi 远程配置** (可选优化):
```
Component config
└── Wi-Fi Remote
    └── Wi-Fi configuration
        ├── Wi-Fi Static RX Buffer Num: 16
        ├── Wi-Fi Dynamic RX Buffer Num: 64
        ├── Wi-Fi Dynamic TX Buffer Num: 64
        ├── Wi-Fi AMPDU TX Enable: Yes
        └── Wi-Fi AMPDU RX Enable: Yes
```

### 5.5 主机编译与烧录

```bash
# 编译项目
idf.py build

# 查看主机串口
ls /dev/tty* | grep -E "(USB|ACM)"

# 烧录固件 (替换 /dev/ttyUSB0 为实际串口)
idf.py -p /dev/ttyUSB0 flash

# 查看运行日志
idf.py -p /dev/ttyUSB0 monitor
```

## 6. 烧录与测试

### 6.1 系统启动验证

**主机启动日志** (预期输出):
```
I (522) transport: Attempt connection with slave: retry[0]
I (525) transport: Reset slave using GPIO[5]
I (1712) transport: Received INIT event from ESP32 peripheral
I (1712) transport: EVENT: 12
I (1715) transport: capabilities: 0xe8
I (1719) transport: Features supported are:
I (1724) transport:        - HCI over SPI
I (1728) transport:        - BLE only
I (1741) transport: Base transport is set-up
```

### 6.2 Wi-Fi 功能测试

#### 基础连接测试

在主机串口输入以下命令:

```bash
# 扫描附近 Wi-Fi
sta_scan

# 连接 Wi-Fi (替换为实际 SSID 和密码)
sta_connect "Your_WiFi_SSID" "Your_Password"

# 查看 IP 地址
sta_ip

# 断开连接
sta_disconnect
```

#### iperf 性能测试

**1. UDP 发送测试**:
```bash
# 主机命令
iperf -u -c <目标IP> -t 60 -i 3

# 外部设备运行
iperf -u -s -i 3
```

**2. TCP 接收测试**:
```bash
# 主机命令  
iperf -s -i 3

# 外部设备运行
iperf -c <主机IP> -t 60 -i 3
```

### 6.3 蓝牙功能测试

```bash
# 启用蓝牙
bt_enable

# 设置设备名
bt_name "ESP32-Host"

# 设置可发现模式
bt_discoverable 1
```

## 7. 性能优化配置

### 7.1 高性能主机配置

为 ESP32-S3 创建 `sdkconfig.defaults.esp32s3`:

```ini
# Wi-Fi 性能优化
CONFIG_WIFI_RMT_STATIC_RX_BUFFER_NUM=16
CONFIG_WIFI_RMT_DYNAMIC_RX_BUFFER_NUM=64
CONFIG_WIFI_RMT_DYNAMIC_TX_BUFFER_NUM=64
CONFIG_WIFI_RMT_AMPDU_TX_ENABLED=y
CONFIG_WIFI_RMT_TX_BA_WIN=32
CONFIG_WIFI_RMT_AMPDU_RX_ENABLED=y
CONFIG_WIFI_RMT_RX_BA_WIN=32

# LWIP 优化
CONFIG_LWIP_TCP_SND_BUF_DEFAULT=65534
CONFIG_LWIP_TCP_WND_DEFAULT=65534
CONFIG_LWIP_TCP_RECVMBOX_SIZE=64
CONFIG_LWIP_UDP_RECVMBOX_SIZE=64
CONFIG_LWIP_TCPIP_RECVMBOX_SIZE=64
CONFIG_LWIP_TCP_SACK_OUT=y

# CPU 性能
CONFIG_ESP32S3_DEFAULT_CPU_FREQ_240=y
```

### 7.2 SPI 时钟频率优化

**逐步提升频率测试**:
```bash
# 测试频率序列 (MHz)
5 → 10 → 15 → 20 → 25 → 30 → 35 → 40
```

**最大理论频率**:
- ESP32-C3: ~40MHz (查看 IDF_PERFORMANCE_MAX_SPI_CLK_FREQ)
- 实际可用: 通常 20-30MHz (取决于线缆质量)

### 7.3 数据完整性保护

```bash
# 启用校验和 (强烈推荐)
CONFIG_ESP_SPI_CHECKSUM=y          # 从机端
CONFIG_ESP_HOSTED_SPI_CHECKSUM=y   # 主机端
```

## 8. 故障排除

### 8.1 常见问题诊断

#### 问题1: 从机不响应
**症状**: 主机日志显示连接超时
```
E (1000) transport: Failed to get response from slave
```

**解决方案**:
1. 检查硬件连接，特别是 Reset 线
2. 确认从机固件正确烧录
3. 检查供电是否稳定
4. 降低 SPI 时钟频率至 1MHz 测试

#### 问题2: 数据传输错误
**症状**: 出现校验和错误或数据损坏
```
E (1234) spi_drv: SPI transaction checksum mismatch
```

**解决方案**:
1. 降低 SPI 时钟频率
2. 使用更短、高质量的连接线
3. 检查电源纹波
4. 在信号线上添加串联电阻 (22Ω)

#### 问题3: Wi-Fi 连接失败
**症状**: 扫描成功但连接失败

**解决方案**:
1. 检查 Wi-Fi 密码正确性
2. 确认 Wi-Fi 安全模式支持
3. 查看从机 Wi-Fi 驱动日志
4. 尝试连接不同的 AP

### 8.2 调试工具

#### 逻辑分析仪调试
建议观察的信号:
- CLK: 时钟信号完整性
- CS: 片选时序
- Handshake: 握手信号时序
- DataReady: 数据准备信号

#### 串口调试
```bash
# 同时监控两个设备
# 终端1: 主机日志
idf.py -p /dev/ttyUSB0 monitor

# 终端2: 从机日志  
idf.py -p /dev/ttyUSB1 monitor
```

### 8.3 性能调优

#### 延迟优化
- 减少任务优先级抢占
- 使用专用 CPU 核心
- 关闭不必要的功能模块

#### 吞吐量优化
- 增加缓冲区大小
- 启用 DMA 传输
- 优化内存分配策略

## 9. 进阶应用

### 9.1 多传输接口配置

**SPI + UART 混合模式**:
- Wi-Fi 数据通过 SPI
- 蓝牙数据通过 UART
- 更好的性能隔离

### 9.2 OTA 固件升级

```bash
# 从机 OTA 升级示例
cd esp-hosted-mcu/examples/host_performs_slave_ota
idf.py build flash monitor
```

### 9.3 自定义应用开发

#### 基础应用框架
```c
#include "esp_wifi.h"
#include "esp_hosted.h"

void app_main(void)
{
    // 1. 初始化 ESP-Hosted
    ESP_ERROR_CHECK(esp_hosted_init());
    
    // 2. 初始化 Wi-Fi
    ESP_ERROR_CHECK(esp_wifi_init());
    
    // 3. 启动 Wi-Fi
    ESP_ERROR_CHECK(esp_wifi_start());
    
    // 4. 你的应用逻辑
    your_application_logic();
}
```

### 9.4 网络分离模式

启用网络分离可让从机独立处理部分网络流量:

```c
// 主机配置
CONFIG_ESP_HOSTED_NETWORK_SPLIT_ENABLED=y

// 从机配置  
CONFIG_ESP_HOSTED_NETWORK_SPLIT_ENABLED=y
CONFIG_ESP_HOSTED_COPROCESSOR_EXAMPLE_MQTT=y
```

## 总结

本指南提供了基于 ESP-Hosted 框架的 ESP32-S3 + ESP32-C3 双 MCU SPI 通信的完整实现方案。通过本指南，您可以:

1. **快速搭建** 双 MCU 通信系统
2. **稳定运行** Wi-Fi 和蓝牙功能  
3. **性能优化** 达到生产级别要求
4. **故障诊断** 解决常见问题
5. **扩展开发** 构建自定义应用

**关键成功因素**:
- 硬件连接正确可靠
- 配置参数匹配一致  
- 逐步调试验证
- 性能参数合理设置

**参考资源**:
- [ESP-Hosted-MCU 官方文档](https://github.com/espressif/esp-hosted-mcu)
- [ESP-IDF 编程指南](https://docs.espressif.com/projects/esp-idf/)
- [ESP32 硬件设计指南](https://www.espressif.com/en/products/hardware/esp32/resources)

---
*文档版本: v1.0 | 创建日期: 2024-11-19 | 适用于: ESP-IDF v5.3+*
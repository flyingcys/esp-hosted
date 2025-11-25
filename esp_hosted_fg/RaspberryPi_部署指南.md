# ESP-Hosted 在 Raspberry Pi 上的完整部署指南

## 📋 项目概览

ESP-Hosted-FG是一个将ESP芯片作为Wi-Fi和蓝牙协处理器的解决方案，让Raspberry Pi等主机可以通过SPI/SDIO/UART接口使用ESP芯片的无线功能。

### 主要特性
- 提供标准802.3网络接口用于Wi-Fi数据传输
- 提供标准HCI接口支持蓝牙/BLE
- 提供控制接口用于配置和管理ESP设备上的Wi-Fi
- 支持多种传输接口：SPI、SDIO、UART

## 🔧 硬件要求

### Raspberry Pi 主机
- **推荐型号**: Raspberry Pi 3 Model B/B+ 或 Raspberry Pi 4 Model B
- **操作系统**: Raspberry Pi OS (64位优先，32位也支持)
- **内核版本**: v4.19 及以上
- **电源**: 正确功率规格的电源适配器

### ESP从机芯片选择

| 芯片型号 | Wi-Fi支持 | 蓝牙支持 | 推荐等级 | 备注 |
|:-------:|:--------:|:--------:|:--------:|:-----|
| **ESP32-C6** | Wi-Fi 6 | BLE 5.3 | ⭐⭐⭐⭐⭐ | 最新技术，功耗较低，价格合理 |
| **ESP32** | Wi-Fi 4 | 经典蓝牙 + BLE 4.2 | ⭐⭐⭐⭐ | 成熟稳定，支持SDIO，价格便宜 |
| **ESP32-C3** | Wi-Fi 4 | BLE 5.0 | ⭐⭐⭐ | RISC-V架构，功耗低 |
| **ESP32-S3** | Wi-Fi 4 | BLE 5.0 | ⭐⭐⭐ | 双核，AI加速 |
| **ESP32-C2** | Wi-Fi 4 | BLE 5.0 | ⭐⭐ | 入门级，内存较小 |
| **ESP32-S2** | Wi-Fi 4 | 无 | ⭐⭐ | 仅Wi-Fi，无蓝牙 |

### 连接方式对比

| 接口类型 | 推荐等级 | 优点 | 缺点 | 适用场景 |
|:-------:|:--------:|:-----|:-----|:-------|
| **SPI** | ⭐⭐⭐⭐⭐ | 信号完整性好，跳线连接可靠 | 速度相对较慢 | 原型开发，跳线连接 |
| **SDIO** | ⭐⭐⭐ | 传输速度快 | 对信号质量要求高 | PCB设计，高性能需求 |
| **UART** | ⭐⭐ | 简单易用 | 仅适用于蓝牙 | 蓝牙专用连接 |

## 🚀 快速部署指南

### 1. Raspberry Pi 软件环境准备

```bash
# 1. 更新系统并安装内核头文件
sudo apt update
sudo apt install raspberrypi-kernel-headers

# 2. 安装必要的依赖包
sudo apt install git raspi-gpio bluetooth bluez bluez-tools rfkill bluez-firmware pi-bluetooth python3

# 3. 添加当前用户到蓝牙组
sudo usermod -G bluetooth -a $(whoami)

# 4. 验证内核头文件安装正确
ls /lib/modules/$(uname -r)/build/
```

### 2. 获取ESP-Hosted源码

```bash
# 克隆代码仓库
git clone --recurse-submodules https://github.com/espressif/esp-hosted.git
cd esp-hosted
git submodule update --init --recursive
```

### 3. 配置Raspberry Pi系统

编辑配置文件（根据系统版本选择路径）：
- **新版本 (Bookworm及之后)**: `/boot/firmware/config.txt`
- **旧版本**: `/boot/config.txt`

#### 对于SPI接口：
```bash
sudo nano /boot/firmware/config.txt
```
添加以下内容：
```
dtparam=spi=on
dtoverlay=disable-bt
```

#### 对于SDIO接口：
```bash
sudo nano /boot/firmware/config.txt
```
添加以下内容：
```
dtoverlay=sdio,poll_once=off
dtoverlay=disable-bt
```

#### 优化SPI性能（推荐）：
```bash
sudo nano /etc/default/cpu_governor
```
添加：
```
CPU_DEFAULT_GOVERNOR="performance"
```

**重启Raspberry Pi使配置生效**：
```bash
sudo reboot
```

## 🔌 硬件连接方案

### 方案一：SPI接口连接（推荐）

#### ESP32-C6 与 Raspberry Pi SPI连接：

| Raspberry-Pi引脚 | GPIO编号 | ESP32-C6引脚 | 功能 |
|:---------------:|:-------:|:-----------:|:----:|
| 24 | CE0 | IO10 | CS0 (片选) |
| 23 | GPIO11 | IO6 | SCLK (时钟) |
| 21 | GPIO9 | IO2 | MISO (主入从出) |
| 19 | GPIO10 | IO7 | MOSI (主出从入) |
| 25 | - | GND | 地线 |
| 15 | GPIO22 | IO3 | 握手信号 |
| 13 | GPIO27 | IO4 | 数据就绪 |
| 31 | GPIO6 | RST | 复位信号 |

#### 连接注意事项：
- 使用优质短跳线（< 10cm），所有跳线长度尽量一致
- 可选：在CS线上添加10kΩ外部上拉电阻防止总线浮空
- 确保所有地线连接良好，降低噪声

#### ESP32 SPI连接（其他型号参考）：

| Raspberry-Pi引脚 | ESP32引脚 | ESP32-S2/S3引脚 | ESP32-C2/C3/C5引脚 |
|:---------------:|:---------:|:---------------:|:-----------------:|
| 24 | IO15 | IO10 | IO10 |
| 23 | IO14 | IO12 | IO6 |
| 21 | IO12 | IO13 | IO2 |
| 19 | IO13 | IO11 | IO7 |
| 15 | IO2 | IO2 | IO3 |
| 13 | IO4 | IO4 | IO4 |
| 31 | EN | RST | RST |

### 方案二：SDIO接口连接

#### ESP32 SDIO连接：

| Raspberry-Pi引脚 | ESP32引脚 | ESP32-C6引脚 | 功能 |
|:---------------:|:---------:|:-----------:|:----:|
| 13 | IO13+上拉 | IO23+上拉 | DAT3 |
| 15 | IO14 | IO19 | CLK |
| 16 | IO15+上拉 | IO18+上拉 | CMD |
| 18 | IO2+上拉 | IO20+上拉 | DAT0 |
| 22 | IO4+上拉 | IO21+上拉 | DAT1 |
| 31 | EN | RST | 复位 |
| 37 | IO12+上拉 | IO22+上拉 | DAT2 |
| 39 | GND | GND | 地线 |

**⚠️ SDIO重要提示：**
- SDIO对信号完整性要求很高，**强烈建议使用PCB连接**
- 如必须用跳线，请使用极短（< 5cm）高质量跳线
- 必须在CMD、DAT0-DAT3线上添加10kΩ上拉电阻

## 📦 驱动编译与加载

### SPI模式驱动加载

```bash
# 进入控制目录
cd esp_hosted_fg/host/linux/host_control/

# 编译并加载SPI驱动
./rpi_init.sh spi

# 对于SPI+UART模式（蓝牙走UART）
./rpi_init.sh spi btuart

# 查看可用参数
./rpi_init.sh --help
```

### SDIO模式驱动加载

```bash
# 进入控制目录
cd esp_hosted_fg/host/linux/host_control/

# 编译并加载SDIO驱动
./rpi_init.sh sdio

# 对于SDIO+UART模式（蓝牙走UART）
./rpi_init.sh sdio btuart
```

### 手动模块加载（高级用户）

#### SPI模块：
```bash
# 加载模块
sudo insmod esp_hosted_fg/host/linux/host_driver/esp32/esp32_spi.ko \
    resetpin=518 clockspeed=10 spi_bus=0 spi_cs=0 spi_mode=3 \
    spi_handshake=517 spi_dataready=524

# 卸载模块
sudo rmmod esp32_spi
```

#### SDIO模块：
```bash
# 加载模块
sudo insmod esp_hosted_fg/host/linux/host_driver/esp32/esp32_sdio.ko \
    resetpin=518 clockspeed=50

# 卸载模块
sudo rmmod esp32_sdio
```

## 🔥 ESP固件准备

### 方法一：使用预编译固件（推荐新手）

1. **下载预编译固件**：
   ```bash
   # 访问GitHub releases页面下载
   wget https://github.com/espressif/esp-hosted/releases/latest
   ```

2. **烧录固件**：
   ```bash
   # 使用esptool烧录（需要先安装esptool）
   pip install esptool
   
   # 烧录命令（以ESP32-C6为例，具体参数参考readme.txt）
   esptool.py --chip esp32c6 --port /dev/ttyUSB0 \
       write_flash 0x0 bootloader.bin 0x8000 partition-table.bin \
       0x10000 network_adapter.bin
   ```

### 方法二：源码编译（推荐开发者）

1. **安装ESP-IDF**：
   ```bash
   cd esp_hosted_fg/esp/esp_driver
   ./setup-idf.sh
   source ./esp-idf/export.sh
   ```

2. **编译固件**：
   ```bash
   cd network_adapter
   rm -rf sdkconfig build
   
   # 设置目标芯片（选择对应的芯片）
   idf.py set-target esp32c6  # 或 esp32, esp32s3, esp32c3 等
   
   # 配置项目
   idf.py menuconfig
   # 导航到：Example Configuration -> Transport layer -> SPI interface -> select
   
   # 编译并烧录
   idf.py -p /dev/ttyUSB0 build flash
   
   # 查看日志
   idf.py -p /dev/ttyUSB0 monitor
   ```

## ✅ 部署验证

### 1. 检查网络接口
```bash
# 应该看到 ethsta0 (Station模式) 和 ethap0 (AP模式) 接口
ifconfig -a

# 预期输出示例：
# ethap0: flags=4098<BROADCAST,MULTICAST>  mtu 1500
# ethsta0: flags=4098<BROADCAST,MULTICAST>  mtu 1500
```

### 2. 检查蓝牙接口
```bash
# 应该看到 hci0 接口
hciconfig

# 预期输出示例：
# hci0:   Type: Primary  Bus: SDIO
#         BD Address: 3C:71:BF:9A:C2:46  ACL MTU: 1021:9  SCO MTU: 255:4
```

### 3. 检查驱动加载状态
```bash
# 查看内核消息
dmesg | grep -i esp

# 成功时应该看到类似：
# Features supported are:
#   * WLAN
#   * BT/BLE
#     - HCI over SPI/SDIO
#     - BLE 5.0/5.3
```

### 4. 测试Wi-Fi功能
```bash
# 进入Python测试目录
cd esp_hosted_fg/host/linux/host_control/python_support/

# 扫描Wi-Fi网络
sudo python3 test.py get_connected_ap_info

# 连接到Wi-Fi网络
sudo python3 test.py connect_ap --ssid "您的WiFi名称" --pwd "您的WiFi密码"

# 断开Wi-Fi连接
sudo python3 test.py disconnect_ap
```

## 🛠️ 常用操作指南

### Wi-Fi操作

#### Station模式（连接外部AP）：
```bash
# 扫描可用网络
sudo python3 test.py get_connected_ap_info

# 连接到网络
sudo python3 test.py connect_ap --ssid "YourWiFi" --pwd "YourPassword"

# 断开连接
sudo python3 test.py disconnect_ap
```

#### SoftAP模式（创建热点）：
```bash
# 创建热点
sudo python3 test.py start_softap --ssid "ESP_WiFi" --pwd "ESP_WiFi@123" \
    --channel 6 --sec_prot wpa_wpa2_psk --max_conn 9 --hide_ssid False --bw 40

# 查看连接的设备
sudo python3 test.py softap_connected_clients_info

# 停止热点
sudo python3 test.py stop_softap

# 为AP接口配置IP（创建热点后执行）
sudo ifconfig ethap0 192.168.4.5

# 启动DHCP服务器（可选）
sudo dnsmasq --no-daemon --no-resolv --no-poll \
    --dhcp-script=/system/bin/dhcp_announce \
    --dhcp-range=192.168.4.1,192.168.4.20,1h
```

### 蓝牙操作

#### BLE连接：
```bash
# 启动bluetoothctl
sudo bluetoothctl

# 在bluetoothctl中执行：
power on
discoverable on
pairable on
default-agent
agent on
scan on

# 找到目标设备后
scan off
trust <设备MAC地址>
pair <设备MAC地址>
connect <设备MAC地址>
```

#### GATT服务器模式：
```bash
sudo bluetoothctl
menu advertise
name MyESP32Device
back
advertise on
```

## 🐛 故障排除

### 常见问题及解决方案

#### 1. 驱动编译失败
```bash
# 检查内核头文件
ls /lib/modules/$(uname -r)/build/

# 重新安装内核头文件
sudo apt update
sudo apt install --reinstall raspberrypi-kernel-headers
```

#### 2. SPI接口无法识别
```bash
# 检查SPI是否启用
ls /dev/spi*

# 检查config.txt配置
grep spi /boot/firmware/config.txt

# 重新启用SPI
sudo raspi-config
# 选择 Interfacing Options -> SPI -> Enable
```

#### 3. SDIO接口问题
```bash
# 检查SDIO配置
dmesg | grep -i sdio

# 检查config.txt中的SDIO配置
grep sdio /boot/firmware/config.txt
```

#### 4. ESP固件烧录失败
```bash
# 检查串口权限
sudo usermod -a -G dialout $USER
# 注销重新登录

# 检查ESP连接
ls /dev/ttyUSB* /dev/ttyACM*

# 手动进入下载模式
# 按住BOOT按钮，按下RESET按钮，松开RESET，松开BOOT
```

#### 5. 网络接口未出现
```bash
# 检查驱动加载状态
lsmod | grep esp

# 重新加载驱动
sudo rmmod esp32_spi  # 或 esp32_sdio
cd esp_hosted_fg/host/linux/host_control/
./rpi_init.sh spi  # 或 sdio
```

### 日志收集

#### ESP端日志：
```bash
# 通过串口查看ESP日志
sudo minicom -D /dev/ttyUSB0 -b 115200

# 或使用idf.py
idf.py -p /dev/ttyUSB0 monitor
```

#### 主机端日志：
```bash
# 查看内核消息
dmesg | tail -50

# 实时查看内核消息
sudo dmesg -w

# 查看系统日志
sudo journalctl -f
```

## 📈 性能优化

### SPI性能优化
```bash
# 设置CPU调频器为性能模式
echo performance | sudo tee /sys/devices/system/cpu/cpufreq/policy0/scaling_governor

# 调整SPI时钟频率（重新加载驱动时）
sudo insmod esp_hosted_fg/host/linux/host_driver/esp32/esp32_spi.ko clockspeed=20
```

### 网络性能测试
```bash
# 安装iperf3
sudo apt install iperf3

# 在另一台设备上运行服务器
iperf3 -s

# 在Raspberry Pi上测试
iperf3 -c <服务器IP地址>
```

## 📋 完整部署检查清单

### 硬件检查
- [ ] Raspberry Pi电源功率足够
- [ ] ESP芯片电源连接正确
- [ ] 跳线连接牢固，长度< 10cm
- [ ] 地线连接良好
- [ ] SDIO连接添加上拉电阻（如适用）

### 软件检查
- [ ] 内核头文件已安装
- [ ] 依赖包已安装完整
- [ ] config.txt配置正确
- [ ] 已重启应用配置
- [ ] ESP-Hosted源码已下载
- [ ] 驱动编译成功
- [ ] ESP固件已烧录

### 功能验证
- [ ] 网络接口ethsta0/ethap0可见
- [ ] 蓝牙接口hci0可见
- [ ] Wi-Fi扫描功能正常
- [ ] 蓝牙扫描功能正常
- [ ] 数据传输测试通过

## 🔗 相关文档链接

### 官方文档
- [ESP-Hosted GitHub仓库](https://github.com/espressif/esp-hosted)
- [ESP-IDF文档](https://docs.espressif.com/projects/esp-idf/)
- [Raspberry Pi官方文档](https://www.raspberrypi.org/documentation/)

### 本项目文档
- [Linux主机设置指南](docs/Linux_based_host/Linux_based_readme.md)
- [SPI接口设置](docs/Linux_based_host/SPI_setup.md)
- [SDIO接口设置](docs/Linux_based_host/SDIO_setup.md)
- [用户使用指南](docs/Linux_based_host/Getting_started.md)
- [故障排除指南](docs/Linux_based_host/Troubleshoot.md)
- [控制API文档](docs/common/ctrl_apis.md)
- [Python演示程序](docs/common/python_demo.md)

## 📞 技术支持

如遇到问题，可以通过以下方式获取帮助：

1. 查看[故障排除文档](docs/Linux_based_host/Troubleshoot.md)
2. 在[GitHub Issues](https://github.com/espressif/esp-hosted/issues)中搜索相关问题
3. 提交新的Issue时，请包含：
   - 硬件配置信息
   - 完整的错误日志
   - 重现步骤

---

## 更新日志

- **2025-11-19**: 创建完整部署指南
- 包含硬件选择、连接方案、软件配置、故障排除等全面内容

---

*本文档基于ESP-Hosted-FG项目编写，适用于在Raspberry Pi上部署ESP-Hosted解决方案。*
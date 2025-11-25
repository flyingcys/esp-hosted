# 基于 Linux 主机的入门指南

- 基于 Linux 主机的目录结构说明请参见[这里](directory_structure.md)
- 下图显示了使用 ESP-Hosted 构建的典型 Linux 系统的硬件和软件框图。

![ESP-Hosted linux based design](./linux_hosted_design.svg)

- 本文档说明 ESP-Hosted 的设置和使用。文档分为两部分:
  - [1. 快速入门指南](#1-快速入门指南)  
    - 本节简要说明 ESP-Hosted 的设置。用户可以参考本指南快速准备和测试 ESP-Hosted 解决方案。

  - [2. ESP-Hosted 综合指南](#2-esp-hosted-综合指南)  
    - 本节提供有关 ESP-Hosted 设置、可用自定义选项等的深入信息。

# 1. 快速入门指南
* 借助本指南，用户可以轻松设置并开始使用以 Raspberry-Pi 作为主机的 ESP-Hosted 解决方案。
* 本节使用预构建的 ESP 固件发布二进制文件和默认配置。
* 有关更多详细信息和自定义选项，请参阅 [ESP-Hosted 综合指南](#2-esp-hosted-综合指南)。

### 1.1 硬件要求
* Raspberry-Pi 3 Model B/B+ 或 Raspberry-Pi 4 Model B
* ESP32/ESP32-S2/S3/C2/C3/C5/C6 开发板
* 8-12 根长度 < 10cm 的跳线

### 1.2 主机设置
确保 Raspberry-Pi 已安装以下内容：
* 安装 Linux 内核头文件
	```sh
	$ sudo apt update
	$ sudo apt install raspberrypi-kernel-headers
	```
* 需要在 Raspberry-Pi 上安装依赖工具：
	```sh
	$ sudo apt install git raspi-gpio bluetooth bluez bluez-tools rfkill bluez-firmware pi-bluetooth python3
	```
* 蓝牙服务的用户访问权限
	```sh
	$ sudo usermod -G bluetooth -a $(whoami)
	```
* 使用发布的代码库
	* 从 [releases](https://github.com/espressif/esp-hosted/releases) 下载预构建的 ESP-Hosted 固件发布二进制文件
	* :warning: 确保使用 `Assets` 文件夹中的 `Source code (zip)` 以及相关版本进行主机构建。
* 使用最新的 master 分支
	* 克隆 ESP-Hosted 代码仓库
	```
	$ git clone --recurse-submodules <url_of_esp_hosted_repository>
	$ cd esp-hosted
	$ git submodule update --init --recursive
	```
	* 使用源代码刷写 ESP 时，请使用完全相同的 git 提交。

### 1.3 Setup

Prepare connections based on interface requirements and setup host as below.

* **Wi-Fi and Bluetooth over SDIO**
	* Connection Setup
		* Prepare connections as per section [1.1 Hardware Setup](SDIO_setup.md#11-hardware-setup) of [SDIO setup document](SDIO_setup.md)
	* Host Software
		* Prepare Raspberry-Pi as per section [1.2 Raspberry-Pi Software Setup](SDIO_setup.md#12-raspberry-pi-software-setup) of [SDIO setup document](SDIO_setup.md)
		* Compile and load host driver as below:
			```sh
			$ cd esp_hosted_fg/host/linux/host_control/
			$ ./rpi_init.sh sdio
			```
* **Wi-Fi and Bluetooth over SPI**
	* Connection Setup
		* Prepare connections as per section [1.1 Hardware Setup](SPI_setup.md#11-hardware-setup) of [SPI Setup document](SPI_setup.md)
	* Host Software
		* Prepare Raspberry-Pi as per [1.2 Raspberry-Pi Software Setup](SPI_setup.md#12-raspberry-pi-software-setup) of [SPI Setup document](SPI_setup.md)
		* Compile and load host driver as below:
			```sh
			$ cd esp_hosted_fg/host/linux/host_control/
			$ ./rpi_init.sh spi
			```
* **Wi-Fi over SDIO and Bluetooth over UART**
	* Connection Setup
		* Prepare SDIO connections as per section [1.1 Hardware Setup](SDIO_setup.md#11-hardware-setup) of [SDIO setup document](SDIO_setup.md)
		* Prepare UART connections as per section [1.1 Hardware Setup](UART_setup.md#11-hardware-setup) of [UART setup document](UART_setup.md)
	* Host Software
		* Prepare Raspberry-Pi for SDIO operations as per section [1.2 Raspberry-Pi Software Setup](SDIO_setup.md#12-raspberry-pi-software-setup) of [SDIO setup document](SDIO_setup.md)
		* Prepare Raspberry-Pi for UART operations as per section [1.2 Raspberry-Pi Software Setup](UART_setup.md#12-raspberry-pi-software-setup) of [UART setup document](UART_setup.md)
		* Compile and load host driver as below:
			```sh
			$ cd esp_hosted_fg/host/linux/host_control/
			$ ./rpi_init.sh sdio btuart
			```
		* After loading ESP firmware, execute below command to create `hci0` interface
			```sh
			$ sudo hciattach -s 921600 /dev/serial0 any 921600 flow
			```

* **Wi-Fi over SPI and Bluetooth over UART**
	* Connection Setup
		* Prepare connections as per section [1.1 Hardware Setup](SPI_setup.md#11-hardware-setup) of [SPI Setup document](SPI_setup.md)
		* Prepare UART connections as per section [1.1 Hardware Setup](UART_setup.md#11-hardware-setup) of [UART setup document](UART_setup.md)
	* Host Software
		* Prepare Raspberry-Pi as per [1.2 Raspberry-Pi Software Setup](SPI_setup.md#12-raspberry-pi-software-setup) of [SPI Setup document](SPI_setup.md)
		* Prepare Raspberry-Pi for UART operations as per section [1.2 Raspberry-Pi Software Setup](UART_setup.md#12-raspberry-pi-software-setup) of [UART setup document](UART_setup.md)
		* Compile and load host driver as below:
			```sh
			$ cd esp_hosted_fg/host/linux/host_control/
			$ ./rpi_init.sh spi btuart
			```
		* After loading ESP firmware, execute below command to create `hci0` interface
			```sh
			$ sudo hciattach -s 921600 /dev/serial0 any 921600 flow
			```

#### 1.3.1 ESP Firmware Setup
* Download pre-built firmware binaries from [releases](https://github.com/espressif/esp-hosted/releases)
* Follow `readme.txt` from release tarball to flash the ESP binary
* :warning: Make sure that you use `Source code (zip)` in `Assets` fold with associated release for host building.

#### 1.3.2 Setup Validation
Once everything is setup and host software and ESP firmware are loaded
* Verify that `ethsta0` and `ethap0` interfaces are seen on host using following command.
	```sh
	$ ifconfig -a
	```
* Verify that hci0 interface is present using below command
	```sh
	$ hciconfig
	```
* Proceed to section [3. ESP-Hosted Usage Guide](#3-esp-hosted-usage-guide) to test Wi-Fi and Bluetooth/BLE functionality.


# 2. ESP-Hosted Comprehensive Guide

Setup is required on two machines.
**First** to setup `ESP-Hosted Linux Host driver building` on Raspberry Pi
**Second** to create a development environment set-up on your native machine so that you can build the ESP-Hosted firmware and flash it on the ESP chipset.
The native machine here refers to your Windows/Linux/Mac desktop/laptop.
Although, if you prefer to use the released binaries for ESP firmware, second part of native machine setup can be skipped.

### 2.1 Linux Host: Development Environment Setup
* This section list downs environment setup and tools needed to make ESP-Hosted solution work with Linux based host.
* If you are using Raspberry-Pi as a Linux host, both [section 2.1.1](#211-raspberry-pi-specific-setup) and [section 2.1.2](#212-additional-setup) are applicable.
* If you are using other Linux platform, skip to [section 2.1.2](#212-additional-setup)

#### 2.1.1 Raspberry-Pi Specific Setup
This section identifies Raspberry-Pi specific setup requirements.

* Linux Kernel Setup
	* We recommend full version Raspberry Pi OS install on Raspberry-Pi to ensure easy driver compilation. 64bit OS is preferred, although 32bit OS is also supported.
	* Please make sure to use kernel version `v4.19` and above. Prior kernel versions may work, but are not tested.
	* Kernel headers are required for driver compilation. Please install them as:
	```sh
	$ sudo apt update
	$ sudo apt install raspberrypi-kernel-headers
	```
	* Verify that kernel headers are installed properly by running following command. Failure of this command indicates that kernel headers are not installed correctly. In such case, follow https://github.com/RPi-Distro/rpi-source and run `rpi-source` to get current kernel headers. Alternatively upgrade/downgrade kernel and reinstall kernel headers.
	```sh
	$ ls /lib/modules/$(uname -r)/build/  #Note the ending '/'
	```
* User previledges
	* Current user needs to be added to `bluetooth` group to use bluetoothctl without sudo
	```sh
	$ sudo usermod -G bluetooth -a $(whoami)
	```

* Additional Tools
	* Bluetooth Stack and utilities:
		```sh
		$ sudo apt install pi-bluetooth
		```
    * For throughput testing
		```sh
		$ sudo apt install iperf #for iperf2
		$ sudo apt install iperf3 #for iperf3
		```

#### 2.1.2 Additional Setup
* Linux Kernel setup on non Raspberry-Pi
	* Please make sure to use kernel version `v4.19` and above. Prior kernel versions may work, but are not tested.
	* Please install kernel headers as those are required for driver compilation.
	* Verify that kernel headers are installed properly by running following command. Failure of this command indicates that kernel headers are not installed correctly.
	```sh
	$ ls /lib/modules/$(uname -r)/build/  # Note the last '/'
	```

* Install following tools on Linux Host machine.
	* Git
	* Python 2.x or 3.x: We have tested ESP-Hosted solution with python 2.7.13 and 3.5.3
	* Bluetooth Stack and utilities:
	  :warning:`Note: ESP-Hosted related BR/EDR 4.2 and BLE 4.2 functionalities are tested with bluez 5.43+. Whereas BLE 5.0 functionalities are tested with bluez 5.45+.`
		* bluetooth
		* bluez
		* bluez-tools
		* rfkill
		* bluez-firmware
	* We suggest latest stable bluez version to be used. Any other bluetooth stack instead of bluez also could be used.

### 2.2 ESP-IDF Setup
- If you are going to use released firmware binaries, ESP-IDF setup is not required, please continue with `2.3 ESP-Hosted Code Repository` below.
- Follow steps hereon on your **native machine** (your Windows/Linux/Mac desktop/laptop)
- **Note on Windows 11**: follow [these instructions](/esp_hosted_fg/esp/esp_driver/setup_windows11.md) to setup ESP-IDF and build the esp firmware.
- You can install the ESP-IDF using the `setup-idf.sh` script (run `./setup-idf.sh -h` for supported options):
```sh
$ cd esp_hosted_fg/esp/esp_driver
$ ./setup-idf.sh
```
- Once ESP-IDF has been installed, set-up the build environment using
```sh
$ . ./esp-idf/export.sh
```

To remove the ESP-IDF installed by `setup-idf.sh`, you can run the `./remove-idf.sh` script.

### 2.3 ESP-Hosted Code Repository
Clone esp-hosted repository on Linux host.
```
$ git clone --recurse-submodules <url_of_esp_hosted_repository>
$ cd esp-hosted
$ git submodule update --init --recursive
```
Please make sure that ESP and host checkeout to **same git commit**.

### 2.4 ESP-Hosted Setup and Load Project

ESP-Hosted solutions supports SDIO and SPI as transport for Wi-Fi and Bluetooth/BLE connectivity. Bluetooth/BLE connectivity is supported over UART as well. Follow below setup guides according to transport layer of your choice.

* [Wi-Fi and BT/BLE connectivity Setup over SDIO](SDIO_setup.md)

* [Wi-Fi and BT/BLE connectivity Setup over SPI](SPI_setup.md)

* [Bluetooth/BLE connectivity Setup over UART](UART_setup.md)


# 3. ESP-Hosted Usage Guide

Following guide explains how to use ESP-Hosted solution.
* [User Guide for ESP-Hosted with Linux Host](./Getting_started.md)


# 4. ESP-Hosted Porting Guide to other Linux Platforms

Following document explains guidelines for porting solution to othe Linux platforms
* [Porting Guide](./porting_guide.md)
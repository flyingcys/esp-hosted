# 基于 MCU 主机的入门指南
- 基于微处理器主机的目录结构说明请参见[这里](directory_structure.md)
- 下图显示了使用 ESP-Hosted 构建的典型 MCU 系统的硬件和软件框图。


> [!CAUTION]
>
> ESP-Hosted-FG 中的 MCU 支持现已弃用。对于所有基于 MCU 的应用程序，请使用专用的 [ESP-Hosted-MCU 仓库](https://github.com/espressif/esp-hosted-mcu)。以下信息仅为向后兼容性而保留。


![ESP-Hosted 框图](./MCU_based_design.png)

# 1. 开发环境搭建

## 1.1 前提条件

### 1.1.1 STM32CubeIDE 安装

我们推荐在 PC 上使用 STMicroelectronics 的最新版本 STM32CubeIDE。用户可以从[这里](https://www.st.com/en/development-tools/stm32cubeide.html#get-software)下载 IDE。

### 1.1.2 测试工具
* **Arping**:
	测试项目需要 Arping 软件。
	Arping 是一个软件工具，通过向 MAC 地址标识的主机发送使用 ARP 请求的链路层帧来探测网络链路上的主机。更多详细信息可以在[此链接](https://devconnected.com/arping-command-on-linux-explained/)上找到。

	要在基于 ubuntu 的系统上安装 arping，请使用
	```
	$ sudo apt install arping
	```
	对于 Windows 主机的安装，[请查看此链接](https://elifulkerson.com/projects/arp-ping.php)

	arping 可以轻松安装在其他架构上。

* **串口通信程序**:
	对于 Linux 和 Mac 开发主机，需要 minicom。对于基于 Windows 的主机，需要 Tera Term。

### 1.1.3 值得注意的事项
* **移植解决方案到非 STM32 MCU**
	使用一个 ESP 芯片作为主机和另一个作为从机的 ESP-Hosted 解决方案可以在 [ESP as Host](https://github.com/espressif/esp-hosted/issues/186#issuecomment-1429252815) 找到
	可以参考此解决方案，以便轻松移植到基于非 STM32 的 MCU。这里的移植层已大大简化。即将发布的版本将提供正式支持。

* **网络协议栈集成**
	虽然目前网络协议栈保持开放供用户移植，但在即将发布的版本中，我们计划展示 lwip 作为示例网络协议栈。
	可以参考 [Dror Gluska](https://github.com/drorgl) 完成的移植示例：https://github.com/drorgl/stm32-lwip-esp-hosted

* **STM32 的时钟注意事项**
	对于基于 STM32 的主机，为简单起见，默认时钟有意保持较小。一旦基本解决方案正常工作，建议使用 STM32CubeIDE 或 STM32CubeMX 中的 ioc 增加/调整 SPI 时钟。

### 1.1.4 ESP-Hosted 代码仓库
在使用 STM32CubeIDE 连接/烧录到主机的机器上克隆 ESP-Hosted 仓库。
```
$ git clone --recurse-submodules <url_of_esp_hosted_repository>
$ cd esp-hosted
$ git submodule update --init --recursive
```

# 2. 设置

根据接口需求准备连接，并按如下方式设置 ESP 外设。

* **在 STM32F412ZGT6-Nucleo 144 上通过 SDIO 使用 Wi-Fi**
	* 连接设置
		* 按照 [SDIO 设置文档](SDIO_setup.md)的 [1.1 硬件设置](SDIO_setup.md#11-hardware-setupconnections) 章节准备连接
	* ESP 外设设置
		* 按照 [SDIO 设置文档](SDIO_setup.md)的 [2.2 ESP 外设设置](SDIO_setup.md#22-setup) 章节进行 ESP 外设设置

* **在 STM32F469I-Discovery 上通过 SPI 使用 Wi-Fi**
	* 连接设置
		* 按照 [SPI 设置文档](SPI_setup.md)的 [1.1 硬件设置](SPI_setup.md#11-hardware-setupconnections) 章节准备连接
	* ESP 外设设置
		* 按照 [SPI 设置文档](SPI_setup.md)的 [2.2 ESP 外设设置](SPI_setup.md#22-setup) 章节进行 ESP 外设设置

# 3. ESP-Hosted 使用指南
以下指南说明如何在基于 MCU 的平台上使用 ESP-Hosted 解决方案。
* [基于 MCU 主机的用户指南](./Getting_started.md)

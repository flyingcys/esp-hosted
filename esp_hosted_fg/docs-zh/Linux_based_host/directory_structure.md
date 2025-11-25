### 基于 Linux 主机的目录结构

```
├── esp_hosted_fg
│   │
│   ├── host                            (host 目录对 MCU 和 MPU 是通用的)
│   │   ├── LICENSES
│   │   │   ├── Apache-2.0
│   │   │   └── GPL-2.0
│   │   ├── components                  (通用工具，如队列等)
│   │   ├── control_lib                 (Hosted 控制路径库)
│   │   ├── linux
│   │   │   ├── host_control            (包含控制路径安装所需的文件)
│   │   │   │   ├── c_support           (包含用于测试基本控制路径命令的文件和用于压力测试的 stress.c)
│   │   │   │   ├── python_support      (包含 Wi-Fi 功能的 python 脚本，
│   │   │   │   │                           `test.py` 用于测试基本控制路径命令，stress.py 用于压力测试，以及
│   │   │   │   │                           `commands_lib.py` 控制路径命令实现，使用
│   │   │   │   │                           `ctypes` 模块将命令请求从 python 转换为 c，并将命令响应从 c 映射到 python)
│   │   │   │   ├── rpi_init.sh         (ESP-Hosted-FG 驱动程序的安装脚本)
│   │   │   │   └── spidev_disabler.dts (SPI 传输的 dts 文件)
│   │   │   ├── host_driver             (包含 ESP-Hosted-FG 内核模块文件)
│   │   │   │   └── esp32               (ESP-Hosted 内核模块文件)
│   │   │   │       ├── sdio            (包含内核模块用于与 ESP 外设通信的
│   │   │   │       │                       SDIO 传输文件)
│   │   │   │       └── spi             (包含内核模块用于与 ESP 外设通信的
│   │   │   │                               SPI 传输文件)
│   │   │   └── port                    (用于操作系统抽象的移植文件，包含线程创建、信号量操作、内存函数、
│   │   │                                   串行驱动程序操作等的包装器)
│   │   └── virtual_serial_if           (虚拟串行接口，平台无关层，提供通过串行驱动程序
│   │                                       设置控制路径的抽象)
```

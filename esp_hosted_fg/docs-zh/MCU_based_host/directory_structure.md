````markdown
### 基于 MCU 主机的目录结构

```
├── esp_hosted_fg
│   │ 
│   ├── host                          (host 目录对 MCU 和 MPU 通用)
│   │   ├── LICENSES
│   │   │   ├── Apache-2.0
│   │   │   └── GPL-2.0
│   │   ├── components                (通用工具，如队列等)
│   │   ├── control_lib               (Hosted 控制路径库)
│   │   ├── stm32
│   │   │   ├── app                   (包含 STM32 固件的初始化序列、控制
│   │   │   │   │                         和数据路径模块)
│   │   │   │   ├── control           (包含控制路径文件，用于 Wi-Fi 连接)
│   │   │   │   └── data              (包含演示应用程序、ARP 服务器的文件。应用程序
│   │   │   │                             需要在这里挂钩。)
│   │   │   ├── common                (包含应用程序和驱动程序中使用的通用结构)
│   │   │   ├── driver                (包含网络、串行接口和 SPI 传输的模块)
│   │   │   │   ├── netif             (网络设备操作的 API (netdev))
│   │   │   │   ├── network           (包含 netdev API 实现和网络存根。网络存根
│   │   │   │   │                         应由用户替换为实际的网络存根，如 lwip)
│   │   │   │   ├── serial            (包含通过 SPI 传输实现的虚拟串行接口)
│   │   │   │   └── transport
│   │   │   │       ├── SDIO          (包含 SDIO 传输的驱动程序)
│   │   │   │       └── SPI           (包含 SPI 传输的驱动程序)
│   │   │   ├── proj                  (包含用于项目设置的 Windows 批处理(.bat)文件和 sh 脚本。还包含
│   │   │   │                             `.ioc` 文件，这是 STM32 的 HAL 层，用于在 STM32CubeIDE 中安装项目)
│   │   │   └── port                  (操作系统抽象的移植文件，包含线程创建、
│   │   │                                 信号量操作、内存函数、串行驱动程序操作等的封装器)
│   │   └── virtual_serial_if         (虚拟串行接口，平台无关层，
│   │                                      提供通过串行驱动程序设置控制路径的抽象)
```

````

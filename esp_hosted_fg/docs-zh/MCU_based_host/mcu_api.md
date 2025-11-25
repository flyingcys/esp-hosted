# 基于 MCU 主机的 API

# 1. 串行接口层
本节解释了基于 MCU 的 ESP 主机软件提供的串行接口 API 和数据结构。

## 1.1 数据结构

### _struct_ `serial_handle_s`
此结构保存虚拟串行接口的实例。它包含以下字段：

*公共成员*
- `QueueHandle_t queue`:
用于存储接收数据包的缓冲区队列
- `uint8_t if_type`:
ESP Hosted 接口类型
- `uint8_t if_num`:
ESP Hosted 接口编号
- `struct serial_operations *ops`:
虚拟串行接口支持的钩子函数
- `uint8_t state`:
句柄的状态
- `void (*serial_rx_callback) (void)`:
上层注册的 Rx 回调。

---

### _struct_ `serial_operations`
此结构定义了由虚拟串行驱动程序定义的钩子函数

*公共成员*
- `int (*open)  (serial_handle_t *serial_hdl)`:
准备并打开指定的串行接口以进行通信。
  - 参数：
    - `serial_hdl`:
虚拟串行接口的非空句柄
  - 返回值：
    - 0: 成功
    - -1: 失败

- `uint8_t *(*read)  (const serial_handle_t * serial_hdl, uint16_t * rlen)`:
此函数在指定的串行接口句柄上执行非阻塞读取操作。
  - 参数：
    - `serial_hdl`:
虚拟串行接口的非空句柄
    - `rlen`:
输出参数，表示读取的字节数
  - 返回值：
    - 成功时，指向接收缓冲区的指针
    - 失败时（以及没有数据可读取时），NULL

- `int (*write) (const serial_handle_t * serial_hdl, uint8_t * wbuffer, const uint16_t wlen)`:
此函数在指定的串行接口句柄上执行写入操作。
  - 参数：
    - `serial_hdl`:
虚拟串行接口的非空句柄
    - `wbuffer`:
要通过串行接口写入的数据缓冲区
    - `wlen`:
要写入的数据长度（字节）
  - 返回值
    - 0: 成功
    - -1: 失败

- `int (*close) (serial_handle_t * serial_hdl)`:
关闭指定的串行接口句柄。
  - 参数：
    - `serial_hdl`:
虚拟串行接口的非空句柄
  - 返回值
    - 0: 成功
    - -1: 失败

---


## 1.2 函数

### `serial_handle_t * serial_init(void(*rx_data_ind)(void))`
上层可以使用此 API 来设置串行接口。作为响应，返回一个串行接口句柄。此句柄可用于在指定的串行接口上执行进一步操作。

#### 参数
- `void(*rx_data_ind)(void)`:
上层的回调函数。用于向上层指示 Rx 数据的可用性。上层可以执行读取操作来获取此数据。

#### 返回值
- NULL: 失败
- 非 NULL: 指向有效串行接口句柄的指针

---

# 2. 网络接口层
本节解释了 ESP 主机软件提供的网络接口 API 和数据结构。

## 2.1 数据结构

### _struct_ `netdev`
- 这是一个不透明的结构，网络协议栈应该定义它。
- 这表示网络协议栈中网络设备的实例。
- 除了网络协议栈特定数据外，它还应该保存底层驱动程序的私有结构。

---

### _struct_ `pbuf`
这是一个基本结构，用于保存正在传输或接收的网络数据包。

*公共成员*
- `uint8_t *payload`:
指向正在传输或接收的网络有效载荷缓冲区
- `uint16_t len`:
表示有效载荷字段的长度（字节）

---

### _struct_ `netdev_ops`
此结构表示由底层驱动程序（在这种情况下是 SPI 主机驱动程序）实现的管理钩子。

*公共成员*
- `int (* netdev_open) (struct netdev *)`
此函数为指定网络设备实例上的数据传输或接收准备底层驱动程序。
- 参数：
    - `netdev`:
非空网络设备实例
- 返回值：
    - 0: 成功
    - -1: 失败

- `int (* netdev_close) (struct netdev *)`
网络协议栈在关闭网络设备实例时调用此函数。
  - 参数：
    - `netdev`:
非空网络设备实例
  - 返回值：
    - 0: 成功
    - -1: 失败

- `int (* netdev_xmit) (struct netdev *, struct pbuf *)`
网络协议栈调用此函数将数据包从网络协议栈传输到底层 SPI 主机驱动程序。
  - 参数：
    - `netdev`:
非空网络设备实例
    - `pbuf`:
非空缓冲区指针。这将由 SPI 主机驱动程序释放。
  - 返回值：
    - 0: 成功
    - -1: 失败

---

## 2.2 函数
以下是网络协议栈应实现的 API。

### `struct netdev * netdev_alloc(uint32_t sizeof_priv, char *name)`
此函数为给定的网络接口名称分配并初始化网络设备实例。此函数还为存储 SPI 主机驱动程序的 priv 实例分配内存。

#### 参数
- `sizeof_priv`:
表示 SPI 主机驱动程序的 priv 实例的大小（字节）。
- `name`:
要为其分配网络设备实例的网络接口名称

#### 返回值
- NULL: 失败
- 非 NULL: 指向 struct netdev 的指针

---

### `void netdev_free(struct netdev *ndev)`
此函数释放网络设备实例。这还释放为存储 SPI 主机驱动程序的 priv 实例分配的内存。

#### 参数
- `ndev`:
要释放的非空网络设备实例

---

### `void * netdev_get_priv(struct netdev *ndev)`
此函数从指定的网络设备实例返回指向 SPI 主机驱动程序的 priv 实例的指针

#### 参数
- `ndev`:
非空网络设备实例

#### 返回值
- NULL: 失败
- 非 NULL : 指向 SPI 主机驱动程序的 priv 实例的指针

---

### `int netdev_register(struct netdev *ndev, struct netdev_ops *ops)`
此函数向网络协议栈注册网络设备。

#### 参数
- `ndev`:
要注册的非空网络设备实例
- `ops`:
由 SPI 主机驱动程序实现的管理钩子

#### 返回值
- 0: 成功
- -1: 失败

---

### `int netdev_unregister(struct netdev *ndev)`
此函数注销网络设备

#### 参数
- `ndev`:
要注销的非空网络设备实例

#### 返回值
- 0: 成功
- -1: 失败

---


### `int netdev_rx(struct netdev *ndev, struct pbuf *net_buf)`
SPI 主机驱动程序调用此函数将接收的网络数据包传递给网络协议栈

#### 参数
- `ndev`:
已接收数据包的非空网络设备实例
- `net_buf`:
包含接收的网络数据包的非空缓冲区。SPI 主机驱动程序将分配此缓冲区。网络协议栈应该释放此缓冲区。

#### 返回值
- 0: 成功
- -1: 失败

---

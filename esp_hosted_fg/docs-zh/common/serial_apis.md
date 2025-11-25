# 串行 API
- 串行 API 分为 `虚拟串行接口 API` 和 `串行驱动 API`
- 控制路径的演示应用使用 **虚拟串行接口**，[esp_hosted_fg/host/virtual_serial_if/include/serial_if.h](../../host/virtual_serial_if/include/serial_if.h)
- 虚拟串行接口使用串行驱动
- 串行驱动是特定平台的移植，它实际实现了特定于该平台的串行驱动 \
  例如，Linux 使用 `/dev/esps0` 作为串行驱动文件
- MPU（即基于 Linux 的主机）的串行驱动位于 **Linux 的串行驱动**，[esp_hosted_fg/host/linux/port/include/platform_wrapper.h](../../host/linux/port/include/platform_wrapper.h)

# 1. 虚拟串行接口 API

### 1.1 `int transport_pserial_open(void)`
打开虚拟串行接口

#### 返回值
- 0 : 成功
- !=0 : 失败

---

### 1.2 `uint16_t compose_tlv(uint8_t* buf, uint8_t* data, uint16_t data_length)`
- 需要通过虚拟串行接口写入的数据，需要首先以类型、长度和值元组的形式进行编码
- 以 TLV（类型-长度-值）格式在主机和 ESP 之间传输数据

```
| type | length | value |
```

- `type`
  - 0x01 : 用于端点名称
  - 0x02 : 用于数据
- `length`
  - 相应值字段的数据长度，16 位
- `value`
  - 要传输的实际数据

#### 参数
- `data`
  - 要格式化为 TLV 格式的数据
- `data_length`
  - `data` 的大小

#### 输出参数
- `buf`
  - TLV 格式化的缓冲区

#### 返回值
- `uint16_t`
  - TLV 格式化的 `buf` 的大小

---

### 1.3 `int transport_pserial_send(uint8_t* data, uint16_t data_length)`
在传输层以串行接口类型发送带长度参数的缓冲区

#### 参数
- `data`
  - 要写入的数据
- `data_length`
  - 要写入的字节数

#### 返回值
- 0 : 成功
- !=0 : 失败

---

### 1.4 `uint8_t * transport_pserial_read(uint32_t *out_nbyte)`
使用串行驱动读取并返回 protobuf 编码的缓冲区

#### 参数
- `uint32_t *out_nbyte`
  - 在虚拟串行接口上读取的字节数

#### 返回值
- `uint8_t *`
  - 指向读取数据的指针

---

### 1.5 `uint8_t parse_tlv(uint8_t* data, uint32_t* pro_len)`
- 解析标签、长度和值格式的 protobuf 编码数据
- 这将帮助应用程序解码 protobuf 有效载荷和有效载荷长度

#### 参数
- `uint8_t* data`
  - 在 `serial_drv_read()` 操作中读取的数据缓冲区

#### 输出参数
- `uint32_t* pro_len`
  - 串行数据传输了两个 TLV
  - 解析第一个 TLV 后，解析函数理解下一个 TLV 中的长度，该值是 protobuf 编码的消息长度

#### 返回值
- 0 : 成功
- -1 : 如果数据不是 TLV 格式则失败

---

### 1.6 `int transport_pserial_close(void)`
- 关闭虚拟串行接口

#### 返回值
- 0 : 成功
- -1 : 失败

---

# 2. 串行驱动 API

### 2.1 `struct serial_drv_handle_t* serial_drv_open (const char* transport)`
在 `/dev/esps0` 上打开字符驱动接口

#### 参数
- `transport`
  - 字符驱动文件名。例如，`/dev/esps0`

#### 返回值
- `struct serial_drv_handle_t*`
已打开的串行驱动实例的串行驱动结构指针
- NULL
  - 如果打开失败

---

### 2.2 `int control_path_platform_init(void)`
初始化有效的串行驱动实例，刷新串行驱动中的任何陈旧数据

#### 返回值
- 0 : 成功
- !=0 : 失败

---

### 2.3 `int serial_drv_write (struct serial_drv_handle_t* serial_drv_handle, uint8_t* buf, int in_count, int* out_count)`
写入串行驱动。写入时，它会调用 ESP-Hosted 传输层（如 SPI / SDIO）提供的写入方法

#### 参数
- `struct serial_drv_handle_t* serial_drv_handle`
  - 串行驱动实例
- `uint8_t* buf`
  - 要写入的缓冲区
- `int in_count`
  - 从 `buf` 写入的字节数

#### 输出参数
- `int* out_count`
  - 写入串行驱动的字节数

#### 返回值
- 0 : 成功
- !=0 : 失败

---

### 2.4  `uint8_t * serial_drv_read(struct serial_drv_handle_t *serial_drv_handle, int *out_nbyte)`
- 在串行驱动上读取串行消息并进行两步 TLV 解析
- 返回 TLV 解析后的缓冲区
- 使用 `parse_tlv()` 解析 TLV（类型、长度、值）
- 输出缓冲区仍然是 protobuf 编码的，调用者应该进行 protobuf 解码

#### 参数
- `struct serial_drv_handle_t* serial_drv_handle`
  - 串行驱动实例

#### 输出参数
- `out_nbyte`
  - 返回缓冲区的字节大小

#### 返回值
- 从 TLV 格式中读取的输出缓冲区

---

### 2.5 `int control_path_platform_deinit(void)`
清理串行驱动使用的资源。应该在关闭串行驱动之前调用

#### 返回值
- 0 : 成功
- !=0 : 失败

---

### 2.6 `int serial_drv_close (struct serial_drv_handle_t** serial_drv_handle)`
关闭已打开的有效串行驱动实例

#### 参数
- `struct serial_drv_handle_t** serial_drv_handle`
已打开的串行驱动实例的串行驱动指针

#### 返回值
- 0 : 成功
- !=0 : 失败

---

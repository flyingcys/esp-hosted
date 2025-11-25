# C语言演示应用

### 介绍
- 这个演示应用展示了配置控制路径的方法。
- 应用可在目录 [c_support/](../../host/linux/host_control/c_support) 下找到
- 应用使用 [控制路径API](./ctrl_apis.md) 与 [`Hosted控制库`](../../host/control_lib) 交互。
- API头文件可在 [ctrl_api.h](../../host/control_lib/include/ctrl_api.h) 找到

## 示例应用

c_support目录包含多个与ESP设备接口的应用：

- 1. `test.out` \
使用 **test.c**: 用于测试控制RPC API的简单演示应用

- 2. `stress.out` \
使用 **stress.c**: 控制路径API的内部压力测试

- 3. `hosted_shell.out` \
**hosted_shell.c**: 基于测试扩展的交互式shell接口

- 4. `hosted_daemon.out` \
**hosted_daemon.c**: 网络管理的后台守护进程

这些应用以 [Hosted控制库](../../host/control_lib/) 为基础工作。\
这些应用还使用 **app_custom_rpc.c**，它为应用特定通信提供简单的自定RPC实现

## 1. 演示应用 (test.c)

### 源文件
- 源文件为 [test.c](../../host/linux/host_control/c_support/test.c) 和 [test_utils.c](../../host/linux/host_control/c_support/test_utils.c)
- 配置文件：[ctrl_config.h](../../host/linux/host_control/c_support/ctrl_config.h)

### 控制路径命令列表
- 以下是演示应用中展示的控制路径命令列表

| 命令行参数 | 操作 |
|:----|:----|
| get_sta_mac_addr | 获取Wi-Fi站点模式的Mac地址 |
| get_softap_mac_addr | 获取Wi-Fi软AP模式的Mac地址 |
| set_sta_mac_addr | 设置Wi-Fi站点模式的Mac地址 |
| set_softap_mac_addr | 设置Wi-Fi软AP模式的Mac地址 |
|||
| get_wifi_mode | 获取当前Wi-Fi模式 |
| set_wifi_mode | 设置Wi-Fi模式 |
|||
| get_ap_scan_list | 获取邻近AP（Wi-Fi路由器或热点）列表 |
| sta_connect | 连接ESP站点到外部AP（Wi-Fi路由器或热点），将ESP站点的MAC地址分配给`ethsta0`并启用`ethsta0`接口 |
| get_sta_config | 获取站点模式下已连接AP的详细信息 |
| sta_disconnect | 断开ESP站点与外部AP的连接并关闭`ethsta0`接口 |
|||
| set_softap_vendor_ie | 设置ESP软AP的厂商信息元素 |
| reset_softap_vendor_ie | 重置ESP软AP的厂商信息元素 |
| softap_start | 启动ESP软AP，将ESP软AP的MAC地址分配给`ethap0`并启用`ethap0`接口 |
| get_softap_config | 获取软AP配置 |
| softap_connected_sta_list | 获取软AP的已连接站点信息 |
| softap_stop | 停止ESP软AP并关闭`ethap0`接口 |
|||
| set_wifi_powersave_mode | 设置Wi-Fi省电模式 |
| get_wifi_powersave_mode | 获取Wi-Fi省电模式 |
|||
| set_wifi_max_tx_power | 设置Wi-Fi最大发射功率 |
| get_wifi_curr_tx_power | 获取Wi-Fi当前发射功率 |
|||
| ota </path/to/ota_image.bin> | 使用本地OTA二进制文件执行OTA操作 |
|||
| get_fw_version | 获取固件版本 |
| enable_wifi | 启用Wi-Fi驱动程序 |
| disable_wifi | 禁用Wi-Fi驱动程序 |
| enable_bt | 启用蓝牙驱动程序 |
| disable_bt | 禁用蓝牙驱动程序 |
|||
| get_fw_version | 获取固件版本 |
|||
| get_dhcp_dns_status | 获取DHCP和DNS状态（启用网络分离时有效） |
|||
| set_country_code | 在禁用IEEE802.11d的情况下设置国家代码 |
| set_country_code_enabled | 在启用IEEE802.11d的情况下设置国家代码 |
| get_country_code | 获取当前国家代码|
|||
| send_packed_data__only_ack | 自定义RPC演示1 - 发送数据仅需确认 |
| send_packed_data__echo_back_as_response | 自定义RPC演示2 - 发送数据并接收回应作为响应 |
| send_packed_data__echo_back_as_event | 自定义RPC演示3 - 发送数据并接收回应作为事件 |



> [!NOTE]
>
> 1. 当启用IEEE802.11d时，使用站点所连接AP的国家信息。例如，如果配置的国家是美国，而站点连接的AP的国家信息是日本，那么将使用日本的国家信息。如果站点与AP断开连接，国家信息会自动设置回站点的国家信息，在此示例中为美国。
> 2. 当禁用IEEE802.11d时，始终使用配置的国家信息。
> 3. 当由于配置或站点连接到不同的外部AP而导致国家信息发生变化时，软AP的探测响应/信标中的国家IE也会发生变化。

### 运行方法
它使用[ctrl_api.h](../../host/control_lib/include/ctrl_api.h)中的API。用户应首先修改[ctrl_config.h](../../host/linux/host_control/c_support/ctrl_config.h)中的配置参数。然后在[c_support/](../../host/linux/host_control/c_support)中运行`make`来编译`test.c`。

请按以下方式执行`test.out`。

```sh
$ make
$ sudo ./test.out \
	[ get_sta_mac_addr      || get_softap_mac_addr     || set_sta_mac_addr          || \
	  set_softap_mac_addr   || get_wifi_mode           || set_wifi_mode             || \
	  get_ap_scan_list      || sta_connect             || get_sta_config            || \
	  sta_disconnect        || set_softap_vendor_ie    || reset_softap_vendor_ie    || \
	  softap_start          || get_softap_config       || softap_connected_sta_list || \
	  softap_stop           || set_wifi_powersave_mode || get_wifi_powersave_mode   || \
	  set_wifi_max_tx_power || get_wifi_curr_tx_power  || \
	  ota </path/to/esp_firmware_network_adapter.bin> || \
	  enable_wifi || disable_wifi || enable_bt || disable_bt || get_fw_version || \
	  set_country_code || set_country_code_enabled || get_country_code || \
	  get_dhcp_dns_status || send_packed_data__only_ack || \
	  send_packed_data__echo_back_as_response || send_packed_data__echo_back_as_event
	]
```
例如，
```sh
$ sudo ./test.out get_wifi_mode
```

### 注意要点
- 在站点模式下连接到AP
  - 在`sta_connect`之后，用户需要运行DHCP客户端从外部AP获取IP地址。然后网络数据路径将为上层应用程序打开，以使用`ethsta0`接口进行数据通信。示例如下。

  ```sh
  $ sudo killall dhclient      # kill earlier dhclient processes
  $ sudo dhclient ethsta0 -v   # Run DHCP client to get IP from AP/Router
  ```

- 在站点模式下断开AP连接
  - 断开连接后，用户可以删除DHCP租约。例如，

  ```sh
  $ sudo dhclient ethsta0 -r     # clean-up earlier assigned DHCP IP
  and
    $ sudo killall dhclient      # kill earlier dhclient processes

  ```

- 对于软AP厂商特定IE
  - `set_softap_vendor_ie`只有在启动ESP软AP之前执行才会生效
  - 一旦设置了厂商IE，连续的`set_softap_vendor_ie`操作将失败，除非使用`reset_softap_vendor_ie`重置厂商IE或重启ESP
- 软AP启动
  - 在`softap_start`启动数据连接后，在树莓派上设置DHCP服务器，或为AP接口（`ethap0`）配置静态IP地址。示例如下：

  ```sh
  $ sudo dnsmasq --no-daemon --no-resolv --no-poll --dhcp-script=/system/bin/dhcp_announce --dhcp-range=192.168.4.1,192.168.4.20,1h

  $ sudo ifconfig ethap0 192.168.4.5
  ```

- 软AP停止
  - 停止软AP后，可以根据用户期望关闭/终止dnsmasq

- OTA
  - 使用C语言的OTA更新目前假设完整的二进制文件已下载到本地
  - 使用HTTP URL的OTA更新仅在[Python演示应用](python_demo.md#ota-update)中支持
  - 如果需要基于HTTP的OTA更新，用户可以使用第三方HTTP客户端库实现

  ```sh
  ex.
  ./test.out ota </path/to/ota_image.bin>
  ```

- 设置Wi-Fi最大发射功率
  - 这只是对Wi-Fi驱动程序的请求。实际设置的功率可能与确切请求的功率略有不同。

## 2. 压力测试应用 (stress.c)

[stress.c](../../host/linux/host_control/c_support/stress.c)用于控制路径API的内部压力测试。它类似于演示应用程序，但另外允许多次迭代测试。

### 源文件
- 源文件为[stress.c](../../host/linux/host_control/c_support/stress.c)和[test_utils.c](../../host/linux/host_control/c_support/test_utils.c)
- 配置文件：[ctrl_config.h](../../host/linux/host_control/c_support/ctrl_config.h)

### 运行方法
- 从配置文件更改预期配置
- 在[c_support](../../host/linux/host_control/c_support)目录中运行`make stress`来编译`stress.c`。
- 请按以下方式执行`stress.out`。

```sh
$ sudo ./stress.out <Number of test iterations> [get_sta_mac_addr] [get_softap_mac_addr] \
		[set_sta_mac_addr] [set_softap_mac_addr] [get_wifi_mode] [set_wifi_mode] \
		[get_ap_scan_list] [sta_connect] [get_sta_config] [sta_disconnect] \
		[set_softap_vendor_ie] [reset_softap_vendor_ie] [softap_start] \
		[get_softap_config] [softap_connected_sta_list] [softap_stop] \
		[set_wifi_powersave_mode] [get_wifi_powersave_mode] [set_wifi_max_tx_power] \
		[get_wifi_curr_tx_power] [set_country_code] [set_country_code_enabled] [get_country_code] \
		[ota </path/to/esp_firmware_network_adaptor.bin>]

例如：
$ sudo ./stress.out 10 scan sta_connect sta_disconnect ap_start sta_list ap_stop wifi_tx_power
```

## 3. 交互式Shell应用 (hosted_shell.c)

[hosted_shell.c](../../host/linux/host_control/c_support/hosted_shell.c)提供了一个用于控制ESP设备的交互式shell界面。它通过具有命令自动补全和提示等功能的命令行shell，提供了一种更用户友好的设备交互方式。


### 功能特性
- 交互式命令行界面
- 命令和参数的Tab补全
- 命令提示
- 所有命令的帮助文档

### 构建和运行方法

###### replxx
`replxx`用作命令行处理器，即shell处理程序。您可以自由更改为首选的shell处理程序。

您需要按照GitHub页面安装replxx，https://github.com/AmokHuginnsson/replxx。

```sh
# install replxx software from above link first
$ make hosted_shell
$ sudo ./hosted_shell.out
```

在shell中，您可以双凼tab键查看所有可用命令

## 4. 网络管理守护进程 (hosted_daemon.c)

[hosted_daemon.c](../../host/linux/host_control/c_support/hosted_daemon.c)实现了一个后台守护进程，用于管理ESP设备的网络接口。它处理网络事件并根据来自ESP设备的事件自动配置接口。

### 功能特性
- 作为后台守护进程运行
- 自动管理网络接口
- 处理DHCP和DNS配置
- 响应来自ESP设备的网络状态变化

### 构建和运行方法
```sh
$ make hosted_daemon
$ sudo ./hosted_daemon.out
```

以前台模式运行（用于调试）：
```sh
$ sudo ./hosted_daemon.out -f
```

# 自定义RPC通信 (app_custom_rpc.c)

[app_custom_rpc.c](../../host/linux/host_control/c_support/app_custom_rpc.c)演示了如何使用ESP Hosted的自定义远程过程调用（RPC）功能。这允许主机和ESP设备之间进行应用程序特定的通信。

### 功能特性
- 演示主机和ESP设备之间的自定义通信
- 允许发送带有自定义数据的事件和请求
- 展示如何处理自定义响应和事件

> [!NOTE]
>
> 1. 提供用于在主机和ESP设备之间发送打包数据的API。
> 2. 用户负责在发送前序列化数据并在接收后反序列化。

### Example Demo Functions
- `custom_rpc_demo1_request_only_ack`: Sends a request with only acknowledgement (uses `CUSTOM_RPC_REQ_ID__ONLY_ACK`)
- `custom_rpc_demo2_request_echo_back_as_response`: Sends data and receives an echo back as response (uses `CUSTOM_RPC_REQ_ID__ECHO_BACK_RESPONSE`)
- `custom_rpc_demo3_request_echo_back_as_event`: Sends data and receives echo back as an event (uses `CUSTOM_RPC_REQ_ID__ECHO_BACK_AS_EVENT` and `CUSTOM_RPC_EVENT_ID__DEMO_ECHO_BACK_REQUEST`)

These demos are integrated in applications like `test.out` and `hosted_shell.out` and demonstrate the complete flow of custom RPC communication between host and ESP device.
It uses underlying control path API for reliable communication.

> [!NOTE]
>
> Current APIs discussed can carry your own 'packed' data from host to slave or vice versa. If you need pure serialised message handling, you can add new message in esp_hosted_config.proto and handle similar to other existing RPC protobuf messages

### Adding New Application-Specific RPC

1. Get ready with your own packed data in bytes. **The data would be assumed to be already serialized**, outside knowledge of ESP-Hosted
2. User can extend functionalities to add new user request IDs and Event IDs in file [esp_hosted_custom_rpc.h](../../host/linux/host_control/include/esp_hosted_custom_rpc.h)
3. Implementation of **host handlers** & adding own message types:
- Header
  - Use the provided APIs in `esp_hosted_custom_rpc.h` to send and receive custom RPC data
  - Optionally add new Request or Event IDs to the existing enums:
    ```c
    typedef enum {
        CUSTOM_RPC_REQ_ID__ONLY_ACK = 1,
        CUSTOM_RPC_REQ_ID__ECHO_BACK_RESPONSE,
        CUSTOM_RPC_REQ_ID__ECHO_BACK_AS_EVENT,
        /* Add your custom request IDs here */
    } custom_rpc_req_id_e;

    typedef enum {
        CUSTOM_RPC_EVENT_ID__DEMO_ECHO_BACK_REQUEST = 1,
        /* Add your custom event IDs here */
    } custom_rpc_event_id_e;
    ```

- Host
  - Add your custom `requests` or `events` in [app_custom_rpc.c](../../host/linux/host_control/c_support/app_custom_rpc.c) and [app_custom_rpc.h](../../host/linux/host_control/c_support/app_custom_rpc.h).
  - Optionally, add your own Request and Message ID handling functions similar to the existing demo functions

  > [!CAUTION] Custom RPC Request - Response
  >
  > 1. The handlers in these requests should be as concise as possible.
  > 2. Although it is not interrupt context, try not to have blocking calls in the response handler, as this function is called as callback.

- Slave
  - In [slave_control.c](../../esp/esp_driver/network_adapter/main/slave_control.c), the default response handler for underlying RPC request handler is called with:
  ```c
  register_custom_rpc_unserialised_req_handler()
  ```
  - [esp_hosted_coprocessor.c](../../esp/esp_driver/network_adapter/main/esp_hosted_coprocessor.c): The default response handler for these requests is handled with:
  ```c
  register_custom_rpc_unserialised_req_handler(handle_custom_unserialised_rpc_request);
  ```
  - For your own message IDs, add cases in `handle_custom_unserialised_rpc_request()`

  > [!CAUTION] Custom RPC events
  >
  > 1. The handlers in these requests should be as concise as possible.
  > 2. Although it is not interrupt context, try not to have blocking calls in the response handler, as this function is called as callback.
  > 3. Refrain sending any synchronous RPC request as this would make it dead block (RPC Request `without` a response function callback registered - > `Sync RPC Req`)
  > 4. Sending any 'asynchronous' RPC request is supported (RPC Request `with` a response function callback registered - > `Async RPC Req`)

  - You can also trigger events instead of immediate responses as demonstrated in `CUSTOM_RPC_REQ_ID__ECHO_BACK_AS_EVENT`
  - To add your own event, you can re-use `create_and_send_custom_rpc_unserialised_event()`

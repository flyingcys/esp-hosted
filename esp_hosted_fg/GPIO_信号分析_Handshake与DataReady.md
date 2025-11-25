# ESP-Hosted SPI 通信中的 GPIO 信号深度分析

## Handshake GPIO 与 Data Ready GPIO 的作用与区别

---

## 📋 目录

1. [概述](#1-概述)
2. [Handshake GPIO 详解](#2-handshake-gpio-详解)
3. [Data Ready GPIO 详解](#3-data-ready-gpio-详解)
4. [两者的核心区别](#4-两者的核心区别)
5. [SPI 事务流程与时序](#5-spi-事务流程与时序)
6. [代码实现分析](#6-代码实现分析)
7. [配置选项](#7-配置选项)
8. [最佳实践与注意事项](#8-最佳实践与注意事项)

---

## 1. 概述

在 ESP-Hosted 项目的 SPI 通信方案中，除了标准的 4 线 SPI（MOSI、MISO、CLK、CS）之外，还使用了两个额外的 GPIO 信号来实现高效的握手和数据同步机制：

| 信号名称 | 方向 | 作用概要 |
|---------|------|---------|
| **Handshake** | ESP → Host (输出) | 指示 ESP 外设已准备好执行 SPI 事务 |
| **Data Ready** | ESP → Host (输出) | 指示 ESP 外设有有效数据要发送给主机 |

这两个信号协同工作，实现了：
- ✅ 避免主机在从机未就绪时发起事务
- ✅ 减少无意义的空事务（没有数据交换）
- ✅ 提高通信效率和功耗优化

---

## 2. Handshake GPIO 详解

### 2.1 基本定义

**Handshake GPIO** 是一个由 ESP 外设（从机）控制的输出引脚，用于向主机指示 SPI 外设硬件是否已准备好接受下一次 SPI 事务。

### 2.2 物理特性

```c
// 在 spi_slave_api.c 中的定义
#define GPIO_HANDSHAKE             CONFIG_ESP_SPI_GPIO_HANDSHAKE
#define GPIO_MASK_HANDSHAKE        (1ULL << GPIO_HANDSHAKE)

// GPIO 配置为输出模式
gpio_config_t io_conf={
    .intr_type=GPIO_INTR_DISABLE,
    .mode=GPIO_MODE_OUTPUT,
    .pin_bit_mask=GPIO_MASK_HANDSHAKE
};

// 配置上拉以避免悬空时的干扰
gpio_set_pull_mode(CONFIG_ESP_SPI_GPIO_HANDSHAKE, H_HS_PULL_REGISTER);
```

### 2.3 信号控制逻辑

#### 设置为高电平（Set）
```c
#define set_handshake_gpio()   gpio_set_level(GPIO_HANDSHAKE, 1);
```

**触发时机：** 在 `spi_post_setup_cb()` 回调函数中
```c
static void IRAM_ATTR spi_post_setup_cb(spi_slave_transaction_t *trans)
{
    /* ESP peripheral ready for spi transaction. Set handshake line high. */
    set_handshake_gpio();
}
```

**含义：** "我（ESP 从机）已将 SPI 事务排队到硬件，DMA 和 SPI 外设已就绪，主机现在可以开始时钟传输数据了！"

#### 复位为低电平（Reset）
```c
#define reset_handshake_gpio() gpio_set_level(GPIO_HANDSHAKE, 0);
```

**触发时机：**

1. **标准模式（HS_DEASSERT_ON_CS=0）：** 在事务完成后
```c
static void IRAM_ATTR spi_post_trans_cb(spi_slave_transaction_t *trans)
{
#if !HS_DEASSERT_ON_CS
    /* Clear handshake line */
    reset_handshake_gpio();
#endif
}
```

2. **CS 边沿触发模式（HS_DEASSERT_ON_CS=1）：** 通过 CS 引脚中断
```c
static void IRAM_ATTR gpio_disable_hs_isr_handler(void* arg)
{
#if HS_DEASSERT_ON_CS
    int level = gpio_get_level(GPIO_CS);
    if (level == 0) {
        /* CS is asserted, disable HS */
        reset_handshake_gpio();
    }
#endif
}
```

### 2.4 协议作用

> **核心原则：** 主机**不允许**在 Handshake 为低电平时发起 SPI 事务。

这是一个硬性协议要求，确保：
- 从机 SPI 外设已完成上一次事务处理
- DMA 缓冲区已更新并准备好
- 避免数据丢失或错乱

---

## 3. Data Ready GPIO 详解

### 3.1 基本定义

**Data Ready GPIO** 是一个由 ESP 外设（从机）控制的输出引脚，用于通知主机"我有实际的数据包要发送给你"。

### 3.2 物理特性

```c
// 在 spi_slave_api.c 中的定义
#define GPIO_DATA_READY            CONFIG_ESP_SPI_GPIO_DATA_READY
#define GPIO_MASK_DATA_READY       (1ULL << GPIO_DATA_READY)

// GPIO 配置为输出模式
gpio_config_t io_data_ready_conf={
    .intr_type=GPIO_INTR_DISABLE,
    .mode=GPIO_MODE_OUTPUT,
    .pin_bit_mask=GPIO_MASK_DATA_READY
};

// 配置上拉以避免悬空时的干扰
gpio_set_pull_mode(CONFIG_ESP_SPI_GPIO_DATA_READY, H_DR_PULL_REGISTER);
```

### 3.3 信号控制逻辑

#### 设置为高电平（Set）
```c
#define set_dataready_gpio()   gpio_set_level(GPIO_DATA_READY, 1);
```

**触发场景：**

1. **发送启动事件时：**
```c
void generate_startup_event(uint8_t cap)
{
    // ... 准备启动事件数据 ...
    
    // 将事件加入发送队列
    xQueueSend(spi_tx_queue[PRIO_Q_OTHERS], &buf_handle, portMAX_DELAY);
    xSemaphoreGive(spi_tx_sem);
    
    // 通知主机有数据
    set_dataready_gpio();
    
    queue_next_transaction();
}
```

2. **应用层写入数据时：**
```c
static int32_t esp_spi_write(interface_handle_t *handle, 
                             interface_buffer_handle_t *buf_handle)
{
    // ... 准备发送缓冲区 ...
    
    // 加入发送队列
    xQueueSend(spi_tx_queue[PRIO_Q_OTHERS], &tx_buf_handle, portMAX_DELAY);
    xSemaphoreGive(spi_tx_sem);
    
    // 通知主机有数据
    set_dataready_gpio();
    
    return tx_buf_handle.payload_len;
}
```

#### 复位为低电平（Reset）
```c
#define reset_dataready_gpio() gpio_set_level(GPIO_DATA_READY, 0);
```

**触发场景：** 当发送队列为空，使用 dummy buffer 时
```c
static uint8_t * get_next_tx_buffer(uint32_t *len)
{
    interface_buffer_handle_t buf_handle = {0};
    esp_err_t ret = ESP_OK;

    // 尝试从发送队列获取数据
    ret = xQueueReceive(spi_tx_queue, &buf_handle, 0);
    
    if (ret == pdTRUE && buf_handle.payload) {
        // 有真实数据
        *len = buf_handle.payload_len;
        return buf_handle.payload;
    }

    /* No real data, using dummy buffer */
    ESP_LOGV(TAG, "[TX] No data - using dummy buffer");
    reset_dataready_gpio();  // 清除数据就绪标志
    return dummy_buffer;
}
```

### 3.4 协议作用

> **优化目的：** 帮助主机决定是否值得发起 SPI 事务。

Data Ready 信号实现了**按需通信**：
- ✅ 当 ESP 有数据时，主动通知主机
- ✅ 当 ESP 无数据时，主机可以选择不发起事务（除非主机自己有数据要发送）
- ✅ 减少无效的 dummy 事务，节省 CPU 和总线资源

---

## 4. 两者的核心区别

### 4.1 对比总结表

| 维度 | **Handshake GPIO** | **Data Ready GPIO** |
|------|-------------------|-------------------|
| **主要作用** | 指示 **硬件就绪状态** | 指示 **数据可用性** |
| **检查内容** | SPI 外设是否已准备好事务 | 发送队列是否有有效数据 |
| **协议级别** | **强制性** 协议要求 | **优化性** 协议建议 |
| **违反后果** | 数据丢失、通信失败 | 执行不必要的空事务 |
| **信号持续** | 事务排队时拉高，事务完成后拉低 | 有数据时拉高，数据取走后拉低 |
| **主机决策** | 必须等待 Handshake=HIGH 才能发起事务 | 根据 DataReady 决定是否值得发起事务 |
| **设置时机** | 在 `spi_post_setup_cb()` 中 | 在数据加入队列后立即设置 |
| **清除时机** | 在事务完成回调或 CS 中断中 | 在队列为空返回 dummy buffer 时 |

### 4.2 类比说明

可以用快递员和收件人的关系来理解：

- **Handshake = "快递员到门口了"**  
  快递员必须先按门铃通知你他已经准备好了，你才能开门接收包裹。

- **Data Ready = "快递员手里有包裹"**  
  快递员可能只是路过（没包裹），也可能真的有包裹要送。Data Ready 告诉你"我这次是真的有东西给你"。

如果 Handshake=HIGH（快递员在门口）但 Data Ready=LOW（手里没包裹），你可以选择：
- 如果你自己有东西要寄出去 → 开门交易
- 如果你也没东西要寄 → 不开门，等下次

---

## 5. SPI 事务流程与时序

### 5.1 完整事务时序图

```
ESP 从机侧：
    1. 准备 TX/RX Buffer
    2. 调用 spi_slave_queue_trans()
    3. [spi_post_setup_cb] ─────────> set_handshake_gpio() ──┐
    4. 如果 TX 有效数据 ─────────────> set_dataready_gpio() ─┤
                                                            │
                                                            ▼
主机侧：                                              收到中断
    5. [GPIO 中断触发]
    6. 检查 gpio_handshake 状态
       ├─ if LOW  → 忽略，等待
       └─ if HIGH → 继续判断
    7. 检查 gpio_rx_data_ready 和本地 TX 队列
       ├─ if (data_ready==HIGH || 本地有数据) → 执行 SPI 事务
       └─ else → 跳过，等待下次
    8. 执行 SPI 传输（交换 TX/RX 数据）
                                                            │
                                                            ▼
ESP 从机侧：                                          事务完成
    9. [spi_post_trans_cb 或 CS 中断] ──> reset_handshake_gpio()
   10. 如果 TX 是有效数据 ──────────────> reset_dataready_gpio()
   11. 处理接收到的数据
   12. queue_next_transaction() ────────> 回到步骤 1
```

### 5.2 关键时间点说明

| 阶段 | Handshake 状态 | Data Ready 状态 | 主机行为 |
|-----|---------------|----------------|---------|
| 初始状态 | LOW | LOW | 等待中断 |
| 事务排队后 | **HIGH** | HIGH（如有数据）| 收到中断 |
| 主机判断 | HIGH | HIGH/LOW | 决定是否传输 |
| 事务进行中 | HIGH | 不变 | SPI 传输中 |
| 事务完成后 | **LOW** | **LOW**（如有数据） | 处理数据 |

---

## 6. 代码实现分析

### 6.1 ESP 从机侧（Slave）

#### 初始化配置
```c
static interface_handle_t * esp_spi_init(void)
{
    // ... SPI 总线配置 ...
    
    // 配置 Handshake 为输出
    gpio_config_t io_conf={
        .intr_type=GPIO_INTR_DISABLE,
        .mode=GPIO_MODE_OUTPUT,
        .pin_bit_mask=GPIO_MASK_HANDSHAKE
    };
    gpio_config(&io_conf);
    reset_handshake_gpio();  // 初始为低
    
    // 配置 Data Ready 为输出
    gpio_config_t io_data_ready_conf={
        .intr_type=GPIO_INTR_DISABLE,
        .mode=GPIO_MODE_OUTPUT,
        .pin_bit_mask=GPIO_MASK_DATA_READY
    };
    gpio_config(&io_data_ready_conf);
    reset_dataready_gpio();  // 初始为低
    
    // 注册 CS 引脚中断（用于控制 Handshake 清除时机）
    register_hs_disable_pin(GPIO_CS);
    
    // ... 其余初始化 ...
}
```

#### 事务处理流程
```c
static void spi_transaction_post_process_task(void* pvParameters)
{
    for (;;) {
        // 等待事务完成
        ESP_ERROR_CHECK(spi_slave_get_trans_result(ESP_SPI_CONTROLLER, 
                                                    &spi_trans, portMAX_DELAY));

#if HS_DEASSERT_ON_CS
        // 在 CS 边沿模式下，等待 CS 释放再排队下一个事务
        xSemaphoreTake(wait_cs_deassert_sem, portMAX_DELAY);
#endif

        // 立即排队下一个事务（保持流水线）
        queue_next_transaction();  // 这里会触发 set_handshake_gpio()

        // 处理接收到的数据
        if (spi_trans->rx_buffer) {
            rx_buf_handle.payload = spi_trans->rx_buffer;
            process_spi_rx(&rx_buf_handle);
        }

        // 释放 TX 缓冲区
        if (spi_trans->tx_buffer != dummy_buffer) {
            spi_buffer_tx_free((void *)spi_trans->tx_buffer);
        }

        spi_trans_free(spi_trans);
    }
}
```

### 6.2 主机侧实现

#### Linux 主机（host/linux/host_driver/esp32/spi/esp_spi.c）

```c
// 两个中断处理函数（功能相同，都唤醒 SPI 工作任务）
static irqreturn_t spi_data_ready_interrupt_handler(int irq, void * dev)
{
#if defined(CONFIG_ESP_HOSTED_USE_WORKQUEUE)
    if (spi_context.spi_workqueue)
        queue_work(spi_context.spi_workqueue, &spi_context.spi_work);
#else
    up(&spi_sem);
#endif
    return IRQ_HANDLED;
}

static irqreturn_t spi_interrupt_handler(int irq, void * dev)
{
    // 同上，唤醒 SPI 任务
#if defined(CONFIG_ESP_HOSTED_USE_WORKQUEUE)
    if (spi_context.spi_workqueue)
        queue_work(spi_context.spi_workqueue, &spi_context.spi_work);
#else
    up(&spi_sem);
#endif
    return IRQ_HANDLED;
}

// 中断注册
status = request_irq(gpio_to_irq(context->handshake_gpio), 
                     spi_interrupt_handler,
                     IRQF_SHARED | IRQF_TRIGGER_RISING,
                     "ESP_SPI_Handshake", context);

status = request_irq(gpio_to_irq(context->dataready_gpio), 
                     spi_data_ready_interrupt_handler,
                     IRQF_SHARED | IRQF_TRIGGER_RISING,
                     "ESP_SPI_DataReady", context);
```

#### STM32 主机（host/stm32/driver/transport/spi/spi_drv.c）

```c
// GPIO 外部中断回调
void HAL_GPIO_EXTI_Callback(uint16_t GPIO_Pin)
{
    if ((GPIO_Pin == GPIO_DATA_READY_Pin) ||
        (GPIO_Pin == GPIO_HANDSHAKE_Pin))
    {
        // 释放信号量通知主任务
        if (osSemaphore != NULL) {
            osSemaphoreRelease(osSemaphore);
        }
    }
}

// 检查并执行 SPI 事务
static void check_and_execute_spi_transaction(void)
{
    uint8_t *txbuff = NULL;
    uint8_t is_valid_tx_buf = 0;
    GPIO_PinState gpio_handshake = GPIO_PIN_RESET;
    GPIO_PinState gpio_rx_data_ready = GPIO_PIN_RESET;

    // 读取 Handshake 引脚：从机是否就绪？
    gpio_handshake = HAL_GPIO_ReadPin(GPIO_HANDSHAKE_GPIO_Port,
                                      GPIO_HANDSHAKE_Pin);

    // 读取 Data Ready 引脚：从机是否有数据？
    gpio_rx_data_ready = HAL_GPIO_ReadPin(GPIO_DATA_READY_GPIO_Port,
                                          GPIO_DATA_READY_Pin);

    if (gpio_handshake == GPIO_PIN_SET) {
        // 从机已就绪，获取本地待发送数据
        txbuff = get_tx_buffer(&is_valid_tx_buf);

        // 决策逻辑：从机有数据 OR 主机有数据
        if ((gpio_rx_data_ready == GPIO_PIN_SET) ||
            (is_valid_tx_buf)) {
            // 执行 SPI 事务
            execute_spi_transaction(txbuff);
        } else {
            // 都没数据，跳过这次事务
            // 释放空的 TX buffer
            if (txbuff) {
                free_tx_buffer(txbuff);
            }
        }
    }
}
```

---

## 7. 配置选项

### 7.1 Handshake 清除模式

#### 配置宏：`CONFIG_ESP_SPI_DEASSERT_HS_ON_CS`

```c
#if defined(CONFIG_ESP_SPI_DEASSERT_HS_ON_CS)
#define HS_DEASSERT_ON_CS (1)
#else
#define HS_DEASSERT_ON_CS (0)
#endif
```

#### 两种模式对比

| 模式 | HS_DEASSERT_ON_CS | Handshake 清除时机 | CS 中断类型 | 适用场景 |
|-----|-------------------|-------------------|------------|---------|
| **标准模式** | 0 | 在 `spi_post_trans_cb()` 中 | `GPIO_INTR_NEGEDGE` | 主机能够快速响应 |
| **CS 边沿模式** | 1 | 在 CS 引脚中断中 | `GPIO_INTR_ANYEDGE` | 主机延迟释放 CS |

#### CS 边沿模式的必要性

某些 MCU 主机在 SPI 事务结束后会延迟一段时间才释放 CS 引脚。如果 ESP 从机在 CS 仍然保持 ASSERT 状态时就拉高 Handshake 并排队下一个事务，可能导致：

1. 从机 SPI 硬件误以为事务继续
2. 主机没有发送时钟，导致数据丢失
3. 通信不稳定

**解决方案：** 在 CS 边沿中断中控制 Handshake 的清除
```c
static void IRAM_ATTR gpio_disable_hs_isr_handler(void* arg)
{
#if HS_DEASSERT_ON_CS
    int level = gpio_get_level(GPIO_CS);
    if (level == 0) {
        /* CS is asserted (LOW), disable HS */
        reset_handshake_gpio();
    } else {
        /* CS is deasserted (HIGH), transaction complete */
        if (wait_cs_deassert_sem)
            xSemaphoreGive(wait_cs_deassert_sem);
    }
#endif
}
```

### 7.2 GPIO 引脚配置

#### ESP 从机侧（sdkconfig）

```kconfig
CONFIG_ESP_SPI_GPIO_MOSI=13
CONFIG_ESP_SPI_GPIO_MISO=12
CONFIG_ESP_SPI_GPIO_CLK=15
CONFIG_ESP_SPI_GPIO_CS=14
CONFIG_ESP_SPI_GPIO_HANDSHAKE=2
CONFIG_ESP_SPI_GPIO_DATA_READY=4
```

#### 主机侧（以 STM32 为例，在 CubeMX 中配置）

```c
// 在 gpio.c 或 main.h 中生成
#define GPIO_HANDSHAKE_Pin       GPIO_PIN_6
#define GPIO_HANDSHAKE_GPIO_Port GPIOC
#define GPIO_DATA_READY_Pin      GPIO_PIN_7
#define GPIO_DATA_READY_GPIO_Port GPIOC

// 配置为外部中断模式
GPIO_InitStruct.Pin = GPIO_HANDSHAKE_Pin;
GPIO_InitStruct.Mode = GPIO_MODE_IT_RISING;  // 上升沿触发
GPIO_InitStruct.Pull = GPIO_PULLDOWN;
HAL_GPIO_Init(GPIO_HANDSHAKE_GPIO_Port, &GPIO_InitStruct);

// 使能中断
HAL_NVIC_SetPriority(EXTI9_5_IRQn, 5, 0);
HAL_NVIC_EnableIRQ(EXTI9_5_IRQn);
```

---

## 8. 最佳实践与注意事项

### 8.1 硬件设计建议

1. **上拉/下拉电阻配置**
   ```c
   // ESP 从机侧已内置上拉配置
   gpio_set_pull_mode(GPIO_HANDSHAKE, GPIO_PULLDOWN_ONLY);
   gpio_set_pull_mode(GPIO_DATA_READY, GPIO_PULLDOWN_ONLY);
   ```
   - 建议在 PCB 上添加 10kΩ 下拉电阻作为额外保护
   - 确保系统启动时引脚不会悬空导致误触发

2. **信号完整性**
   - Handshake 和 Data Ready 是关键控制信号，需确保信号质量
   - 如果线长 >10cm，考虑串联 22Ω~33Ω 电阻抑制振铃
   - 避免与高速信号（如 SPI CLK）平行走线过长

3. **GPIO 驱动能力**
   ```c
   // 对于高速应用，可增强驱动能力
   gpio_set_drive_capability(GPIO_HANDSHAKE, GPIO_DRIVE_CAP_3);
   gpio_set_drive_capability(GPIO_DATA_READY, GPIO_DRIVE_CAP_3);
   ```

### 8.2 软件实现要点

1. **中断优先级配置**
   - Handshake 和 Data Ready 中断应设置为较高优先级
   - 确保能够及时响应从机就绪信号

2. **防抖动处理**
   - 在主机侧读取 GPIO 状态时，建议读取两次确认
   ```c
   GPIO_PinState hs1 = HAL_GPIO_ReadPin(GPIO_HANDSHAKE_GPIO_Port, GPIO_HANDSHAKE_Pin);
   osDelay(1);  // 短暂延迟
   GPIO_PinState hs2 = HAL_GPIO_ReadPin(GPIO_HANDSHAKE_GPIO_Port, GPIO_HANDSHAKE_Pin);
   if (hs1 == hs2 && hs1 == GPIO_PIN_SET) {
       // 确认 Handshake 稳定为高
   }
   ```

3. **超时保护**
   - 主机在等待 Handshake 时应设置超时机制
   - 如果超过合理时间（如 100ms）仍未就绪，应进行错误处理或复位

4. **调试日志**
   ```c
   ESP_LOGV(TAG, "Handshake: %d, DataReady: %d, TX queue: %d",
            gpio_get_level(GPIO_HANDSHAKE),
            gpio_get_level(GPIO_DATA_READY),
            uxQueueMessagesWaiting(spi_tx_queue));
   ```

### 8.3 常见问题排查

#### 问题 1：主机收不到中断

**可能原因：**
- GPIO 引脚号配置错误
- 中断未使能或优先级冲突
- 从机侧 GPIO 初始化失败

**排查步骤：**
```c
// 在主机侧添加日志
printk(KERN_INFO "Handshake IRQ: %d, DataReady IRQ: %d\n",
       gpio_to_irq(handshake_gpio), gpio_to_irq(dataready_gpio));

// 在从机侧确认 GPIO 输出
ESP_LOGI(TAG, "Setting Handshake GPIO %d to HIGH", GPIO_HANDSHAKE);
set_handshake_gpio();
vTaskDelay(pdMS_TO_TICKS(1000));
reset_handshake_gpio();
```

#### 问题 2：通信不稳定，偶尔丢包

**可能原因：**
- Handshake 在 CS 释放前被清除（需要启用 `HS_DEASSERT_ON_CS`）
- 主机侧中断处理延迟过高
- SPI 时钟频率过高超出从机能力

**解决方法：**
1. 启用 CS 边沿模式：
   ```
   idf.py menuconfig
   → ESP-Hosted config
     → SPI Configuration
       → [*] De-assert Handshake signal on CS instead of at end of transaction
   ```

2. 降低 SPI 时钟频率（从 40MHz 降至 20MHz 或 10MHz）

3. 检查主机侧中断延迟：
   ```c
   uint32_t start = HAL_GetTick();
   // ... 执行 SPI 事务 ...
   uint32_t end = HAL_GetTick();
   if ((end - start) > 50) {  // 超过 50ms 警告
       printf("Warning: SPI transaction took %lu ms\n", end - start);
   }
   ```

#### 问题 3：Data Ready 一直为高

**可能原因：**
- 从机发送队列数据未被取走
- 主机侧没有正确处理接收到的数据
- `reset_dataready_gpio()` 逻辑未执行

**排查步骤：**
```c
// 在从机侧检查队列状态
ESP_LOGI(TAG, "TX queue remaining: %d", 
         uxQueueMessagesWaiting(spi_tx_queue));

// 检查 get_next_tx_buffer() 的返回
uint32_t len = 0;
uint8_t *buf = get_next_tx_buffer(&len);
if (buf == dummy_buffer) {
    ESP_LOGI(TAG, "Using dummy buffer - Data Ready should be LOW");
} else {
    ESP_LOGI(TAG, "Real data buffer - Data Ready should be HIGH");
}
```

---

## 9. 性能优化建议

### 9.1 减少无效事务

Data Ready 信号的最大价值在于避免无意义的 dummy 事务。合理利用此信号可以：

- 减少主机 CPU 占用（避免频繁 SPI 传输）
- 降低功耗（空闲时主机可进入低功耗模式）
- 提高总线效率（为有效数据传输预留带宽）

**实现示例：**
```c
// 主机侧：仅在必要时才发起事务
if ((gpio_handshake == HIGH) && 
    ((gpio_data_ready == HIGH) || (host_has_tx_data))) {
    execute_spi_transaction();
} else {
    // 什么都不做，等待下次中断
}
```

### 9.2 流水线优化

ESP 从机侧在事务完成后立即排队下一个事务，保持 Handshake 几乎始终为高，这样主机可以随时发起传输而无需等待。

```c
// 从机侧流水线设计
spi_slave_get_trans_result(...);  // 等待事务完成
queue_next_transaction();          // 立即排队下一个事务（触发 Handshake=HIGH）
process_spi_rx(...);               // 处理接收数据（与下一事务准备并行）
```

这种设计确保了即使从机在处理数据，SPI 硬件仍处于就绪状态。

### 9.3 优先级队列

ESP-Hosted 支持按接口类型划分优先级队列：

```c
#ifdef CONFIG_ESP_ENABLE_TX_PRIORITY_QUEUES
    if (header->if_type == ESP_SERIAL_IF)
        xQueueSend(spi_tx_queue[PRIO_Q_SERIAL], ...);
    else if (header->if_type == ESP_HCI_IF)
        xQueueSend(spi_tx_queue[PRIO_Q_BT], ...);
    else
        xQueueSend(spi_tx_queue[PRIO_Q_OTHERS], ...);
#endif
```

当有多个数据包等待发送时，高优先级数据（如串口、蓝牙）会优先被 `get_next_tx_buffer()` 获取并触发 Data Ready。

---

## 10. 总结

### 10.1 核心要点回顾

| 信号 | 核心作用 | 协议属性 | 主机行为 |
|-----|---------|---------|---------|
| **Handshake** | 指示从机 SPI 硬件就绪 | **强制性** | 必须等待 |
| **Data Ready** | 指示从机有数据要发送 | **优化性** | 用于决策 |

### 10.2 设计理念

ESP-Hosted 的双 GPIO 握手机制体现了以下设计原则：

1. **安全性优先：** Handshake 确保不会在从机未就绪时发起事务
2. **效率优化：** Data Ready 避免无意义的空事务
3. **灵活性：** 主机可根据自身状态和 Data Ready 状态灵活决策
4. **可靠性：** 通过硬件信号而非软件轮询，降低通信延迟和丢包率

### 10.3 适用场景

这种机制特别适合：
- 数据传输不规律的应用（突发性数据）
- 对功耗敏感的场景（主机可在空闲时睡眠）
- 需要多个接口共享 SPI 总线的系统（WiFi + BT + Serial）

---

## 11. 参考资料

- [ESP-Hosted 官方文档 - SPI Protocol](../docs/spi_protocol.md)
- [ESP-IDF SPI Slave Driver API](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/spi_slave.html)
- ESP-Hosted 源码：
  - 从机实现：`esp/esp_driver/network_adapter/main/spi_slave_api.c`
  - Linux 主机：`host/linux/host_driver/esp32/spi/esp_spi.c`
  - STM32 主机：`host/stm32/driver/transport/spi/spi_drv.c`

---

**文档版本：** v1.0  
**最后更新：** 2024年  
**作者：** ESP-Hosted 项目分析  

---

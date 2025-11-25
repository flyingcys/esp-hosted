# ESP-IDF SPI Slave 驱动代码深度解析

本文档对 `esp/esp_driver/esp-idf/components/esp_driver_spi/src/gpspi/spi_slave.c` 文件中的所有函数进行逐行解析，重点关注 `spi_slave_queue_trans` 函数。

## 1. 宏定义与静态变量

### 宏定义
- `SPI_CHECK(a, str, ret_val)`: 这是一个错误检查宏。如果条件 `a` 为假，则打印错误日志 `str` 并返回 `ret_val`。
- `SPI_SLAVE_ISR_ATTR`: 用于标记需要在 ISR（中断服务程序）中运行的函数，通常会放置在 IRAM 中以减少延迟。
- `SPI_SLAVE_ATTR`: 用于标记 SPI Slave 相关的函数，也可以配置为放置在 IRAM 中。

### 结构体
- `spi_slave_trans_priv_t`: 私有事务结构体，用于保存原始事务指针以及实际使用的 DMA 缓冲区（如果需要重新分配）。
- `spi_slave_t`: 主结构体，保存 SPI Slave 驱动的上下文信息，包括配置、中断句柄、硬件抽象层上下文、当前事务、队列等。

---

## 2. 辅助函数解析

### `is_valid_host`
**功能**: 检查传入的 SPI 主机 ID 是否有效。

```c
static inline bool is_valid_host(spi_host_device_t host)
{
//SPI1 can be used as GPSPI only on ESP32
#if CONFIG_IDF_TARGET_ESP32
    return host >= SPI1_HOST && host <= SPI3_HOST; // ESP32 支持 SPI1-SPI3
#elif (SOC_SPI_PERIPH_NUM == 2)
    return host == SPI2_HOST; // 只有2个SPI外设的芯片，通常SPI2可用
#elif (SOC_SPI_PERIPH_NUM == 3)
    return host >= SPI2_HOST && host <= SPI3_HOST; // 有3个SPI外设的芯片，通常SPI2/3可用
#endif
}
```
- **解析**: 根据不同的芯片目标（ESP32, S2, C3等），判断传入的 `host` ID 是否在该芯片支持的通用 SPI (GPSPI) 范围内。

### `bus_is_iomux`
**功能**: 检查 SPI 总线是否通过 IOMUX 直接连接（而非 GPIO 矩阵）。

```c
static inline bool SPI_SLAVE_ISR_ATTR bus_is_iomux(spi_slave_t *host)
{
    return host->flags & SPICOMMON_BUSFLAG_IOMUX_PINS;
}
```
- **解析**: 检查 `host->flags` 中是否设置了 `SPICOMMON_BUSFLAG_IOMUX_PINS` 标志。如果是，说明使用的是通过 IOMUX 直连的高速引脚。

### `freeze_cs`
**功能**: 冻结片选 (CS) 信号，使其无效（不被选中）。

```c
static inline void SPI_SLAVE_ISR_ATTR freeze_cs(spi_slave_t *host)
{
#if SPI_LL_SLAVE_NEEDS_CS_WORKAROUND
    // This workaround only for ESP32 due to old hardware design
    // 将 CS 输入信号连接到常量 1 (高电平)，对于低电平有效的 CS 来说，意味着“未选中”
    esp_rom_gpio_connect_in_signal(GPIO_MATRIX_CONST_ONE_INPUT, host->cs_in_signal, false);
#endif
}
```
- **解析**: 这是一个针对 ESP32 旧硬件设计的变通方案。通过 GPIO 矩阵将内部 CS 信号强制拉高，防止在 DMA 准备好之前被意外触发。

### `restore_cs`
**功能**: 恢复片选 (CS) 信号的正常连接。

```c
static inline void SPI_SLAVE_ISR_ATTR restore_cs(spi_slave_t *host)
{
#if SPI_LL_SLAVE_NEEDS_CS_WORKAROUND
    // 针对 ESP32 的变通方案
    if (host->cs_iomux) {
        // 如果是 IOMUX 连接，恢复 IOMUX 的输入路径
        gpio_ll_iomux_in(GPIO_HAL_GET_HW(GPIO_PORT_0), host->cfg.spics_io_num, host->cs_in_signal);
    } else {
        // 如果是 GPIO 矩阵连接，重新将物理引脚连接到 CS 输入信号
        esp_rom_gpio_connect_in_signal(host->cfg.spics_io_num, host->cs_in_signal, false);
    }
#endif
}
```
- **解析**: 对应 `freeze_cs`，在准备好传输后，将 CS 信号恢复为由外部物理引脚控制。

### `ipc_isr_reg_to_core`
**功能**: 在多核环境下，用于在指定 CPU 核心上注册中断。

```c
static void ipc_isr_reg_to_core(void *args)
{
    spi_slave_t *host = ((spi_ipc_param_t *)args)->host;
    // 在当前运行的核心上分配中断
    *((spi_ipc_param_t *)args)->err = esp_intr_alloc(spicommon_irqsource_for_host(host->id), host->intr_flags | ESP_INTR_FLAG_INTRDISABLED, spi_intr, (void *)host, &host->intr);
}
```
- **解析**: 当用户指定 ISR 运行在特定核心时，通过 IPC (Inter-Processor Call) 调用此函数，确保 `esp_intr_alloc` 在目标核心上执行。

---

## 3. 初始化与卸载

### `spi_slave_initialize`
**功能**: 初始化 SPI Slave 驱动。

**代码解析**:
1.  **参数检查**:
    - `SPI_CHECK(is_valid_host(host)...`: 检查主机 ID 是否合法。
    - `SPI_CHECK(dma_chan...`: 检查 DMA 通道配置是否合法（ESP32/S2/GDMA 芯片有不同限制）。
    - `SPI_CHECK((bus_config->intr_flags...`: 检查中断标志，确保没有冲突的标志。
    - `SPI_CHECK(slave_config->spics_io_num...`: 检查 CS 引脚是否合法。
    - `if (slave_config->flags & SPI_SLAVE_NO_RETURN_RESULT)`: 如果设置了不返回结果标志，必须提供 `post_trans_cb` 回调。

2.  **资源申请**:
    - `spi_chan_claimed = spicommon_periph_claim(...)`: 声明占用 SPI 外设。
    - `spihost[host] = heap_caps_malloc(...)`: 为驱动上下文结构体分配内存（必须在内部内存，支持原子操作）。
    - `memset... memcpy...`: 初始化结构体并复制配置。

3.  **DMA 配置**:
    - `if (spihost[host]->dma_enabled)`: 如果启用了 DMA。
        - `spicommon_dma_chan_alloc(...)`: 申请 DMA 通道。
        - `spicommon_dma_desc_alloc(...)`: 分配 DMA 描述符。
        - 获取内部内存对齐大小 (`esp_cache_get_alignment` 或默认 4 字节)。
    - `else`: 如果未启用 DMA，最大传输大小限制为硬件 FIFO 大小 (64字节)。

4.  **IO 初始化**:
    - `spicommon_bus_initialize_io(...)`: 初始化总线 IO 引脚（MOSI, MISO, CLK）。
    - `spicommon_cs_initialize(...)`: 初始化 CS 引脚。
    - 判断 CS 是否通过 IOMUX 连接，并保存 CS 输入信号索引。

5.  **DMA CS 保护**:
    - `freeze_cs(...)`: 如果启用 DMA，先冻结 CS，防止误触发。

6.  **电源管理 (PM)**:
    - `esp_pm_lock_create(...)`: 创建电源管理锁，防止 SPI 工作时 APB 频率改变或进入低功耗模式。
    - `esp_pm_lock_acquire(...)`: 获取锁。

7.  **队列创建**:
    - `xQueueCreate(..., sizeof(spi_slave_trans_priv_t))`: 创建传输队列 `trans_queue`。
    - 创建结果返回队列 `ret_queue` (除非设置了 `NO_RETURN_RESULT`)。

8.  **中断分配**:
    - 如果指定了 CPU 核心，使用 `esp_ipc_call_blocking` 在目标核心分配中断。
    - 否则直接调用 `esp_intr_alloc` 分配中断。ISR 函数为 `spi_intr`。

9.  **硬件初始化**:
    - `spi_slave_hal_init(...)`: 初始化 HAL 层上下文。
    - 设置位序（LSB/MSB）、模式（Mode 0-3）。
    - `spi_slave_hal_setup_device(...)`: 配置硬件寄存器。

### `spi_slave_free`
**功能**: 释放 SPI Slave 驱动资源。

**代码解析**:
1.  **检查**: 检查主机 ID 和驱动状态。
2.  **删除队列**: 删除 `trans_queue` 和 `ret_queue`。
3.  **释放 DMA**: 释放 DMA 描述符内存和 DMA 通道。
4.  **释放 IO**: `spicommon_bus_free_io_cfg` 释放总线 IO。
5.  **释放中断**: `esp_intr_free`。
6.  **释放 PM 锁**: 释放并删除电源管理锁。
7.  **释放内存**: 释放 `spihost[host]` 结构体内存。
8.  **释放外设**: `spicommon_periph_free` 标记外设为空闲。

---

## 4. 内部私有事务处理

### `spi_slave_uninstall_priv_trans`
**功能**: 清理私有事务资源。

**代码解析**:
- 主要是针对 DMA 缓冲区。如果在 `setup` 阶段因为对齐问题重新分配了 `tx_buffer` 或 `rx_buffer`，这里需要：
    - `free(priv_trans->tx_buffer)`: 释放临时的 TX 缓冲区。
    - `memcpy... free(priv_trans->rx_buffer)`: 将接收到的数据从临时对齐缓冲区拷贝回用户的 `trans->rx_buffer`，然后释放临时缓冲区。

### `spi_slave_setup_priv_trans`
**功能**: 准备私有事务，处理 Cache/DMA 的一致性和对齐要求。

**代码解析**:
1.  初始化 `priv_trans` 指针指向用户传入的 buffers。
2.  **L1 Cache/DMA 对齐处理** (`#if SOC_CACHE_INTERNAL_MEM_VIA_L1CACHE`):
    - 获取对齐要求 `alignment`。
    - **TX Buffer**: 如果用户 buffer 不在 DMA 能力内存区域，或者地址/长度未对齐：
        - 检查 `SPI_SLAVE_TRANS_DMA_BUFFER_ALIGN_AUTO` 标志。如果没有设置且不对齐，报错。
        - 如果设置了，`heap_caps_aligned_alloc` 分配一个新的对齐 buffer。
        - `memcpy` 将用户数据拷贝到新 buffer。
        - `esp_cache_msync(..., ESP_CACHE_MSYNC_FLAG_DIR_C2M)`: 执行 Cache 写回 (Clean)，确保数据从 Cache 同步到主存（DMA 从主存读取）。
    - **RX Buffer**: 类似逻辑。如果不自 DMA 能力区域或不对齐：
        - 分配新 buffer。
        - `esp_cache_msync(..., ESP_CACHE_MSYNC_FLAG_DIR_M2C)`: 执行 Cache 无效化 (Invalidate)，虽然这里还没数据，但准备好 buffer 给 DMA 写入。

---

## 5. 重点函数解析：`spi_slave_queue_trans`

该函数用于将一个 SPI 传输事务加入队列。

```c
esp_err_t SPI_SLAVE_ATTR spi_slave_queue_trans(spi_host_device_t host, const spi_slave_transaction_t *trans_desc, TickType_t ticks_to_wait)
{
    BaseType_t r;
    // 1. 检查主机 ID 是否有效
    SPI_CHECK(is_valid_host(host), "invalid host", ESP_ERR_INVALID_ARG);
    // 2. 检查驱动是否已初始化
    SPI_CHECK(spihost[host], "host not slave", ESP_ERR_INVALID_ARG);
    
    // 3. 检查 TX Buffer 是否符合 DMA 要求
    // 如果启用了 DMA，且 tx_buffer 不为空，则 tx_buffer 必须在支持 DMA 的内存区域 (例如 DRAM/SRAM，而不是 Flash/PSRAM)
    SPI_CHECK(spihost[host]->dma_enabled == 0 || trans_desc->tx_buffer == NULL || esp_ptr_dma_capable(trans_desc->tx_buffer),
              "txdata not in DMA-capable memory", ESP_ERR_INVALID_ARG);

    // 4. 检查 RX Buffer 的对齐和 DMA 能力
    // 这里的注释解释了为什么 RX 需要更严格的检查：
    // ESP32 上，如果长度不是字(4字节)对齐，DMA 硬件可能会覆盖最后几个字节之外的相邻内存，这可能导致内存破坏。
    // 为了兼容旧版本驱动，这里只强制检查是否具备 DMA 能力、地址是否字对齐、长度是否 8bit (1字节) 对齐。
    SPI_CHECK(spihost[host]->dma_enabled == 0 || trans_desc->rx_buffer == NULL ||
              (esp_ptr_dma_capable(trans_desc->rx_buffer) && esp_ptr_word_aligned(trans_desc->rx_buffer) &&
               (trans_desc->length % 8 == 0)),
              "rxdata not in DMA-capable memory or not BYTE aligned", ESP_ERR_INVALID_ARG);

    // 5. 检查传输长度是否超过了初始化时配置的最大传输大小
    SPI_CHECK(trans_desc->length <= spihost[host]->max_transfer_sz * 8, "data transfer > host maximum", ESP_ERR_INVALID_ARG);

    // 6. 创建私有事务对象
    // 这个结构体是在栈上分配的，包含指向用户 trans_desc 的指针
    spi_slave_trans_priv_t priv_trans = {.trans = (spi_slave_transaction_t *)trans_desc};
    
    // 7. 设置私有事务 (处理 DMA/Cache 对齐)
    // 这里会根据需要分配临时 buffer 并进行 Cache 同步
    SPI_CHECK(ESP_OK == spi_slave_setup_priv_trans(host, &priv_trans), "slave setup priv_trans failed", ESP_ERR_NO_MEM);

    // 8. 发送事务到队列
    // 将配置好的 priv_trans 结构体（包含可能的临时 buffer 指针）发送到驱动的 trans_queue。
    // 如果队列满，会阻塞 ticks_to_wait 时间。
    r = xQueueSend(spihost[host]->trans_queue, (void *)&priv_trans, ticks_to_wait);
    
    // 9. 处理队列发送失败
    if (!r) {
        // 发送失败（超时），返回超时错误
        return ESP_ERR_TIMEOUT;
    }

    // 10. 启用中断
    // 这是关键一步。如果当前总线空闲，我们需要确保中断是开启的，以便 ISR 可以被触发（当 CS 信号变化或之前的传输完成时）。
    // 实际上 SPI Slave 的工作模式通常是：准备好数据 -> 等待 Master 的时钟和 CS -> 硬件触发中断 -> ISR 处理完成并加载下一个。
    // 这里启用中断是为了确保如果硬件处于空闲状态，可以响应接下来的总线活动。
    esp_intr_enable(spihost[host]->intr);
    
    return ESP_OK;
}
```

### `spi_slave_queue_reset`
**功能**: 重置传输队列。

**代码解析**:
1.  `esp_intr_disable`: 禁用中断，防止在重置过程中 ISR 运行。
2.  `spi_ll_set_int_stat`: 清除中断状态。
3.  `while (uxQueueMessagesWaiting...)`: 循环读取并清空 `trans_queue` 中的所有消息。
4.  `spi_slave_uninstall_priv_trans`: 对每个被丢弃的事务，调用卸载函数释放可能分配的临时 DMA buffer。
5.  `spihost[host]->cur_trans.trans = NULL`: 将当前事务指针置空。

### `spi_slave_queue_trans_isr`
**功能**: 在 ISR (中断) 上下文中将事务加入队列。

**代码解析**:
- 类似于 `queue_trans`，但使用 `xQueueSendFromISR`。
- 检查更为严格，要求 buffer 必须已经对齐（因为 ISR 中不能调用 `malloc` 来分配临时 buffer）。
- 如果成功入队，调用 `portYIELD_FROM_ISR` 进行任务调度。

### `spi_slave_queue_reset_isr`
**功能**: 在 ISR 上下文中重置队列。

**代码解析**:
- 类似 `queue_reset`，但使用 ISR 安全的队列函数。
- 注意：在 ISR 中调用 `free` (在 `uninstall` 中) 通常是不安全的，除非堆内存管理器支持 ISR 调用。这里依赖于具体的 FreeRTOS/Heap 配置，通常建议避免在 ISR 中做重置操作。

### `spi_slave_get_trans_result`
**功能**: 获取已完成的事务结果。

**代码解析**:
- 从 `ret_queue` 接收已完成的事务 `priv_trans`。
- 调用 `spi_slave_uninstall_priv_trans` 清理资源（如处理 RX 数据拷贝回用户 buffer）。
- 返回用户的 `trans_desc`。

### `spi_slave_transmit`
**功能**: 阻塞式传输（发送并等待结果）。

**代码解析**:
- 简单的封装：先调用 `spi_slave_queue_trans`，然后立刻调用 `spi_slave_get_trans_result` 等待完成。

---

## 6. 硬件操作与中断处理

### `s_spi_slave_dma_prepare_data`
**功能**: 准备 DMA 描述符并启动 DMA。

**代码解析**:
- `spicommon_dma_desc_setup_link`: 设置 DMA 描述符链表，指向数据 buffer。
- `spi_dma_reset`: 重置 DMA 通道。
- `spi_slave_hal_hw_prepare_rx/tx`: 配置 SPI 硬件准备接收/发送。
- `spi_dma_start`: 启动 DMA 引擎。

### `s_spi_slave_prepare_data`
**功能**: 准备数据传输（通用）。

**代码解析**:
- 如果启用 DMA，调用 `s_spi_slave_dma_prepare_data`。
- 如果未启用 DMA (CPU 轮询/FIFO 模式)：
    - `spi_slave_hal_push_tx_buffer`: 将数据写入硬件 FIFO。
    - `spi_slave_hal_hw_fifo_reset`: 重置 FIFO 指针。
- `spi_slave_hal_set_trans_bitlen`: 设置传输位长。
- `spi_slave_hal_enable_data_line`: (ESP32特有) 使能数据线。

### `spi_intr`
**功能**: SPI 中断服务程序 (ISR)。这是驱动的核心状态机。

**代码解析**:
1.  **状态检查**: `assert(spi_slave_hal_usr_is_done(hal))` 确保中断是在用户传输完成时触发的。
2.  **处理当前完成的事务** (`if (host->cur_trans.trans)`):
    - **CS 保护**: 如果用 DMA，先 `freeze_cs` 避免误读。
    - **保存结果**: `spi_slave_hal_store_result` 获取传输状态，更新 `trans_len`（实际接收长度）。
    - **ESP32 DMA Workaround**: 处理 ESP32 DMA 可能需要的重置。
    - **Cache 同步**: `esp_cache_msync(..., M2C)` 将 DMA 写入的数据从内存同步到 Cache，确保 CPU 能读到最新数据。
    - **回调**: 如果设置了 `post_trans_cb`，调用它。
    - **返回结果**: 将完成的事务发送到 `ret_queue`（除非设置了不返回）。
    - `cur_trans.trans = NULL`: 标记当前无事务。

3.  **ESP32 DMA Reset 等待**: 处理 ESP32 特有的 DMA 重置逻辑。

4.  **获取下一个事务**:
    - `esp_intr_disable`: 暂时关中断以防竞争。
    - `xQueueReceiveFromISR(..., &priv_trans, ...)`: 尝试从 `trans_queue` 获取下一个等待的事务。

5.  **启动下一个事务**:
    - 如果成功获取到新事务：
        - `esp_intr_enable`: 重新开中断。
        - 更新 `host->cur_trans`。
        - 设置 HAL 层 buffer 和长度。
        - `spi_slave_hal_hw_reset`: 重置硬件。
        - `s_spi_slave_prepare_data`: 准备 DMA 或 FIFO 数据。
        - **恢复 CS**: `restore_cs` 允许 Master 再次选中 Slave。
        - `spi_slave_hal_user_start`: 启动 SPI Slave 硬件逻辑，等待 Master 时钟。
        - **回调**: 如果设置了 `post_setup_cb`，调用它。

6.  **调度**: 如果有高优先级任务被唤醒，请求上下文切换 (`portYIELD_FROM_ISR`)。

---

# STM32 外设面试题

## Q1: STM32 的中断优先级如何工作？

STM32 使用 **NVIC（嵌套向量中断控制器）** 管理中断优先级。

- **抢占优先级**：高抢占优先级可以打断低抢占优先级的 ISR
- **响应优先级**：同时到达时，高响应优先级先执行
- 优先级分组由 `NVIC_PriorityGroupConfig()` 设置

**FreeRTOS 场景：**
- `configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY = 5`
- 优先级 0-4 的中断**不能**调用 FreeRTOS API
- 优先级 5-15 的中断**可以**调用 FromISR API
- FreeRTOS 的 SysTick 和 PendSV 通常设为最低优先级（15）

---

## Q2: DMA 的工作原理？

DMA（直接存储器存取）允许外设和内存之间直接传输数据，**不经过 CPU**。

```
外设 → DMA 控制器 → 内存
       (自动搬运)    (目标缓冲区)
       CPU 在此期间可以处理其他任务
```

**串口 DMA 接收示例：**
```c
HAL_UARTEx_ReceiveToIdle_DMA(&huart1, rx_buf, RX_SIZE);
// 数据到达后自动存入 rx_buf
// 在 HAL_UARTEx_RxEventCallback 中处理
```

---

## Q3: GPIO 的 8 种工作模式

| 模式 | 方向 | 典型用途 |
|------|------|----------|
| 浮空输入 | 输入 | 外部信号检测 |
| 上拉输入 | 输入 | 按键（默认高电平） |
| 下拉输入 | 输入 | 按键（默认低电平） |
| 模拟输入 | 输入 | ADC 采集 |
| 推挽输出 | 输出 | LED、蜂鸣器 |
| 开漏输出 | 输出 | I2C、电平转换 |
| 复用推挽 | 输出 | UART TX、SPI SCK |
| 复用开漏 | 输出 | I2C SDA/SCL |

---

## Q4: 看门狗的作用？

**独立看门狗（IWDG）**：独立于主时钟，用 LSI 时钟源，用于检测程序跑飞。
```c
HAL_IWDG_Init(&hiwdg);      // 初始化
HAL_IWDG_Refresh(&hiwdg);    // 喂狗（在主循环中定期调用）
```

**窗口看门狗（WWDG）**：必须在特定时间窗口内喂狗，太早或太晚都会复位。用于检测任务执行时间异常。

---

## Q5: 低功耗模式有哪些？

| 模式 | 唤醒源 | 典型功耗 | 说明 |
|------|--------|----------|------|
| Sleep | 任意中断 | ~mA | CPU 停止，外设继续 |
| Stop | EXTI | ~10μA | 时钟停止，SRAM 保持 |
| Standby | WKUP/RTC | ~2μA | 最低功耗，复位后唤醒 |

**FreeRTOS Tickless Idle：** 在空闲任务中自动进入 Stop 模式，有任务就绪时通过 SysTick 唤醒。

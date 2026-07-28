# FreeRTOS 面试题

## Q1: FreeRTOS 的任务状态有哪些？

```
Created → Ready ⇄ Running → Blocked
                ↑               ↓
                └── Suspend ←───┘
```

- **Ready**：等待调度器分配 CPU
- **Running**：正在执行（同一时刻只有一个任务在运行）
- **Blocked**：等待事件（`vTaskDelay`、`xQueueReceive` 超时、`xSemaphoreTake`）
- **Suspended**：被 `vTaskSuspend()` 显式挂起，不会被调度

---

## Q2: 消息队列和信号量有什么区别？

| 特性 | 消息队列 | 信号量 |
|------|----------|--------|
| 传递数据 | 有（可携带任意大小的数据） | 无（只有计数） |
| 典型用途 | 任务间通信 | 同步/互斥 |
| 深度 | 可配置（如 8 项） | 二值或计数 |
| 拷贝 | 深拷贝（数据复制到队列） | 无拷贝 |

```c
// 队列：ISR 收到数据后投递到队列
osMessageQueuePut(queueGpsData, &item, 0, 0);

// 信号量：ISR 通知任务处理事件
osSemaphoreRelease(imuSemHandle);
```

---

## Q3: 什么是优先级反转？如何解决？

**优先级反转：** 低优先级任务持有互斥锁，中优先级任务抢占 CPU，导致高优先级任务被间接阻塞。

```
高优先级任务：等锁 → 被阻塞
中优先级任务：抢占 CPU → 持续运行
低优先级任务：持锁但得不到 CPU → 无法释放锁
```

**解决方案：优先级继承（Priority Inheritance）**
- 当高优先级任务等待互斥锁时，临时提升持锁任务的优先级
- FreeRTOS 的 `xSemaphoreCreateMutex()` 默认支持优先级继承

---

## Q4: FreeRTOS 的堆管理方案有哪些？

| 方案 | 特点 | 适用场景 |
|------|------|----------|
| heap_1 | 只分配不释放 | 系统启动时一次性创建所有任务 |
| heap_2 | 支持释放，不合并碎片 | 任务动态创建/删除不频繁 |
| heap_4 | 支持释放，合并相邻空闲块 | 通用场景（推荐） |
| heap_5 | 支持非连续内存区域 | RAM 分散的 MCU |

---

## Q5: 如何调试 FreeRTOS 栈溢出？

1. `configCHECK_FOR_STACK_OVERFLOW = 2`：内核自动检测，调用 `vApplicationStackOverflowHook()`
2. `uxTaskGetStackHighWaterMark()`：查询任务栈的历史最低剩余值
3. 填充模式检测：FreeRTOS 用 `0xA5A5A5A5` 填充未使用的栈空间
4. Keil 的 Stack Analyzer 工具

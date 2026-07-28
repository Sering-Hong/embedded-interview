# Embedded Interview Guide

> 嵌入式系统面试题库 — 覆盖 C 语言、STM32、FreeRTOS、通信协议、PID 控制、Linux 驱动，附详细解答和代码示例。

面试前刷一遍，效果拔群。

---

## 题库目录

### C 语言

| 文件 | 主题 | 题数 |
|------|------|------|
| [c-language/pointers.md](c-language/pointers.md) | 指针、volatile、const、函数指针、void* | 6 |
| [c-language/memory.md](c-language/memory.md) | 内存分区、static、内存对齐、malloc | 4 |

### STM32

| 文件 | 主题 | 题数 |
|------|------|------|
| [stm32/peripherals.md](stm32/peripherals.md) | 中断优先级、DMA、GPIO 模式、看门狗、低功耗 | 5 |

### FreeRTOS

| 文件 | 主题 | 题数 |
|------|------|------|
| [freertos/basics.md](freertos/basics.md) | 任务状态、队列 vs 信号量、优先级反转、堆管理、栈溢出调试 | 5 |

### 通信协议

| 文件 | 主题 | 题数 |
|------|------|------|
| [communication/protocols.md](communication/protocols.md) | UART/I2C/SPI 对比、I2C 时序、SPI 模式、MQTT | 4 |

### PID 控制

| 文件 | 主题 | 题数 |
|------|------|------|
| [pid/theory.md](pid/theory.md) | Kp/Ki/Kd 作用、位置式 vs 增量式、积分饱和、串级 PID | 4 |

---

## 高频面试题速查

### C 语言 TOP 5

1. **`volatile` 的作用？** → 防止编译器优化，用于 ISR 共享变量和硬件寄存器
2. **指针和数组名的区别？** → 数组名是常量不能赋值，sizeof 结果不同
3. **`static` 的三种用法？** → 局部变量延长生命周期、全局变量限制作用域、文件内部链接
4. **内存对齐是什么？** → CPU 要求数据地址是大小的整数倍，影响 struct 大小
5. **嵌入式中为什么不用 malloc？** → 碎片化、执行时间不确定、FreeRTOS heap_1/2 不支持 free

### STM32 TOP 5

1. **中断优先级分组？** → 抢占 + 响应，NVIC_PriorityGroupConfig() 设置
2. **DMA 的作用？** → 外设和内存直接传输，不经过 CPU
3. **GPIO 的 8 种模式？** → 浮空/上拉/下拉/模拟输入 + 推挽/开漏/复用推挽/复用开漏输出
4. **看门狗有几种？** → IWDG（独立）和 WWDG（窗口），一个检测跑飞，一个检测时间异常
5. **低功耗模式？** → Sleep（~mA）、Stop（~10μA）、Standby（~2μA）

### FreeRTOS TOP 5

1. **任务状态？** → Ready、Running、Blocked、Suspended
2. **队列和信号量的区别？** → 队列传递数据，信号量只有计数
3. **优先级反转？** → 低优先级持锁被中优先级抢占，高优先级间接阻塞；用互斥锁优先级继承解决
4. **堆管理方案？** → heap_1（只分配）/heap_2（可释放）/heap_4（合并碎片，推荐）/heap_5（非连续）
5. **栈溢出检测？** → configCHECK_FOR_STACK_OVERFLOW=2 + uxTaskGetStackHighWaterMark()

### PID TOP 4

1. **Kp/Ki/Kd 各自作用？** → 比例响应误差、积分消除稳态误差、微分预测趋势
2. **位置式 vs 增量式？** → 位置式直接输出，需积分限幅；增量式输出增量，天然防饱和
3. **积分饱和？** → 误差长时间存在导致积分无限累积；解法：积分限幅、积分分离、变速积分
4. **串级 PID？** → 外环（位置/角度）输出内环目标，内环（速度）输出执行量；先内后外调参

### 通信协议 TOP 4

1. **UART/I2C/SPI 对比？** → 线数、速率、全双工/半双工、寻址方式各不同
2. **I2C 起始停止条件？** → SCL 高电平时 SDA 的跳变方向
3. **SPI 四种模式？** → CPOL × CPHA 组合，决定空闲电平和采样边沿
4. **MQTT 是什么？** → 轻量级发布/订阅协议，适合 IoT，最小报文 2 字节

---

## 学习路径建议

```
C 语言基础 → STM32 外设 → 通信协议 → FreeRTOS → PID 控制 → 项目实战
    ↓             ↓            ↓           ↓           ↓          ↓
 指针/内存     GPIO/UART    I2C/SPI    任务/队列    Kp/Ki/Kd   智能小车
 volatile     中断/DMA      MQTT      信号量/互斥   串级PID    物联网系统
 static       低功耗        CAN       内存管理      参数整定   嵌入式Linux
```

---

## 目录结构

```
embedded-interview/
├── c-language/              # C 语言面试题
│   ├── pointers.md          #   指针、volatile、const
│   └── memory.md            #   内存分区、static、对齐
├── stm32/                   # STM32 面试题
│   └── peripherals.md       #   中断、DMA、GPIO、看门狗、低功耗
├── freertos/                # FreeRTOS 面试题
│   └── basics.md            #   任务、队列、信号量、堆管理
├── communication/           # 通信协议面试题
│   └── protocols.md         #   UART、I2C、SPI、MQTT
├── pid/                     # PID 控制面试题
│   └── theory.md            #   理论、改进、串级 PID
├── linux/                   # Linux 驱动面试题（待补充）
├── general/                 # 通用嵌入式面试题（待补充）
├── .gitignore
└── README.md
```

---

## License

MIT License

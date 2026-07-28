# C 语言内存管理

## Q1: 嵌入式系统中的内存分区

```
+------------------+ 高地址
|      栈 Stack     |  向下增长，局部变量、函数调用帧
+------------------+
|        ↓         |
|    空闲区域       |
|        ↑         |
+------------------+
|      堆 Heap      |  向上增长，malloc/free
+------------------+
|    BSS 段         |  未初始化的全局变量（自动清零）
+------------------+
|    Data 段        |  已初始化的全局变量
+------------------+
|    Text 段        |  程序代码 + const 常量
+------------------+ 低地址
```

**嵌入式关键点：**
- STM32F103C8 只有 20KB RAM，栈和堆要精心规划
- FreeRTOS 的任务栈从堆（heap）中分配
- 栈溢出是嵌入式最常见的崩溃原因之一

---

## Q2: `static` 在嵌入式中的三种用法

```c
// 1. 局部变量：生命周期延长到程序结束，但作用域不变
void counter(void) {
    static int n = 0;  // 只初始化一次
    n++;
}

// 2. 全局变量/函数：限制为当前文件可见（内部链接）
static uint32_t sys_tick;
static void helper(void) { }

// 3. 在 FreeRTOS 任务函数中：保持状态
void Task_Handler(void *arg) {
    static uint32_t last_wake;  // 不会在任务重启时重新初始化
}
```

---

## Q3: 什么是内存对齐（Alignment）？为什么重要？

CPU 访问内存时，要求数据地址是数据大小的整数倍。

```c
struct {
    char  a;    // 1 byte + 3 padding
    int   b;    // 4 bytes
    char  c;    // 1 byte + 3 padding
} s;            // sizeof = 12, 不是 6

// 优化：按大小降序排列
struct {
    int   b;    // 4 bytes
    char  a;    // 1 byte
    char  c;    // 1 byte + 2 padding
} s2;           // sizeof = 8
```

**嵌入式场景：**
- DMA 传输要求缓冲区 4 字节对齐
- 结构体对齐影响 Flash/RAM 占用
- `__attribute__((packed))` 可以取消对齐（用于协议解析）

---

## Q4: 嵌入式中什么时候用 `malloc`？

**原则：尽量不用。**

原因：
1. 碎片化：长时间运行后堆碎片化导致分配失败
2. 不确定性：`malloc` 执行时间不固定，不适合实时系统
3. FreeRTOS 的 heap_1/heap_2 不支持 `free`

替代方案：
- 静态分配：数组 + 索引
- 内存池：预分配固定大小的块
- FreeRTOS 的 `xTaskCreateStatic()`

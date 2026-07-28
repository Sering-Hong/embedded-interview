# C 语言指针专题

## Q1: 指针和数组名有什么区别？

**数组名**是数组首元素的地址，是**常量**，不能被重新赋值。**指针**是变量，可以指向不同的地址。

```c
int arr[5] = {1, 2, 3, 4, 5};
int *p = arr;       // OK
// arr = p;         // 编译错误：数组名不能赋值
p++;                // OK：指针可以移动
```

`sizeof` 行为不同：
```c
printf("%zu", sizeof(arr));   // 20（整个数组大小）
printf("%zu", sizeof(p));     // 4 或 8（指针本身大小）
```

---

## Q2: 函数指针和指针函数的区别？

```c
// 指针函数：返回值是指针的函数
int *get_array(int n);

// 函数指针：指向函数的指针变量
int (*callback)(int, int);
callback = add;           // 赋值
callback(3, 5);           // 调用
```

---

## Q3: `volatile` 关键字的作用？

告诉编译器：**这个变量可能在任何时候被意外修改，不要优化对它的读写。**

典型场景：
- 中断服务程序中修改的全局变量
- 硬件寄存器映射地址
- RTOS 中被多任务共享的标志位

```c
volatile uint8_t rx_flag = 0;

void USART1_IRQHandler(void) {
    rx_flag = 1;  // ISR 中修改
}

while (!rx_flag) { }  // 主循环等待，不会被优化掉
```

---

## Q4: `const` 和指针的组合

```c
const int *p;          // 指向常量的指针：不能通过 p 修改 *p
int * const p;         // 常量指针：p 不能指向别的地址
const int * const p;   // 两者都不能改
```

记忆口诀：**const 在 * 左边是内容不能改，在 * 右边是指针不能改。**

---

## Q5: 什么是悬空指针（Dangling Pointer）？

指向已经被释放的内存的指针。使用它会导致未定义行为。

```c
int *p = malloc(sizeof(int));
free(p);
*p = 10;  // 未定义行为！p 是悬空指针
```

防范：free 后立即置 NULL。

---

## Q6: `void *` 指针有什么特点？

- 可以指向任意类型的数据
- 不能直接解引用（需要强制类型转换）
- 不能进行指针运算
- `malloc()` 返回的就是 `void *`

```c
void *p = malloc(100);
int *ip = (int *)p;  // 需要转换
```

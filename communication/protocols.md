# 通信协议面试题

## Q1: UART、I2C、SPI 对比

| 特性 | UART | I2C | SPI |
|------|------|-----|-----|
| 线数 | 2（TX/RX） | 2（SDA/SCL） | 4（MOSI/MISO/SCK/CS） |
| 速率 | 115200-921600 bps | 100/400k/1M/3.4M | 数十 MHz |
| 通信方式 | 全双工 | 半双工 | 全双工 |
| 寻址 | 无（点对点） | 7/10位地址 | CS 片选 |
| 从设备数 | 1 | 127（理论） | 受 CS 引脚限制 |
| 典型用途 | 调试串口、GPS | 传感器、EEPROM | Flash、显示屏 |

---

## Q2: I2C 的起始和停止条件？

- **起始条件（Start）**：SCL 高电平时，SDA 从高变低
- **停止条件（Stop）**：SCL 高电平时，SDA 从低变高
- **数据传输**：SCL 低电平时改变 SDA，SCL 高电平时读取 SDA

---

## Q3: SPI 的四种模式？

由 CPOL（时钟极性）和 CPHA（时钟相位）组合：

| 模式 | CPOL | CPHA | 空闲时钟 | 数据采样边沿 |
|------|------|------|----------|-------------|
| 0 | 0 | 0 | 低 | 第一个（上升沿） |
| 1 | 0 | 1 | 低 | 第二个（下降沿） |
| 2 | 1 | 0 | 高 | 第一个（下降沿） |
| 3 | 1 | 1 | 高 | 第二个（上升沿） |

---

## Q4: 什么是 MQTT？

MQTT（Message Queuing Telemetry Transport）是轻量级的发布/订阅消息协议，专为物联网设计。

- 基于 TCP/IP
- 三种角色：发布者、代理（Broker）、订阅者
- 支持 QoS 0/1/2 三个等级
- 报文头最小仅 2 字节
- 适合低带宽、高延迟的网络环境

```c
// 通过 L610 AT 指令连接华为云 MQTT
AT+HMCON="服务器","端口","设备ID","密码"
AT+HMSUB="$oc/devices/设备ID/sys/commands/#"
AT+HMPUB="$oc/devices/设备ID/sys/properties/report","数据"
```

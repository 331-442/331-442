# 嵌入式开发方向 · 学习记录与项目索引

正在学习嵌入式开发方向，关注底层原理与软硬件联调。当前重点复盘 UART / DMA、FreeRTOS 任务调度与 CubeMX → MDK 调试链路，并补充嵌入式 Linux 开发流程与常见工业总线概念，准备嵌入式软件开发实习。

## 技术栈

> 标注说明：课内学过的内容标「基础」，课程团队实验接触过的标「了解流程」，还没动手的标「在补充」。

**课内基础**
C / C++、数据结构、操作系统（进程 / 线程、调度、进程通信、分页分段与虚拟内存）、计算机组成原理（指令系统与寻址、x86 栈帧、Cache 与虚拟内存、流水线、总线与中断 / DMA）、数字逻辑、计算机网络（TCP/IP、ARP/ICMP、HTTP、DNS）、数据库与 SQL、Linux 基础命令。

**嵌入式（课程团队实验，了解开发流程）**
STM32（F103 / F107VCT6）、STM32CubeMX 外设配置与代码生成、Keil MDK、HAL 库、Proteus 仿真、JLink / STLink 交叉调试；GPIO、TIM / PWM 与输入捕获、UART（printf 重定向、DMA 不定长收发）、中断回调、FreeRTOS 任务创建。

**工具**
Git、Cisco Packet Tracer、Wireshark、串口调试助手。

**在补充**
嵌入式 Linux 应用开发与驱动调试流程、SPI / I2C 接口及 CAN / Modbus / EtherCAT 工业总线概念、FreeRTOS 信号量等任务同步机制；printf 重定向与 DMA 空闲中断、FreeRTOS 任务与 TIM7 时基、CubeMX 的 USER CODE BEGIN/END 代码规范等实验原理复盘。

## 公开仓库

| 仓库 | 内容 | 说明 |
| --- | --- | --- |
| [network-protocol-lab](https://github.com/331-442/network-protocol-lab) | 双网段拓扑搭建与连通性验证 | 个人独立完成。含 `lab.pkt` 拓扑文件、实测截图、实验报告 `report.md`；用 `show ip interface brief` / `show ip route` / `ping` 验证跨网段转发，分析首包超时与 TTL 变化 |

> 真实流量抓包因可能包含敏感信息，经脱敏评估后未纳入公开材料。

---

本页内容随学习进度更新。

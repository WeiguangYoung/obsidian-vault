---
{"dg-publish":true,"permalink":"/knowledge/embedded/mcu/index/","title":"MCU 实战 导航","tags":["导航","索引","嵌入式","ESP32-C3","STM32","S32K144","S32K312","车规"],"dg-note-properties":{"title":"MCU 实战 导航","tags":["导航","索引","嵌入式","ESP32-C3","STM32","S32K144","S32K312","车规"]}}
---


# 🔧 MCU 实战 · 目录导航

> 芯片上手记录：**ESP32-C3 入门教具 → STM32F103/F407 主战场 → S32K144 车规入门 → S32K312 车规平台**。
> 每一篇都是「拿到板子到跑通第一个工程」的完整路径，含实测数据与踩过的坑。

返回 [[首页\|🏠 首页]]

---

## 文档索引

| # | 平台 | 文档 | 讲什么 | 适合谁 |
|:--:|:--|:--|:--|:--|
| 01 | **ESP32-C3**<br>RISC-V | [[knowledge/embedded/mcu/01-ESP32C3-烧录与固件实战\|ESP32-C3 烧录与固件实战]] | 引脚实测、时钟树、ROM 符号、esptool 烧录、链接脚本 | 想看「裸机到底怎么从 0 跑起来」，¥17 入门 |
| 02 | **STM32F103C8T6**<br>Cortex-M3 | [[knowledge/embedded/mcu/02-STM32F103-芯片规格详解\|STM32F103C8T6 芯片规格详解]] | 型号怎么读、存储映射、时钟树、外设资源、引脚限制、启动模式与烧录；**bxCAN 实现要点**（位时序必须按 36MHz 重算、14 组过滤器、与 F407 的五处差异）；弱符号 `SysTick_Handler` 同一坑踩两次 | 手上是蓝板，或想学会「读一颗芯片的规格书」，或要移植 F407 工程到 F1 |
| 03 | **STM32F407**<br>Cortex-M4F | [[knowledge/embedded/mcu/03-STM32F407-烧录与开发实战\|STM32F407 烧录与开发实战]] | 芯片手册分工、核心板引脚、三条烧录通道、选项字节与 RDP、SWD 排障定案、裸机 USART 打卡（漏配 OSPEEDR/PUPDR）、**裸机工程实战**（PLL 168MHz、SysTick、EXTI 中断、Flash 擦写、非阻塞 UART 环形缓冲）、**HardFault 现场诊断**（CFSR/HFSR/BFAR 解析、六类故障实测、三个反直觉发现）、**bxCAN 回环与 Bus-Off**（手写寄存器、四个叠加的坑）、**common/ 共享层重构**（与 F103 共用代码，含 F407 全项回归证据）、**STAGE 2 六模块补完**（FPU 未使能这个全局潜伏 bug、USART DMA 三个坑、CAN 多过滤器组 + FIFO 路由、**F4 没有 MEM2MEM 位**、IWDG/WWDG 窗口机制、Timer）及 11 条实坑 | 手上已有 F407 板，要烧录、卡在 SWD 不通，或要从零写裸机工程、练外设寄存器、排查跑飞死机 |
| 04 | **STM32F407 Bootloader**<br>Cortex-M4F | [[knowledge/embedded/mcu/04-STM32F407-Bootloader实战\|STM32F407 Bootloader 实战]] | **为什么需要 Bootloader**（分区布局、头部放在末尾、四重校验、app_ok 确认式回滚）；**跳转实战**（VTOR 128 字节对齐、跳转后串口卡死、A/B 双槽回滚一次挖出 5 个坑、六个坑总表）；**串口刷写排障**（整片 Flash 被擦空、`flash.py --slot` 的真实语义、读回诊断一次定位）；**掉电注入实验**（三类断电点、`make POWERLOSS=1` 隔离、**20/20 零损坏验收**）；**7 个 bug 复盘**（擦除前忘喂狗导致参数区整块丢失、常驻循环用过期的 active_slot 擦掉唯一可启动槽、ACK 后打日志导致帧头被 1 字节 DR 丢弃、回滚失败却把好固件判死） | 要自己写一个能刷固件、能回滚、断电不失联的 Bootloader，或卡在「刷写报成功但 APP 起不来」 |
| 05 | **STM32H743**<br>Cortex-M7 | [[knowledge/embedded/mcu/05-STM32H743-芯片规格与上板实战\|STM32H743 芯片规格与上板实战]] | 核心规格总表、**双 Bank Flash + 六块 RAM**、**三个 PLL 三个域**、**Cache 一致性（三个必须清的场景）**、FDCAN 消息 RAM、寄存器地址对照表、中断向量 98→166、从 F407 迁移的五个静默坑；**后半部分**是鹿小班 H743ZIT6 板实操：**DAPLink 而非 ST-Link**（J29 老固件不认 H7）、**SWD 缺 3.3V 导致 ACK '5'**、LED 实为 **PG7 低电平点亮**、**HSE 25MHz → PLL 480MHz 的八步顺序**（先 VOS0 升压再切 PLL）、**忙等延时被 -Os 优化成隐形故障**、寄存器级验证方法；基址与中断号**全部对官方头文件核过** | 想搞清楚 H7 到底比 F4 难在哪，或要把 F407 工程迁到 H7 |
| 06 | **S32K144**<br>Cortex-M4F | [[knowledge/embedded/mcu/06-S32K144简单介绍\|S32K144 简单介绍]] | 家族定位（车规入门线）、核心规格、**4 KB 扇区 + 8 字节双字 + ECC**、`0x400` 处 16 字节 Flash 配置区、80 KB Bootloader 分区、与 STM32F407 逐项对比（扇区、编程单位、无 Cache）、S32KDS 与经典 SDK、上板顺序 | 想从通用 MCU 跨到车载，又不想一上来就啃 M7 与 Cache |
| 07 | **S32K312**<br>Cortex-M7 | [[knowledge/embedded/mcu/07-S32K312入门指南\|S32K312 入门指南（含学习路线）]] | 功能安全、HSE、IVT 启动链、Flash 寿命约束 + 13 阶段学习路线；**与 STM32H743 逐项对照**（同为 M7 的差异在哪、自证 vs 他证、双 Bank vs 分区规划） | 要投车载岗位，或项目要求车规平台 |

---

## 🧭 怎么选

```
想低成本理解裸机原理        → 01 ESP32-C3（教具，用完就走）
想做能刷固件、能回滚的 Bootloader → 04 STM32F407 Bootloader（STAGE 3）
手上是蓝板 / 想读懂规格书   → 02 STM32F103C8T6（最便宜的入门样本）
想把外设寄存器练透          → 03 STM32F407（资料密度最高，主战场）
想先摸到车规的门槛        → 06 S32K144（M4F 内核，门槛最低）
想做车载 / 过功能安全认证   → 07 S32K312（车规平台，只补增量）
```

> **顺序建议**：01 → 02 → 03 → 04 → 06 → 07。
> F103 是「学规格书」最好的样本：外设够全、寄存器直白、坑都在明面上。
> F407 是能力主战场，Bootloader（04）紧跟其后。
> 06 的 S32K144 是「车规入门」：内核与 F407 同档，先体会 Flash 规则的差异。
> 05 的 H743 是可选的"下一档架构"，07 的 S32K312 只讲「通用 MCU 上不存在的部分」。
> 不要跳过 06 直接上 S32K312——两颗车规芯片的内核与 SDK 并不通用。

---

## 五块芯片的分工

| | ESP32-C3 | F103C8T6 | STM32F407 | S32K144 | S32K312 |
|:--|:--|:--|:--|:--|:--|
| 内核 | RISC-V | Cortex-M3 | Cortex-M4F | Cortex-M4F | **Cortex-M7**（有 Cache） |
| 主频 | 160 MHz | 72 MHz | 168 MHz | 依型号手册 | 120 MHz（配置值） |
| Flash | 外挂 | 64 KB | 1 MB | **512 KB** | 2 MB（可用 1872 KB） |
| SRAM | 400 KB | 20 KB | 192 KB | **64 KB（两段）** | 96 KB + TCM |
| 启动 | ROM + 二级引导 | BOOT0/1 三模式 | 硬件取向量表 | 硬件取向量表 + **Flash 配置区** | **BootROM + IVT** |
| Flash 控制器 | SPI Flash | 1 KB 页 | 不等扇区 + ART | **FTFC**（4 KB 扇区、ECC） | **C40**（8 KB 扇区、ECC） |
| 安全 | 无 | 选项字节 RDP | 选项字节 RDP | Flash 保护 | **HSE 硬件安全引擎** |
| SDK | ESP-IDF / 裸机 | 标准库 | HAL / LL / 寄存器 | **经典 S32 SDK** | **RTD**（AUTOSAR 风格） |
| 定位 | 入门教具 | 规格书样本 | 能力主战场 | 车规入门 | 车规平台 |

---

## 与其他组的关系

| 想做的事 | 需要先看 |
|:--|:--|
| 上 S32K144 | 03 STM32F407（同为 M4F，外设与 Flash 练手）+ 基础组 02（链接脚本） |
| 上 S32K312 | 06 S32K144（先体会车规的 Flash 规则）+ 基础组 01 + 02（启动链、链接脚本） |
| 给 F103 做 CAN 对端 | 汽车总线组 01（协议层）+ 02（对端实现） |
| 写 Bootloader | 本组 02 或 03 + 基础组 02 |
---
{"dg-publish":true,"permalink":"/knowledge/embedded/automotive/02-STM32F103做CAN与UDS对端节点/","title":"STM32F103 做 CAN 与 UDS 对端节点","tags":["STM32","STM32F103","Cortex-M3","bxCAN","CAN","UDS","ISO-TP","对端节点","裸机","故障注入","唤醒死锁","SLAK","克隆片"],"dg-note-properties":{"title":"STM32F103 做 CAN 与 UDS 对端节点","date":"2026-12-03","updated":"2026-12-04","tags":["STM32","STM32F103","Cortex-M3","bxCAN","CAN","UDS","ISO-TP","对端节点","裸机","故障注入","唤醒死锁","SLAK","克隆片"]}}
---


# 🔌 STM32F103 做 CAN 与 UDS 对端节点

> 用一块 **STM32F103C8T6**（Blue Pill 类）+ 一颗 **SN65HVD230**，
> 把一块开发板变成**可编程的 ECU 对端**：能应答 UDS、能做 ISO-TP 多帧、能主动注入故障。
>
> **本文的代码不是凭空写的**，全部对齐仓库 `bare-metal-demo` 的 `common/can.c` 与
> `stm32f103/` 现状：`can_init()` / `can_send()` / `can_recv()` 都是仓库里已有的函数。
> 引脚、位时序、过滤器组数三处硬差异，取自 `stm32f103/chip.h` 的实测注释。

---

## 📑 本页导航

1. [为什么用 F103 做对端](#一为什么用-f103-做对端)
2. [硬件：F103 侧的接线](#二硬件f103-侧的接线)
3. [F103 的 bxCAN 与 F407 的三处硬差异](#三f103-的-bxcan-与-f407-的三处硬差异)
4. [对端固件：模式开关与结构](#四对端固件模式开关与结构)
5. [UDS 服务层](#五uds-服务层)
6. [ISO-TP 多帧](#六iso-tp-多帧)
7. [时序参数（裸机怎么实现）](#七时序参数裸机怎么实现)
8. [联调四步走](#八联调四步走)
9. [故障注入压测](#九故障注入压测)
10. [坑清单](#十坑清单)
11. [一页速查](#十一一页速查)
12. [实机排障记录](#十二实机排障记录)
13. [参考](#十三参考)

---

## 一、为什么用 F103 做对端

### 已有两块板，不要再买第三块

这套对端的起点不是「想学 CAN」，而是**手上正好有两块不同架构的 STM32**：

| 板 | 角色 | 为什么是它 |
|:--|:--|:--|
| **STM32F407VGT6** | 被测端（将来跑 UDS Bootloader） | 主战场，Flash 1 MB、192 KB RAM，够装完整诊断栈 |
| **STM32F103C8T6** | 对端（应答方 + 作恶方） | 已经有能跑通的 bxCAN 驱动，20 KB RAM 做协议验证绰绰有余 |

这样做有三个额外好处：

1. **两颗芯片的 bxCAN 同构、位时序不同** —— 天然验证「BTR 不能互抄」这件事，不是纸面知识
2. **F103 是 Cortex-M3，F407 是 M4F** —— 跨内核通信，栈帧大小、编译选项的差异都会暴露出来
3. **零额外硬件** —— 只要两颗 3.3V 收发器和两根线

### 在 UDS 开发中的位置

```
        ┌──────────────┐                    ┌──────────────┐
        │  F407        │  CANH/CANL         │  F103        │
        │  被测端       │◄──────────────────►│  对端         │
        │  Bootloader  │                    │  UDS 应答     │
        └──────────────┘                    └──────────────┘
               ▲                                   ▲
               │                                   │
        验证对象：诊断栈                     验证工具：可编程
        超时、NRC、多帧、刷写                  想让它错就错
```

**没有对端会怎样**：只能对着真实 ECU 测。出了问题分不清是上位机发错、总线接错，还是 ECU 的 bug。
有了对端，**每一层都能单独验证**。

### 和 USB-CAN 盒子（ZLG）的分工

| | ZLG 盒子 | F103 对端 |
|:--|:--|:--|
| 成本 | ¥300+ | ¥0（已有板） |
| 被动抓包 | ✅ 强 | 一般 |
| **主动作恶** | ❌ 做不到 | ✅ **核心价值** |
| 时序精度 | 受 USB 抖动影响 | 微秒级可控 |
| 多帧/流控 | 库封装 | 自己写，能改任意字段 |

> 结论：**ZLG 用来看，F103 用来试**。两者不冲突，有 ZLG 也要有对端。

---

## 二、硬件：F103 侧的接线

<?xml version="1.0" encoding="UTF-8"?>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 1400 665">
  <defs>
    <style>
      text { font-family: -apple-system,"Segoe UI","Noto Sans CJK SC","PingFang SC","Microsoft YaHei","WenQuanYi Micro Hei",sans-serif; }
      .t-title { font-size:15px; font-weight:700; fill:#1f2a37; }
      .t-sub   { font-size:11.5px; fill:#7b8794; }
      .t-pin   { font-size:12.5px; fill:#33414f; }
      .t-wire  { font-size:11.5px; fill:#6b7887; }
      .t-badge { font-size:11px; fill:#fff; font-weight:700; }
      .t-end   { font-size:11px; fill:#8a6a1f; }
      .t-leg   { font-size:12px; fill:#4a5a6a; }
    </style>
  </defs>

  <!-- ================= F407 板 ================= -->
  <rect x="40" y="90" width="250" height="390" rx="10" fill="#eef4ff" stroke="#7d9dd8" stroke-width="1.5"/>
  <text class="t-title" x="165" y="122" text-anchor="middle">STM32F407VGT6</text>
  <text class="t-sub"   x="165" y="141" text-anchor="middle">被测端 · 主战场</text>
  <line x1="40" y1="154" x2="290" y2="154" stroke="#c9d8ee"/>

  <text class="t-pin" x="275" y="174" text-anchor="end">3V3</text>
  <text class="t-pin" x="275" y="234" text-anchor="end">GND</text>
  <text class="t-pin" x="275" y="294" text-anchor="end">PD0 · CAN1_RX</text>
  <text class="t-pin" x="275" y="354" text-anchor="end">PD1 · CAN1_TX</text>

  <circle cx="288" cy="170" r="5" fill="#7d9dd8"/>
  <circle cx="288" cy="230" r="5" fill="#7d9dd8"/>
  <circle cx="288" cy="290" r="5" fill="#7d9dd8"/>
  <circle cx="288" cy="350" r="5" fill="#7d9dd8"/>

  <text class="t-wire" x="165" y="430" text-anchor="middle">PD0/PD1 复用 AF9</text>
  <text class="t-wire" x="165" y="448" text-anchor="middle" font-size="10.5">（PD0=RX，PD1=TX）</text>

  <!-- ================= F103 板 ================= -->
  <rect x="1110" y="90" width="250" height="390" rx="10" fill="#eefaf1" stroke="#7cc096" stroke-width="1.5"/>
  <text class="t-title" x="1235" y="122" text-anchor="middle">STM32F103C8T6</text>
  <text class="t-sub"   x="1235" y="141" text-anchor="middle">对端 · UDS 应答</text>
  <line x1="1110" y1="154" x2="1360" y2="154" stroke="#c6e6d2"/>

  <text class="t-pin" x="1125" y="174">3V3</text>
  <text class="t-pin" x="1125" y="234">GND</text>
  <text class="t-pin" x="1125" y="294">PA11 · CAN1_RX</text>
  <text class="t-pin" x="1125" y="354">PA12 · CAN1_TX</text>

  <circle cx="1112" cy="170" r="5" fill="#7cc096"/>
  <circle cx="1112" cy="230" r="5" fill="#7cc096"/>
  <circle cx="1112" cy="290" r="5" fill="#7cc096"/>
  <circle cx="1112" cy="350" r="5" fill="#7cc096"/>

  <text class="t-wire" x="1235" y="430" text-anchor="middle">PA11/PA12 固定复用</text>
  <text class="t-wire" x="1235" y="448" text-anchor="middle" font-size="10.5">（PA11=RX，PA12=TX）</text>

  <!-- ================= 左收发器（节点 A）================= -->
  <rect x="350" y="110" width="250" height="360" rx="9" fill="#fdf6ec" stroke="#d9a441" stroke-width="1.6"/>
  <text class="t-title" x="475" y="136" text-anchor="middle" font-size="13">SN65HVD230 模块</text>
  <text class="t-sub"   x="475" y="153" text-anchor="middle">节点 A</text>

  <!-- 芯片本体 -->
  <rect x="429" y="228" width="92" height="94" rx="5" fill="#2f3b4a"/>
  <text x="475" y="270" text-anchor="middle" font-size="12" fill="#fff" font-weight="700">VP230</text>
  <text x="475" y="288" text-anchor="middle" font-size="9.5" fill="#b8c4d2">3.3V CAN</text>
  <text x="475" y="304" text-anchor="middle" font-size="9.5" fill="#b8c4d2">transceiver</text>

  <text class="t-wire" x="475" y="180" text-anchor="middle" font-size="10.5">MCU 侧 4 针</text>
  <text class="t-wire" x="475" y="467" text-anchor="middle" font-size="10.5">蓝色螺钉端子</text>

  <!-- 6 个端点：编号徽章 -->
  <circle cx="370" cy="170" r="10" fill="#4a7c59"/><text class="t-badge" x="370" y="174" text-anchor="middle">1</text>
  <circle cx="370" cy="230" r="10" fill="#6b7887"/><text class="t-badge" x="370" y="234" text-anchor="middle">2</text>
  <circle cx="370" cy="290" r="10" fill="#c2632f"/><text class="t-badge" x="370" y="294" text-anchor="middle">3</text>
  <circle cx="370" cy="350" r="10" fill="#c2632f"/><text class="t-badge" x="370" y="354" text-anchor="middle">4</text>
  <circle cx="580" cy="400" r="10" fill="#3d6fa8"/><text class="t-badge" x="580" y="404" text-anchor="middle">5</text>
  <circle cx="580" cy="440" r="10" fill="#3d6fa8"/><text class="t-badge" x="580" y="444" text-anchor="middle">6</text>

  <text class="t-pin" x="388" y="174">3.3V</text>
  <text class="t-pin" x="388" y="234">GND</text>
  <text class="t-pin" x="388" y="294" font-weight="600">RX</text>
  <text class="t-pin" x="388" y="354" font-weight="600">TX</text>
  <text class="t-pin" x="558" y="404" text-anchor="end" font-weight="600">CAN_H</text>
  <text class="t-pin" x="558" y="444" text-anchor="end" font-weight="600">CAN_L</text>

  <!-- ================= 右收发器（节点 B）================= -->
  <rect x="800" y="110" width="250" height="360" rx="9" fill="#fdf6ec" stroke="#d9a441" stroke-width="1.6"/>
  <text class="t-title" x="925" y="136" text-anchor="middle" font-size="13">SN65HVD230 模块</text>
  <text class="t-sub"   x="925" y="153" text-anchor="middle">节点 B</text>

  <rect x="879" y="228" width="92" height="94" rx="5" fill="#2f3b4a"/>
  <text x="925" y="270" text-anchor="middle" font-size="12" fill="#fff" font-weight="700">VP230</text>
  <text x="925" y="288" text-anchor="middle" font-size="9.5" fill="#b8c4d2">3.3V CAN</text>
  <text x="925" y="304" text-anchor="middle" font-size="9.5" fill="#b8c4d2">transceiver</text>

  <text class="t-wire" x="925" y="180" text-anchor="middle" font-size="10.5">MCU 侧 4 针</text>
  <text class="t-wire" x="925" y="467" text-anchor="middle" font-size="10.5">蓝色螺钉端子</text>

  <circle cx="1030" cy="170" r="10" fill="#4a7c59"/><text class="t-badge" x="1030" y="174" text-anchor="middle">1</text>
  <circle cx="1030" cy="230" r="10" fill="#6b7887"/><text class="t-badge" x="1030" y="234" text-anchor="middle">2</text>
  <circle cx="1030" cy="290" r="10" fill="#c2632f"/><text class="t-badge" x="1030" y="294" text-anchor="middle">3</text>
  <circle cx="1030" cy="350" r="10" fill="#c2632f"/><text class="t-badge" x="1030" y="354" text-anchor="middle">4</text>
  <circle cx="820" cy="400" r="10" fill="#3d6fa8"/><text class="t-badge" x="820" y="404" text-anchor="middle">5</text>
  <circle cx="820" cy="440" r="10" fill="#3d6fa8"/><text class="t-badge" x="820" y="444" text-anchor="middle">6</text>

  <text class="t-pin" x="1012" y="174" text-anchor="end">3.3V</text>
  <text class="t-pin" x="1012" y="234" text-anchor="end">GND</text>
  <text class="t-pin" x="1012" y="294" text-anchor="end" font-weight="600">RX</text>
  <text class="t-pin" x="1012" y="354" text-anchor="end" font-weight="600">TX</text>
  <text class="t-pin" x="842" y="404" font-weight="600">CAN_H</text>
  <text class="t-pin" x="842" y="444" font-weight="600">CAN_L</text>

  <!-- ================= 连线：F407 ↔ 左模块 ================= -->
  <line x1="293" y1="170" x2="358" y2="170" stroke="#4a7c59" stroke-width="2.4"/>
  <line x1="293" y1="230" x2="358" y2="230" stroke="#8b96a3" stroke-width="2.4"/>
  <line x1="293" y1="290" x2="358" y2="290" stroke="#c2632f" stroke-width="2.4"/>
  <line x1="293" y1="350" x2="358" y2="350" stroke="#c2632f" stroke-width="2.4"/>

  <!-- ================= 连线：右模块 ↔ F103 ================= -->
  <line x1="1042" y1="170" x2="1107" y2="170" stroke="#4a7c59" stroke-width="2.4"/>
  <line x1="1042" y1="230" x2="1107" y2="230" stroke="#8b96a3" stroke-width="2.4"/>
  <line x1="1042" y1="290" x2="1107" y2="290" stroke="#c2632f" stroke-width="2.4"/>
  <line x1="1042" y1="350" x2="1107" y2="350" stroke="#c2632f" stroke-width="2.4"/>

  <!-- ================= CAN 总线（精确连到徽章圆心）================= -->
  <line x1="590" y1="400" x2="810" y2="400" stroke="#3d6fa8" stroke-width="2.8"/>
  <line x1="590" y1="440" x2="810" y2="440" stroke="#3d6fa8" stroke-width="2.8"/>
  <text class="t-wire" x="700" y="390" text-anchor="middle" fill="#3d6fa8" font-weight="600">CAN_H</text>
  <text class="t-wire" x="700" y="462" text-anchor="middle" fill="#3d6fa8" font-weight="600">CAN_L</text>

  <!-- 终端电阻：真正的跨接符号，从 CAN_H 经电阻体接到 CAN_L -->
  <line x1="640" y1="400" x2="640" y2="412" stroke="#b5762a" stroke-width="2"/>
  <rect x="632" y="412" width="16" height="16" fill="#fff" stroke="#b5762a" stroke-width="1.8"/>
  <line x1="640" y1="428" x2="640" y2="440" stroke="#b5762a" stroke-width="2"/>

  <line x1="760" y1="400" x2="760" y2="412" stroke="#b5762a" stroke-width="2"/>
  <rect x="752" y="412" width="16" height="16" fill="#fff" stroke="#b5762a" stroke-width="1.8"/>
  <line x1="760" y1="428" x2="760" y2="440" stroke="#b5762a" stroke-width="2"/>

  <text class="t-end" x="640" y="390" text-anchor="middle">120Ω</text>
  <text class="t-end" x="760" y="390" text-anchor="middle">120Ω</text>
  <text class="t-end" x="640" y="490" text-anchor="middle" font-size="10">跳线短接</text>
  <text class="t-end" x="760" y="490" text-anchor="middle" font-size="10">跳线短接</text>
  <text class="t-wire" x="700" y="508" text-anchor="middle" font-size="11">两并联 = 60Ω（标准特征阻抗）</text>

  <!-- ================= GND 共地（从两块板底部引出）================= -->
  <line x1="165" y1="480" x2="165" y2="545" stroke="#4a7c59" stroke-width="2" stroke-dasharray="6 4"/>
  <line x1="1235" y1="480" x2="1235" y2="545" stroke="#4a7c59" stroke-width="2" stroke-dasharray="6 4"/>
  <line x1="165" y1="545" x2="1235" y2="545" stroke="#4a7c59" stroke-width="2" stroke-dasharray="6 4"/>
  <text class="t-wire" x="700" y="568" text-anchor="middle" fill="#3d7a52" font-weight="600">
    GND 共地 —— 缺这根线：间歇性错误帧，时好时坏
  </text>

  <!-- ================= 端点图例（两行，拉开间距）================= -->
  <text class="t-leg" x="700" y="607" text-anchor="middle" font-weight="600" fill="#33414f">
    每个模块 6 个端点
  </text>
  <text class="t-leg" x="700" y="631" text-anchor="middle">
    ① 3.3V　　② GND　　③ RX　　④ TX　　⑤ CAN_H　　⑥ CAN_L
  </text>
</svg>

> **图**：F407 ↔ F103 双节点接线全图。每个收发器的 **6 个端点**用 ①–⑥ 编号，
> 与本章及第五章的表格一一对应。位图版同目录 `can-wiring-f407-f103.png`
> （贴群、发给别人时用，Obsidian 里显示 SVG 更清晰）。

### 引脚是焊死的，没有选择余地

F103 的 CAN1 只有一组引脚，且**没有 AFR 寄存器**（F1 系列没有复用功能选择器）：

| F103 引脚 | 方向 | 功能 | 配置 |
|:--|:--:|:--|:--|
| **PA12** | 输出 | **CAN1_TX** | 复用推挽 50 MHz |
| **PA11** | 输入 | **CAN1_RX** | 浮空输入（由收发器驱动） |

代码里就是这么写的（`stm32f103/chip.h`）：

```c
static inline void can_pins_init(void) {
  // PA11 = CAN1_RX（输入浮空，由收发器驱动）
  // PA12 = CAN1_TX（复用推挽 50MHz）
  // F103 没有 AFR：PA11/PA12 的复用功能是固定的，不需要选 AF 号
  gpio_set_mode(PIN('A', 11), GPIO_MODE_INPUT);
  gpio_set_mode(PIN('A', 12), GPIO_MODE_AF);
}
```

> ⚠️ **PA11/PA12 就是 USB 的 D−/D+**。Blue Pill 板上这两根线同时接到排针和 USB 座。
> **插上 USB 线，就等于把 USB 座并到 CAN 总线上。**
> 用 CAN 时供电必须改走 `5V` 脚或 ST-Link 的 3.3V，不要走 USB。

### 接线表

```
STM32F103C8T6              SN65HVD230 模块
──────────────             ────────────────
3V3  (板载 3.3V 脚) ─────► VCC   (3.3V)
GND  (板载 GND 脚)  ─────► GND
PA12 (CAN1_TX)      ─────► CTX / TXD      (F103 发 → 收发器收)
PA11 (CAN1_RX)      ─────► CRX / RXD      (F103 收 ← 收发器发)
                           CANH ──┬──── 总线 CANH
                           CANL ──┴──── 总线 CANL
                           Rs   ─────── GND   (高速模式)
```

**方向别接反**：MCU 的 TX 接收发器的 **CTX**，MCU 的 RX 接 **CRX**。
接反的典型现象是「发送看起来成功、但总线上什么都没有，也不报错」。

### 与 F407 对接：三根线

```
   F407 节点                        F103 节点
 ┌──────────┐                    ┌──────────┐
 │  F407    │                    │  F103    │
 │ PD1 PD0  │                    │PA12 PA11 │
 └──┬───┬───┘                    └──┬───┬───┘
 ┌──┴───┴──────┐              ┌─────┴───┴──┐
 │ SN65HVD230  │              │ SN65HVD230 │
 │ CANH    CANL│              │CANH    CANL│
 └──┬───────┬──┘              └──┬──────┬──┘
    │       │                    │      │
    ├───────┼────────────────────┤      │  ← CANH ─ CANH
    │       ├────────────────────┼──────┤  ← CANL ─ CANL
   [120Ω]   │                   [120Ω]   │
    └───────┘                    └──────┘

  ═══════ GND ─ GND 必须再连一根 ═══════
```

**只有三根线：CANH、CANL、GND。**

CANH 只能接 CANH。接反时总线电平整体反向，现象是**持续错误帧、TEC 飙到 255、进 Bus-Off**。

### 终端电阻：两端各一个 120Ω

| 位置 | 数量 |
|:--|:--:|
| F407 端 | **1 个** |
| F103 端 | **1 个** |
| 若再加第三个中间节点 | **0 个** |

两个并联 = 60Ω，这才是标准特征阻抗。

> ⚠️ 很多成品 SN65HVD230 模块**自带 120Ω 且无跳线**。两个都带又不清掉，
> 总线变成 30Ω，负载过重，长线必丢帧。买回来先量 CANH–CANL 阻值。

### 收发器必须是 3.3V 那颗

| 型号 | 供电 | 能否用 |
|:--|:--:|:--|
| **SN65HVD230** | 3.3V | ✅ 本文用 |
| TJA1051T/3 | 3.3V | ✅（带 `/3` 后缀才是） |
| TJA1050 | 5V | ❌ 不推荐，理由见下 |
| MCP2551 | 5V | ❌ 同上 |

**为什么不用 5V 收发器**：F103 的 IO 电平阈值是按 3.3V 设计的，
5V 器件输出的高电平长期压着，边沿和功耗都不对。
有人会说「PA11/PA12 是 5V 容忍的，能收」——**这一点我没有对数据手册核实过，不当依据**。
按 3.3V 选器件，不需要赌任何一条。

### 上电前先量三步

| 步骤 | 量什么 | 应该读到 | 异常含义 |
|:--|:--|:--|:--|
| ① 断电 | CANH–CANL 电阻 | **约 60Ω** | 120Ω = 只装一个；30Ω = 多装；开路 = 没接上 |
| ② 上电不发帧 | CANH 对 GND | **≈2.5V** | 0V = VCC 没接；5V = 供电错 |
| ② 上电不发帧 | CANL 对 GND | **≈2.5V** | 同上 |
| ③ 发帧瞬间 | CANH / CANL | **3.5V / 1.5V** | 万用表只能看指针抖一下 |

第 ③ 步要看清必须上示波器或逻辑分析仪。万用表响应太慢。

---

## 三、F103 的 bxCAN 与 F407 的三处硬差异

这两颗芯片的 bxCAN **寄存器布局完全同构**（同一个 `struct can` 结构体就能跑两边），
但有三处必须改，**抄错任何一处都会静默失败**。

### ① BTR 位时序绝不能互抄

| | APB1 | 每比特时钟数 | BRP | tq 分配 | 采样点 | BTR |
|:--|:--:|:--:|:--:|:--|:--:|:--|
| **F407** | 42 MHz | 84 | 4 | 1 + 16 + 4 = 21 | 81.0% | `0x003F0003` |
| **F103** | 36 MHz | 72 | 4 | 1 + 14 + 3 = 18 | 83.3% | `0x002D0003` |

**把 F407 的 `0x003F0003` 抄到 F103 上，实际波特率变成约 583 kbps**——差 17%。

现象：**双方都疯狂产生错误帧、一帧都收不到，但没有任何一行代码报错**。
因为 bxCAN 不会因为波特率不匹配而拒绝发送，它只会一直重传、一直失败。

代码里已经用注释锁死了这件事（`stm32f103/chip.h`）：

```c
// 位时序：APB1 = 36MHz，500kbps -> 72 时钟/比特
//   BRP=4 -> 18 tq（1 同步 + 14 TS1 + 3 TS2），采样点 83.3%
//   BTR 字段减一存储：BRP-1=3, TS1-1=13, TS2-1=2
//   ★ 不能照抄 F407 的 0x003F0003：42/36 会让实际波特率变成约 583kbps
#define CAN_BTR_500K      0x002D0003UL
```

> **为什么 APB1 不同**：F103 是 72 MHz 系统时钟，APB1 二分频 = 36 MHz；
> F407 是 168 MHz，APB1 四分频 = 42 MHz。两者都不是整数关系，所以必须各算各的。

### ② 过滤器组：F103 只有 14 组

| | F407 | F103 |
|:--|:--:|:--:|
| 过滤器组数 | 28 | **14** |

`common/can.h` 里 `struct can` 统一按 28 组声明（基址偏移一致），
但 **F103 上碰第 14 组以后的地址是访问不存在的寄存器**。

所以 `CAN_FILTER_BANKS` 是编译期常量，由 `chip.h` 注入：

```c
#define CAN_FILTER_BANKS  14          // F103 只有 14 组过滤器
```

并且 `can.h` 里有静态断言守着：

```c
_Static_assert(CAN_FILTER_BANKS > 0 && CAN_FILTER_BANKS <= 28,
               "CAN_FILTER_BANKS 超出 struct can 的 FB[28]");
```

### ③ F1 没有 AFR，引脚不能改

| | F407 | F103 |
|:--|:--|:--|
| 引脚 | PD0/PD1**可换**到 PB8/PB9、PA11/PA12 | **PA11/PA12 唯一** |
| 复用选择 | `gpio_set_af(pin, 9)` 选 AF9 | **没有 AFR 寄存器**，硬件固定 |
| 改引脚 | 改宏即可 | **改不了，只能飞线** |

F407 上「PD0/PD1 被以太网占了就换 PB8/PB9」这招，在 F103 上**不存在**。
PA11/PA12 就是唯一答案，而它俩正好是 USB 引脚——这就是为什么前面反复强调别插 USB。

### 附带一条：F103 的过滤器初始化顺序

`common/can.c` 里有一段血泪注释，两边都一样：

```c
c->FMR |= BIT(0);            // FINIT=1 进入过滤器初始化
// 这两个位的语义写反，就变成「16 位列表模式只放行 ID 0」，其它全静默丢弃：
//   FM1R: 0 = 掩码模式, 1 = 列表模式   -> 要掩码，清 0
//   FS1R: 0 = 16 位,   1 = 32 位       -> 要 32 位，置 1
c->FM1R &= ~BIT(0);
c->FS1R |= BIT(0);
c->FFA1R &= ~BIT(0);         // 组 0 挂 FIFO0
c->FB[0].R0 = 0;             // ID = 0
c->FB[0].R1 = 0;             // 掩码 = 0 -> 全部接受
c->FA1R |= BIT(0);           // 激活组 0
c->FMR &= ~BIT(0);           // 退出过滤器初始化
```

> 曾经把「收不到帧」误判成 SILM（静默模式）的问题，实际元凶是 `FM1R`/`FS1R` 配反。
> **配反不报错，只是过滤掉一切。**

> ⚠️ **克隆片警告**：2026-12-04 实测手里这颗 F103C8T6 的**过滤器寄存器是假的**——
> `FA1R` 和 bank0 写进去读回全是 0，收帧等于「全通过」。上面这套配置本身没错
> （F407 上实测通过），但这颗片子上是空转。写完一定要读回来比对，见 [§12.6](#126-第二个发现这颗克隆片的过滤器寄存器是假的)。

---

## 四、对端固件：模式开关与结构

### 不新建工程，改现有 `stm32f103/`

这是本文和「从零搭一个 ESP-IDF 工程」最大的不同：
**F103 上已经有一个能跑的裸机工程**，`make` 就能出 `firmware.bin`，`st-flash` 就能烧。

### 已实现：回环与正模式共存的开关

原来 `main.c` 里写死 `can_init(CAN1, true)`，想上真实总线得改源码重编。
**现在改成运行时菜单**，两种模式都能跑，不用重烧：

```
l  回环自测   (LBKM=1，单板自收自发，不需收发器)
n  正常模式   (真实总线，收帧打印，按键退出)
m  重印菜单
```

上电会**先自动跑一遍回环自测**再进菜单：这样无人值守时
（比如验收时只接串口不按键）依然能在日志里抓到 `>>> F103 CAN 回环: PASS`，
STAGE 2 的验收判据不变。

```c
int main(void) {
  clock_init();
  systick_init(SYS_FREQUENCY / 1000);
  uart_init(UART1, 115200);
  g_uart_blocking = 1;               // 没有 UART 中断，必须走阻塞输出

  (void) can_loopback_test();        // 上电自动跑，打印 PASS/FAIL
  print_menu();

  for (;;) {
    int c = key_poll();              // 轮询 SR/DR，不用中断
    if (c == 'l') (void) can_loopback_test();
    if (c == 'n') can_normal_monitor();      // ← can_init(CAN1, false)
    if (c == 'm') print_menu();
  }
}
```

两个函数各自调自己的 `can_init`，**互不影响**，可以来回切：

| 函数 | `can_init` 第二参数 | 用不用收发器 |
|:--|:--:|:--|
| `can_loopback_test()` | `true`（LBKM=1） | ❌ 不需要 |
| `can_normal_monitor()` | `false` | ✅ 需要 |

正模式是**只收不发**的监控：按 `s` 才发一帧，不周期性发送，
避免干扰对端或 ZLG 的抓包。检测到 Bus-Off 会自动尝试恢复，失败就退回菜单。

> **`can_init()` 现在返回 `int`**（2026-12-04 改）：0 成功，`-1` 表示没能在超时内
> 退出 Sleep / 退出初始化。以前是 `void` 且内部无限等待，引脚条件不满足时会
> **把整个固件卡死在 `main()` 之前**，串口一个字都不出。详见 [§12](#十二实机排障记录)。
>
> 所以调用点要判返回值，失败就把本项演示整段跳过——邮箱写得进去但硬件根本不发，
> 继续跑只会用一堆「已入邮箱 / 没收到」把真正的原因盖掉。

> **为什么用运行时菜单而不是编译宏**：
> F103 这个工程没有 UART 接收中断，按键只能靠轮询 `UART1->SR` 的 RXNE 位。
> 但这恰好够用——按下 `n` 立刻切模式，比 `make clean && make && st-flash` 快得多。
> 编译宏只适合「一次烧录永久生效」的场景，调试时太笨重。

### 下一步：要加 UDS 时再拆文件

现在所有代码还在 `main.c` 一个文件里（约 190 行）。加 UDS 时再拆：

```
stm32f103/
├── chip.h              # 已有：时钟/GPIO/UART/CAN 引脚与 BTR
├── main.c              # 改：主循环 + 菜单
├── uds.c / uds.h       # 新：服务分发 + NRC
├── isotp.c / isotp.h   # 新：多帧收发
├── fault_inject.c/.h   # 新：故障注入（注意别叫 fault.c，会和 common/fault.c 撞名）
└── Makefile            # 改：SOURCES 加三个 .c
```

> ⚠️ **命名冲突**：`common/fault.c` 已经存在，是 HardFault 处理。
> 故障注入的文件必须叫 `fault_inject.c`，否则链接期会出现重复符号，
> 而且报错信息指向 `common/fault.c`，会查错方向。

### Makefile 只改一行

```make
SOURCES = main.c uds.c isotp.c fault_inject.c \
          ../common/startup.c ../common/syscalls.c \
          ../common/fault.c ../common/can.c
```

> ⚠️ `SOURCES` **不跟踪 `.h`**。改了头文件必须 `make clean` 或 `rm firmware.elf`，
> 否则编译器认为目标是最新的，改了等于没改。

### 裸机主循环：没有 RTOS，就别写 vTaskDelay

ESP32-C3 版能开三个 FreeRTOS 任务，F103 这个工程**没有 RTOS**。
所有「并发」都必须收敛成一个主循环 + 时间戳判断。

```c
// 全局状态
static uint8_t  g_session = 0x01;        // 默认会话
static uint8_t  g_unlocked = 0;
static uint32_t g_last_activity;         // 单位 ms，来自 g_ticks

#define ID_REQ   0x7E0
#define ID_RESP  0x7E8

int main(void) {
  clock_init();
  systick_init(SYS_FREQUENCY / 1000);    // 1 ms 心跳，g_ticks 由 SysTick_Handler 自增
  uart_init(UART1, 115200);
  g_uart_blocking = 1;                   // F103 最小工程没开 UART 中断

  printf("\n=== F103 UDS 对端节点 ===\n");
  printf("SYSCLK=%lu APB1=%lu\n",
         (unsigned long) SYS_FREQUENCY, (unsigned long) APB1_FREQUENCY);

  can_init(CAN1, false);                 // ★ 正常模式，不是回环
  g_last_activity = g_ticks;

  printf("waiting 0x%03X ...\n", ID_REQ);

  for (;;) {
    uint32_t id;
    uint8_t  d[8];
    uint8_t  len;

    if (can_recv(CAN1, &id, d, &len) == 0) {
      if (id == ID_REQ) {
        uds_on_frame(d, len);            // 单帧/首帧/连续帧都在里面分流
        g_last_activity = g_ticks;
      }
      // 其它 ID 一律丢弃：对端不参与车身上的其它通信
    }

    s3_poll();                           // 会话保活超时检查
    fault_poll();                        // 串口命令处理（非阻塞）
  }
}
```

**三个必须有的东西**，缺一个就会卡死或行为诡异：

| 项 | 缺了会怎样 |
|:--|:--|
| `systick_init(SYS_FREQUENCY / 1000)` | `g_ticks` 不涨，所有超时判断永远不触发 |
| `SysTick_Handler` 强定义 | 链接到 `common/startup.c` 的弱空实现，`g_ticks` 永远是 0 |
| `g_uart_blocking = 1` | `printf` 走非阻塞路径，缓冲塞满后 100 ms 超时、整段丢掉 |

> `g_ticks` 的强定义在 `stm32f103/main.c` 里：
> ```c
> void SysTick_Handler(void) { g_ticks++; }
> ```
> 没有它，链接器会选弱符号，**编译通过、运行静默失控**。

### 初始化顺序不能换

```c
clock_init();          // 1. 先有时钟，否则 APB1 频率算错，BTR 就错
systick_init(...);     // 2. 才有 1ms 时基
uart_init(...);        // 3. 才有 printf
if (can_init(CAN1, false) != 0) {   // 4. 最后开 CAN；返回 -1 = 唤醒超时
  printf("CAN 初始化失败：RX 上采不到隐性位\n");
  return;
}
```

`can_init()` 内部会调 `can_pins_init()` 和开 APB1 的 CAN 时钟（bit25），
**不需要**在外面重复配 GPIO。

---

## 五、UDS 服务层

> 以下与原 ESP32-C3 版一致，**与芯片无关**，只需把 `twai_message_t` 换成裸机的 `(id, data, len)`。

### 服务分发骨架

```c
#define ID_REQ   0x7E0
#define ID_RESP  0x7E8

// 收到一帧后调用。d 指向 8 字节数据，len 是 DLC
void uds_on_frame(const uint8_t *d, uint8_t len) {
  if (len < 2) return;

  uint8_t pci = d[0] >> 4;
  if (pci != 0x0) {
    isotp_on_frame(d, len);          // 多帧，交给 ISO-TP
    return;
  }

  uint8_t sf_len = d[0] & 0x0F;
  if (sf_len < 1 || sf_len > 7) return;

  uint8_t sid = d[1];
  uds_dispatch(sid, &d[2], (uint8_t) (sf_len - 1));
}

void uds_dispatch(uint8_t sid, const uint8_t *param, uint8_t plen) {
  switch (sid) {
  case 0x10: handle_session_control(param, plen); break;
  case 0x11: handle_ecu_reset(param, plen);       break;
  case 0x22: handle_read_did(param, plen);        break;
  case 0x27: handle_security_access(param, plen); break;
  case 0x2E: handle_write_did(param, plen);       break;
  case 0x31: handle_routine_control(param, plen); break;
  case 0x3E: handle_tester_present(param, plen);  break;
  default:
    send_negative(sid, NRC_SERVICE_NOT_SUPPORTED); // 0x11
    break;
  }
}
```

### 响应构造

```c
static void send_positive(uint8_t sid, const uint8_t *data, uint8_t len) {
  uint8_t buf[8];
  uint8_t total = (uint8_t) (1 + len);

  if (total > 7) {                    // 超 7 字节走多帧
    isotp_send(ID_RESP, sid, data, len);
    return;
  }

  buf[0] = total;                     // SF 长度
  buf[1] = (uint8_t) (sid + 0x40);    // 肯定响应 SID
  memcpy(&buf[2], data, len);
  can_send(CAN1, ID_RESP, buf, (uint8_t) (total + 1));
}

static void send_negative(uint8_t sid, uint8_t nrc) {
  uint8_t buf[4] = { 0x03, 0x7F, sid, nrc };
  can_send(CAN1, ID_RESP, buf, 4);
}
```

> `can_send()` 长度参数是 **DLC**，不是「有效字节数」。SF 响应实际发 `total + 1` 字节，
> 因为首字节是 PCI。这里差一个字节，上位机就会解析错乱。

### NRC 码速查

| NRC | 名称 | 触发场景 |
|:--:|:--|:--|
| `0x10` | generalReject | 通用拒绝 |
| `0x11` | serviceNotSupported | SID 不认识 |
| `0x12` | subFunctionNotSupported | 子功能不支持 |
| `0x13` | incorrectMessageLengthOrInvalidFormat | 长度不对 |
| `0x22` | conditionsNotCorrect | 状态不满足（如未进扩展会话就写） |
| `0x24` | requestSequenceError | 请求顺序错（没解锁就写） |
| `0x31` | requestOutOfRange | DID / 例程 ID 不存在 |
| `0x33` | securityAccessDenied | 未解锁 |
| `0x35` | invalidKey | 密钥错误 |
| `0x36` | exceededNumberOfAttempts | 尝试次数超限 |
| `0x37` | requiredTimeDelayNotExpired | 延时未到 |
| `0x71` | transferDataSuspended | 连续帧序号错 |
| `0x72` | generalProgrammingFailure | 编程失败（擦/写） |
| `0x78` | requestCorrectlyReceivedResponsePending | **处理中，稍后给正式响应** |

### 0x10 DiagnosticSessionControl

```c
static void handle_session_control(const uint8_t *p, uint8_t len) {
  if (len < 1) { send_negative(0x10, 0x13); return; }
  uint8_t sub = p[0] & 0x7F;          // 去掉 suppressPosRsp 位

  switch (sub) {
  case 0x01: case 0x02: case 0x03: {
    g_session = sub;
    g_last_activity = g_ticks;        // 关键：重置 S3 计时

    uint8_t rsp[5] = {
      sub,
      0x00, 0x32,                     // P2Server_max  = 50 ms（单位 1ms）
      0x01, 0xF4                      // P2*Server_max = 5000 ms（单位 10ms）
    };
    send_positive(0x10, rsp, 5);
    break;
  }
  default:
    send_negative(0x10, 0x12);
  }
}
```

> **P2 单位陷阱**：`P2Server_max` 以**毫秒**为单位（0x0032 = 50 ms）；
> `P2*Server_max` 以**10 毫秒**为单位（0x01F4 = 5000 ms）。
> 两个字段挨着放，单位却差 10 倍，很多实现在这里写错。

### 0x3E TesterPresent

```c
static void handle_tester_present(const uint8_t *p, uint8_t len) {
  g_last_activity = g_ticks;          // 无条件重置 S3
  uint8_t sub = len ? p[0] : 0;
  if (sub & 0x80) return;             // suppressPosRsp：不回

  uint8_t rsp[1] = { (uint8_t) (sub & 0x7F) };
  send_positive(0x3E, rsp, 1);
}
```

### 0x27 SecurityAccess

**这是最有价值的一个服务**，因为它逼你实现状态机：种子 → 密钥 → 锁定计数 → 延时。

```c
static uint32_t g_seed;
static uint8_t  g_wrong_key_count;
static uint32_t g_lockout_until;

// 对端不需要真安全，只需要「确定性」：被测端能算出同一个值就行
static uint32_t calc_key(uint32_t seed) {
  return seed ^ 0xA5A5A5A5u;
}

static void handle_security_access(const uint8_t *p, uint8_t len) {
  if (len < 1) { send_negative(0x27, 0x13); return; }
  uint8_t sub = p[0];

  // 锁定期内一律拒绝
  if (g_lockout_until && g_ticks < g_lockout_until) {
    send_negative(0x27, 0x37);        // requiredTimeDelayNotExpired
    return;
  }

  if ((sub & 1) == 1) {               // 奇数次 = 请求种子
    if (g_unlocked) { send_negative(0x27, 0x22); return; }

    g_seed = next_rand();             // 裸机没有 esp_random()
    uint8_t rsp[4] = {
      sub,
      (uint8_t) (g_seed >> 24), (uint8_t) (g_seed >> 16),
      (uint8_t) (g_seed >> 8)
    };
    send_positive(0x27, rsp, 4);

  } else {                            // 偶数次 = 发送密钥
    if (len < 5) { send_negative(0x27, 0x13); return; }

    uint32_t key = ((uint32_t) p[1] << 24) | ((uint32_t) p[2] << 16)
                 | ((uint32_t) p[3] << 8)  |  (uint32_t) p[4];

    if (key == calc_key(g_seed)) {
      g_unlocked = 1;
      g_wrong_key_count = 0;
      uint8_t rsp[1] = { sub };
      send_positive(0x27, rsp, 1);
    } else {
      g_wrong_key_count++;
      if (g_wrong_key_count >= 3) {
        send_negative(0x27, 0x36);    // 次数超限
        g_lockout_until = g_ticks + 10000;   // 锁 10 秒
      } else {
        send_negative(0x27, 0x35);    // 密钥错
      }
    }
  }
}
```

裸机的伪随机源，用 LCG 就够（对端不要求密码学强度）：

```c
static uint32_t g_rand_state = 0x12345678u;

static uint32_t next_rand(void) {
  g_rand_state = g_rand_state * 1664525u + 1013904223u;
  return g_rand_state;
}
```

> ⚠️ **不要用 `rand()`**：`nano.specs` 下的 `rand()` 需要 `_sbrk` 支持，
> 而且默认种子固定，每次上电种子都一样——对端调试时反而更难分辨。

### 0x22 ReadDataByIdentifier

```c
static void handle_read_did(const uint8_t *p, uint8_t len) {
  if (len < 2) { send_negative(0x22, 0x13); return; }
  uint16_t did = (uint16_t) ((p[0] << 8) | p[1]);

  switch (did) {
  case 0xF190: {                      // VIN，17 字节 → 必须多帧
    uint8_t rsp[19];
    rsp[0] = 0xF1; rsp[1] = 0x90;
    memcpy(&rsp[2], "LSVAA1234567890AB", 17);
    send_positive(0x22, rsp, 19);     // 19 > 7 → ISO-TP
    break;
  }
  case 0xF187: {                      // 零件号，短，单帧
    uint8_t rsp[6] = { 0xF1, 0x87, 'P', 'N', '0', '1' };
    send_positive(0x22, rsp, 6);
    break;
  }
  default:
    send_negative(0x22, 0x31);        // requestOutOfRange
  }
}
```

> `0xF190` 读 VIN 是**逼你实现 ISO-TP 的经典用例**：
> VIN 固定 17 字节，响应必然超过单帧的 7 字节上限。

### 0x78 responsePending

```c
static void handle_routine_control_slow(const uint8_t *p, uint8_t len) {
  send_negative(0x31, 0x78);          // 先说"在处理"
  delay_ms(3000);                     // 模拟擦 Flash
  uint8_t rsp[4] = { 0x01, 0x02, 0x03, 0x00 };
  send_positive(0x31, rsp, 4);
}
```

裸机延时不能用 `vTaskDelay`，用 `g_ticks` 轮询：

```c
static void delay_ms(uint32_t ms) {
  uint32_t start = g_ticks;
  while ((g_ticks - start) < ms) spin(1);
}
```

> ⚠️ `delay_ms()` 是**阻塞**的。F103 对端在这 3 秒里收不到任何新帧
> （bxCAN 硬件会收进 FIFO，但主循环没去取，深了会溢出）。
> 做协议验证够用；真要做「0x78 期间还能响应其它请求」，得改成状态机。

### 0x36 TransferData 只回响应，不收数据

F103 只有 **20 KB SRAM**，装不下一份固件镜像。对端在这里的定位是**验证协议流**，不是真的收固件：

```c
static void handle_transfer_data(const uint8_t *p, uint8_t len) {
  // p[0] = blockSequenceCounter
  // 数据直接丢弃，只回肯定响应
  uint8_t rsp[1] = { p[0] };
  send_positive(0x36, rsp, 1);
}
```

> 想验证「分片序号」「流控窗口」这些逻辑，这样就够了。
> 想验证「校验和/CRC」，把收到的块累加进 CRC 寄存器即可，仍然不必存全量。

---

## 六、ISO-TP 多帧

### 四种 PCI 帧类型

| 类型 | 高 4 bit | 格式 | 长度字段 |
|:--|:--:|:--|:--|
| **SF** 单帧 | `0x0` | `0L DD DD...` | 低 4 bit = 数据长度（1–7） |
| **FF** 首帧 | `0x1` | `1L LL DD...` | 低 4 bit + 第二字节 = 总长度（12 bit，最大 4095） |
| **CF** 连续帧 | `0x2` | `2S DD DD...` | 低 4 bit = 序号（0–15 循环） |
| **FC** 流控帧 | `0x3` | `3F BS ST` | F = 流状态，BS = 块大小，ST = 最小间隔 |

```
第三字节：3F BS ST
               │  │   └── 最小间隔：0x00-0x7F = 毫秒；0xF1-0xF9 = 100-900 微秒
               │  └────── 块大小：允许连续发几帧后需再等 FC，0 = 不限
               └───────── 流状态：
                            0 = ContinueToSend (CTS) 继续发
                            1 = Wait (WT)            等我
                            2 = Overflow (OVFLW)     缓冲不够，别发了
```

### 发送侧（对端回长响应）

```c
typedef struct {
  uint8_t  buf[64];
  uint16_t total;
  uint16_t sent;
  uint8_t  next_seq;
  uint8_t  stmin_ms;
  bool     active;
} isotp_tx_t;

static isotp_tx_t g_tx;

void isotp_send(uint32_t id, uint8_t sid, const uint8_t *data, uint8_t len) {
  uint8_t flen = 0;
  g_tx.buf[flen++] = (uint8_t) (sid + 0x40);
  memcpy(&g_tx.buf[flen], data, len);
  flen = (uint8_t) (flen + len);

  if (flen <= 7) {                              // 单帧
    uint8_t buf[8] = { flen };
    memcpy(&buf[1], g_tx.buf, flen);
    can_send(CAN1, id, buf, (uint8_t) (flen + 1));
    return;
  }

  // 首帧：低 4bit 是总长高 4 位，第二字节是低 8 位
  g_tx.total    = flen;
  g_tx.sent     = 6;
  g_tx.next_seq = 1;
  g_tx.active   = true;

  uint8_t ff[8];
  ff[0] = (uint8_t) (0x10 | ((flen >> 8) & 0x0F));
  ff[1] = (uint8_t) (flen & 0xFF);
  memcpy(&ff[2], g_tx.buf, 6);
  can_send(CAN1, id, ff, 8);

  // 等对端 FC（见 isotp_on_frame 的 case 0x3），拿到 BS/STmin 后继续
}

void isotp_continue_tx(uint32_t id) {
  while (g_tx.active && g_tx.sent < g_tx.total) {
    uint8_t cf[8];
    uint8_t n = (uint8_t) (g_tx.total - g_tx.sent);
    if (n > 7) n = 7;

    cf[0] = (uint8_t) (0x20 | (g_tx.next_seq & 0x0F));
    memcpy(&cf[1], &g_tx.buf[g_tx.sent], n);
    if (n < 7) memset(&cf[1 + n], 0xCC, 7 - n);  // 填充（可选）

    can_send(CAN1, id, cf, 8);
    g_tx.sent = (uint16_t) (g_tx.sent + n);
    g_tx.next_seq++;

    if (g_tx.stmin_ms) delay_ms(g_tx.stmin_ms);
  }
  g_tx.active = false;
}
```

> `g_tx.buf` 是 64 字节。F103 有 20 KB RAM，放大到 256 或 512 都行，
> 但**不要开到 4 KB 以上**——`main` 栈默认很小，大缓冲区必须放全局或 `static`。

### 接收侧（对端收被测端的长请求）

```c
typedef struct {
  uint8_t  buf[64];
  uint16_t total;
  uint16_t got;
  uint8_t  next_seq;
  bool     active;
} isotp_rx_t;

static isotp_rx_t g_rx;

void isotp_on_frame(const uint8_t *d, uint8_t len) {
  uint8_t pci = d[0] >> 4;

  switch (pci) {
  case 0x0: {                                   // 单帧（理论上到不了这里）
    uint8_t n = d[0] & 0x0F;
    uds_dispatch(d[1], &d[2], (uint8_t) (n - 1));
    break;
  }

  case 0x1: {                                   // 首帧
    g_rx.total = (uint16_t) (((d[0] & 0x0F) << 8) | d[1]);
    if (g_rx.total > sizeof(g_rx.buf)) {         // 装不下，直接拒绝
      g_rx.active = false;
      send_negative(0x00, 0x72);
      break;
    }
    memcpy(g_rx.buf, &d[2], 6);
    g_rx.got      = 6;
    g_rx.next_seq = 1;
    g_rx.active   = true;

    // 回 FC：CTS，块大小 0（不限），STmin 0
    uint8_t fc[3] = { 0x30, 0x00, 0x00 };
    can_send(CAN1, ID_RESP, fc, 3);
    break;
  }

  case 0x2: {                                   // 连续帧
    if (!g_rx.active) { send_negative(0x00, 0x72); break; }

    uint8_t seq = d[0] & 0x0F;
    if (seq != (g_rx.next_seq & 0x0F)) {
      g_rx.active = false;
      send_negative(0x00, 0x71);                // transferDataSuspended
      break;
    }

    uint8_t n = (uint8_t) (g_rx.total - g_rx.got);
    if (n > 7) n = 7;
    memcpy(&g_rx.buf[g_rx.got], &d[1], n);
    g_rx.got = (uint16_t) (g_rx.got + n);
    g_rx.next_seq++;

    if (g_rx.got >= g_rx.total) {
      g_rx.active = false;
      uds_dispatch(g_rx.buf[0], &g_rx.buf[1], (uint8_t) (g_rx.total - 1));
    }
    break;
  }

  case 0x3:                                     // 对端的流控（我们发长响应时收到）
    g_tx.stmin_ms = (d[2] <= 0x7F) ? d[2] : 1;
    if ((d[0] & 0x0F) == 0) isotp_continue_tx(ID_RESP);
    break;

  default:
    break;
  }
}
```

### 何时可以不上 ISO-TP

**第一批只做 SF 完全够用**：

| 服务 | 请求长度 | 响应长度 | 需要 MF？ |
|:--|:--:|:--:|:--:|
| `0x10` | 2 | 6 | ❌ |
| `0x3E` | 2 | 2 | ❌ |
| `0x11` | 2 | 2 | ❌ |
| `0x27`（种子） | 2 | 5 | ❌ |
| `0x22`（短 DID） | 3 | ≤7 | ❌ |
| `0x22`（VIN） | 3 | 19 | ✅ |
| `0x31` | ≤7 | ≤7 | ❌ |
| `0x36`（传固件） | — | — | ✅ |

> 建议顺序：**先 SF 跑通 0x3E / 0x10 / 0x27，再加 ISO-TP 上 VIN**。
> 一上来就写多帧，出问题时根本分不清是协议错还是分片错。

---

## 七、时序参数（裸机怎么实现）

这三个参数不对，被测端的 UDS 栈 bug 永远测不出来——**因为大部分 bug 就在超时处理里**。

### 三个必做项

| 参数 | 值 | 单位 | 谁来保证 |
|:--|:--:|:--|:--|
| `P2Server_max` | 50 | ms | 响应方（对端） |
| `P2*Server_max` | 5000 | ms | 响应方（对端） |
| `S3Server` | 5000 | ms | 响应方（对端） |
| `STmin` | 0–127 | ms | 接收方（发 FC 时指定） |
| `N_Bs`（等 FC） | 1000 | ms | 发送方超时 |
| `N_Cr`（等 CF） | 1000 | ms | 接收方超时 |

### P2Server_max：50 ms 内必须出声

对端收到请求后，**正常响应必须在 50 ms 内发出**。做不到就先回 `0x78`。

裸机上这个约束很宽松——只要不在处理里调 `delay_ms(1000)` 就行。

### P2*Server_max：发了 0x78 之后放宽到 5 秒

```c
static void long_operation(void) {
  for (int i = 0; i < 10; i++) {
    delay_ms(3000);
    send_negative(0x31, 0x78);        // 每 3 秒续一次
  }
  uint8_t rsp[4] = { 0x00, 0x00, 0x00, 0x00 };
  send_positive(0x31, rsp, 4);
}
```

> 关键：**每次发 `0x78` 都重新计 5 秒**。不是总共 5 秒。

### S3Server：非默认会话下 5 秒无 0x3E 就退回

裸机版没有定时器任务，靠主循环里的 `s3_poll()`：

```c
static void s3_poll(void) {
  if (g_session != 0x01) {                       // 不在默认会话
    if ((g_ticks - g_last_activity) > 5000) {    // 5 秒没动静
      g_session  = 0x01;
      g_unlocked = 0;
      g_rx.active = false;                       // 丢弃半截的多帧
      g_tx.active = false;
      printf("[S3] timeout -> default session\n");
    }
  }
}
```

**`g_ticks` 的减法必须用无符号**。`uint32_t` 溢出回绕时 `(now - start)` 仍然正确，
这是嵌入式里唯一推荐的超时写法：

```c
if ((g_ticks - start) >= timeout_ms) { ... }     // ✅ 正确，回绕也安全
if (g_ticks > start + timeout_ms)     { ... }    // ❌ 回绕时永远不成立
```

---

## 八、联调四步走

### 第 1 步：单板回环（不需要任何外部设备）

```c
can_init(CAN1, true);      // 回环：内部 TX 接 RX，绕开引脚和收发器
```

仓库里 `stm32f103/main.c` 现在就是这个模式，跑一次会打印：

```
=== STM32F103C8T6 bxCAN 回环 ===
[1] 0x123 len8: id=0x123 len=8 data=... OK
[2] 0x7FF len3: OK
>>> F103 CAN 回环: PASS
```

能 PASS 说明**外设、位时序、过滤器配置、邮箱读写**全部正确。

#### ⚠️ 但「回环 PASS」不等于「接线正确」

> **回环证明的是「外设自己没问题」，不是「物理接线没问题」。**

因为环回在片内把 TX 直接短接到 RX，**完全绕过了 PA12/PA11 引脚、收发器和 CANH/CANL 两根线**。

| 能证明 | 不能证明 |
|:--|:--|
| bxCAN 外设本身正常 | 引脚是否真的引到排针 |
| 时钟、分频、位时序正确 | 收发器是否接对 |
| 过滤器 / 邮箱 / FIFO 通路通 | CANH/CANL 是否接反 |
| BTR 值与 APB1 匹配 | 终端电阻、共地 |

> 📌 换句话说：**第 1 步只能把「外设坏了」这个可能性排除掉。真正的接线验证在第 2 步。**

### 第 2 步：接 F407 抓包 / 对发（验证物理层）

把 F103 改成 `can_init(CAN1, false)`，让它周期发一帧：

```c
for (;;) {
  uint8_t d[2] = { 0xAA, 0x55 };
  can_send(CAN1, 0x7E8, d, 2);
  delay_ms(100);
}
```

F407 侧（或 ZLG 盒子）应该每秒收到 10 帧 `0x7E8`。

能收到 → **物理层 + 仲裁 + ACK 全通**。

> 收不到时按这个顺序查：**① 共地 ② 终端电阻 60Ω ③ CANH/CANL 是否接反 ④ 两边 BTR 是否一致**。
> 这四项占九成。

### 第 3 步：与 F407 真实握手

F407 发 `0x7E0: 02 3E 00`，F103 回 `0x7E8: 02 7E 00`。

通了之后你就有了**可反复重放的对端**，不必再靠猜。

验证序列（建议按此顺序）：

| 步骤 | 请求 | 期望响应 | 验证点 |
|:--:|:--|:--|:--|
| 1 | `02 3E 00` | `02 7E 00` | 基本链路 |
| 2 | `02 10 03` | `06 50 03 00 32 01 F4` | 会话切换 + P2 参数 |
| 3 | `03 22 F1 90` | 多帧 VIN | ISO-TP 收包 |
| 4 | `02 27 01` | `05 67 01 XX XX XX` | 种子 |
| 5 | `02 27 02 ...` | `02 67 02` 或 `03 7F 27 35` | 密钥校验 |
| 6 | `04 31 01 02 03` | `03 7F 31 78` → 后 `04 71 01 02 03 00` | 0x78 延时 |

### 第 4 步：故障注入压测

见下一节。

---

## 九、故障注入压测

**ZLG 只能被动记录，F103 能主动作恶。**这些场景你拿真 ECU 根本试不出来。

### 场景清单

| # | 注入内容 | 被测端应有行为 | 对端改动 |
|:--:|:--|:--|:--|
| 1 | 完全不响应 | P2Server 超时触发 | 收到请求后直接 return |
| 2 | `0x78` 后延迟 6 秒 | P2* 超时触发（>5000 ms） | `delay_ms(6000)` 再响应 |
| 3 | `0x78` 后延迟 3 秒 | 正常继续等 | `delay_ms(3000)` |
| 4 | CF 序号跳号（1→3） | 丢弃整包 + NRC `0x71` | 发送时 `next_seq += 2` |
| 5 | 回 NRC `0x13` 长度错 | 记录并上报 | 故意回错 NRC |
| 6 | 回超长响应（撑爆缓冲） | 不崩溃、报错 | 发 100 字节响应 |
| 7 | 响应 SID 错（回 `0x51` 而非 `0x50`） | 判定为非法响应 | 改响应字节 |
| 8 | 流控帧回 `Overflow`（`0x32`） | 停止发送 | FC 第三字节 0x02 |
| 9 | 流控帧 `WAIT`（`0x31`） | 等待而非继续 | FC 第三字节 0x01 |
| 10 | STmin 设 127 ms | 按间隔发送 | FC 第三字节 0x7F |
| 11 | 总线 `BUS_OFF` | 恢复机制 | 短接 CANH/CANL 制造 |
| 12 | 非默认会话下不发 `0x3E` | S3 超时回默认 | 对端 5 秒后自动回默认 |

### 可配置的故障注入

```c
typedef struct {
  uint8_t  drop_next_n;        // 接下来 N 个请求不响应
  int32_t  delay_ms;           // 响应前延迟
  uint8_t  force_nrc;          // 非 0 则强制回此 NRC
  uint8_t  corrupt_seq;        // CF 序号跳号
  uint8_t  fc_flow_status;     // 0=CTS 1=WT 2=OVFLW
} fault_config_t;

static fault_config_t g_fault;
```

在主循环里套一层：

```c
static void uds_on_frame_injected(const uint8_t *d, uint8_t len) {
  if (g_fault.drop_next_n > 0) {     // 注入 1：不响应
    g_fault.drop_next_n--;
    return;
  }
  if (g_fault.delay_ms > 0) {        // 注入 2/3：延迟
    delay_ms((uint32_t) g_fault.delay_ms);
  }
  if (g_fault.force_nrc) {           // 注入 5：强制 NRC
    send_negative(d[1], g_fault.force_nrc);
    return;
  }
  uds_on_frame(d, len);              // 正常处理
}
```

### 串口命令：不重烧固件就能改参数

F103 没有 FreeRTOS 任务，命令解析只能塞进主循环，**必须非阻塞**：

```c
static char    g_cmd[32];
static uint8_t g_cmd_len;

// 从 UART 环形缓冲里取字符，凑够一行就执行
static void fault_poll(void) {
  int ch;
  while ((ch = uart_getchar_nonblock()) >= 0) {   // 没有字符就立刻返回
    if (ch == '\r' || ch == '\n') {
      g_cmd[g_cmd_len] = '\0';
      if (g_cmd_len) cli_exec(g_cmd);
      g_cmd_len = 0;
    } else if (g_cmd_len < sizeof(g_cmd) - 1) {
      g_cmd[g_cmd_len++] = (char) ch;
    }
  }
}
```

> ⚠️ **不要在 `fault_poll()` 里用阻塞的 `getchar()`**。一阻塞，
> CAN 接收就停了，FIFO 溢出，压测结果全废。

支持的几条命令（够用）：

| 命令 | 效果 |
|:--|:--|
| `nrc 13` | 接下来所有响应强制回 NRC 0x13 |
| `drop 3` | 接下来 3 个请求不响应 |
| `delay 6000` | 响应前延迟 6 秒 |
| `seq 1` | 下次多帧发送时序号跳号 |
| `reset` | 清空所有注入配置 |

> 这里需要 F103 的 UART 能收。现在这个最小工程**只开了发送**（`g_uart_blocking = 1`），
> 要收命令得补 `USART1->CR1 |= BIT(5)`（RXNEIE）并使能 NVIC。
> **这一步不做也能压测**，只是每次改参数要重烧固件。

---

## 十、坑清单

### 10.1 协议层（bxCAN / UDS / ISO-TP）

| # | 坑 | 表现 | 解法 |
|:--:|:--|:--|:--|
| 1 | **F407 的 BTR 抄到 F103** | 错误帧刷屏，TEC 飙到 255，一帧都收不到 | F103 用 `0x002D0003`（36 MHz），F407 用 `0x003F0003`（42 MHz） |
| 2 | 用 5V 收发器（TJA1050/MCP2551） | 电平阈值不匹配，边沿异常 | 换 SN65HVD230 |
| 3 | 波特率不一致 | 错误帧刷屏，TEC 飙到 255 | 双方确认同一波特率 |
| 4 | 只有一端有 120Ω | 短线能通，长线随机丢帧 | 两端各一个 |
| 5 | 没共地 | 间歇性错误帧，时好时坏 | GND 必须连 |
| 6 | `FM1R`/`FS1R` 配反 | 只有 ID 0 能收到，其它静默丢弃 | 掩码模式：`FM1R=0`、`FS1R=1` |
| 7 | `TSR` 邮箱判断错 | 一直返回「邮箱满」 | `TME(i)` 是 bit `26+i`，且要三选一 |
| 8 | 写 `TIR` 太早 | 数据被忽略，发出的是空帧 | 先写 `TDTR/TDLR/TDHR`，**最后**写 `TIR` |
| 9 | `P2` 和 `P2*` 单位搞混 | 报 50 / 5 而非 50 ms / 5000 ms | P2 用 ms，P2* 用 10 ms |
| 10 | 没实现 S3 超时 | 会话永远不退出 | 主循环加 `s3_poll()` |
| 11 | CF 序号从 1 开始但封装成 `0x21` | 对端解析失败 | `0x20 \| (seq & 0x0F)`，seq 从 1 起 |
| 12 | 首帧长度只写低 8 位 | >255 字节的包长度错 | `0x10 \| ((len>>8) & 0x0F)` + `len & 0xFF` |
| 13 | 用有符号比较超时 | `g_ticks` 回绕后超时永远不触发 | `(uint32_t)(now - start) >= ms` |
| 14 | 信「回环 PASS」 | 以为接线没问题，一上总线全无 | 回环只验外设 |

### 10.2 板级（F103C8T6 实测/已知）

| # | 坑 | 表现 | 解法 |
|:--:|:--|:--|:--|
| 15 | **PA11/PA12 同时是 USB D−/D+** | 插 USB 后 CAN 不通，固件卡死在 `can_init` | 用 CAN 时**不要插 USB**；固件已加内部上拉 + 回环兜底（见 [12.3](#123-根因唤醒门槛是-11-个隐性位)） |
| 16 | 忘了 `g_uart_blocking = 1` | `printf` 前 100 ms 有输出，之后整段静默 | 最小工程没有 UART 中断，必须阻塞 |
| 17 | `SysTick_Handler` 没强定义 | `g_ticks` 永远是 0，所有超时失效 | 在 `main.c` 里写 `void SysTick_Handler(void){g_ticks++;}` |
| 18 | 改头文件没 `make clean` | 改了等于没改 | `SOURCES` 不跟踪 `.h`，`rm firmware.elf` |
| 19 | 故障注入文件叫 `fault.c` | 链接期重复符号，报错指向 `common/fault.c` | 改名 `fault_inject.c` |
| 20 | 用 `rand()` 做种子 | 每次上电种子相同 / 链接失败 | 自己写 LCG |
| 21 | 大缓冲区放栈上 | HardFault 或数据被踩 | 64 B 以上放 `static` 或全局 |
| 22 | Blue Pill 没有用户按键 | 想按一下触发却找不到 | 本板通常无按键，触发靠串口命令 |
| 23 | 串口要外接 USB-TTL | 板载 USB 只有 USB 功能，没有 UART 桥 | PA9/PA10 + CH340/CP2102 模块 |
| 24 | 烧录时 ST-Link 供电，同时插 USB | 两路 3.3V 对冲 | 只留一路供电 |
| 25 | **无上限等 `MSR.SLAK`** | 上电完全无反应，串口一个字都不出 | 所有等待都要有上限，超时返回错误（[§12.4](#124-修复上拉--有上限的等待--回环兜底)） |
| 26 | 以为「清 SLEEP 位就醒了」 | 位清了但内核仍在 Sleep，收发全静默、ESR 还报 0 | 硬件门槛是 RX 上 11 个连续隐性位；退出初始化同样要 |
| 27 | 克隆片过滤器寄存器是假的 | 写 `FA1R` / bank0 读回全 0，收帧等于「全通过」 | 写完立刻读回自检，别信 `can_filter()` 返回（[§12.6](#126-第二个发现这颗克隆片的过滤器寄存器是假的)） |
| 28 | 没有串口就当瞎子 | 只能靠猜，改一版烧一版 | 用调试器读寄存器 / 注入帧 / 断点读变量（[§12.5](#125-不用串口怎么验这套方法以后都能用)） |

> 💡 第 15 条是最容易被忽略的：很多人调试时图方便插着 USB 看串口，
> 结果 CAN 死活不通，查半天是 USB 座把 PA11/PA12 拉住了。
>
> 而且它**不是「偶尔丢帧」级别的干扰，是直接死锁**：主机侧 D− 上的 15 kΩ 下拉
> 比片内 30~50 kΩ 上拉更硬，CAN_RX 被钉在显性电平，内核永远完不成总线同步，
> 固件就停在 `can_init()` 里，看起来跟没上电一模一样。详见 [§12](#十二实机排障记录)。

---

## 十一、一页速查

### 硬件

```
F103C8T6                SN65HVD230
3V3 ────────────────── VCC   (3.3V)
GND ────────────────── GND
PA12 (CAN1_TX) ─────── CTX / TXD
PA11 (CAN1_RX) ─────── CRX / RXD
                       CANH ─┬─ 总线 CANH（对端 120Ω）
                       CANL ─┴─ 总线 CANL
                       Rs ──── GND
```

### 三处硬差异（相对 F407）

| 项 | F407 | F103 |
|:--|:--|:--|
| APB1 | 42 MHz | **36 MHz** |
| BTR @500k | `0x003F0003` | **`0x002D0003`** |
| 过滤器组 | 28 | **14** |
| CAN 引脚 | PD0/PD1 + AF9（可换） | **PA11/PA12 固定** |
| 与 USB 冲突 | 无 | **PA11/PA12 = D−/D+** |

### 初始化失败怎么一眼判断

```
BTR 还是 0x01230000（复位值）+ MSR = 0x0A（SLAK=1）  → 卡在唤醒，不查位时序
GPIOA_IDR bit11 = 0                                  → RX 被按在显性（PA11=USB D−）
```

完整寄存器判据见 [§12.7](#127-判据速查表)。

### 标准 ID

| 用途 | ID |
|:--|:--|
| 物理请求 | `0x7E0` |
| 物理响应 | `0x7E8` |
| 功能请求 | `0x7DF` |

### PCI

| 类型 | 首字节 | 说明 |
|:--|:--|:--|
| SF | `0L` | L = 长度 1–7 |
| FF | `1H LL` | 总长 = (H<<8) \| LL |
| CF | `2S` | S = 序号 0–15 循环 |
| FC | `3F BS ST` | F=流状态 BS=块大小 ST=间隔 |

### 关键参数

| 参数 | 值 |
|:--|:--|
| `P2Server_max` | 50 ms |
| `P2*Server_max` | 5000 ms |
| `S3Server` | 5000 ms |
| `STmin` | 0–127 ms |

### 必备 NRC

`0x11` 服务不支持 · `0x12` 子功能不支持 · `0x13` 长度错 · `0x22` 条件不满足 · `0x31` 超范围 · `0x33` 未解锁 · `0x35` 密钥错 · `0x71` 传输暂停 · `0x78` 处理中

### 联调顺序

1. 上电自动回环（或按 `l`）→ 验外设，看 `>>> F103 CAN 回环: PASS`
2. 接 F407，按 `n` 进正模式 → 验物理层
3. `3E` / `10` / `27` 握手 → 验协议
4. 故障注入 12 场景 → 验健壮性

### 编译与烧录

```bash
cd ~/repos/bare-metal-demo/stm32f103

make clean && make            # 改了头文件必须 clean
st-flash --reset write firmware.bin 0x8000000

# 看串口（需要外接 USB-TTL 到 PA9/PA10）
picocom -b 115200 /dev/ttyUSB0
```

---

## 十二、实机排障记录

> 2026-12-04 在真板子上跑回环自测，撞上一次「上电完全无反应」。
> 过程记录在这里，一方面是这条死锁太隐蔽，另一方面这套**不用串口的验证手法**后面调 UDS 还会一直用。

### 12.1 症状：像没上电

| 观察 | 结果 |
|:--|:--|
| 串口（PA9/PA10） | 一个字节都不出，菜单进不去 |
| `st-info --probe` | 正常，`chipid 0x0410`，F1 Medium-density |
| 烧录 | `Flash written and verified` |
| 电流 / 供电 | 正常 |

第一反应会怀疑串口线、UART 配置、板子没上电——都不是。用调试器 halt 一下，PC 指向一个自旋循环里，问题立刻暴露。

### 12.2 定位：读 PC + 读寄存器，别猜

```tcl
# /tmp/can_diag.cfg —— openocd 脚本，一段就能定性
init
reset run
sleep 800
halt
reg pc
mdw 0x40006400 8      ;# MCR MSR TSR RF0R RF1R IER ESR BTR
mdw 0x40010804 1      ;# GPIOA_CRH
mdw 0x40010808 1      ;# GPIOA_IDR
mdw 0x4002101c 1      ;# RCC_APB1ENR
shutdown
```

```
pc (/32): 0x08000A20                 ← 落在 spin() 里，不是主循环
MCR = 0x00000000
MSR = 0x0000000A                     ← SLAK=1：内核还在 Sleep
BTR = 0x01230000                     ← 复位值！位时序根本没写进去
RCC_APB1ENR = 0x02000000             ← CAN 时钟（bit25）已开
GPIOA_CRH   = 0x888b44b4             ← PA11=0x4 浮空、PA12=0xB 复用推挽
GPIOA_IDR   = 0x0000d700             ← PA11 读到 0（显性电平）
```

判读顺序很重要：

1. **`BTR` 还是复位值 `0x01230000`** → 说明连「进初始化模式、写位时序」都没走到
2. **`MSR.SLAK=1`** → 卡在 `while (c->MSR & MSR_SLAK)`，也就是唤醒那一步
3. **`RCC_APB1ENR` bit25=1** → 排除「时钟没开」这种常见误判
4. **`GPIOA_IDR` bit11=0** → RX 脚是显性，硬件等不到隐性位，所以永远醒不了

如果没有第 4 条，很容易误改成「BTR 算错了」或「过滤器配反了」——这两条是这篇笔记里已有记载的老坑，但这次都不是。

### 12.3 根因：唤醒门槛是 11 个隐性位

RM0008 第 14 章给的门槛是**两条**，而且都和「总线同步」有关，跟是不是回环模式无关：

| 动作 | 硬件条件 |
|:--|:--|
| 退出 Sleep（`MCR.SLEEP` 清 0 → `MSR.SLAK` 落 0） | CAN_RX 上连续采到 **11 个隐性位** |
| 退出初始化（`MCR.INRQ` 清 0 → `MSR.INAK` 落 0） | 同上，11 个连续隐性位 |

所以「写 `MCR &= ~SLEEP` 就等于醒了」是错的，写位只是**允许**它醒。

这块板子上 RX 脚被外部按在显性电平：PA11 就是 F103 的 **USB D−**，Type-C 一头接主机时，主机侧有 15 kΩ 下拉。片内上拉只有 30~50 kΩ，压不过去。三级验证：

| PA11 配置 | `IDR` bit11 | 结果 |
|:--|:--:|:--|
| 输入浮空（原代码） | 0 | 卡死在 `SLAK` |
| 输入上拉 | **0** | 仍然卡死——内部上拉顶不住 15 kΩ |
| 推挽输出高 | 1 | 立刻退出 Sleep，`BTR` 被写入 `0x402d0003` |

> ⚠️ 顺带排除了一个误判方向：一开始怀疑「是不是外部短路/片子坏了」。
> 用推挽输出高能读回 1，说明只是**弱下拉**，可以安全驱动——真正的短路会读回 0。

### 12.4 修复：上拉 + 有上限的等待 + 回环兜底

三处改动，`common/can.c` 是 F1/F4 共用的，所以 F407 侧要保证零影响。

**① 引脚默认上拉**（`stm32f103/chip.h`）

```c
static inline void can_pins_init(void) {
  // 不能用输入浮空：空总线时脚上读到显性，内核就永远醒不过来
  gpio_set_pull(PIN('A', 11), GPIO_PULL_UP);
  gpio_set_mode(PIN('A', 12), GPIO_MODE_AF);
}
```

F407 的 `can_pins_init()` 里**本来就有** `gpio_set_pull(PD0, GPIO_PULL_UP)`，只是 F103 这份漏了——属于补齐既有约定，不是新设计。

**② 等待必须有上限**（`common/can.c`）

```c
#define CAN_WAKE_SPINS 200000UL   // 72MHz 上约 40ms

static inline bool can_wait_bit(volatile uint32_t *reg, uint32_t mask,
                                bool set) {
  for (uint32_t i = 0; i < CAN_WAKE_SPINS; i++) {
    if (((*reg & mask) != 0) == set) return true;
    spin(1);
  }
  return false;
}
```

**③ 回环模式才有兜底**（`common/can.c`）

```c
  bool forced = false;
  bool ok = can_wait_bit(&c->MSR, MSR_SLAK, false);
  if (!ok && loopback) {           // 回环时 RX 不参与协议，可以临时驱动
    can_rx_force_recessive();
    forced = true;
    ok = can_wait_bit(&c->MSR, MSR_SLAK, false);
  }
  if (!ok) { if (forced) can_rx_restore_idle(); return -1; }
  ...
  c->MCR &= ~MCR_INRQ;
  ok = can_wait_bit(&c->MSR, MSR_INAK, false);   // ← 这一刻也要隐性位
  if (forced) can_rx_restore_idle();             // 同步完成后才恢复输入
  return ok ? 0 : -1;
```

**踩过的坑**：第一版是「唤醒成功后立刻 `can_rx_restore_idle()`」，结果卡在下一步：

```
MCR = 0x00000000
MSR = 0x00000009     ← INAK=1，退不出初始化
BTR = 0x402d0003     ← 位时序已经写进去了
```

因为**退出初始化同样要 11 个隐性位**。强制电平必须一直撑到 `INAK` 落下为止。这一点只看「退出 Sleep」的文档描述是看不出来的。

**F407 为什么不受影响**：它的两个钩子是空实现。

```c
// stm32f407/chip.h —— PD0 由收发器的 RXD 驱动，MCU 抢电平会打起来
static inline void can_rx_force_recessive(void) {}
static inline void can_rx_restore_idle(void) {}
```

F407 的 PD0 本来有上拉、也没接这块蓝板的下拉，两处等待都是第一轮就过，路径和以前完全一致；唯一变化是失败时从「无限死等」变成「返回 -1」。编译用同一套 `-Werror -Wconversion` 验过，零警告。

结果：

```
r6(pass) = 2    r4(fail) = 0
TSR = 0x1c000003（TXOK0=1）   ESR = 0x00000000（TEC=REC=0）
BTR = 0x402d0003（LBKM=1）    MSR = 0x00000008（SLAK=0 INAK=0）
```

而且 `GPIOA_IDR` bit11 仍然是 0、`CRH=0x888b84b4`（已恢复输入上拉）——说明**外部下拉还在**，靠的是兜底路径，不是侥幸。

### 12.5 不用串口怎么验（这套方法以后都能用）

没有 USB-TTL 时，串口那条路等于断了。下面三个办法都只靠 ST-Link。

**① 注入帧法：绕开固件，直接驱动外设**

halt 住 CPU 之后外设照常工作。此时 CAN 已被固件配成回环模式，直接往 TX 邮箱写一帧：

```tcl
# id=0x321, DLC=4, data=11 22 33 44；先写数据，最后写 TIR 触发
mww 0x40006584 0x00000004      ;# TDTR
mww 0x40006588 0x44332211      ;# TDLR
mww 0x4000658c 0x00000000      ;# TDHR
mww 0x40006580 0x64200001      ;# TIR = (0x321 << 21) | TXRQ
sleep 100
mdw 0x40006408 1               ;# TSR  → 期望 0x1c000003
mdw 0x4000640c 1               ;# RF0R → 期望 0x00000001（FMP0=1）
mdw 0x400065b0 4               ;# RX0 RIR/RDTR/RDLR/RDHR
```

| 注入 | 读回 RX 邮箱 |
|:--|:--|
| id=0x321, 4B, `11 22 33 44` | `RIR=0x64200000` `RDTR=4` `RDLR=0x44332211` ✅ |
| id=0x456, 2B, `C3 D4` | `RIR=0x8AC00000` `RDTR=2` `RDLR=0x0000D4C3` ✅ |

这一招同时证明了「TX 打包、内部环回、RX 邮箱、DLC、数据」全对，而且完全不依赖固件的 `printf` 和串口。

**② 断点读变量法：直接看固件自己的判定**

在 `if (fail == 0)` 那条指令上下硬件断点，读寄存器：

```tcl
bp 0x8000320 2 hw     ;# cmp r4,#0 ; bne → FAIL
resume
wait_halt 3000
reg r6                ;# pass
reg r4                ;# fail
```

⚠️ 每次重编译寄存器分配都会变（这次是 `r6=pass / r4=fail`，上一版是 `r4=pass / r5=fail`），地址也要从 `objdump` 里重新找，别抄旧值。

**③ 为什么放弃 gdb**

`st-util` 和 `openocd` 的 HLA 后端配 gdb 9.2，`continue` 一律报：

```
Cannot execute this command while the target is running.
```

`set target-async off`、`monitor halt` 都没用。改用 openocd 自己的 Tcl（`bp` / `resume` / `wait_halt` / `mdw`）反而一路顺畅，也就没再纠缠 gdb。

### 12.6 第二个发现：这颗克隆片的过滤器寄存器是假的

顺手核过滤器时发现的：

```tcl
mww 0x40006240 0x0FFE0000   ;# bank0 R0 = id 0x7FF
mww 0x40006244 0x0FFE0004   ;# bank0 R1 = 掩码 + 标准帧
mww 0x4000621c 0x00000001   ;# FA1R = 1（激活 bank0）
mdw 0x40006200 1            ;# 读回 0x00000000
mdw 0x4000621c 1            ;# 读回 0x00000000
mdw 0x40006240 2            ;# 读回 0x00000000 0x00000000
```

**写不进去、也读不出来，`FA1R` 永远是 0**，但帧照样能收到——也就是说这颗片子的接收是「全通过」，`can_filter()` 是空转。

影响不小：

- `can_filter_test` 那类用例在这颗片子上会**假 PASS**（配了 0x123→FIFO0、0x456→FIFO1，其实根本没生效）
- F407 上实测通过的「多过滤器组 + FIFO1 路由」结论**不能直接搬到这颗 F103**
- 做 UDS 对端节点时，`0x7E0`/`0x7E8` 的过滤靠不住，得在软件层按 ID 再筛一遍

自检办法很简单：**写完立刻读回来比对**，对不上就说明是这类片子。

### 12.7 判据速查表

| 寄存器 / 位 | 含义 | 期望 |
|:--|:--|:--|
| `RCC->APB1ENR` bit25 | CAN1 时钟 | 1 |
| `MCR` | `SLEEP`=0（bit1）、`INRQ`=0（bit0）、`DBF`=0（bit16） | `0x00000000` |
| `MSR` bit1 `SLAK` | 还在 Sleep | **0** |
| `MSR` bit0 `INAK` | 还在初始化 | **0** |
| `BTR` | 回环 500 kbps | `0x402D0003`（含 `LBKM`=bit30） |
| `TSR` | 发送完成 | bit0 `RQCP0`=1、bit1 `TXOK0`=1、bits26-28 `TME`=111 |
| `ESR` bits23:16 / 31:24 | TEC / REC | **0 / 0**（有错误先从位时序和接线查） |
| `RF0R` bits1:0 | `FMP0` 待处理帧数 | 收到 1，取走后 0 |
| `GPIOA_IDR` bit11 | CAN_RX 电平 | 隐性=1；读到 0 就会卡在唤醒 |

---

## 十三、参考

| 用途 | 资源 |
|:--|:--|
| 芯片手册 | RM0008（STM32F101/102/103/105/107 参考手册）第 14 章 bxCAN |
| 位时序推导 | 本文第三章；`stm32f103/chip.h` 的 `CAN_BTR_500K` 注释 |
| 驱动实现 | 仓库 `common/can.c`（`can_init` / `can_send` / `can_recv` / `can_recover`） |
| F103 芯片规格 | [[knowledge/embedded/mcu/02-STM32F103芯片规格详解\|STM32F103C8T6 芯片规格详解]] |
| F407 侧对照 | [[knowledge/embedded/mcu/03-STM32F407烧录与裸机实战\|STM32F407 烧录与裸机实战]] |
| 诊断协议 | ISO 14229-1（UDS）· ISO 15765-2（ISO-TP）· ISO 15765-4（CAN 诊断） |
| 上位机侧 | [[knowledge/embedded/automotive/01-CAN总线与UDS诊断刷写\|CAN 总线与 UDS 诊断刷写]]（ZLG 两代库、刷写全时序） |
| 多点移植 | 仓库 `docs/multi-chip-porting.md`（F407 与 F103 的逐项差异） |
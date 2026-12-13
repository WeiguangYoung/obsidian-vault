---
{"dg-publish":true,"permalink":"/knowledge/embedded/mcu/04-STM32F407-Bootloader实战/","title":"STM32F407 Bootloader 实战","tags":["STM32","STM32F407","Bootloader","A/B分区","回滚","掉电注入","串口刷写","扇区擦除","VTOR","向量表"],"dg-note-properties":{"title":"STM32F407 Bootloader 实战","updated":"2026-12-13","tags":["STM32","STM32F407","Bootloader","A/B分区","回滚","掉电注入","串口刷写","扇区擦除","VTOR","向量表"]}}
---


# STM32F407 Bootloader 实战

**STM32F407VGT6 / A/B 双槽 / 串口刷写 / 手写寄存器**

> 本文只讲 Bootloader：从"跳转后串口卡死"一路做到"A/B 双槽回滚闭环"，
> 再到现在准备做掉电注入。
>
> 裸机外设（GPIO / USART / CAN / DMA / Timer / Flash 擦写 / HardFault）
> 见 STM32F407 实战记录。
> 本文依赖那里已经练过的 Flash 擦写与 VTOR 基础。

---

## 目录

| 章节 | 内容 | 状态 |
|:--|:--|:--|
| 一 | Bootloader 跳转实战（STAGE 3） | ✅ 已跑通 |
| 1.1 | 跳转后串口卡死：VTOR 128 字节对齐 | ✅ |
| 1.2 | A/B 双槽回滚闭环：一次挖出 5 个坑 | ✅ |
| 1.3 | 六个坑的总表 | — |
| 二 | 掉电注入实验：7 个 bug 与 20/20 验收 | ✅ 已跑通 |
| 2.7 | 掉电注入挖出的 7 个 bug | ✅ |
| 三 | 串口刷写排障：一次"写不进去"的假象 | ✅ |

---

## 〇、这个 Bootloader 是什么

先讲清楚它要解决的问题，再看后面所有踩坑，才不会被细节淹没。

### 为什么需要 Bootloader

没有 Bootloader 的单片机：上电直接从 `0x08000000` 跑唯一的固件。
固件写坏了就**变砖**，只能接 SWD 救回来。

```
上电 → 0x08000000 的固件
         └─ 写坏了 → 整块板子报废（除非有调试器）
```

有了 Bootloader：

```
上电 → Bootloader（永远不坏的区域，0x08000000，64KB）
         ├─ 检查 APP 是否有效
         ├─ 有效     → 跳过去
         ├─ 无效     → 停在串口等刷写
         └─ 收到命令 → 从串口收固件写进 Flash
```

**核心收益**：APP 区可以坏，Bootloader 区不会坏，所以**永远有救回来的路**。

### 分区布局

```
0x08000000  扇区 0-3   16KB×4   Bootloader（64KB）
0x08010000  扇区 4     64KB     参数区（双槽交替 + seq）
0x08020000  扇区 5     128KB    A 槽
0x08040000  扇区 6-7   256KB    B 槽（实际只用前 128KB）
```

三个设计取舍：

| 取舍 | 内容 | 理由 |
|:--|:--|:--|
| Bootloader 只用扇区 0-3 | 64KB | 扇区 4 要留给参数区独占 |
| 参数区独占一个扇区 | 64KB 只放 44 字节 | 擦除必须整扇区，参数区不能和代码挤一起 |
| B 槽物理 256KB 但 `LENGTH` 写 128k | 与 A 槽一致 | 避免"A 装得下 B 装不下"的歧义 |

### 三个关键概念

**APP 头部**（16 字节，放在分区**末尾**）

```
mag_size   [31:16] 魔数 0x5058("PX")  [15:0] app_size
version    版本号
crc        覆盖 [slot_base, slot_base + app_size) 的 CRC32
reserved   保留
```

**放在末尾而不是开头**：Cortex-M 的 VTOR 只认 128 字节对齐地址。
头部放在开头会把向量表挤到 `+0x10`，写 VTOR 会被硬件截断回起点，
CPU 拿头部那 16 字节当向量表用，SysTick 一开中断就跳飞。

**四重校验**（`app_valid()`，从便宜到贵）

| 顺序 | 检查 | 拦什么 |
|:--:|:--|:--|
| 1 | SP/PC 范围 + Thumb 位 | 空白区、明显跑飞 |
| 2 | 魔数 `0x5058` | 别的固件误烧进来 |
| 3 | 版本号 + 长度合法性 | 版本非法、长度越界 |
| 4 | 全量 CRC32 | 写了一半、数据损坏 |

**app_ok 确认式回滚**

```
① Bootloader 跳转前：app_ok = 0, boot_try++
② APP 自检通过后自己写：app_ok = 1
③ 下次上电：app_ok=1 → 成功，清 boot_try
             app_ok=0 → 没确认，boot_try 已记过
               boot_try >= 3 → 回滚到另一槽
```

关键点：**`app_ok` 是 APP 自己写的**，Bootloader 猜不出来"它跑起来了"。
IWDG 4 秒兜底让整个回滚不需要人工干预。

---

## 一、Bootloader 跳转实战（STAGE 3）

> 本部分由两篇独立排障记录合并而来：
> 先解决「跳转后串口卡死」（VTOR 对齐），再做 A/B 验收时连环挖出 5 个坑。
> 两个 bug 的根源都指向同一件事：**向量表位置与链接地址的约束**。


> 本节由两篇独立排障记录合并而来：
> 先解决「跳转后串口卡死」（VTOR 对齐），再做 A/B 验收时连环挖出 5 个坑。
> 两个 bug 的根源都指向同一件事：**向量表位置与链接地址的约束**。

### 1.1 跳转后串口卡死：VTOR 128 字节对齐

## 🐛 跳转到 APP 后串口输出中途卡死（已解决）

> **状态：已解决。**
> 根因：<b>APP 头部占用 <code>0x08020000</code>，把向量表挤到 <code>0x08020010</code>，
> 而 VTOR 只接受 128 字节对齐地址，导致中断向量取错，SysTick 一开就跳飞。</b>
> 解决：向量表回到分区起点，头部移到分区末尾。
>
> 出现于 STM32F407 Bootloader 的 A/B 分区联调阶段，2026-12-09。
> 影响范围：APP 侧串口输出；Bootloader 侧从未受影响。


---

### 一、现象

Bootloader 跳转到 APP 后，串口**只能输出 0~12 个字符，之后永久静默**，
约 4 秒后被 IWDG 复位，重新回到 Bootloader banner。

```
Jump to APP: SP=0x20020000 PC=0x080204CD

*** APP st                    ← 停在这里，后面全没了
=== STM32F407 Bootloader ===  ← 4 秒后 IWDG 复位
Reset cause: 0x09 (IWDG )
```

#### 1.1 最反直觉的特征：卡死位置随代码漂移

| 改动 | 实际输出 | 卡死点 |
|:--|:--|:--|
| 原始 `printf("*** APP started ***")` | `*** APP st` | 第 9 字符 |
| 前插 5 字节 `[A]\r\n` | `[A]` 完整 + `*** st` | 第 5 字节后 |
| 21 字节 `'X'` 循环 | 12 个 `X` | 第 12 字节 |
| 寄存器快照 `SR=000000C0\n` | 该行完整 | 第 13 字符 |
| `[SHORT1][SHORT2][SHORT3]` | **一个字都没出** | 第 0 字节 |

改一行代码，卡死点就从第 12 字节跳到第 0 字节。

---

### 二、根因

#### 2.1 VTOR 的 128 字节对齐约束

Cortex-M 的 `SCB->VTOR` 寄存器**低 7 位是保留位**（`VTOR[6:0]`），
写入的任何值都会被硬件截断：

```
0x08020010 & 0xFFFFFF80 = 0x08020000
```

也就是说，**写 `0x08020010` 和写 `0x08020000` 效果完全相同**。

#### 2.2 当时的内存布局

```text
0x08020000   16B     APP 头部（魔数 0x5058 / 版本 / CRC / 保留）
0x08020010  128KB-16 向量表 + 代码
```

- Boot 跳转时执行 `SCB_VTOR = slot_base + 16 = 0x08020010`
- 硬件截断后实际生效的是 `0x08020000`
- CPU 去 `0x08020000` 取向量 —— **那里是 APP 头部**，不是向量表

#### 2.3 为什么是「12 个字符」

向量表错位后，`vec[15]`（SysTick）本应位于 `0x08020010 + 0x3C = 0x0802004C`，
但 CPU 实际去读 `0x08020000 + 0x3C = 0x0802003C` —— 那是头部后面的代码区，
取到一个无效地址。

**第一次 SysTick 中断在约 1ms 后触发**（SysTick 配置为 1ms），
而 115200 波特率下 12 个字符正好约 1ms。

所以这不是「发到第 12 个字符就停」，而是 **「跑到第 1ms 就跳飞」**。
看起来像串口问题，实际是中断问题。

---

### 三、分析过程（14 个排除项）

排查耗时很长，因为每一步都有一个「看起来很像」的假设。

#### 3.1 已排除的方向

| # | 怀疑方向 | 排除依据 |
|:--|:--|:--|
| 1 | CRC / APP 头部 / 跳转代码错 | Boot 侧四重校验全 PASS；跳转 SP/PC 正确 |
| 2 | `.ramfunc` 未拷贝到 SRAM | 反汇编 `_reset` 确认拷贝循环存在；`_siramfunc` 处 bin 内容与 elf 的 `.ramfunc` 完全一致 |
| 3 | `g_uart_blocking` 未生效 | `main` 开头汇编 `str r7,[r3]`，目标即 `g_uart_blocking` 地址，r7=1 |
| 4 | 波特率算错 | BRR=729，实际 115226 Hz，误差 0.02% |
| 5 | 串口硬件损坏 | 读得 `SR=0x000000C0`，TXE 与 TC 均置位 |
| 6 | 线材 / USB-TTL 模块 | 换新 CH340 后现象完全不变 |
| 7 | `printf` / newlib 问题 | 手写纯 volatile 轮询循环（不经 newlib）**同样卡** |
| 8 | `USART1_IRQHandler` 抢中断 | 整个 ISR 删掉后现象**无变化** |
| 9 | 缺少 `clock_init()` | 加与不加都卡 |
| 10 | `_write` 汇编被优化坏 | 反汇编确认每轮真读 SR、真写 DR，分支正常 |
| 11 | 栈溢出 | `_ebss` 与 `_estack` 间可用约 127KB |
| 12 | 调换 `uart_init` 与 GPIO 初始化顺序 | 互换后现象无变化 |
| 13 | APP 完全不调 `uart_init` | 一个字节都发不出（Boot 跳转前执行了 `UART1->CR1 = 0`），反而验证 **APP 必须重新初始化 UART** |
| 14 | 写 Flash（`confirm_app_ok`）破坏内存 | 注释掉整段确认逻辑后**仍然卡死** |

#### 3.2 三个转折点

**转折 1：读到 `SR=0x000000C0`**

用纯手工循环（不经 printf）打印寄存器快照：

```
SR=000000C0
```

- `bit7 TXE = 1`：发送寄存器空
- `bit6 TC  = 1`：传输完成

**外设完全空闲。** 这一步排除了整类「串口硬件/配置」方向 ——
不是外设在等，是 CPU 已经不在发送循环里了。

`Reset cause: 0x09 (IWDG)` 进一步确认：程序是**卡住**了，不是跑飞后没人管。

**转折 2：注释 `confirm_app_ok()` 无效**

最初的最优假设是「A/B 改造新增的写 Flash 路径破坏了内存」。
注释掉后现象**完全没变** —— 假设推翻，同时说明这个问题在 A/B 改造之前就存在。

**转折 3：禁用 `systick_init()` 后全部正常**

这是决定性的一步：

```
Jump to APP → VTOR = 0x08020000 → VTOR relocation: OK → 完整日志输出
```

一旦不启动 SysTick，APP 打印完整、主循环照常跑。
**问题锁定在「SysTick 中断」而不是「串口」。**

有了这个结论，再看 `SCB_VTOR` 的打印值和向量表的实际地址，
128 字节对齐这个硬约束就浮出来了。

---

### 四、解决方案

#### 4.1 核心改动：头部从分区开头挪到分区末尾

```text
修复前：
  0x08020000   16B      APP 头部          ← VTOR 指这里
  0x08020010   剩余空间  向量表 + 代码      ← 永远无法被 VTOR 引用

修复后：
  0x08020000   向量表 + 代码 + 数据初值     ← 天然 128B 对齐 ✓
  ...
  0x0803FFF0   16B      APP 头部          ← 在 app_size 之外
```

#### 4.2 各文件改动

| 文件 | 改动 |
|:--|:--|
| `app/link.ld` | 删除 `appf` 区，向量表回 `0x08020000`；断言改为「向量表必须在分区起点」+「固件不侵占尾部 16B」 |
| `app/Makefile` | `-DVTOR_BASE` 从 `0x08020010` 改回 `0x08020000` |
| `tools/apphdr.py` | 头部写入地址改为 `slot_base + slot_size - 16`；按 `--slot A\|B` 计算；CRC 直接算 `[0, app_size)` |
| `boot/apphdr.h` | 注释更新为新布局；CRC 约定简化 |
| `boot/main.c` | 所有读头部的地方改为 `slot_base + slot_size - APP_HDR_SIZE`；`app_crc_compute()` 去掉「crc 字段当 0」的技巧 |
| `app/main.c` | VTOR 自检的期望值改回 `0x08020000` |

#### 4.3 关键代码

**链接脚本（向量表回到起点）：**

```ld
MEMORY {
  flash(rx)  : ORIGIN = 0x08020000, LENGTH = 128k
  sram(rwx) : ORIGIN = 0x20000000, LENGTH = 128k
}
/* 固件不能长到尾部 16 字节头部区 */
_flash_end = LOADADDR(.ramfunc) + SIZEOF(.ramfunc);
ASSERT(ADDR(.vectors) == 0x08020000, "向量表必须在 0x08020000（VTOR 需 128 字节对齐）")
ASSERT(_flash_end <= ORIGIN(flash) + LENGTH(flash) - 16, "APP 超过分区容量")
```

**Boot 侧读头部：**

```c
uint32_t image_base = slot_base;                            // 向量表在起点
uint32_t hdr_addr   = slot_base + slot_size - APP_HDR_SIZE; // 头部在末尾
const struct app_hdr *hdr = (const struct app_hdr *) hdr_addr;
uint32_t sp = *(volatile uint32_t *) image_base;
uint32_t pc = *(volatile uint32_t *) (image_base + 4);
```

**Boot 侧 CRC（简化了）：**

```c
// 头部在 app_size 之外，直接算区间即可。
// 旧布局下要先「把 crc 字段当 0」，因为 crc 覆盖了自己。
uint32_t crc = 0xFFFFFFFFUL;
crc = crc32_iso_hdlc_update(crc, (const uint8_t *) slot_base, app_size);
return crc ^ 0xFFFFFFFFUL;
```

**烧写工具（头部位置）：**

```python
hdr_off = slot_size - APP_HDR_SIZE    # A: 0x1FFF0 → 0x0803FFF0
image[hdr_off:hdr_off + 16] = hdr
```

#### 4.4 验证结果

修复后串口输出：

```
Jump to APP: SP=0x20020000 PC=0x080204BD

*** APP started ***
IWDG: fed in main loop (inherited from bootloader)
VTOR = 0x08020000 (expected 0x08020000)
This program linked at = 0x080201FD
VTOR relocation: OK
EXTI0 self-test: count 0 -> 1 (PASS interrupt used APP vector table)
app_ok: CONFIRMED (boot_try was 1, seq=3)
APP: EXTI0 fired count=1
APP alive t=2033 key=1
APP alive t=4033 key=1
APP alive t=6033 key=1
APP alive t=8033 key=1
```

逐项对照：

| 验收点 | 结果 |
|:--|:--|
| 串口完整输出不中断 | ✅ |
| VTOR = 0x08020000（128B 对齐） | ✅ |
| EXTI0 中断走 APP 自己的向量表 | ✅ 自检 PASS |
| `app_ok` 确认机制闭环 | ✅ CONFIRMED |
| 主循环持续运行，IWDG 正常喂狗 | ✅ 8 秒无复位 |

---

### 五、经验教训

#### 5.1 VTOR 只认 128 字节对齐

这是 PM0214 里写明的（`SCB_VTOR` 位域描述），但没有出现在多数「烧录实战」类教程里。

**凡是涉及硬件寄存器「对齐」的字段，一律去翻参考手册的位域定义**，
不要凭「看起来合理」下结论。

#### 5.2 卡死时先确认 CPU 在哪，而不是先怀疑外设

`SR=0x000000C0` 这一手读数，一次就排除了整类「串口硬件/配置」方向。

排查顺序建议：

1. 读 `RCC->CSR` 看复位原因（`0x09` = IWDG = 卡死）
2. 读外设 `SR` 看状态（TXE/TC 都置位 = 外设空闲）
3. 只有这两条都正常，才说明「是执行流的问题，不是外设的问题」

#### 5.3 症状的「固定长度」往往是时间，不是长度

「总是发到第 12 个字符」看起来很像是缓冲区边界、DMA 长度、FIFO 深度之类的问题。
实际上 12 个字符 = 约 1ms = 第一次 SysTick 中断。

**遇到「固定 N 个」的现象，先算一算 N 对应多少时间。**

#### 5.4 改动要小步验证

A/B 改造一次性引入「写 Flash + 参数区读写 + 槽位切换」三件事，
出问题时难以二分，排查被拉长到十几轮。

如果当时先单独验证「A/B 代码不动、只把 APP 的 SysTick 打开」，
这个问题可能 10 分钟就暴露了。

#### 5.5 一个「看起来正确」的自检比没有自检更危险

原来的自检是：

```c
printf("VTOR = 0x%08lX (expected 0x08020000)\n", SCB_VTOR);
if (SCB_VTOR == 0x08020000UL) printf("VTOR relocation: OK\n");
```

它打印 `VTOR = 0x08020000` 并判定 OK —— **但正确的向量表地址是 `0x08020010`，
而 VTOR 因为截断永远只能读到 `0x08020000`。**

自检「通过」了，实际是错的。**自检必须验证「行为」，不能只验证「寄存器读回值」**——
这也是后来加上 `EXTI0 self-test`（真实触发一次中断，看计数是否增加）的原因。

---

### 六、复现与验证步骤

```bash
cd stm32f407-bootloader

# --- 1. 编译两侧
cd boot && make && cd ../app && make && cd ..

# --- 2. 生成带尾部头部的 APP 镜像
python3 tools/apphdr.py app/firmware.bin --version 1 --slot A

# --- 3. 烧录
st-flash reset
st-flash write boot/firmware.bin 0x8000000
st-flash write app/firmware.bin  0x8020000

# --- 4. 观察串口 /dev/ttyUSB0 @115200
```

**观察点**：

- 跳转后日志是否持续（不应在 1ms 左右停止）
- `VTOR = 0x08020000`
- `EXTI0 self-test ... (PASS ...)`
- `app_ok: CONFIRMED`
- 不应出现 `Reset cause: 0x09 (IWDG)`

---

### 七、相关文件

- `stm32f407-bootloader/app/link.ld` —— 向量表位置与尾部头部预留
- `stm32f407-bootloader/app/main.c` —— APP 主程序（含 VTOR 自检与 EXTI0 自检）
- `stm32f407-bootloader/boot/apphdr.h` —— 头部结构定义与分区表
- `stm32f407-bootloader/boot/main.c` —— `app_valid()` / `app_crc_compute()` / 跳转
- `stm32f407-bootloader/tools/apphdr.py` —— 镜像生成（尾部头部）
- `docs/stm32f407-bootloader-evolution.html` —— Bootloader 演进图（含内存布局演进）

---

---

### 1.2 A/B 双槽回滚闭环：一次挖出 5 个坑

## 🔁 A/B 双槽回滚闭环排查记录（已跑通）

> **状态：已跑通。**
> 一共挖出 5 个 bug，其中真正的根因是**构建层**的一个：
> `app/link.ld` 把基址写死在 A 槽，导致刷进 B 槽的固件地址全错。
> 之前所有对跳转逻辑的怀疑都是错的。
>
> 时间：2026-12-09 · 板子：STM32F407VGT6 / 串口 /dev/ttyUSB0


---

### 一、起因

前面 VTOR 对齐问题 修完之后，
APP 能正常启动了，于是要做最后的验收：**A/B 双槽能不能真的切换。**

预期很简单：

1. A 槽跑 v1，B 槽刷 v2
2. 触发切换，板子应该跑 v2
3. 如果 v2 起不来，3 次后自动回滚到 v1

**结果一路撞了 5 个坑，每个都像“根因”，但真正的原因在最后一个。**

---

### 二、五个 bug 的发现顺序

| # | 症状 | 表象指向 | 真实原因 | 层级 |
|:--|:--|:--|:--|:--|
| 1 | 串口刷写报成功但不切槽 | “切换逻辑写错了” | 刷写**从不写尾部头部** | 应用层 |
| 2 | 刷完两槽固件版本号一样 | “参数区格式错” | 协议**没有 version 字段** | 协议层 |
| 3 | 切换后仍跑 A 槽 | “A/B 状态机有 bug” | **`link.ld` 基址写死在 A 槽** | **构建层** |
| 4 | B 槽 VTOR 自检报 WRONG | “VTOR 没设对” | 自检**期望值硬编码** | 自检逻辑 |
| 5 | 回滚计数在 0..3 震荡 | “计数逻辑错” | 回滚失败时**清零了 boot_try** | 逻辑瑕疵 |

**最有价值的一条教训**：前 4 次我都以为是“代码写错了”，实际是**构建配置错了**。
链接脚本里一个 `ORIGIN` 就决定了整个 A/B 方案能不能成立。

---

### 三、逐个拆解

#### 3.1 Bug 1：串口刷写从不写尾部头部

**现象**

```
✓ 刷写成功，CRC 校验通过
  bootloader 应已跳转到新 APP
```

但读 B 槽末尾：

```
0x0807FFF0: 0xFFFFFFFF 0xFFFFFFFF 0xFFFFFFFF 0xFFFFFFFF
```

**原因**

```c
// flash_app_from_uart() 全程
uint32_t addr = slot_base;        // 从分区起点往后写固件
while (remaining > 0) {
    flash_program_word(addr + i, w);   // 只写固件本体
}
uint32_t crc_got = crc32_iso_hdlc((const uint8_t *) slot_base, len);
// 校验范围也只到 len —— 头部在 len 之外，根本没参与
// ★ 函数到此结束。整个函数没有一处写 slot_base + slot_size - 16
```

于是 `app_valid()` 去读头部拿到 `0xFFFF`，魔数不符 → REJECT → 不切槽。

**为什么以前没暴露**：A 槽是用 `st-flash write` 烧的**完整镜像**（镜像里自带尾部头部），
绕过了串口刷写路径。**这个 bug 只存在于串口升级路径**。

**修法**：CRC 校验通过后补写 16 字节头部到分区末尾。

```c
const uint32_t hdr_addr = slot_base + slot_size - APP_HDR_SIZE;
struct app_hdr nh;
nh.mag_size = (APP_HDR_MAGIC16 << 16) | (len & APP_HDR_SIZE_LOW);
nh.version  = ver;
nh.crc      = crc_expect;
for (i = 0; i < APP_HDR_SIZE; i += 4)
    flash_program_word(hdr_addr + i, le32(...));
```

> 头部在 `app_size` 之外，不参与 CRC。所以先验 CRC 再写头，顺序无所谓。

---

#### 3.2 Bug 2：协议没有 version 字段

**现象**：两槽刷不同版本，但参数区里 `app_version` 读出来永远是 1。

**原因**：帧头只有 `LEN[4] + CRC32[4]`，头部里的 version 只能写死：

```c
nh.version = 1UL;   // 协议没这个字段，只能固定
```

**修法（方案 A）**：帧头扩到 12 字节，主机下发版本号。

```
主机:  A5 5A
boot:  0x17 ACK_HDR
主机:  LEN[4] + CRC32[4] + VER[4]
boot:  0x11 ACK_READY
```

boot 侧校验 `APP_VERSION_MIN..MAX`，`flash.py` 新增 `--version N`。

> ⚠️ **协议不兼容**：8 字节 vs 12 字节帧头，新旧版本握手会失败，必须配套使用。

---

#### 3.3 Bug 3：`link.ld` 基址写死（真正的根因）

**现象**

```
Active slot: B (0x08040000)
APP header: magic=0x5058 size=13884 version=2 crc=0xA67658A4   ← 头部完全正确
APP vector: SP=0x20020000 PC=0x080204D9                        ← ★ 但 PC 在 A 槽
Rollback: alternate slot B is not valid either.                ← 被判无效
```

**头部四项全对，仍然被判无效** —— 说明卡在向量表检查：

```c
if (pc < image_base || pc >= slot_base + slot_size || (pc & 1UL) == 0) {
    printf("  REJECT: PC not in APP range\n");
    return false;
}
```

`image_base = 0x08040000`，`pc = 0x080204D9` → **PC 不在 B 槽范围**。

**为什么 PC 是 A 槽的地址？**

```ld
/* app/link.ld —— 修改前 */
flash(rx) : ORIGIN = 0x08020000, LENGTH = 128k   /* ← 写死 A 槽 */
```

**B 槽固件是用同一份 link.ld 编译的**，所以代码里所有地址都按 `0x08020000` 算。
刷进 `0x08040000` 之后，二进制内容没变，但地址全错位了。

> 打个比方：这就像把一本按“从第 1 页开始编号”写的书，直接塞进从第 100 页开始的书里，
> 书里写着“见第 50 页”的引用，现在指的完全不是那个地方。

**修法**：基址改为链接期可配置。

```ld
AT_SLOT_BASE = DEFINED(AT_SLOT_BASE) ? AT_SLOT_BASE : 0x08020000;

MEMORY {
  flash(rx) : ORIGIN = AT_SLOT_BASE, LENGTH = 128k
}
ASSERT(ADDR(.vectors) == ORIGIN(flash), "向量表必须在分区起点");
```

```makefile
SLOT ?= A
ifeq ($(SLOT),B)
  AT_SLOT_BASE   := 0x08040000
  FLASH_ADDR     := 0x8040000
  APP_VERSION_FW := 2
else
  AT_SLOT_BASE   := 0x08020000
  FLASH_ADDR     := 0x8020000
  APP_VERSION_FW := 1
endif

CFLAGS += -DVTOR_BASE=$(AT_SLOT_BASE)UL -DAPP_VERSION_FW=$(APP_VERSION_FW)
LDFLAGS += -Tlink.ld -Wl,--defsym=AT_SLOT_BASE=$(AT_SLOT_BASE)
```

用法：

```bash
make SLOT=A     # → 链接到 0x08020000，ver 1
make SLOT=B     # → 链接到 0x08040000，ver 2
```

**验证**

| 槽 | 编译后向量表 |
|:--|:--|
| A (`SLOT=A`) | `SP=0x20020000 PC=0x080204C9` ✅ |
| B (`SLOT=B`) | `SP=0x20020000 PC=0x080404C9` ✅ |

> ⚠️ **A 和 B 不能是同一个二进制。** 地址不同，必须分别链接。
> 这是 A/B 方案最容易被忽略的一条 —— 很多人以为“刷一份固件到两个槽”就行了。

---

#### 3.4 Bug 4：VTOR 自检期望值硬编码

**现象**

```
VTOR = 0x08040000 (expected 0x08020000)
VTOR relocation: WRONG! APP interrupts would go to Bootloader vector table
EXTI0 self-test: count 0 -> 1 (PASS interrupt used APP vector table)   ← 但中断明明是好的
```

**原因**

```c
printf("VTOR = 0x%08lX (expected 0x08020000)\n", SCB_VTOR);
if (SCB_VTOR == 0x08020000UL)   // ← 写死 A 槽
```

B 槽跑起来 VTOR 当然是 `0x08040000`，所以永远报 WRONG。**硬件是对的，自检是错的。**

**修法**

```c
printf("VTOR = 0x%08lX (expected 0x%08lX)\n", SCB_VTOR, (uint32_t) VTOR_BASE);
if (SCB_VTOR == (uint32_t) VTOR_BASE) ...
```

> **教训复现**：这正是 VTOR 对齐那轮排查里
> “自检必须验证行为，不能只比对寄存器读数”的同一个坑 —— 这次是“比对了一个写死的错误期望值”。
>
> 注意这轮日志里 EXTI0 自检是 PASS 的，**行为正确但读数比对错误**。如果只看自检结论会误判。

---

#### 3.5 Bug 5：回滚失败清零 boot_try

**现象**：`boot_try` 在 0..3 之间来回震荡，回滚尝试次数被浪费。

**原因**

```c
} else {
    printf("Both slots unusable -> staying in Bootloader.\n");
    prm.boot_try = 0;    // ← 清零
    param_save(&prm);
}
```

清零等于「每次回滚失败都重新给 3 次机会」，下次上电 `boot_try=0`，
要再跑 3 次才会再试回滚。

**修法**：保留原值，`app_ok` 仍清 0。

```c
prm.app_ok = 0;
// 不清 boot_try：下次上电仍 >= 阈值，直接再试
```

---

### 四、最终验证日志

```
Param: seq=20 active=1 app_size=13880 app_crc=0xFA64BE25 ver=2
Param: rollback=0 boot_try=1 app_ok=1  (loaded from flash)
Active slot: B (0x08040000, max 262144)
APP header: magic=0x5058 size=13880 version=2 crc=0xFA64BE25
APP vector: SP=0x20020000 PC=0x080404D9
Rollback: previous boot was CONFIRMED by APP, reset boot_try (was 1)
Rollback: boot_try -> 1 (max 3), app_ok cleared, save rc=0

Interruptible for 2s (waiting A5 5A), else jumping...

Jump to APP: SP=0x20020000 PC=0x080404D9


*** APP started ***
APP firmware version = 2
IWDG: fed in main loop (inherited from bootloader)
VTOR = 0x08040000 (expected 0x08040000)
VTOR relocation: OK
EXTI0 self-test: count 0 -> 1 (PASS interrupt used APP vector table)
app_ok: CONFIRMED (boot_try was 1, seq=23)
APP: EXTI0 fired count=1
APP alive t=2034 key=1
APP alive t=4034 key=1
APP alive t=6034 key=1
APP alive t=8034 key=1
```

逐项对照：

| 验收点 | 证据 |
|:--|:--|
| B 槽固件按自己的地址链接 | `PC=0x080404D9` 落在 `0x08040000~` |
| Boot 切槽成功 | `active_slot=1`，`Active slot: B` |
| VTOR 指向 B 槽向量表 | `VTOR = 0x08040000`，`relocation: OK` |
| 中断走 APP 自己的向量表 | EXTI0 计数 `0 → 1`，自检 PASS |
| APP 确认启动 | `app_ok: CONFIRMED (seq=23)` |
| 版本可区分 | 打印 `version = 2`，与 B 槽一致 |
| 主循环持续运行 | `t=2034/4034/6034/8034` 无复位 |

---

### 五、经验教训

#### 5.1 A/B 的两个槽必须是**两份分别链接**的固件

这是整件事的核心。很多人以为“编译一次，刷两个槽”就是 A/B，**这是错的**。
地址不同 → 必须分别链接 → 必须用 `make SLOT=A` / `make SLOT=B` 产出两份。

**检查方法**：编译完看向量表的 PC 值，必须落在目标槽区间。

#### 5.2 症状会把你带向错误的方向

前 4 轮我一直在看跳转代码、`app_valid()`、参数区格式 —— 全都在**应用层**打转。
真正的 bug 在**链接脚本**里，一个 `ORIGIN` 常量。

**排障启发**：当一个“某条路径完全不生效，但另一条路径正常”时，优先怀疑**构建/配置差异**，
而不是运行时逻辑。A 槽好、B 槽坏 → 先问“这两份固件有什么区别”。

#### 5.3 头部有效性 ≠ 固件可用

日志里 `APP header: magic=0x5058 size=13884 version=2 crc=0xA67658A4` 全对，
但从没打过“REJECT: PC not in APP range”，因为**打印信息不够**。

修完之后 REJECT 带上了数值：

```
REJECT: PC 0x080204D9 outside [0x08040000, 0x08080000) or Thumb bit=0
```

**一眼就能看出问题**。诊断日志里带着“期望值 vs 实际值”是基本要求。

#### 5.4 自检的期望值也不能写死

VTOR 自检写死 `0x08020000`，B 槽跑起来必然报错。
**自检参数同样要跟着配置走**，否则自检本身成为新的故障源。

#### 5.5 CRC 覆盖范围要想清楚

现在 CRC 只覆盖固件本体 `[slot_base, slot_base+app_size)`，头部在范围外。
这意味着**头部被写坏（掉电、位翻转）CRC 查不出来**，只能靠魔数和版本号兜底。

**潜在改进**：把头部也纳入 CRC，或者头部自带 CRC。当前没做，因为头部只有 16 字节且写失败会留 0xFF。

---

### 六、协议速查（当前版本）

```
主机 → A5 5A
boot → 0x17 ACK_HDR              已就绪
主机 → LEN[4] + CRC32[4] + VER[4]   12 字节
boot → 0x11 ACK_READY            擦除完毕
主机 → 数据分块 256B
boot → 0x06 ACK_BLOCK            每块应答
boot → 0x12 ACK_DONE             回读 CRC 通过
       0x13 ACK_CRC_BAD          CRC 不符
       0x15 ACK_NAK              失败
       0x16 BEACON               空闲信标（250ms）
```

**为什么全是控制码**：同一条串口上有 printf 日志，`'R'`/`'K'` 会和字母换行撞车。

**为什么帧头分两段发**：F407 的 USART 接收寄存器只有 1 字节深，
一口气发 14 字节只有最后 1 个留得下来。

---

### 七、分区与构建对照

| | A 槽 | B 槽 |
|:--|:--|:--|
| 起始 | `0x08020000` | `0x08040000` |
| 容量 | 128KB（扇区 5） | 256KB（扇区 6-7） |
| 擦除扇区 | 1 个 | 2 个 |
| 构建命令 | `make SLOT=A` | `make SLOT=B` |
| 版本宏 | `APP_VERSION_FW=1` | `APP_VERSION_FW=2` |
| 头部位置 | `0x0803FFF0` | `0x0807FFF0` |

> `link.ld` 的 `LENGTH` 两槽都写 128k（当前固件 13.8KB，够用）。
> B 槽实际有 256KB，但只用前 128KB。

---

### 八、相关文件

- `stm32f407-bootloader/app/link.ld` —— `AT_SLOT_BASE` 可配置基址
- `stm32f407-bootloader/app/Makefile` —— `SLOT=A|B` / 版本注入
- `stm32f407-bootloader/app/main.c` —— VTOR 自检跟随宏、版本打印
- `stm32f407-bootloader/boot/main.c` —— 刷写写头部、回滚计数、REJECT 带数值
- `stm32f407-bootloader/tools/flash.py` —— 12 字节帧头、`--version`
- `docs/stm32f407-bootloader-evolution.html` —— Bootloader 演进图

---

---

### 1.3 六个坑的总表

| # | 坑 | 层级 | 症状 | 修法 |
|:--|:--|:--|:--|:--|
| 1 | 头部在分区开头，VTOR 被截断 | 布局 | 打印约 1ms 后静默 | 头部移到分区末尾 |
| 2 | 串口刷写从不写尾部头部 | 应用 | 刷写报成功但永不切槽 | CRC 后补写 16B 头部 |
| 3 | 协议没有 version 字段 | 协议 | 两槽固件无法区分 | 帧头 8→12 字节，加 VER |
| 4 | `link.ld` 基址写死 A 槽 | **构建** | **B 槽固件 PC 指向 A 槽** | `AT_SLOT_BASE` 按槽注入 |
| 5 | VTOR 自检期望值硬编码 | 自检 | B 槽永远报 WRONG | 改用 `VTOR_BASE` 宏 |
| 6 | 跳转时 VTOR 多加 16 | 掩盖型 | 靠硬件截断侥幸正确 | `SCB_VTOR = slot_base` |

### 1.3.1 六条教训（按重要性）

1. **A 和 B 不能是同一个二进制** —— 地址不同，必须 `make SLOT=A` / `make SLOT=B` 分别链接
2. **症状会把你带向错误的方向** —— 前 4 轮都在应用层打转，根因在链接脚本的 `ORIGIN`
3. **硬件兜底会掩盖代码错误** —— VTOR 低 7 位被截断，让 `+0x10` 侥幸正确；能跑 ≠ 对了
4. **自检必须验证行为，不能只比对读数** —— VTOR 读寄存器会被硬编码期望值误导，EXTI0 看计数才是真凭实据
5. **诊断日志必须带期望值 vs 实际值** —— 只写「不在范围」让定位多花 5 个回合
6. **CRC 覆盖范围要想清楚** —— 现在头部在 CRC 之外，坏头部只能靠魔数兜底

### 1.3.2 当前验收状态

| 项 | 证据 | 状态 |
|:--|:--|:--:|
| A/B 切换 | `Active slot: B (0x08040000)` | ✅ |
| B 槽地址正确 | `PC=0x080404D9` | ✅ |
| VTOR 重定位 | `VTOR = 0x08040000`，无偏移 | ✅ |
| 中断路由 | `EXTI0 self-test: count 0 -> 1 PASS` | ✅ |
| 启动确认 | `app_ok: CONFIRMED` | ✅ |
| 版本区分 | `APP firmware version = 2` | ✅ |
| 持续运行 | `alive t=2045/4045/6045` | ✅ |
| **掉电注入 20 轮** | `20 通过 0 失败，出现半截头 0` | ✅ |
| CAN 触发升级 | — | ⬜ 未开始 |

---

### 1.4 相关文件与文档

| 资源 | 说明 |
|:--|:--|
| `stm32f407-bootloader/app/link.ld` | `AT_SLOT_BASE` 可配置基址 |
| `stm32f407-bootloader/app/Makefile` | `SLOT=A\|B` / 版本注入 |
| `stm32f407-bootloader/app/main.c` | VTOR 自检跟随宏、版本打印 |
| `stm32f407-bootloader/boot/main.c` | 刷写写头部、回滚计数、VTOR 无偏移 |
| `stm32f407-bootloader/tools/flash.py` | 12 字节帧头、`--version` |
| `stm32f407-bootloader/tools/apphdr.py` | 镜像生成（尾部头部） |
| `docs/stm32f407.html` | 外设 + Bootloader 架构图（20 个 tab） |
| `docs/stm32f407-bootloader.md` | Bootloader 知识点与原理 |

---


---

## 二、掉电注入实验：7 个 bug 与 20/20 验收

### 2.1 要验证什么

A/B 的设计承诺是：

- 刷写永远写非活动槽，正在跑的固件不动
- 头部最后写，CRC 不过就 REJECT
- 4 秒 IWDG 兜底

理论上任何时刻断电都安全。**但"理论上"不算验收。**

### 2.2 为什么用调试器复位当"断电"

`st-flash reset` 走 SWD 发 SYSRESETREQ，**不会打断正在进行的那次
Flash 擦/写**，只会停在"这次做完、下一句还没执行"。对 A/B 来说
这就是最坏的那一刹那，而且完全可复现。

真去拔 VDD 反而不合适：擦写中掉 VDD 会让 Flash 内容不确定，
可能把 Bootloader 自己也搞坏，那测的就不是 A/B 了。

### 2.3 三类断电点

| 模式 | 断电时机 |
|:--|:--|
| `param` | 擦完目标槽、刚回 `ACK_READY`，一个数据字节都没发 |
| `data` | 传完 N 个 256B 块（默认 4 块 = 1KB） |
| `prmzone` | **参数区扇区已擦空、较新那份还没写回**（`param.c` 里写明的唯一不可恢复窗口） |

`prmzone` 的实现：用 `--bad-crc` 让刷写先失败回到常驻循环，
再发 `'p'` 触发 `param_save()`，Boot 在钩子里打 `0x18` 标记并等 PA0，
标记一到就复位。

### 2.4 实验代码的隔离

实验会往 Bootloader 主流程里插"等待窗口""提前握手"这类行为，
它们对正常固件是有害的：上电多等 1.5 秒、窗口内收到 A5 5A
就绕过全部有效性检查。

所以全部隔离在 `boot/powerloss.c`，用编译开关控制：

```bash
make              # 正常固件，19700 B，一行实验代码都不进
make POWERLOSS=1  # 实验固件，20612 B
```

三处实验行为：

| 函数 | 位置 | 作用 |
|:--|:--|:--|
| `powerloss_early_handshake()` | 主循环开头 | 等 1.5 秒收 A5 5A，收到回 `ACK_HDR` |
| `powerloss_stay_window()` | 跳 APP 前 | 停 2 秒等刷写命令 |
| `powerloss_spin()` | 参数区擦完后 | 等 PA0 或超时 5 秒 |

### 2.5 最终结果

```
掉电注入 20 轮（mixed）：20 通过，0 失败（305 s）
断电后: 两槽都好 0 / 只有一槽好 20 / 出现半截头 0
```

分批数据：

| 模式 | 轮数 | 通过 | 断电损坏 | 耗时 |
|:--|:--:|:--:|:--:|:--:|
| `param` | 6 | **6** | 0 | 91 s |
| `mixed` | 20 | **20** | 0 | 305 s |

**"出现半截头 0" 是这里最关键的数字**：20 次在任意时刻断电，没有一次
留下「头部写了一半」的固件。`app_valid()` 的四道闸全程有效。

断电后的参数区表现也符合设计：

| 观察项 | 表现 | 说明 |
|:--|:--|:--|
| 目标槽 | 始终空白 | 断电点来得太早，数据还没开始发 |
| 活动槽 | 始终 `OK(v2)` | **从未损坏** |
| `app_ok` | 始终 0 | 断电点在"清 app_ok、等 APP 确认"之间 |
| `boot_try` | 1→2→3 循环 | 每次断电都算一次未确认启动 |
| `rollback_count` | 每 3 轮 +1 | `boot_try` 到阈值后正确触发回滚 |

`rollback_count` 的增长是**正确的**：断电注入每轮都在 APP 确认之前把电断了，
`boot_try` 累加到 3 就触发一次回滚。真机上 APP 会正常确认，不会走到这里。

### 2.6 状态

| 项 | 状态 |
|:--|:--|
| 实验代码隔离与编译开关 | ✅ |
| `powerloss.py` 基本流程 | ✅ |
| 握手稳定性 | ✅ 连续 4 次握手 + 擦除零失败 |
| 20 轮掉电注入 | ✅ **20/20，零损坏** |

---

### 2.7 掉电注入挖出的 7 个 bug

这一节是本书最值钱的部分。**为了让实验跑起来，一共挖出 7 个 bug，
其中 2 个是固件真 bug**（生产环境同样会触发），不是测试脚本的问题。

### 速查表

| # | 症状 | 根因 | 性质 |
|:--:|:--|:--|:--|
| 1 | 打完 `[FLASH] target slot A` 后紧跟第二次启动横幅 | 窗口消费了 A5 5A，下游不知道 | 胶水 bug |
| 2 | 刷写失败后直接跳进旧 APP | 失败返回后仍落到 `jump_to_app()` | **逻辑 bug** |
| 3 | 收到 `ACK_HDR` 后 12 字节帧头超时 | `ACK_HDR` 与 `rx_exact` 之间插了 printf | 时序 bug |
| 4 | 复位后参数区读到全 `0xFF` | **`param_save` 全程没喂狗** | **固件真 bug** |
| 5 | 主机等不到 `ACK_HDR`，反复复位 | 早期握手回了 `BEACON` 而非 `ACK_HDR` | 协议 bug |
| 6 | **唯一可启动的 B 槽被擦空** | 常驻循环用了过期的 `prm.active_slot` | **固件真 bug** |
| 7 | 板子卡死在 Bootloader 出不来 | 回滚失败但当前槽完好时仍判不可启动 | **逻辑 bug** |

---

### Bug 1：窗口吃掉了 A5 5A，下游不知道

**症状**

```
[FLASH] target slot A (0x08020000, max 131072 bytes)
=== STM32F407 Bootloader ===          ← 紧跟第二次启动横幅
```

刷写刚进去就重来一遍。

**根因**

`powerloss_stay_window()` 检测到 A5 5A 后把它**消费掉了**，返回 true。
调用方接着调 `flash_write_slot()` → `flash_app_from_uart()`，
后者以为主机还没发 A5 5A，回完 `ACK_HDR` 就等帧头；
而主机正在等 `ACK_HDR` 才肯发帧头。**双方互等**。

**修法**

给 `flash_app_from_uart()` 加参数 `already_have_start`：

```c
static bool flash_app_from_uart(uint32_t slot, bool already_have_start);
```

窗口路径传 `true`，正常路径传 `false`。关键认知：

> **`ACK_HDR` 照发不误。** 区别只在语义 —— 不是"我刚检测到 A5"，
> 而是"我准备好收帧头了"。主机只认这个字节。

---

### Bug 2：刷写失败后直接跳进旧 APP

**症状**

窗口里收到 A5 5A，刷写失败，但**不影响**：代码继续往下走
`jump_to_app()`，跳进那个本来就有效的旧 APP。实验者看到的现象是
"刷写没发生、APP 照常跑"。

**根因**

```c
if (powerloss_stay_window()) {
  flash_write_slot(slot);   // 失败时只是 return，不终止
}
jump_to_app(sp, pc, slot_base);   // ← 无条件执行
```

**修法**

```c
if (powerloss_stay_window()) {
  flash_write_slot(slot, true);   // 成功会自己跳走，不返回
  printf("\nFlash window failed, back to waiting loop\n");
  // 落到常驻循环等主机重试，不再 jump_to_app
} else {
  jump_to_app(sp, pc, slot_base);   // 只有"窗口没收到命令"才跳
}
```

**这条的教训是通用的**：`if (可能失败的调用) { ... }` 之后若无条件
执行"成功才该做的事"，失败路径就会被静默吞掉。

---

### Bug 3：ACK_HDR 后面不能打日志

**症状**

主机收到 `ACK_HDR`，立即发 12 字节帧头，但 boot 报
`ERR: timeout receiving header`。**一个字节都没收到。**

**根因**（这是本次最精妙的一个）

为了排查加了行诊断：

```c
uart_write_byte(UART1, ACK_HDR);
printf("  [dbg] ACK_HDR sent, waiting 12 bytes\n");   // ← 凶手
if (rx_exact(hdr, sizeof hdr) != 0) { ... }
```

时间账：

| 动作 | 线上时间 |
|:--|:--|
| 12 字节帧头 | 约 1.0 ms |
| 那行 printf（40 字节） | 约 3.5 ms |

主机在收到 `ACK_HDR` 后 **1 ms 内**就把 12 字节发完了，
而 boot 还在打那 3.5 ms 的日志。**USART 的 DR 只有 1 字节深，
剩下 11 个被硬件静默丢弃。**

**修法**

`ACK_HDR` 必须是 `rx_exact()` 之前的**最后一个动作**，中间不能插任何 printf。

```c
if (already_have_start) {
  printf("  (A5 5A already consumed upstream)\n");   // 必须在 ACK_HDR 之前
}
uart_write_byte(UART1, ACK_HDR);   // ← 之后立刻 rx_exact，不许打日志
if (rx_exact(hdr, sizeof hdr) != 0) { ... }
```

**为什么提示可以放在前面**：那时主机还在等 `ACK_HDR`，不会发数据，
打多少日志都安全。

> **通用原则**：在"回 ACK 然后立刻收数据"这种裸协议里，
> ACK 与接收之间的任何输出都是 bug —— 哪怕只是一行调试日志。

---

### Bug 4：`param_save` 全程没喂狗（固件真 bug）

**症状**

复位后读参数区，两槽都是 `0xFFFFFFFF`。boot 只能靠
「从两槽头部反推活动槽」的兜底重建，日志表现为：

```
Param: uninitialized (both slots invalid) - will init on first save
Active slot: recovered from headers (A=invalid B=valid) -> B
```

**根因**

`param.c` 里一次 `iwdg_feed()` 都没有。`param_save()` 的结构是：

```c
flash_unlock();
int err = flash_erase_sector(PARAM_SECTOR);   // 擦整个 64KB 扇区
if (err == 0) {
  if (have_backup) err = slot_write(newer, &backup);   // 写回旧的
  if (err == 0)  err = slot_write(older, p);           // 写新的
}
flash_lock();
```

单次擦除只几十毫秒，远小于 IWDG 的 4 秒。**问题在于它被调用得很频繁**：
上电流程里连着三次（记录 APP 信息、`boot_try` 递增、APP 侧 `app_ok` 确认），
中间还夹着全量 CRC 校验（读十几 KB）。累计起来就能撞上 IWDG。

后果不是"写失败"那么轻：**擦除和写回之间被复位，扇区已经是空的，
两份参数一起没了** —— 正是 `param.c` 文件头说的"唯一不可恢复窗口"。

**修法**

```c
iwdg_feed();
flash_unlock();
int err = flash_erase_sector(PARAM_SECTOR);
iwdg_feed();
if (err == 0) { /* 写回... */ }
flash_lock();
```

**验证**：连续三次「复位 → 立刻 halt」读参数区，全部读到
`41524d50 00000002`，不再出现全 `0xFF`。

> **教训**：`flash_erase_sector()` 内部 `cpsid i` 关中断，
> 擦除期间进不了中断，也就没法靠中断喂狗。**必须在擦之前喂满一次。**

---

### Bug 5：早期握手回了错误的字节

**症状**

主机 `enter_boot()` 等 4 秒 `ACK_HDR` 超时，然后**重新复位**。
那一次复位恰好打断已经开始的刷写流程。

**根因**

```c
if (b == 0xA5 && b2 == 0x5A) {
  uart_write_byte(UART1, POWERLOSS_BEACON);   // 0x16
  return true;
}
```

`POWERLOSS_BEACON` 是 `0x16`，而主机等的是 `ACK_HDR` = `0x17`。

**修法**

```c
#define POWERLOSS_ACK_HDR 0x17U   // 与 main.c 的 ACK_HDR 同值
...
uart_write_byte(UART1, POWERLOSS_ACK_HDR);
```

同时把窗口从 600 ms 拉到 1500 ms，并让主机**复位后持续重发**：

```python
reset_board()
deadline = time.time() + 4.0
while time.time() < deadline:
    line.write(b"\xa5\x5a")
    ok, _ = wait_byte(line, 0.15, ACK_HDR)
    if ok:
        break
```

**为什么必须持续重发**：`st-flash reset` 走 SWD 的 SYSRESETREQ，
会先把 MCU 拉住一小段再放它跑。这段时间里发的字节被静默丢弃。
原来「复位前发一次」的做法命中率很低，日志上表现为偶尔能进、偶尔不能。

---

### Bug 6：常驻循环擦掉了唯一可启动的槽（固件真 bug）

**症状**

```
写前: A=空白  B=OK(v2)
写后: A=空白  B=空白        ← B 被擦了
```

脚本以为在写 A，boot 却擦了 B。**两槽全空，只能 SWD 刷回。**

**根因**

启动流程里有一段「参数区过期兜底」，把 `slot` 从参数区记录的
A 槽修正为实际可跑的 B 槽。**但常驻循环没用这个修正结果**：

```c
// 启动时已经修正好 slot = B
...
for (;;) {
  if (!wait_flash_cmd(0)) continue;
  uint32_t cur_slot = 0;
  if (prc == 0 && prm.active_slot < APP_SLOT_COUNT)
    cur_slot = prm.active_slot;      // ← 又读回那个过期的 A！
  flash_write_slot(cur_slot, false); // → 写 A^1 = B，擦掉唯一能启动的固件
}
```

**修法**

```c
for (;;) {
  if (!wait_flash_cmd(0)) continue;
  flash_write_slot(slot, false);   // 用启动时修正过的 slot
}
```

同样的错误在 `powerloss_early_handshake()` 分支里也有一份：

```c
flash_write_slot(prc == 0 ? prm.active_slot : 0, true);   // ← 同样过期
```

也改成自己先做一遍活动槽定位。

> **这是本节最重要的教训**：
> **"当前活动槽"在 boot 里必须是一个只算一次、之后只读的变量。**
> 每处需要它的时候重新去读 `prm.active_slot`，就是在给"参数区过期"
> 这个坑留后门 —— 而参数区过期恰恰是掉电实验最容易制造的状态。

---

### Bug 7：回滚失败但当前固件完好时，板子卡死

**症状**

```
*** ROLLBACK TRIGGERED ***
Switching B -> A ...
Rollback: alternate slot A is not valid either.
[停在这里，出不来]
```

B 槽明明是好固件，却永远卡在 Bootloader。

**根因**

触发回滚的唯一证据是「APP 连续 N 次没来确认 `app_ok`」。
**可这个证据并不牢靠** —— 掉电注入实验每轮都在 APP 确认之前把电断掉，
`boot_try` 照样会累加到阈值。

原代码在这种情况下直接判 `ok = false`，哪怕当前槽的固件完全没问题。

**修法**

```c
if (ok) {
  // 当前槽的固件是好的，只是没拿到"确认"
  printf("          Current slot %c is still valid -> keep running it.\n", ...);
  prm.boot_try = 0;      // 清零，避免下次上电又立刻判定回滚
  prm.app_ok = 0;
  (void) param_save(&prm);
  // ok 保持为真，继续往下跳转
} else {
  // 当前槽的固件本身过不了校验 → 确实没救
  printf("          Both slots unusable -> staying in Bootloader.\n");
  ...
}
```

**注意 `boot_try` 必须清零**：如果保持原值，下次上电仍会 `>= 阈值`，
每次都重复这一轮回滚判定，等于永久卡死。

> **教训**：**回滚失败 ≠ 当前固件坏了。**
> "没确认"只是"没拿到证据"，不是"证据表明它坏了"。
> 在没有更好选择时，继续跑一个能通过 CRC 的固件，永远优于卡死。

---

#### 2.7.1 七条教训

按重要性排序：

1. **"当前活动槽"只能算一次。** 任何地方重新读 `prm.active_slot`，
   都是在给"参数区过期"留后门（Bug 6，直接擦掉唯一固件）。
2. **擦除前必须喂狗。** `flash_erase_sector` 关中断，中断喂不进；
   攒够几次调用就会撞 IWDG，后果是参数区整块丢失（Bug 4）。
3. **回滚失败 ≠ 固件坏了。** 当前槽能过 CRC 就继续跑，
   卡死在 Bootloader 是最坏的结果（Bug 7）。
4. **ACK 之后立刻收数据，中间不许打日志。** 1 字节 DR 耗不起
   3.5 ms 的 printf（Bug 3）。
5. **`if (可能失败) { }` 后面不要无条件做"成功才该做的事"**
   （Bug 2）。
6. **协议两端的字节值必须对齐。** `0x16` 和 `0x17` 只差一位，
   代价是反复复位打断流程（Bug 5）。
7. **判断"板子坏没坏"之前，先确认读取时机对。** 本次排查里
   有好几次是"MCU 正在 `param_save` 擦扇区时读了 Flash"，
   读到的中间态被误判成"槽损坏"。用 SWD halt 住再读才可靠。

#### 2.7.2 顺带发现：`reset_cause_str()` 位定义错位（未修）

日志里一直打印：

```
Reset cause: 0x05 ()
```

`0x05` 是 `RST_PIN(1) | RST_SFT(4)`，即"NRST 引脚 + 软件复位"，
正是 `st-flash reset` 的特征。但字符串是**空的**。

原因：`common/watchdog.h` 里位定义是

```c
RST_PIN = 1<<0, RST_POR = 1<<1, RST_SFT = 1<<2, RST_IWDG = 1<<3, ...
```

而 `reset_cause_str()` 里判断的是 `RST_IWDG`、`RST_WWDG`…… 没有一个
匹配 `0x05`，于是返回空串。

不影响功能（`0x05` 的数值是对的），但**调试时会误以为没有复位原因**。
修法是让 `reset_cause_str()` 按位逐个拼，而不是 `if-else` 只返回第一个匹配：

```c
static inline const char *reset_cause_str(uint32_t m) {
  static char buf[64];
  buf[0] = 0;
  if (m & RST_PIN)  strcat(buf, "NRST ");
  if (m & RST_POR)  strcat(buf, "POR ");
  if (m & RST_SFT)  strcat(buf, "SFT ");
  if (m & RST_IWDG) strcat(buf, "IWDG ");
  ...
  return buf[0] ? buf : "?";
}
```

（裸机环境没有 `strcat`，实际实现要手写拼接。）

---

# 三、串口刷写排障：一次"写不进去"的假象（2026-12-12）

> 做 A/B 掉电注入实验前的准备阶段，串口刷写连续失败。
> 一路查下来，**Flash 驱动从头到尾都是好的**，真正的问题是三个错误叠在一起。
> 这一节的价值集中在最后那条结论：`flash.py --slot` 的语义。

## 3.1 现象链：三个阶段、三种"失败"

| 阶段 | 现象 | 当时的判断 |
|:--|:--|:--|
| 1 | `st-flash write` 报 `flash loader run error` | 以为调试器坏了 |
| 2 | 串口刷写报 `✓ 刷写成功、CRC 校验通过`，复位后 APP 起不来 | 以为 `flash_program_word()` 有 bug |
| 3 | 读回 A 槽，向量表在、头部是 `0xFFFF` | 以为"只写了一半" |

三种判断全是错的。

## 3.2 阶段一：整片 Flash 被擦空

### 现象

```bash
$ st-flash --reset write firmware.bin 0x8000000
ERROR flash_loader.c: flash loader run error
ERROR stlink_flash_loader_run(0x8000000) failed! == -1
```

`erase` 能跑完、`read` 能读，只有 `write` 一直失败。

### 排查：先确认芯片还在

```bash
$ st-info --probe
Found 1 stlink programmers
 serial: 3f0040000900463241423836
  flash: 1048576 (pagesize: 16384)
   sram: 196608
 chipid: 0x0413
  descr: F4 device
```

### 排查：读 Flash 看里面还有什么

```python
分区逐段读，统计非 0xFF 字节
Bootloader: SP=0xFFFFFFFF PC=0xFFFFFFFF  前1KB全FF=True  非FF字节=0
slot A:  magic=0xFFFF  非FF字节 0
slot B:  magic=0xFFFF  非FF字节 0
参数区:  非FF字节 0
```

整片 1MB 全空。之前那次 `st-flash erase` 是**成功**执行的，把 Bootloader 一起擦了。

### 修复

```bash
$ st-flash --reset write boot/firmware.bin 0x8000000
size: 18800
INFO common.c: Flash written and verified! jolly good!     ← 通过了
```

> **`flash loader run error` 不一定是硬件问题。** 这颗芯片在"有旧内容 + 地址被擦过"的混合状态下会让 flash loader 卡住；整片擦干净后一次就写成。

## 3.3 阶段二：刷写"成功"但 APP 起不来

### 现象

```bash
$ python3 tools/flash.py app/firmware.bin --slot A --version 1
  传输完成，1.42 s，9.8 KB/s
✓ 刷写成功，CRC 校验通过
```

复位后：

```
APP header: magic=0xFFFF size=65535 version=4294967295 crc=0xFFFFFFFF
APP vector: SP=0xFFFFFFFF PC=0xFFFFFFFF
  REJECT: SP 0xFFFFFFFF not in [0x20000000, 0x20020000]
```

### 排查：直接读 A 槽

```python
raw = read_flash(0x08020000, 0x20000)
sp, pc = struct.unpack_from("<II", raw, 0)
mag, ver, crc, _ = struct.unpack_from("<IIII", raw, len(raw) - 16)
```

```
A槽 向量: SP=0x20020000 PC=0x080204C9    ← 向量表有效
A槽 头部: magic=0xFFFF size=65535 ...    ← 只有尾部 16 字节是空的
非FF字节 14055, 首末 0x0..0x3787
```

**修正判断**：不是整个没写进去。固件本体在、向量表正确，**只有尾部 16 字节头部是空的**。

### 排查：再刷一次，确认可复现

```bash
$ python3 tools/flash.py app/firmware.bin --slot A --version 1
✓ 刷写成功，CRC 校验通过
```

读回结果完全一样：`非FF字节 14055`，头部仍 `0xFFFF`。**可复现，范围缩到"写头部"那 4 次 `flash_program_word`。**

## 3.4 阶段三：加读回诊断，一次定位

### 改法

在 `flash_app_from_uart()` 写完头部之后，立刻读回并打印，同时导出 `FLASH->CR/SR/ACR`：

```c
const volatile uint32_t *rb = (const volatile uint32_t *) hdr_addr;
printf("  Readback @0x%08lX: 0x%08lX 0x%08lX 0x%08lX 0x%08lX\n", ...);
printf("  Expect  : 0x%08lX ...\n", ...);
printf("  FLASH CR=0x%08lX SR=0x%08lX ACR=0x%08lX\n", ...);
if (rb[0] != 期望值) {
    printf("  ERR: header did NOT stick (write reported OK)\n");
    uart_write_byte(UART1, ACK_NAK);
    return false;
}
```

### 关键输出

```
  Verifying by readback ...
  crc expect=0xBFCE912B actual=0xBFCE912B
  OK: flash success, CRC verified

  Writing header to 0x0807FFF0 ...           ← 注意地址！
  Header written (magic=0x5058 size=14216 ver=1 crc=0xBFCE912B)
  Readback @0x0807FFF0: 0x50583788 0x00000001 0xBFCE912B 0x00000000
  Expect  : 0x50583788 0x00000001 0xBFCE912B 0x00000000    ← 完全一致
  FLASH CR=0x80000238 SR=0x00000000 ACR=0x00000105         ← SR 无错误位

APP header: magic=0x5058 size=14216 version=1
APP vector: SP=0x20020000 PC=0x080204C9
  REJECT: PC 0x080204C9 outside [0x08040000, 0x08080000)   ← PC 在 A 槽
Flash succeeded but APP still invalid, staying in Bootloader
```

### 三条同时成立的事实

| # | 输出 | 说明 |
|:--|:--|:--|
| 1 | `Writing header to 0x0807FFF0` | 写的是 **B 槽**末尾 |
| 2 | `Readback == Expect` | Flash 真的写进去了，`flash_program_word` 正常 |
| 3 | `PC 0x080204C9 outside [0x08040000,...)` | 固件是**按 A 槽链接**的，被刷进了 B 槽 |

## 3.5 根因：三个错误叠出来的假象

| 层 | 真实行为 | 被误判成 |
|:--|:--|:--|
| Flash 层 | 写成功，`SR=0` 无 PGERR/WRPERR | "驱动坏了" |
| 槽位层 | Bootloader 永远写**非活动槽**（A/B 设计） | "应该写到 `--slot A` 指定的槽" |
| 链接层 | 固件按 `0x08020000` 链接 | "`--slot A` 表示往 A 槽写" |

**结论：`flash.py --slot` 的真实语义是"这份固件为哪个槽链接"，不是"写到哪个槽"。**

因为参数区当时是空的（`Param: uninitialized`），`active_slot` 回落到 0（A），于是非活动槽 = B，固件就被写进了 B 槽。而 B 槽固件必须用 `make SLOT=B` 链接。

## 3.6 正确用法与验证

### 按目标槽链接

```bash
$ cd app && make clean && make SLOT=B
-DVTOR_BASE=0x08040000UL -DAPP_VERSION_FW=2 -Wl,--defsym=AT_SLOT_BASE=0x08040000

$ xxd firmware.bin | head -1
00000000: 0000 0220 d904 0408 ...     ← PC=0x080404D9，B 槽
```

### 刷写

```bash
$ python3 tools/flash.py app/firmware.bin --version 2
  传输完成，1.39 s，9.8 KB/s
✓ 刷写成功，CRC 校验通过
```

### 刷完立刻跳进 APP

```
APP alive t=2045 key=1
APP alive t=4045 key=1
```

### 复位后从头启动

```
Param: seq=2 active=1 app_size=13880 app_crc=0xFA64BE25 ver=2
Param: rollback=0 boot_try=1 app_ok=1  (loaded from flash)
Active slot: B (0x08040000, max 262144)
APP header: magic=0x5058 size=13880 version=2 crc=0xFA64BE25
APP vector: SP=0x20020000 PC=0x080404D9
  Verifying CRC over 13880 bytes ...
  OK: magic/version/CRC all pass
Rollback: previous boot was CONFIRMED by APP, reset boot_try (was 1)
Jump to APP: SP=0x20020000 PC=0x080404D9

*** APP started ***
APP firmware version = 2
VTOR = 0x08040000 (expected 0x08040000)
This program linked at = 0x080401FD
VTOR relocation: OK
EXTI0 self-test: count 0 -> 1 (PASS interrupt used APP vector table)
app_ok: CONFIRMED (boot_try was 1, seq=5)
```

整条链路通过：刷写 → 写头部 → CRC → 切槽 → VTOR 重定位 → 中断路由 → APP 自确认 → 参数区持久化。

## 3.7 教训

### 一、诊断要打印"期望值 + 实际值 + 地址"

如果只打印 `Header written` 而不打印写到了**哪个地址**，这个 bug 会继续往 Flash 驱动方向查。
三行读回诊断把方向从"驱动坏了"直接拉回"槽位选错了"。

### 二、"写入成功"有两种含义

`flash_program_word()` 返回 0 只代表 **PGERR/WRPERR 没置位**，不代表内容符合预期。
真正的成功判定必须**读回比对**，而不是相信返回值。

### 三、报成功率最高的地方往往是语义差异，不是代码 bug

`✓ 刷写成功，CRC 校验通过` 是**真话**：数据确实完整写进了 Flash，CRC 也确实对得上。
错的只是"写进去的是给哪个槽的固件"这层语义。

> **当一段代码"每一步都对、结果却不对"时，先检查输入参数的语义，而不是怀疑实现。**

### 四、复制粘贴的刷写分支是坑的温床

`main.c` 里刷写逻辑原本**复制了两份**（跳转前一处、常驻循环一处），第 4、5 个坑就是这么来的。
本次抽成 `flash_write_slot(uint32_t cur_slot)`，两处入口共用一份实现。

## 3.8 顺带的工程调整

| 项 | 改动 |
|:--|:--|
| `boot/main.c` | 抽 `flash_write_slot()`，净减 55 行 |
| `boot/powerloss.c/h` | 掉电注入实验代码全部隔离，`make POWERLOSS=1` 才编译 |
| `boot/Makefile` | 加 `POWERLOSS=1` 开关 |

| 配置 | 镜像 |
|:--|:--:|
| `make`（默认，正常固件） | 18800 B |
| `make POWERLOSS=1`（实验） | 19436 B |

> 实验行为包括：主循环开头 600 ms 早期握手、跳 APP 前 2 秒等待窗口、参数区擦除后等 PA0。
> 这些对正常固件是有害的（上电多等 2.8 秒、窗口内收到 A5 5A 就绕过全部有效性检查），所以必须编译期隔离。

## 3.9 相关文件

| 资源 | 说明 |
|:--|:--|
| `stm32f407-bootloader/boot/main.c` | `flash_write_slot()`、写头部后的读回诊断 |
| `stm32f407-bootloader/boot/powerloss.c` | 掉电注入钩子（默认不编译） |
| `stm32f407-bootloader/boot/powerloss.h` | 实验接口与 `POWERLOSS_HOOK` 开关定义 |
| `stm32f407-bootloader/boot/Makefile` | `POWERLOSS=1` 编译开关 |
| `stm32f407-bootloader/tools/flash.py` | 串口刷写主机端，`--slot` 语义见 9.5 |
| `stm32f407-bootloader/tools/powerloss.py` | 掉电注入脚本（CH340 抖动问题未解决，见 9.10） |

## 3.10 遗留问题

| 项 | 状态 |
|:--|:--|
| `flash_app_from_uart()` 末尾的读回诊断 | 保留（每次刷写多 5 行输出，排查价值大于噪音） |
| `tools/powerloss.py` 握手稳定性 | ⬜ CH340 每次 `open()` 都会抖动 DTR，导致启动日志随机断在中间；尚未绕开 |
| 掉电注入实验本身 | ⬜ 未做 |

---

## 四、相关文件与文档

| 资源 | 说明 |
|:--|:--|
| `stm32f407-bootloader/boot/main.c` | 主流程、`flash_write_slot()`、`app_valid()` |
| `stm32f407-bootloader/boot/param.c` | 参数区双槽交替 + seq + CRC |
| `stm32f407-bootloader/boot/apphdr.h` | 头部布局、分区常量 |
| `stm32f407-bootloader/boot/powerloss.c` | 掉电注入钩子（默认不编译） |
| `stm32f407-bootloader/boot/Makefile` | `POWERLOSS=1` 编译开关 |
| `stm32f407-bootloader/app/link.ld` | `AT_SLOT_BASE` 可配置基址 |
| `stm32f407-bootloader/app/Makefile` | `SLOT=A\|B` / 版本注入 |
| `stm32f407-bootloader/tools/flash.py` | 串口刷写主机端 |
| `stm32f407-bootloader/tools/apphdr.py` | 镜像头部注入 |
| `stm32f407-bootloader/tools/powerloss.py` | 掉电注入脚本 |
| `docs/stm32f407-bootloader.html` | 架构图 / 流程图 / 演进 |
| `docs/stm32f407-bootloader.md` | 知识点与原理 |
| `docs/bootloader-comparison.md` | 三方开源 bootloader 对比与借鉴点 |

---

## 五、下一步

STAGE 3 的验收项已经全部完成（跳转 ✅ / A/B 回滚 ✅ / 掉电注入 20/20 ✅）。
下面按"收益 / 改动量"排序，前四项来自 `docs/bootloader-comparison.md`
对三个开源 bootloader 的交叉分析。

| 优先级 | 事项 | 原因 / 改动量 |
|:--:|:--|:--|
| 高 | `flash_program_word` 末尾加**读回比对** | 硬件状态位全对也可能没写进去。约 10 行 |
| 高 | `param_save` 改**追加写**，不擦整扇区 | 把「几十毫秒的不可恢复窗口」压到「写 44 字节」。约 40 行 |
| 中 | `active_slot` 判断改成**静态查表** | 三处兜底逻辑已难维护（见 2.7 的 Bug 6）。约 30 行 |
| 中 | 修 `reset_cause_str()` 位定义错位 | 调试时误以为没有复位原因（见 2.7.2）。约 15 行 |
| 中 | 擦/写之前先落盘「正在刷 B 槽」 | 断电实验的判定会更简单。约 25 行 |
| 中 | 头部加入 CRC（头部自带校验） | 当前头部坏了只能靠魔数兜底 |
| 中 | `size` 从 16 位扩到 24 位 | 当前上限 64KB |
| 低 | 签名校验（ECDSA） | 只验完整性不验来源；参考 MCUboot 的 TLV + KEYHASH 方案 |
| 低 | CAN 触发升级 | STAGE 4 |

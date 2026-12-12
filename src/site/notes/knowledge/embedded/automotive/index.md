---
{"dg-publish":true,"permalink":"/knowledge/embedded/automotive/index/","title":"汽车总线与诊断 导航","tags":["导航","索引","汽车","车载","CAN","CANFD","UDS","ISO-TP","刷写","Bootloader"],"dg-note-properties":{"title":"汽车总线与诊断 导航","tags":["导航","索引","汽车","车载","CAN","CANFD","UDS","ISO-TP","刷写","Bootloader"]}}
---


# 🚗 汽车总线与诊断 · 目录导航

> 车载开发的两条命脉：**怎么在总线上收发** + **怎么把新固件刷进 ECU**。
> 这两篇都与芯片无关 —— 换成任何 MCU，做法都不变。

返回 [[首页\|🏠 首页]]

---

## 文档索引

| # | 文档 | 讲什么 | 读完能做什么 |
|:--:|:--|:--|:--|
| 01 | [[knowledge/embedded/automotive/01-CAN总线与UDS诊断刷写\|CAN 总线与 UDS 诊断刷写]] | ControlCAN vs zlgcan 两代库、兼容卡怎么用、ISO-TP 分片、UDS 刷写全时序 | 用 USB-CAN 盒子收发报文，能写出完整的刷写脚本 |
| 02 | [[knowledge/embedded/automotive/02-STM32F103做CAN与UDS对端节点\|STM32F103 做 CAN 与 UDS 对端节点]] | 用裸机 bxCAN 把 F103 变成可编程 ECU，做 UDS 应答与故障注入 | 手上没有真实 ECU 时，自己造一个对端来测 |

---

## 🧭 两篇怎么配着看

```
01 讲「怎么发」——上位机侧，USB-CAN 盒子 + 刷写脚本
02 讲「怎么收」——ECU 侧，自己造一个会应答的节点

两侧都有，整条刷写链路才能验证透：
  发请求 → 收响应 → 多帧流控 → 擦除 → 下载 → 校验 → 跳转
```

> 只有 01 没有 02：你只能对着真实 ECU 测，出了问题分不清是上位机错还是 ECU 错。
> 只有 02 没有 01：你造了对端但发不出正确的请求。

---

## 覆盖的知识点

| 层 | 内容 | 在哪 |
|:--|:--|:--|
| 数据链路 | CAN 2.0 / CAN FD 帧格式、位时序、终端电阻 | 01 五 |
| 传输层 | ISO-TP（ISO 15765-2）：SF / FF / CF / FC 四种帧 | 01 九、02 |
| 应用层 | UDS（ISO 14229）：0x10 / 0x27 / 0x22 / 0x2E / 0x31 / 0x34 / 0x36 / 0x37 | 01 九 |
| 工具 | ZLG 两代库（ControlCAN / zlgcan）、兼容卡、python-can | 01 二~四 |
| 对端实现 | 裸机 bxCAN 驱动、UDS 服务层、ISO-TP、故障注入 | 02 |

---

## 与其他组的关系

| 想做的事 | 需要先看 |
|:--|:--|
| 在具体芯片上写 CAN 驱动 | 基础组 03（中断与临界区）；平台组对应文章 |
| 写 UDS Bootloader | 本组 01（协议）+ 平台组 03（Flash 擦写） |
| 做刷写测试台 | 本组 02（对端）+ 01（上位机） |

> ⚠️ **一个容易踩的坑**：CAN FD 的对端也必须支持 FD。
> 用经典 CAN 盒子测 FD 帧，只能看到错误帧，不是驱动写错。
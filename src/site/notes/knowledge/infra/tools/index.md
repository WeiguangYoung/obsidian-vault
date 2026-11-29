---
{"dg-publish":true,"permalink":"/knowledge/infra/tools/index/","title":"工具部署 导航","tags":["导航","索引","工具","部署","运维"],"dg-note-properties":{"title":"工具部署 导航","tags":["导航","索引","工具","部署","运维"]}}
---


# 🔧 工具部署 · 目录导航

> 自建服务的部署与运维记录：调度系统、内网穿透、对象存储挂载、开发环境、内容发布工具、网络代理。
> 每篇都是「能跑起来的完整步骤 + 踩过的坑」，按需查。

返回 [[首页\|🏠 首页]] ｜ 上级 [[knowledge/infra/ai/index\|🧠 基础设施]]

---

## 📊 目录

| # | 文档 | 讲什么 | 典型用途 |
|:-:|:--|:--|:--|
| 01 | [[knowledge/infra/tools/Airflow部署方案\|Airflow 部署方案]] | K8s 集群内 Airflow 部署、DAG 调度、定时任务托管 | 批量定时任务从脚本迁到调度平台 |
| 02 | [[knowledge/infra/tools/frp内网穿透部署实战\|frp 内网穿透部署实战]] | 服务端 + 客户端隧道，把无公网 IP 的内网机器暴露出去 | 远程访问家里/公司内网的板子和服务 |
| 03 | [[knowledge/infra/tools/腾讯云COS挂载实战\|腾讯云 COS 挂载实战]] | rclone + FUSE 把对象存储挂成本地目录 | 跨机共享文件、备份、大文件分发 |
| 04 | [[knowledge/infra/tools/SmartIDE部署和使用\|SmartIDE 部署和使用]] | 云端开发环境（容器化 IDE）搭建 | 换机器不重装环境 |
| 05 | [[knowledge/infra/tools/OpenClaw部署记录\|OpenClaw 部署记录]] | 独立实例部署：主机、服务、开机自启 | 常驻助手/自动化节点 |
| 06 | [[knowledge/infra/tools/FunClip部署和使用\|FunClip 部署和使用]] | 达摩院 FunASR 视频智能剪辑：语音识别 + 字幕 | 批量出字幕、按文本剪视频 |
| 07 | [[knowledge/infra/tools/DigitalGarden部署方案\|DigitalGarden 部署方案]] | Obsidian 笔记发布为数字花园（11ty + GitHub Pages） | 笔记公开成站 |
| 08 | [[knowledge/infra/tools/v2rayA部署和使用\|v2rayA 安装部署与使用]] | Linux 上的代理服务部署与运维要点 | 出网受限环境 |

---

## 🗂 按场景分组

### 服务与调度

```
Airflow          定时任务编排
frp              内网穿透（把内网服务暴露到公网）
COS 挂载         对象存储当本地盘用
```

### 开发环境

```
SmartIDE         云端 IDE
OpenClaw         常驻自动化助手
```

### 内容与媒体

```
FunClip          视频转录与智能剪辑
DigitalGarden    笔记发布成站
```

### 网络

```
v2rayA           代理服务
```

---

## 🔍 按症状找文档

| 症状 | 去哪查 |
|:--|:--|
| 定时任务要统一管理、看执行历史 | [[knowledge/infra/tools/Airflow部署方案\|01 Airflow]] |
| 家里的机器没有公网 IP，外面连不上 | [[knowledge/infra/tools/frp内网穿透部署实战\|02 frp]] |
| 多台机器要共享大文件、备份 | [[knowledge/infra/tools/腾讯云COS挂载实战\|03 COS 挂载]] |
| 挂载后读写慢 / 断连 | [[knowledge/infra/tools/腾讯云COS挂载实战\|03 COS 挂载]] |
| 换机器要重装整套开发环境 | [[knowledge/infra/tools/SmartIDE部署和使用\|04 SmartIDE]] |
| 服务重启后没自启 | [[knowledge/infra/tools/OpenClaw部署记录\|05 OpenClaw]] |
| 视频要转文字 / 批量出字幕 | [[knowledge/infra/tools/FunClip部署和使用\|06 FunClip]] |
| 笔记想公开成网站 | [[knowledge/infra/tools/DigitalGarden部署方案\|07 DigitalGarden]] |
| 访问外网受限 | [[knowledge/infra/tools/v2rayA部署和使用\|08 v2rayA]] |

---

## 部署类文档的共同套路

这几篇虽然工具不同，套路一致，先掌握这个再看具体文档会快很多：

```
① 确认前置（系统版本、内核、依赖、端口占用）
② 最小可跑（先让它起来，不追配置最优）
③ 持久化（数据目录、配置文件位置）
④ 开机自启（systemd unit / docker restart policy）
⑤ 验证（重启一次，确认真的自启了）
⑥ 排障入口（日志在哪、怎么重启、怎么回滚）
```

> 第 ⑤ 步最容易被跳过 —— 服务「现在在跑」不等于「重启后还会跑」。
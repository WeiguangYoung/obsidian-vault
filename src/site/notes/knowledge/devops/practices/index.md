---
{"dg-publish":true,"permalink":"/knowledge/devops/practices/index/","title":"实战演练 导航","tags":["导航","索引","实战演练"],"dg-note-properties":{"title":"实战演练 导航","tags":["导航","索引","实战演练"]}}
---


# 🛠️ 实战演练 · 目录导航

> 落地实战：Jenkins（部署/迁移/排障）→ CI 工程化（版本规范 + GitLab CI + ci-lib）→ k3s 集群 → 网关与告警 → 制品与 Harbor → 机器人 CI 门禁。
> 全部按「问题 → 根因 → 解决」组织，可直接照做复现。
>
> 编译构建相关（CMake / Bazel / 多架构交叉编译）已独立到 [[knowledge/devops/build/index\|🔨 编译构建]]；本目录重新按 01–07 连续编号。
> 原「AI Agent 辅助 CI 排障」已并入 [[knowledge/infra/ai/05-LLM辅助CICD实践\|05 LLM 辅助 CI/CD]] §3.3。

返回 [[首页\|🏠 首页]]

---

## 📊 目录概览

| 类别 | 文档 |
|:--|:--|
| **CI/CD 主线** | 01 Jenkins 部署迁移 · 02 Jenkins 排障 · 03 CI 工程化 |
| **编译构建** | 见 [[knowledge/devops/build/index\|🔨 编译构建]]：CMake · Bazel · 多架构交叉编译 |
| **集群运维** | 04 k3s 集群 · 05 网关与告警 |
| **制品与专项** | 06 制品管理与 Harbor |
| **机器人 CI** | **07 机器人 CI 门禁实战**（镜像 + 流水线 + 模型门禁） |

---

## 文档索引

| # | 文档 | 说明 |
|:--|:-----|:-----|
| 01 | [[knowledge/devops/practices/01-Jenkins部署与迁移实战\|01-Jenkins部署与迁移实战]] | Master + 三种 Agent 接入（Linux/Windows/K8s），附迁移 k3s 完整方案 |
| 02 | [[knowledge/devops/practices/02-Jenkins流水线实战\|02-Jenkins流水线实战]] | **排障案例库**：50+ 条按问题分类，DNS/语法/Agent/Shell/状态/配置六大类 |
| 03 | [[knowledge/devops/practices/03-CI工程化实战\|03-CI工程化实战]] | 版本发布规范（SemVer/GitFlow/门禁）+ GitLab CI 双平台对比 + ci-lib 共享库 |
| 04 | [[knowledge/devops/practices/04-k3s集群部署实战\|04-k3s集群部署实战]] | 三节点跨地域集群 + WireGuard 统一平面 + 监控栈 + 问题速查 19 条 |
| 05 | [[knowledge/devops/practices/05-网关与告警接入实战\|05-网关与告警接入实战]] | APISIX 网关迁移（含 RCE 事件）+ Alertmanager 告警出口 + 节点安全审计 |
| 06 | [[knowledge/devops/practices/06-制品管理与Harbor实战\|06-制品管理与Harbor实战]] | 制品管理全景（工具选型/命名规范/生命周期）+ Harbor 实战（RBAC/漏洞门禁/GC/CI 集成） |
| 07 | [[knowledge/devops/practices/07-机器人CI门禁实战\|机器人 CI 门禁实战]] | **镜像 + 流水线 + 模型门禁**：Docker 5 大坑、Jenkins 11 个坑、影响面计算、URDF/TF/SIL 门禁、模型性能 6 项 + 精度 3 项、失败路径实测 |

---

## 🔍 按症状找文档

| 症状 | 去哪查 |
|:--|:--|
| Jenkins 装不起来 / Agent 接不上 | 01 |
| `Could not resolve host` / 镜像拉不下来 | 02 §1 |
| `MissingPropertyException` / Groovy 语法错 | 02 §2 |
| `docker: not found` / agent 起不来 | 02 §3 |
| 构建 SUCCESS 但产物不对 / 门禁假绿 | 02 §4 · §5 |
| 配置改了不生效 / 重启后消失 | 02 §6 |
| 版本号乱 / Tag 没规范 | 03 第一部分 |
| Jenkins 与 GitLab CI 怎么选 | 03 第二部分 |
| 集群节点 NotReady / 网络不通 | 04 问题速查 |
| 家宽节点 `kubectl logs` 502 | 04 家宽节点接入 |
| 告警发不出去 / 企微收不到 | 05 第二部分 |
| CMake 交叉编译 / 链接脚本 / 闭源库 | [[knowledge/devops/build/01-CMake工程实战\|01 CMake]] · [[knowledge/devops/build/03-多架构交叉编译实战\|03 交叉编译]] |
| 构建慢 / 缓存不共享 / 想换 Bazel | [[knowledge/devops/build/02-Bazel构建改造实战\|02 Bazel]] |
| 镜像仓库怎么选 / Harbor 怎么配 | 06 第一部分 |
| 镜像扫描不生效 / 漏洞门禁拦不住 | 06 第二部分 |
| CI 失败日志看不懂 / 想做根因诊断 | [[knowledge/infra/ai/05-LLM辅助CICD实践\|05 LLM 辅助 CI/CD]] §3.3 |
| 构建 SUCCESS 但归档为空 / 产物混了别的芯片 | 06 · [[knowledge/devops/build/03-多架构交叉编译实战\|03 交叉编译]] |
| ARM 产物架构不对 / 目标板跑不起来 | [[knowledge/devops/build/03-多架构交叉编译实战\|03 交叉编译]] |
| ROS sysroot 缺包 / typesupport 找不到 | [[knowledge/devops/build/03-多架构交叉编译实战\|03 交叉编译]] §三 |
| 机器人 CI 门禁 / URDF / TF / SIL | 07 |
| checkout 报 `.git/index.lock: File exists` | 02 §3.13 |

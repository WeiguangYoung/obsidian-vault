---
{"dg-publish":true,"permalink":"/knowledge/devops/build/index/","title":"编译构建 · 目录导航","tags":["导航","索引","编译构建","CMake","Bazel","交叉编译","制品"],"dg-note-properties":{"title":"编译构建 · 目录导航","tags":["导航","索引","编译构建","CMake","Bazel","交叉编译","制品"]}}
---


# 🔨 编译构建 · 目录导航

> 编译构建专题：CMake 工程组织 → Bazel 改造 → x86 交叉编译到 ARM 部署。
>
> 这里是**构建工具链与制品**，不是 CI 流水线；流水线、Jenkins、门禁见 [[knowledge/devops/practices/index\|🛠️ 实战演练]]。

返回 [[首页\|🏠 首页]]

---

## 📊 目录概览

| # | 文档 | 说明 |
|:--:|:--|:--|
| 01 | [[knowledge/devops/build/01-CMake工程实战\|01-CMake工程实战]] | CMake 工程组织、可见性传播、三种交叉编译、链接期依赖、包导出 |
| 02 | [[knowledge/devops/build/02-Bazel构建改造实战\|02-Bazel构建改造实战]] | Bazel 改造全流程：MODULE/BUILD、Makefile 对照、远程缓存、toolchain |
| 03 | [[knowledge/devops/build/03-多架构交叉编译实战\|03-多架构交叉编译实战]] | x86 → ARM64：部署决策、arm64 sysroot 5 坑、QEMU/readelf 验证、CI 与目标板落机 |

---

## 🔍 按症状找文档

| 症状 | 去哪查 |
|:--|:--|
| CMake 目标可见性、链接脚本、闭源库 | [[knowledge/devops/build/01-CMake工程实战\|01-CMake工程实战]] |
| 构建慢 / 缓存不共享 / 想换 Bazel | [[knowledge/devops/build/02-Bazel构建改造实战\|02-Bazel构建改造实战]] |
| ARM 产物架构不对 / 目标板跑不起来 | [[knowledge/devops/build/03-多架构交叉编译实战\|03-多架构交叉编译实战]] |
| ROS sysroot 缺包 / typesupport 找不到 | [[knowledge/devops/build/03-多架构交叉编译实战\|03-多架构交叉编译实战]] §三 |

---

## 相关文档

- [[knowledge/devops/practices/index\|🛠️ 实战演练]] — CI、Jenkins、制品与门禁
- [[knowledge/embedded/basics/02-编译链接装载与库\|编译、链接、装载与库]] — 编译链接基础
- [[knowledge/embedded/robotics/08-真机迁移\|08 真机迁移]] — ARM 部署场景
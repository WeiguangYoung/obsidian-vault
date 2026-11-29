---
{"dg-publish":true,"permalink":"/knowledge/embedded/robotics/index/","title":"机器人实现 · 目录导航","tags":["导航","索引","机器人","ROS2","学习路线"],"dg-note-properties":{"title":"机器人实现 · 目录导航","tags":["导航","索引","机器人","ROS2","学习路线"]}}
---


# 🤖 机器人实现 · 目录导航

> 机器人方向的开发实践记录。主线是移动机器人：环境搭建 → 节点通信 → 仿真/SIL → 感知 → 定位导航 → 真机；03 是并行支线，07 是可选分支。
>
> CI 与门禁见 [[knowledge/devops/practices/07-机器人CI门禁实战\|🔧 机器人 CI 门禁实战]]；ARM 部署延伸见 [[knowledge/devops/build/03-多架构交叉编译实战\|📦 多架构交叉编译]]。
>
> 路线规划见 [[knowledge/embedded/robotics/00-机器人入门路线\|📋 机器人入门路线]] ｜ 行业背景见 [[knowledge/devops/industry/02-机器人行业专题\|🏭 机器人行业专题]]

返回 [[首页\|🏠 首页]]

---

## 🧭 主线与分支

```
主线（移动机器人）
01 环境 → 02 通信与建模 → 04 仿真 → 05 感知 → 06 导航 → 08 真机

并行支线
03 构建体系（不阻塞主线，可穿插）

可选分支
07 机械臂与操作（做抓取再进，不是 06→08 的必经阶段）
```

> 进入 01 前先看 [[knowledge/embedded/robotics/01-环境搭建#前置能力提示\|前置能力提示]]：Linux / Python / C++ / Git / 调试五条不达标，先补再装 ROS 2。

---

## 📊 目录概览

> **编号规则**：00 是总纲；01–08 是学习阶段，编号保持稳定。类型看第 2 列。

| 编号 | 类型 | 主题 | 文档 | 状态 |
|:--:|:--:|:--|:--|:--|
| **00** | 总纲 | 入门路线（知识地图） | [[knowledge/embedded/robotics/00-机器人入门路线\|00-机器人入门路线]] | ✅ |
| **01** | 主线 | 环境搭建（ROS 2 + GPU） | [[knowledge/embedded/robotics/01-环境搭建\|01-环境搭建]] | ✅ 完成 |
| **02** | 主线 | 节点通信与 TF2 | [[knowledge/embedded/robotics/02-节点通信与TF2\|02-节点通信与TF2]] | ✅ 完成 |
| **03** | 并行支线 | colcon 构建体系 | [[knowledge/embedded/robotics/03-colcon构建体系\|03-colcon构建体系]] | ✅ 完成 |
| **04** | 主线 | Gazebo 仿真与 SIL | [[knowledge/embedded/robotics/04-Gazebo仿真与SIL\|04-Gazebo仿真与SIL]] | ✅ 完成 |
| **05** | 主线 | 颜色检测与坐标变换 | [[knowledge/embedded/robotics/05-颜色检测与坐标变换\|05-颜色检测与坐标变换]] | 🟡 节选 |
| **06** | 主线 | 定位与导航 | [[knowledge/embedded/robotics/06-定位与导航\|06-定位与导航]] | ⬜ 骨架（待实测） |
| **07** | 可选分支 | 机械臂与操作 | [[knowledge/embedded/robotics/07-机械臂与操作\|07-机械臂与操作]] | ⬜ 骨架（待实测） |
| **08** | 主线 | 真机迁移 | [[knowledge/embedded/robotics/08-真机迁移\|08-真机迁移]] | ⬜ 骨架（待实测） |

> **03** 不阻塞主线，可以穿插；**07** 不是 06 与 08 之间的必经阶段。

---

## 文档索引

| 编号 | 文档 | 说明 |
|:--:|:-----|:-----|
| **00** | [[knowledge/embedded/robotics/00-机器人入门路线\|00-机器人入门路线]] | 路线总览 / 主线与分支 / 最短路径 / 阶段验收 / 执行进度表；具体步骤下放各阶段文档 |
| **01** | [[knowledge/embedded/robotics/01-环境搭建\|01-环境搭建]] | Humble + Gazebo Fortress 从零搭建；**国内源限速定位**、rosdep 三层换源、headless 仿真 + **附录：NVIDIA 驱动安装与传感器复活验证** |
| **02** | [[knowledge/embedded/robotics/02-节点通信与TF2\|02-节点通信与TF2]] | talker/listener 双向通信 + 参数化 + launch + 差速车 URDF + TF2 树验证 |
| **03** | [[knowledge/embedded/robotics/03-colcon构建体系\|03-colcon构建体系]] | **五个构建实验**：依赖 DAG、增量传播边界、`--packages-*` 语义、overlay、merge-install；含 CI 设计四原则 |
| **04** | [[knowledge/embedded/robotics/04-Gazebo仿真与SIL\|04-Gazebo仿真与SIL]] | **SIL 门禁完整实现**：Gazebo + 桥接 + 闭环控制 + JSON 断言 + 退出码；含 headless Sensors 卡死定位全过程 |
| **05** | [[knowledge/embedded/robotics/05-颜色检测与坐标变换\|05-颜色检测与坐标变换]] | **视觉链路最小集**：OpenCV 颜色检测实测、相机内参/畸变原理、像素→世界坐标（Y 误差 4mm，固定深度 + 平面假设） |
| **06** | [[knowledge/embedded/robotics/06-定位与导航\|06-定位与导航]] | **主线第 6 阶段**：导航分层、SLAM Toolbox、AMCL、Nav2、TF/时钟检查、验收与排障顺序（待实测） |
| **07** | [[knowledge/embedded/robotics/07-机械臂与操作\|07-机械臂与操作]] | **可选分支**：URDF/SRDF、MoveIt Setup Assistant、规划与碰撞避让、抓放递进、常见坑（待实测） |
| **08** | [[knowledge/embedded/robotics/08-真机迁移\|08-真机迁移]] | **主线终点**：ros2_control 架构、hardware_interface 生命周期、标定、安全边界、部署方式（待实测） |

---

## 🔍 按症状找文档

### 开发侧（本目录）

| 症状 | 去哪查 |
|:--|:--|
| ROS 2 装不上 / `packages.ros.org` 卡死 | [[knowledge/embedded/robotics/01-环境搭建\|01-环境搭建]] §4.1 |
| `rosdep update` 卡在 GitHub | [[knowledge/embedded/robotics/01-环境搭建\|01-环境搭建]] §2.4 |
| Gazebo 在 CI 里起不来 / 无显示器 | [[knowledge/embedded/robotics/01-环境搭建\|01-环境搭建]] §3.4 · §5.3 |
| colcon 构建报错（环境层） | [[knowledge/embedded/robotics/01-环境搭建\|01-环境搭建]] §3.3 |
| 命令行传 URDF 参数报错 | [[knowledge/embedded/robotics/02-节点通信与TF2\|02-节点通信与TF2]] §6.1 |
| launch 改完不生效 | [[knowledge/embedded/robotics/02-节点通信与TF2\|02-节点通信与TF2]] §6.3 |
| TF 树缺 `base_footprint` | [[knowledge/embedded/robotics/02-节点通信与TF2\|02-节点通信与TF2]] §5.1 |
| 参数改了不生效 / 多配置跑流水线 | [[knowledge/embedded/robotics/02-节点通信与TF2\|02-节点通信与TF2]] §3 |
| 改一个包结果重编一堆 / 只跑影响面 | [[knowledge/embedded/robotics/03-colcon构建体系\|03-colcon构建体系]] §3 · §4 |
| 明明编译了但运行还是旧代码 | [[knowledge/embedded/robotics/03-colcon构建体系\|03-colcon构建体系]] §5 |
| CMake 缓存污染 / 改了依赖没用 | [[knowledge/embedded/robotics/03-colcon构建体系\|03-colcon构建体系]] §7.1 |
| CI 里环境变量太长 / 镜像太大 | [[knowledge/embedded/robotics/03-colcon构建体系\|03-colcon构建体系]] §6 |
| Gazebo headless 卡死不响应 | [[knowledge/embedded/robotics/04-Gazebo仿真与SIL\|04-Gazebo仿真与SIL]] §6 |
| `ros_gz_bridge` 配了但没话题 | [[knowledge/embedded/robotics/04-Gazebo仿真与SIL\|04-Gazebo仿真与SIL]] §4 |
| `InvalidParameterTypeException` | [[knowledge/embedded/robotics/04-Gazebo仿真与SIL\|04-Gazebo仿真与SIL]] §7.1 |
| 新增入口点后 `StopIteration` | [[knowledge/embedded/robotics/04-Gazebo仿真与SIL\|04-Gazebo仿真与SIL]] §7.2 |
| 仿真跑不起来但进程还在 | [[knowledge/embedded/robotics/04-Gazebo仿真与SIL\|04-Gazebo仿真与SIL]] §6.2 |
| cv2 报 `_ARRAY_API not found` | [[knowledge/embedded/robotics/05-颜色检测与坐标变换\|05-颜色检测与坐标变换]] §4 坑1 |
| TF 树缺 `base_link` | [[knowledge/embedded/robotics/05-颜色检测与坐标变换\|05-颜色检测与坐标变换]] §4 坑2 |
| 导航原地打转 / 规划失败 | [[knowledge/embedded/robotics/06-定位与导航\|06-定位与导航]] §八 · §九 |
| AMCL 不收敛 / 激光与地图错位 | [[knowledge/embedded/robotics/06-定位与导航\|06-定位与导航]] §五 · §九 |
| MoveIt 规划失败 / IK 无解 | [[knowledge/embedded/robotics/07-机械臂与操作\|07-机械臂与操作]] §六 |
| 规划成功但抓空 / 夹爪不动 | [[knowledge/embedded/robotics/07-机械臂与操作\|07-机械臂与操作]] §六 |
| 真机控制器不激活 / 车不动 | [[knowledge/embedded/robotics/08-真机迁移\|08-真机迁移]] §九 |
| 真车走不直 / 转角度不对 | [[knowledge/embedded/robotics/08-真机迁移\|08-真机迁移]] §4.5 · §九 |
| arm64 包装不上 / sysroot 缺包 / typesupport 找不到 | [[knowledge/devops/build/03-多架构交叉编译实战\|多架构交叉编译]] §三 |
| 交叉编译链接找不到 libpython3.10.so | 同上 §三 |

### CI / 门禁侧（devops/practices/07）

| 症状 | 去哪查 |
|:--|:--|
| Docker 构建卡在 `exporting layers` | [[knowledge/devops/practices/07-机器人CI门禁实战\|07]] §2.1 坑1 |
| Dockerfile 卡在 `curl ros.key` | 同 §2.1 坑2 |
| `docker pull` 任何镜像都卡住 | 同 §2.1 坑3 |
| 容器里 colcon 找不到 ament_cmake | 同 §2.1 坑4 |
| 容器里 Gazebo 没有传感器话题 | 同 §2.1 坑5 |
| Jenkins agent `UnsupportedClassVersion` | 同 §10 坑1-2 |
| systemd 用户服务 216/GROUP | 同 §10 坑3 |
| Jenkins 里 `source: not found` | 同 §10 坑5 |
| Groovy 报 `No such property` | 同 §10 坑6 |
| `colcon test` 报 install layout merged | 同 §10 坑8 |
| CI 里报模型文件不存在 | 同 §10 坑9 |
| 门禁全绿但构建 FAILURE | 同 §10 坑10 |
| 单类指标误判 / 门禁假绿 | 同 §7.6 · §10 坑11 |
| 模型换了性能崩了没人发现 | 同 §7.1 |

---

## 🎯 已固化的关键认知

### 环境层（01）

1. **Gazebo 与 ROS distro 强绑定**：Ubuntu 22.04 → Humble → Fortress，混装必然出问题
2. **三个网络坑**：apt 源、rosdep sources、rosdistro index（最后一个硬编码在 Python 源码里，只能靠 `ROS_DISTRO_INDEX_URL`）
3. **CI 里只装 `ros-base`**，不装 `desktop`（GUI 依赖全是浪费）
4. **DDS 中间件必须显式固定** `RMW_IMPLEMENTATION`，本地单机看不出，装进容器就暴露

### 通信层（02）

1. **参数优先于硬编码**：所有可变项必须 `declare_parameter`，否则进 CI 改不动
2. **`base_footprint` 不能省**：它是 TF 树的根，缺了 SLAM/Nav2 全断
3. **launch 改完必须重 build**：CI 里这是「假绿」的典型来源
4. **`continuous` vs `revolute`**：车轮必须 continuous，用错 Gazebo 里会卡住

### 构建层（03）

1. **改接口 ≠ 改实现**：接口变更只触发下游重新链接（0.10s），实现变更才重编（2.74s）——**缓存要分两档设计**
2. **`--packages-above` 是影响面工具**，比 `select` 和 `up-to` 值钱，对应车载的"部件粒度增量"
3. **overlay 是开发期便利，部署期是风险**：CI 镜像只 source 一个工作区
4. **CI 用 `--merge-install`**：短 `AMENT_PREFIX_PATH` + 更少镜像层

### 仿真层（04）

1. **Gazebo 与 ROS 2 是两套通信系统**，`ros_gz_bridge` 是唯一桥梁，没它两边都是瞎子
2. **`/clock` 必须桥**：不桥则所有定时器用墙上时间，超时判断全乱
3. **headless ≠ 不需要渲染**：`ogre2` 在无 GPU 驱动时会静默阻塞。**但先查 `nvidia-smi`**——有显卡却没装驱动才是真因（见 01）；确实无 GPU 时才降级用 `ray`（CPU）替代 `gpu_ray`
4. **SIL 门禁必须三维断言**：是否到达 + 精度 + 耗时，只看"动没动"等于没测
5. **JSON + 退出码**才是门禁，纯文本日志只能算 demo

### 视觉层（05）

1. **像素→世界坐标必须走 TF2**：相机内参只能到相机系，再往下要靠 `tf2_ros` 查 `base_link`
2. **畸变校正在标定时就完成**：`camera_info` 里带 D 系数，直接套 `undistort` 比手算稳
3. **opencv 与 numpy 版本强绑定**：`_ARRAY_API not found` 一般是 numpy 2.x + 老 cv2

### 多架构附录（附A）

1. **交叉编译的难点在 sysroot，不在编译器**：装工具链 1 分钟，凑 sysroot 3 小时
2. **`Architecture: all` 包没有 `:arm64` 变体**：Debian 多架构的硬限制，必须用 `apt-get download` 绕过
3. **ROS 依赖链 93 个包**：不递归解析会一直缺东西
4. **ament 假设本机能 import ament_package**：sysroot 的 Python 包要加 `PYTHONPATH`
5. **`AMENT_PREFIX_PATH` 决定 typesupport 能否被找到**
6. **QEMU 能让 x86 跑 ARM 二进制**：验证产物正确性的最低成本方式

### CI / 门禁层（devops/practices/07）

1. **Docker 29 + buildkit 会假死**：长构建一律 `DOCKER_BUILDKIT=0`
2. **镜像加速器不代理认证**：`auth.docker.io` 不通就彻底拉不动，只能自建 registry
3. **ROS 密钥要从国内镜像拿**：USTC 可用，TUNA 的 `ros.asc` 是 404
4. **容器里 colcon 找不到 ament**：`--entrypoint` 覆盖导致没 source
5. **Ignition Transport 有分区隔离**：所有组件必须在同一容器内
6. **Dockerfile 是唯一可信源**：不存 tar 包，避免版本漂移；只在搬机器时临时导出
7. **模型门禁的判据必须是相对基线**：绝对数值跨机器不可比
8. **P95 比 mean 更重要**：机器人怕的是偶发卡顿，不是平均慢
9. **签名检查是最后防线**：「更快更小」不代表「是同一个模型」
10. **门禁必须测失败路径**：不测阻断的阻断器等于没有

---

## 💡 机器人 CI 门禁的独有点

普通 CI 只查「编译过没过」，机器人 CI 还能查这些 —— **这是车载 CI 经验平移过来的最大价值**。
实施细节见 [[knowledge/devops/practices/07-机器人CI门禁实战\|机器人 CI 门禁实战]]。

| 门禁项 | 查什么 | 为什么重要 |
|:--|:--|:--|
| **URDF 合法性** | `check_urdf` | 能编译但模型加载失败 |
| **TF 树完整性** | `base_footprint` 是否存在、链路是否连通 | 能编译但 SLAM/Nav2 全断 |
| **参数可配置性** | 硬编码扫描 | 同一流水线跑不了多配置 |
| **launch 产物新鲜度** | 构建 hash 校验 | 假绿：跑了旧版本 |
| **接口变更影响面** | `--packages-above` 求闭包 | 只跑全量太慢，只跑自己漏测 |
| **包名冲突检测** | merge-install 下重名扫描 | 同名可执行文件静默覆盖 |
| **SIL 闭环回归** | 仿真 + 断言 + JSON | 机器人独有的「集成测试」 |
| **仿真环境能力探测** | GPU/EGL 可用性预检 | 防止 CI 卡死整晚 |
| **传感器话题存活检查** | `/scan` `/camera` 频率探测 | 传感器静默失效最难发现 |
| **世界就绪轮询** | 不用固定 sleep | 慢机器上固定等待必失败 |
| **镜像可复现性** | 镜像 digest 固定 | 避免「昨天能跑今天不行」 |
| **多架构产物检查** | `readelf -h` 验证 Machine | 防止误发 x86 制品给 ARM 板 |
| **sysroot 完整性** | 依赖闭包校验 | 缺包时编译失败而非运行时崩 |
| **模型性能回归** | 延迟/P95/吞吐 vs baseline | 代码没改也可能变差 |
| **模型接口签名** | 输入输出 shape 校验 | 换了模型下游会崩 |
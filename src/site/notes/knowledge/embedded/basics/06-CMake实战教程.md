---
{"dg-publish":true,"permalink":"/knowledge/embedded/basics/06-CMake实战教程/","title":"CMake 实战教程（嵌入式视角）","tags":["CMake","构建系统","嵌入式","交叉编译","静态分析","单元测试","依赖管理","教程"],"dg-note-properties":{"title":"CMake 实战教程（嵌入式视角）","date":"2026-11-29","tags":["CMake","构建系统","嵌入式","交叉编译","静态分析","单元测试","依赖管理","教程"]}}
---


# 🛠 CMake 实战教程（嵌入式视角）

> 原 `cmake-examples` 七章 3061 行，按**嵌入式岗位日常**压缩到核心可用的部分。
> 删掉的是「用时再查」型内容（CPack 变量清单、Conan 全流程、Boost 测试框架细节），
> 留下的是每天都要碰的：**target 模型、作用域、多目录组织、交叉编译、CI 门禁、主机侧单测**。

返回 [[knowledge/embedded/basics/index\|🧱 基础与工具链导航]]

> 交叉编译细节、ROS 2 / colcon 见 [[knowledge/embedded/robotics/06-多架构交叉编译\|多架构交叉编译]] 与 [[knowledge/embedded/robotics/03-colcon构建体系\|colcon 构建体系]]，本篇不重复。

---

## 📑 目录

- [一、现代 CMake 的核心：target 模型](#一现代-cmake-的核心target-模型)
- [二、作用域与传递性（最容易错的地方）](#二作用域与传递性最容易错的地方)
- [三、多目录工程组织](#三多目录工程组织)
- [四、交叉编译：嵌入式工程的标准姿势](#四交叉编译嵌入式工程的标准姿势)
- [五、代码生成：configure_file](#五代码生成configure_file)
- [六、静态分析接入 CI](#六静态分析接入-ci)
- [七、单元测试：主机侧跑逻辑](#七单元测试主机侧跑逻辑)
- [八、产物处理：从 ELF 到 bin/hex](#八产物处理从-elf-到-binhex)
- [九、依赖管理：五条路线怎么选](#九依赖管理五条路线怎么选)
- [十、踩坑速查总表](#十踩坑速查总表)

---

## 一、现代 CMake 的核心：target 模型

### 1.1 最小骨架

```cmake
cmake_minimum_required(VERSION 3.20)
project(fw C CXX ASM)

add_executable(fw
    src/main.c
    src/board.c
)
```

| 命令 | 作用 |
|:--|:--|
| `cmake_minimum_required(VERSION 3.20)` | 声明最低版本。**新项目写 3.20 起步**，3.5 是 2017 年的语境 |
| `project(fw C CXX ASM)` | 声明工程名并启用语言。**嵌入式必须显式写 `C ASM`**，否则 `.s` 启动文件不参与编译 |
| `add_executable(<name> <src...>)` | 生成可执行目标 |

### 1.2 一切围绕 target

现代 CMake 里，可执行文件、库、自定义命令**都是 target**。后续所有配置都是「给某个 target 加属性」：

```cmake
target_include_directories(fw PRIVATE include)
target_compile_definitions(fw PRIVATE USE_HAL_DRIVER)
target_compile_options(fw PRIVATE -Wall -Wextra -Werror)
target_link_libraries(fw PRIVATE m)
```

**守则：不要用 `include_directories()` / `link_directories()` / `add_definitions()`。**

这三个是全局命令，会污染所有子目录里所有 target，而且无法传递依赖。是「上古 CMake」的标志。

### 1.3 库的四种形态

```cmake
add_library(x STATIC   a.c b.c)   # 静态库 .a —— 嵌入式最常见
add_library(x SHARED   a.c b.c)   # 动态库 .so —— 车载 Linux 侧
add_library(x INTERFACE)          # 纯头文件库，不编译任何东西
add_library(x OBJECT   a.c b.c)   # 只编成 .o 集合，可被多个 target 复用
add_library(ns::x ALIAS x)        # 别名，只读，不能用于 install()
```

| | `STATIC` | `SHARED` | `INTERFACE` | `OBJECT` |
|:--|:--|:--|:--|:--|
| 产物 | `.a` | `.so` | 无 | `.o` 集合 |
| 编译 | ✅ | ✅ | ❌ | ✅ |
| 典型用途 | 固件内部拆模块 | 车载 Linux 应用 | header-only 配置库 | 多 target 共享同一批源文件 |
| 运行时依赖 | 无 | 需 `.so` 在路径中 | 无 | 无 |

> **嵌入式默认用 `STATIC`**：体积可控、无运行时加载、链接结果确定。`OBJECT` 适合「同一批驱动同时给 bootloader 和 app 用」，避免重复编译。

### 1.4 `find_package` 与 IMPORTED target

```cmake
find_package(ZLIB 1.2 REQUIRED)
target_link_libraries(fw PRIVATE ZLIB::ZLIB)
```

`find_package` 找到后导出两种东西：

- **老式变量**：`ZLIB_FOUND`、`ZLIB_INCLUDE_DIRS`、`ZLIB_LIBRARIES`
- **IMPORTED target**：`ZLIB::ZLIB` ← **用这个**

IMPORTED target 自带头文件路径 + 库路径 + 依赖链，一站式带全。用 `${ZLIB_LIBRARIES}` 还得自己补 `include_directories`，容易漏。

```cmake
# IMPORTED target 的内部长这样（Config 文件里写的）
add_library(ZLIB::ZLIB SHARED IMPORTED)
set_target_properties(ZLIB::ZLIB PROPERTIES
    IMPORTED_LOCATION "/usr/lib/x86_64-linux-gnu/libz.so"
    INTERFACE_INCLUDE_DIRECTORIES "/usr/include"
)
```

**双冒号前缀（`Boost::`、`Qt5::`、`Threads::`）是约定**：标识「这是外部或别名 target，不是本工程普通 target」。

### 1.5 构建类型

| 类型 | 标志 | 用途 |
|:--|:--|:--|
| `Debug` | `-g` | 单步调试 |
| `Release` | `-O3 -DNDEBUG` | 发布 |
| `MinSizeRel` | `-Os -DNDEBUG` | **嵌入式的常用档**，优先体积 |
| `RelWithDebInfo` | `-O2 -g -DNDEBUG` | 发布 + 可调试，线上排障 |

```bash
cmake .. -DCMAKE_BUILD_TYPE=MinSizeRel
```

给项目设默认值（推荐写进顶层）：

```cmake
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE RelWithDebInfo CACHE STRING "Build type" FORCE)
  set_property(CACHE CMAKE_BUILD_TYPE PROPERTY STRINGS
    "Debug" "Release" "MinSizeRel" "RelWithDebInfo")
endif()
```

> ⚠️ **不设构建类型时 CMake 不加任何优化标志**，体积和性能都会差一个量级。这是「为什么我的固件这么大」的头号原因。
>
> ⚠️ 多配置生成器（Ninja Multi-Config / VS）下 `CMAKE_BUILD_TYPE` 无效，改用 `cmake --build . --config Release`。

### 1.6 生不生成器：为什么推荐 Ninja

```bash
cmake .. -G Ninja && ninja
```

| 生成器 | 产物 | 特点 |
|:--|:--|:--|
| `Unix Makefiles`（默认） | `Makefile` | 通用，递归解析慢 |
| `Ninja` | `build.ninja` | 依赖 DAG 极简，大工程快 20~50% |
| `Ninja Multi-Config` | `build-*.ninja` | 一目录多配置 |

嵌入式工程文件数上千后 Ninja 的优势明显。用 `CMakePresets.json` 固化，不要手敲：

```json
{
  "version": 3,
  "configurePresets": [{
    "name": "fw",
    "generator": "Ninja",
    "binaryDir": "${sourceDir}/build",
    "cacheVariables": {
      "CMAKE_BUILD_TYPE": "MinSizeRel",
      "CMAKE_TOOLCHAIN_FILE": "${sourceDir}/cmake/arm-none-eabi.cmake"
    }
  }]
}
```

```bash
cmake --preset fw && cmake --build --preset fw
```

### 1.7 C/C++ 标准

```cmake
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)      # 关掉 GNU 扩展，可移植
```

`EXTENSIONS OFF` 对嵌入式有实际意义：`gnu11` 和 `c11` 在 `asm`、内联汇编、`__attribute__` 的宽容度不同，锁死标准能提前暴露可移植性问题。

---

## 二、作用域与传递性（最容易错的地方）

### 2.1 三关键字

| 关键字 | 自己编译需要 | 传给依赖我的 target |
|:--|:--:|:--:|
| `PRIVATE` | ✅ | ❌ |
| `PUBLIC` | ✅ | ✅ |
| `INTERFACE` | ❌ | ✅ |

### 2.2 为什么 `PUBLIC` 不能随便改成 `PRIVATE`

典型场景：库的头文件需要被使用者也包含。

```cmake
# 库
add_library(sensor STATIC src/sensor.c)
target_include_directories(sensor PUBLIC include)   # ← 必须 PUBLIC

# 应用
add_executable(app src/main.c)
target_link_libraries(app PRIVATE sensor)
```

`sensor.h` 暴露给使用者，所以 `include/` 必须 `PUBLIC` 传出去。写成 `PRIVATE` 时，`app` 编译 `#include "sensor.h"` 会直接报 `No such file or directory`。

```
sensor ── PUBLIC include/ ──▶ app 自动获得 -Iinclude/
```

**判断口诀**：头文件被 `#include` 到库的 public 头里 → `PUBLIC`；只在 `.c` 内部用 → `PRIVATE`。

### 2.3 `INTERFACE` 用在哪

纯头文件库、或者「只传配置不编译」的库：

```cmake
add_library(board_cfg INTERFACE)
target_include_directories(board_cfg INTERFACE include)
target_compile_definitions(board_cfg INTERFACE
    HSE_VALUE=8000000
    USE_HAL_DRIVER
)
```

这样的好处：一个代码库里放多块板的配置，切换板子只换链接哪个 `INTERFACE` 库，宏定义自动生效。

> **实战价值**：本项目踩过 `HSE_VALUE` 被框架默认 25MHz 覆盖的坑，根治办法就是用 `INTERFACE` 库把 `-D HSE_VALUE=8000000` 显式绑到 target 上，而不是改 `hal_conf.h`。

### 2.4 `target_link_libraries` 的作用域

- 给库链接依赖 → 想传给使用者就用 `PUBLIC`
- 给可执行文件链接 → 一律 `PRIVATE`（没人会链接可执行文件）

> ⚠️ 不写作用域时，老策略 `CMP0022` 按 `PUBLIC` 处理，会造成依赖意外泄漏。**新代码必须显式写**。

---

## 三、多目录工程组织

### 3.1 标准结构

```
project/
├── CMakeLists.txt              顶层：只做组织和全局策略
├── cmake/
│   └── arm-none-eabi.cmake     工具链文件
├── drivers/
│   ├── CMakeLists.txt          一个库
│   ├── include/
│   └── src/
├── app/
│   ├── CMakeLists.txt          可执行文件
│   └── src/main.c
└── tests/
    └── CMakeLists.txt          主机侧单测
```

顶层只做两件事：**声明工程 + 挂子目录**。

```cmake
cmake_minimum_required(VERSION 3.20)
project(fw C CXX ASM)

add_subdirectory(drivers)
add_subdirectory(app)

if(CMAKE_BUILD_TYPE STREQUAL "Debug")
    enable_testing()
    add_subdirectory(tests)
endif()
```

### 3.2 子目录写法

```cmake
# drivers/CMakeLists.txt
add_library(drivers STATIC
    src/uart.c
    src/spi.c
)
add_library(fw::drivers ALIAS drivers)

target_include_directories(drivers PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_link_libraries(drivers PUBLIC hal)      # 依赖也传出去
```

**两个技巧**：

1. **`${PROJECT_NAME}` 代替硬编码名字** —— 改名只改 `project()` 一行
2. **`ALIAS` 加命名空间前缀** —— `fw::drivers`，和外部包风格统一，日后换实现不用改调用方

> ⚠️ `PROJECT_NAME` 在子目录里被 `project()` 覆盖后指向子工程名。想跨层引用顶层用 `CMAKE_PROJECT_NAME`。

### 3.3 `add_subdirectory` 的顺序

**被依赖的目录必须写在依赖者之前。**

```cmake
add_subdirectory(drivers)   # 先
add_subdirectory(app)       # 后，app 要用 fw::drivers
```

写反了会报 `Target "fw::drivers" not found`。

### 3.4 什么时候不用 `add_subdirectory`

| 方式 | 用途 |
|:--|:--|
| `add_subdirectory(dir)` | 子目录子工程，target 共享，最常用 |
| `include(xxx.cmake)` | 引入脚本片段，不创建作用域 |
| `add_library(x IMPORTED)` | 引用外部预编译库，不参与构建 |

### 3.5 多 target 共享源文件：`OBJECT` 库

bootloader 和 app 都要用同一批驱动时：

```cmake
add_library(common_objs OBJECT
    drivers/uart.c
    drivers/crc.c
)

add_executable(boot boot/main.c)
target_link_libraries(boot PRIVATE common_objs)

add_executable(app app/main.c)
target_link_libraries(app PRIVATE common_objs)
```

只编译一次，两份 .o 被分别链接。比让两个 target 各自编译一遍省时间，也避免编译选项不一致导致的诡异问题。

---

## 四、交叉编译：嵌入式工程的标准姿势

### 4.1 工具链文件

CMake 交叉编译的唯一正确入口是 `CMAKE_TOOLCHAIN_FILE`。**必须在首次配置时指定**，因为它会被写进 `CMakeCache.txt`；改了就删 `build/` 重来。

`cmake/arm-none-eabi.cmake`：

```cmake
set(CMAKE_SYSTEM_NAME      Generic)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER   arm-none-eabi-gcc)
set(CMAKE_CXX_COMPILER arm-none-eabi-g++)
set(CMAKE_ASM_COMPILER arm-none-eabi-gcc)
set(CMAKE_OBJCOPY      arm-none-eabi-objcopy)
set(CMAKE_SIZE         arm-none-eabi-size)

# 关键：告诉 CMake 不要在目标文件系统里找库
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

```bash
cmake .. -DCMAKE_TOOLCHAIN_FILE=../cmake/arm-none-eabi.cmake
```

> `CMAKE_SYSTEM_NAME Generic` 是裸机的标志。CMake 由此知道「不是 Linux」，不会尝试链接 `libc` 的宿主版本、不会生成动态库。

### 4.2 裸机必需的编译/链接选项

```cmake
target_compile_options(fw PRIVATE
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
    -ffunction-sections
    -fdata-sections
    -Wall -Wextra -Werror
)

target_link_options(fw PRIVATE
    -mcpu=cortex-m4
    -mthumb
    -mfpu=fpv4-sp-d16
    -mfloat-abi=hard
    -T${CMAKE_SOURCE_DIR}/link.ld
    -Wl,--gc-sections
    -Wl,-Map=${CMAKE_BINARY_DIR}/fw.map
    -nostartfiles
    --specs=nano.specs
    --specs=nosys.specs
)
```

| 选项 | 作用 | 不加会怎样 |
|:--|:--|:--|
| `-ffunction-sections -fdata-sections` + `--gc-sections` | 无用代码段回收 | 固件体积可能翻倍 |
| `-T link.ld` | 指定链接脚本 | 用默认脚本，内存布局全错 |
| `-Wl,-Map=fw.map` | 生成 map 文件 | 出问题无法定位「段超了」 |
| `-nostartfiles` | 不用宿主 crt0 | 链接报 `_start` 未定义 |
| `--specs=nano.specs` | newlib-nano，小体积 printf | 体积暴涨几十 KB |
| `--specs=nosys.specs` | 提供 syscall 空桩 | 报 `_write` `_sbrk` 等未定义 |

> **`-Werror` 是必须的**：警告在嵌入式里经常就是真 bug（隐式声明导致的指针截断、未初始化变量）。CI 上加 `-Werror`，本地不加，两头兼顾。

### 4.3 一个完整的裸机 CMakeLists.txt

```cmake
cmake_minimum_required(VERSION 3.20)
project(fw C CXX ASM)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

add_executable(fw
    src/main.c
    src/startup_stm32f407xx.s
    src/syscalls.c
)

target_include_directories(fw PRIVATE include)
target_compile_definitions(fw PRIVATE
    STM32F407xx
    USE_HAL_DRIVER
    HSE_VALUE=8000000          # ← 显式覆盖，别指望 hal_conf.h
)

target_compile_options(fw PRIVATE
    -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard
    -ffunction-sections -fdata-sections
    -Wall -Wextra
)

target_link_options(fw PRIVATE
    -mcpu=cortex-m4 -mthumb -mfpu=fpv4-sp-d16 -mfloat-abi=hard
    -T${CMAKE_SOURCE_DIR}/link.ld
    -Wl,--gc-sections
    -Wl,-Map=${CMAKE_BINARY_DIR}/fw.map
    -nostartfiles
    --specs=nano.specs --specs=nosys.specs
)

# 产物转换（见第八章）
add_custom_command(TARGET fw POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:fw> ${CMAKE_BINARY_DIR}/fw.bin
    COMMAND ${CMAKE_OBJCOPY} -O ihex   $<TARGET_FILE:fw> ${CMAKE_BINARY_DIR}/fw.hex
    COMMAND ${CMAKE_SIZE} $<TARGET_FILE:fw>
)
```

### 4.4 什么时候不需要交叉编译

| 场景 | 编译方式 |
|:--|:--|
| 固件本体 | 交叉编译（本章） |
| **主机侧单元测试** | 宿主编译器，见第七章 |
| 车载 Linux 应用 | `aarch64-linux-gnu` 工具链 |
| 配置/烧录工具 | 宿主编译器 |

> 双编译（target + host）是嵌入式工程的标准形态：**同一份纯逻辑代码，两套工具链各编一次**。CMake 用一个工具链文件切换即可，不需要维护两套构建脚本。

---

## 五、代码生成：configure_file

### 5.1 用途

把 CMake 里算出来的值（版本号、路径、编译特性）注入到头文件或脚本里。

```
configure-files/
├── CMakeLists.txt
├── main.c
├── ver.h.in          ← 模板
└── path.h.in
```

```cmake
set(fw_VERSION_MAJOR 0)
set(fw_VERSION_MINOR 2)
set(fw_VERSION_PATCH 1)
set(fw_VERSION "${fw_VERSION_MAJOR}.${fw_VERSION_MINOR}.${fw_VERSION_PATCH}")

configure_file(ver.h.in  ${PROJECT_BINARY_DIR}/ver.h)
configure_file(path.h.in ${PROJECT_BINARY_DIR}/path.h @ONLY)

target_include_directories(fw PRIVATE ${PROJECT_BINARY_DIR})
```

### 5.2 两种模板语法

`ver.h.in` —— `${}` 语法（会被 CMake 解析）：

```c
const char* ver = "${fw_VERSION}";
```

`path.h.in` —— `@...@` 语法（`@ONLY` 才替换）：

```c
const char* path = "@CMAKE_SOURCE_DIR@";
```

| 写法 | 默认模式 | `@ONLY` 模式 |
|:--|:--:|:--:|
| `@VAR@` | ✅ | ✅ |
| `${VAR}` | ✅ | ❌ |

> **处理 `.c` / `.h` / `.sh` 模板时几乎必须加 `@ONLY`**。因为源码里的 `${...}` 可能是 shell 变量或 C 的字符串拼接，被 CMake 误替换会静默改坏代码。

### 5.3 条件宏生成

```c
#cmakedefine USE_DMA          →  #define USE_DMA   或   /* #undef USE_DMA */
#cmakedefine01 USE_DMA        →  #define USE_DMA 1 或   #define USE_DMA 0 */
```

比手写 `#ifdef` 干净，配置项集中在 CMake 里。

### 5.4 三条原则

1. **生成物一律放 `CMAKE_BINARY_DIR`**，绝不写回源码目录
2. **`target_include_directories` 要包含生成目录**，否则头文件找不到
3. **改模板要触发重新生成**：`configure_file` 本身会检测模板变化，但 `add_custom_command` 生成的产物必须把输入写进 `DEPENDS`

### 5.5 其他生成方式（简）

| 方式 | 用途 |
|:--|:--|
| `add_custom_command(OUTPUT ...)` | 任意工具生成文件，最通用 |
| `#include` 里嵌 `.cmake` | 生成 CMake 片段，少见 |
| protobuf / gRPC 插件 | 协议代码生成，车载通信常用但细节查文档即可 |

---

## 六、静态分析接入 CI

### 6.1 最省事的三种内置变量

```cmake
set(CMAKE_C_CLANG_TIDY    "clang-tidy")
set(CMAKE_C_CPPCHECK      "cppcheck;--enable=all;--error-exitcode=1")
set(CMAKE_C_INCLUDE_WHAT_YOU_USE "include-what-you-use")
```

设置后，**每次编译都会自动跑分析**，不需要额外命令。缺点是只能整体启用，无法按模块关。

### 6.2 编译数据库：一切分析的基础

```cmake
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
```

生成 `build/compile_commands.json`，记录了每个源文件的**完整编译命令行**（包括所有 `-I`、`-D`）。

clang-tidy、cppcheck、clangd（编辑器补全）全靠这份文件。**没有它，分析工具会报一堆找不到头文件。**

软链到源码根目录，IDE 直接能用：

```bash
ln -sf build/compile_commands.json compile_commands.json
```

> 多构建目录时（Debug / Release / 交叉编译），各自生成一份，用各自的路径。

### 6.3 自定义分析目标（可控版）

```cmake
find_program(CPPCHECK cppcheck)
if(CPPCHECK)
    add_custom_target(cppcheck
        COMMAND ${CPPCHECK}
            --project=${CMAKE_BINARY_DIR}/compile_commands.json
            --enable=warning,style,performance,portability
            --error-exitcode=1
            --suppress=missingIncludeSystem
        WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
        COMMENT "Running cppcheck"
    )
endif()
```

```bash
cmake --build build --target cppcheck
```

**关键参数**：

| 参数 | 作用 |
|:--|:--|
| `--project=compile_commands.json` | 用编译数据库，自动拿到所有 `-I` |
| `--error-exitcode=1` | **发现问题就返回非零**，CI 才会红 |
| `--suppress=missingIncludeSystem` | 不报系统头找不到 |

> 漏了 `--error-exitcode=1`，CI 永远是绿的，等于没接。

### 6.4 clang-format：格式门禁

```cmake
find_program(CLANG_FORMAT clang-format)
if(CLANG_FORMAT)
    file(GLOB_RECURSE ALL_SRC
        ${CMAKE_SOURCE_DIR}/src/*.c
        ${CMAKE_SOURCE_DIR}/src/*.h
    )
    add_custom_target(format-check
        COMMAND ${CLANG_FORMAT} --dry-run --Werror ${ALL_SRC}
        COMMENT "Checking format"
    )
    add_custom_target(format
        COMMAND ${CLANG_FORMAT} -i ${ALL_SRC}
        COMMENT "Formatting"
    )
endif()
```

`--dry-run --Werror` 是检查模式：有格式问题就失败，不改文件。CI 用这个，本地用 `-i` 直接改。

### 6.5 三层接入方式对比

| 层级 | 方式 | 优点 | 缺点 |
|:--|:--|:--|:--|
| 工具变量 | `CMAKE_C_CPPCHECK` | 一行生效 | 无法精细控制 |
| 自定义 target | `add_custom_target` | 可控、可按模块、可加参数 | 要写几十行 |
| 外部包装 | `scan-build make` | 不改工程 | 只在 CI 侧，本地看不到 |

### 6.6 嵌入式特有的分析重点

| 检查项 | 工具 | 为什么重要 |
|:--|:--|:--|
| 未初始化变量 | cppcheck / `-Wmaybe-uninitialized` | 栈在裸机里不复位，脏数据直接跑飞 |
| 隐式函数声明 | `-Werror=implicit-function-declaration` | 默认 `int` 返回会截断指针 |
| 数组越界 | cppcheck | 裸机没有 MMU，越界直接踩坏别的变量 |
| 中断里调阻塞函数 | 人工 review | 工具查不出，只能靠规范 |
| 栈深度 | `-fstack-usage` + 脚本 | 裸机栈溢出是静默崩溃 |

---

## 七、单元测试：主机侧跑逻辑

### 7.1 双编译架构

嵌入式单测的核心思路：**纯逻辑代码剥离硬件依赖，用宿主编译器编译测试**。

```
project/
├── src/
│   ├── crc.c          ← 纯逻辑，无硬件依赖
│   ├── uart.c         ← 有硬件依赖
│   └── main.c
└── tests/
    ├── CMakeLists.txt
    └── test_crc.c
```

```cmake
# tests/CMakeLists.txt —— 用宿主工具链
cmake_minimum_required(VERSION 3.20)
project(fw_tests C)

enable_testing()

add_executable(test_crc test_crc.c)
target_sources(test_crc PRIVATE ${CMAKE_SOURCE_DIR}/src/crc.c)
target_include_directories(test_crc PRIVATE ${CMAKE_SOURCE_DIR}/include)

add_test(NAME crc COMMAND test_crc)
```

宿主机构建（不带 `CMAKE_TOOLCHAIN_FILE`）：

```bash
cmake -S . -B build-host -DBUILD_TESTING=ON
cmake --build build-host
ctest --test-dir build-host --output-on-failure
```

### 7.2 CTest 三步

```cmake
enable_testing()                            # 1. 开启（顶层）
add_test(NAME crc COMMAND test_crc)         # 2. 注册
set_tests_properties(crc PROPERTIES
    TIMEOUT 5                               # 3. 设属性
    LABELS "unit"
)
```

| 命令 | 作用 |
|:--|:--|
| `enable_testing()` | 开启测试，必须写在顶层 CMakeLists |
| `add_test(NAME n COMMAND cmd)` | 注册一个用例 |
| `set_tests_properties(n PROPERTIES ...)` | 超时、标签、环境变量 |
| `ctest -R <regex>` | 按名字过滤 |
| `ctest -L <label>` | 按标签过滤 |
| `ctest --output-on-failure` | 失败时打印输出 |

### 7.3 测试框架怎么引入

| 方式 | 命令 | 适用 |
|:--|:--|:--|
| 系统安装 | `find_package(GTest REQUIRED)` | 开发机已有 |
| 源码内嵌（vendored） | 把 catch2 单头文件放进 `third_party/` | **嵌入式推荐**：离线、无外部依赖 |
| 配置阶段下载 | `FetchContent` | 有网络、要固定版本 |

`vendored` 方式最简单，且不依赖网络：

```cmake
add_library(catch2 INTERFACE)
target_include_directories(catch2 INTERFACE ${CMAKE_CURRENT_SOURCE_DIR}/third_party)

add_executable(test_crc test_crc.c)
target_link_libraries(test_crc PRIVATE catch2)
target_sources(test_crc PRIVATE ${CMAKE_SOURCE_DIR}/src/crc.c)
```

> **不要用 GoogleTest 的 `FetchContent` 在离线环境**：配置阶段就要联网，CI 一断网全挂。嵌入式 CI 常常是内网环境，vendored 更稳。

### 7.4 硬件依赖怎么处理

三种手段，按侵入性从低到高：

```
① 抽取纯逻辑     把算法从硬件代码里剥出来（最优）
② HAL 桩         提供空实现的 hal_xxx() 给测试链接
③ mock 框架      用弱符号 / 函数指针注入假实现
```

**① 是最该做的**：CRC、协议解析、状态机、滤波器，这些本来就不该依赖寄存器。

```c
/* 差：逻辑和硬件绑死，测不了 */
uint16_t read_temp(void) {
    uint16_t raw = ADC1->DR;
    return (raw * 3300 / 4096 - 500) / 10;
}

/* 好：纯函数，主机侧直接测 */
int16_t raw_to_temp(uint16_t raw) {
    return (raw * 3300 / 4096 - 500) / 10;
}
```

### 7.5 目标板上的集成测试

逻辑单测在主机跑，**外设和时序必须在板上验**。这块 CTest 帮不上，靠：

- 串口命令触发的自检
- 板上跑的 assert + 错误码上报
- 逻辑分析仪 / 示波器

---

## 八、产物处理：从 ELF 到 bin/hex

### 8.1 POST_BUILD 转换（嵌入式标配）

```cmake
add_custom_command(TARGET fw POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O binary $<TARGET_FILE:fw> ${CMAKE_BINARY_DIR}/fw.bin
    COMMAND ${CMAKE_OBJCOPY} -O ihex   $<TARGET_FILE:fw> ${CMAKE_BINARY_DIR}/fw.hex
    COMMAND ${CMAKE_SIZE} $<TARGET_FILE:fw>
    COMMENT "Generating bin/hex/size"
)
```

`$<TARGET_FILE:fw>` 是生成器表达式，展开成实际 ELF 路径，不用手写。

### 8.2 体积检查门禁

体积超标是嵌入式最常见的 CI 失败原因。加一条自动检查：

```cmake
# 生成体积明细
add_custom_command(TARGET fw POST_BUILD
    COMMAND ${CMAKE_SIZE} -A $<TARGET_FILE:fw> > ${CMAKE_BINARY_DIR}/fw.size
    COMMENT "Size breakdown -> fw.size"
)

# 体积门禁：超过 60 KB 就让构建失败
add_custom_target(size_check ALL
    COMMAND ${CMAKE_COMMAND}
            -DELF=$<TARGET_FILE:fw>
            -DLIMIT=61440
            -P ${CMAKE_SOURCE_DIR}/cmake/check_size.cmake
    DEPENDS fw
    COMMENT "Checking firmware size"
)
```

`cmake/check_size.cmake`：

```cmake
# 用 CMAKE_SIZE 输出解析 text 段，超限则 FATAL_ERROR
execute_process(
    COMMAND ${CMAKE_SIZE} -A ${ELF}
    OUTPUT_VARIABLE out
    RESULT_VARIABLE rc
)
if(NOT rc EQUAL 0)
    message(FATAL_ERROR "size 执行失败")
endif()

string(REGEX MATCH "\\.text[ \\t]+([0-9]+)" _ "${out}")
set(text ${CMAKE_MATCH_1})

math(EXPR text_kb "${text} / 1024")
if(text GREATER LIMIT)
    message(FATAL_ERROR "固件 text 段 ${text} 字节 (${text_kb} KB) 超过上限 ${LIMIT} 字节")
endif()
message(STATUS "text = ${text} 字节 (${text_kb} KB)，上限 ${LIMIT} 字节 — OK")
```

> 用 CMake 脚本解析比塞 `sh -c` 稳：不依赖 shell 转义、跨平台、`$$` 转义也不会出错。

### 8.3 是否需要 `install()` / CPack

| 产物 | 用什么 |
|:--|:--|
| 固件 `.bin` / `.hex` | `POST_BUILD`，**不用 install** |
| 给客户的 SDK（库 + 头文件） | `install()` + CPack 打 `.tar.gz` |
| 车载 Linux 应用 | `install()` + CPack 打 `.deb`，走 OTA |
| 主机侧配置/烧录工具 | `install()` |

> **「嵌入式不用 CPack」是误解**。固件本身不用，但配套的 SDK、配置工具、上位机工具都要打包分发。只是固件那条路径上确实用不到。

```cmake
# SDK 安装示例
install(TARGETS drivers
    ARCHIVE DESTINATION lib
    PUBLIC_HEADER DESTINATION include
)
```

> ⚠️ `install(DIRECTORY include/ ...)` 末尾斜杠不能少：少了会变成 `include/include/`。

---

## 九、依赖管理：五条路线怎么选

### 9.1 决策表

| 场景 | 推荐 | 理由 |
|:--|:--|:--|
| 系统已有的库（zlib / openssl） | **A 系统包管理器** | 一行 `find_package`，不折腾 |
| 小体积、要改源码的库 | **B vendoring**（git submodule） | 离线可用，版本可追 |
| 源码里带 CMakeLists 的第三方 | **B 或 D** | `add_subdirectory` 直接挂 |
| 只提供 Makefile / autotools | **C ExternalProject_Add** | 包一层编译 |
| 现代项目、要固定版本、能联网 | **D FetchContent** | CMake 原生，无外部工具 |
| 团队已有 Conan 基础设施 | **E Conan** | 二进制包，编译快 |

### 9.2 路线 A：系统包管理器

```cmake
find_package(ZLIB REQUIRED)
target_link_libraries(fw PRIVATE ZLIB::ZLIB)
```

前提：`apt install zlib1g-dev`。**代价是版本受发行版约束**，嵌入式 CI 里宿主机版本不一致会导致行为差异。

### 9.3 路线 B：源码内嵌（vendoring）

```bash
git submodule add https://github.com/xxx/lib.git third_party/lib
```

```cmake
add_subdirectory(third_party/lib)
target_link_libraries(fw PRIVATE lib::lib)
```

| 方式 | 特点 |
|:--|:--|
| `git submodule` | 只存指针，可追踪版本，克隆需 `--recursive` |
| `git subtree` | 代码真进仓库，克隆者无感，仓库变大 |

**嵌入式首选**：离线可构建、版本锁死、可打补丁。

### 9.4 路线 D：FetchContent（现代首选，但要联网）

```cmake
include(FetchContent)

FetchContent_Declare(fmt
    GIT_REPOSITORY https://github.com/fmtlib/fmt.git
    GIT_TAG        10.2.1
)
FetchContent_MakeAvailable(fmt)

target_link_libraries(fw PRIVATE fmt::fmt)
```

**离线构建的办法**：预先把依赖拉到本地，用 `FETCHCONTENT_SOURCE_DIR_<NAME>` 指过去：

```bash
cmake .. -DFETCHCONTENT_SOURCE_DIR_FMT=/opt/deps/fmt
```

> ⚠️ 默认行为是配置阶段联网。内网 CI 会卡住，必须配 `SOURCE_DIR` 或改 `FETCHCONTENT_FULLY_DISCONNECTED=ON`。

### 9.5 路线 E：Conan（团队级，本篇不展开）

Conan 2 的核心机制：生成 `toolchain.cmake` + `xxxConfig.cmake`，CMake 侧看不到 Conan 痕迹。

```bash
conan install . --output-folder=build --build=missing
cmake .. -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake
```

**岗位现实**：嵌入式团队用 Conan 的不多，多数还是 submodule + `find_package`。**除非公司已有基础设施，不必主动上**。

### 9.6 五条路线横向对比

| | A 系统包 | B vendoring | C ExternalProject | D FetchContent | E Conan |
|:--|:--|:--|:--|:--|:--|
| 离线可用 | ✅ | ✅ | ✅ | ❌需配置 | ✅ |
| 版本锁定 | ❌ | ✅ | ✅ | ✅ | ✅ |
| 可改源码 | ❌ | ✅ | ✅ | ⚠️ | ✅ |
| 配置复杂度 | 低 | 低 | 高 | 中 | 高 |
| 嵌入式适用度 | 中 | **高** | 中 | 中 | 低 |

---

## 十、踩坑速查总表

### 10.1 语法与作用域

| 现象 | 原因 | 解决 |
|:--|:--|:--|
| 找不到头文件 | 依赖用 `PRIVATE` 声明了 include | 改 `PUBLIC` / `INTERFACE` |
| 依赖意外泄漏 | `target_link_libraries` 没写作用域 | 显式写 `PRIVATE` |
| `Target "x::y" not found` | `add_subdirectory` 顺序反了 | 被依赖的写前面 |
| `PROJECT_NAME` 值不对 | 子目录 `project()` 覆盖了 | 跨层用 `CMAKE_PROJECT_NAME` |
| `ALIAS` 报错 | 别名只读 | 不能用于 `install()` / `add_custom_command` |

### 10.2 嵌入式特有

| 现象 | 原因 | 解决 |
|:--|:--|:--|
| `.s` 启动文件不编译 | `project()` 没写 `ASM` | `project(fw C CXX ASM)` |
| 固件体积巨大 | 没设 `CMAKE_BUILD_TYPE` | 用 `MinSizeRel` |
| `_start` 未定义 | 没加 `-nostartfiles` | 补链接选项 |
| `_write` / `_sbrk` 未定义 | 没用 `--specs=nosys.specs` | 补 specs，或自己实现 syscalls |
| `printf` 占几十 KB | 没用 `nano.specs` | 加 `--specs=nano.specs` |
| 时钟频率不对 | `HSE_VALUE` 被框架默认值覆盖 | 在 `target_compile_definitions` 里显式定义 |
| map 文件缺失 | 没加 `-Wl,-Map=` | 补链接选项 |
| 段超了不知道在哪 | 没看 map 文件 | 搜 `*(.text)` 归集处 |
| 换了工具链没生效 | 已缓存 | 删 `build/` 重建 |
| 生成的 `.bin` 是空的 | `objcopy` 目标写错 | 确认 `$<TARGET_FILE:fw>` 是 ELF |

### 10.3 CI 与工具链

| 现象 | 原因 | 解决 |
|:--|:--|:--|
| CI 分析永远绿 | 缺 `--error-exitcode=1` | 补参数 |
| cppcheck 一堆 missingInclude | 没拿到编译数据库 | 用 `--project=compile_commands.json` |
| `compile_commands.json` 没生成 | 忘开开关 | `set(CMAKE_EXPORT_COMPILE_COMMANDS ON)` |
| 分析每次全量跑很慢 | 没标 `EXCLUDE_FROM_ALL` | 补上 |
| 离线 CI 卡住 | `FetchContent` 在联网 | 配 `FETCHCONTENT_SOURCE_DIR_*` |
| 本地过、CI 挂 | 编译器版本不同 | 固定工具链版本，或用容器 |

### 10.4 三条守则（贴在墙上）

1. **一切围绕 target** —— 不用 `include_directories()` / `link_directories()` / `add_definitions()`
2. **依赖用 `Namespace::Target`** —— 能拿到传递性，别手动拼变量
3. **作用域想清楚** —— `PRIVATE` 自己用、`PUBLIC` 一起用、`INTERFACE` 只给别人用

---

## 附：命令速查

```cmake
# 必备三件套
cmake_minimum_required(VERSION 3.20)
project(name C CXX ASM)
add_executable(name src...)

# 库
add_library(t STATIC|SHARED|INTERFACE|OBJECT src...)
add_library(ns::t ALIAS t)

# 属性（全部 target 级）
target_include_directories(t PRIVATE|PUBLIC|INTERFACE dir...)
target_link_libraries(t      PRIVATE|PUBLIC|INTERFACE target...)
target_compile_definitions(t PRIVATE|PUBLIC|INTERFACE MACRO)
target_compile_options(t     PRIVATE|PUBLIC|INTERFACE -Wall)
target_link_options(t        PRIVATE -T${CMAKE_SOURCE_DIR}/link.ld)

# 外部依赖
find_package(Pkg VERSION x.y REQUIRED COMPONENTS a b)

# 代码生成
configure_file(in.h.in ${CMAKE_BINARY_DIR}/out.h @ONLY)

# 单测
enable_testing()
add_test(NAME n COMMAND cmd)

# 产物
add_custom_command(TARGET t POST_BUILD COMMAND ${CMAKE_OBJCOPY} ...)
```
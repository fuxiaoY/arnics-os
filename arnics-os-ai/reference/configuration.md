# A05 配置项说明

> 本文覆盖：平台选择、组件开关、部门 TAG、驱动启用宏、Flash 分区、FreeRTOS 配置与三平台构建方法。扩展/移植的步骤规范见 [extension.md](extension.md)。

## 1. 平台选择

文件：[projDefine.h](../../arnics-os/Inc/projDefine.h)

以下摘录用于定位现有平台识别块，保留原有宏和条件编译写法。

```c
// 手工覆盖（优先级更高，取消注释即强制生效）
// #define PLATFORM_WIN     1
// #define PLATFORM_MCU     1

// 未手工指定时，按编译器内建宏自动识别
#if !defined(PLATFORM_LINUX) && !defined(PLATFORM_WIN) && !defined(PLATFORM_MCU)
  #if defined(_WIN32)
    #define PLATFORM_WIN     1
  #elif defined(__linux__)
    #define PLATFORM_LINUX   1
  #else
    #define PLATFORM_MCU     1
  #endif
#endif
```

| 宏 | 派生宏 | 适用 |
|---|---|---|
| `PLATFORM_WIN=1`（Windows 下自动选中） | `_USE_WIN_` | Windows 主机，MSVC |
| `PLATFORM_LINUX=1`（Linux 下自动选中） | `_USE_LINUX_` | Linux 主机，`build-arnics-os.sh` |
| `PLATFORM_MCU=1`（其它工具链自动选中） | `_USE_FREERTOS_` + `_USE_FREERTOS_SYSTEM_MONITOR_` | STM32 + FreeRTOS |

- 未显式定义的平台宏在文件内补 0。
- 编译期校验：三者之和 > 1 报“互斥”错误；==0 报“未选平台”错误。**必须且只能启用一个**。
- [风险] **禁止把某个平台宏硬编码为 1**：历史版本这里是 `#define PLATFORM_LINUX 1`，导致 Windows 上 CMake 把 Linux 后端也收进编译、报 `无法打开包括文件: "pthread.h"`。改为自动识别后，手工覆盖仍可用，但只有在确实要“用 A 平台工具链编 B 平台后端”时才取消注释。
- [风险] `build-arnics-os.sh` 的平台断言是**文本匹配**（要求存在 `#define PLATFORM_LINUX 1` 这一行），而自动识别块里始终保留该行，所以：Linux 上直接跑脚本即可通过；但若你在 Linux 上手工强制了 `PLATFORM_WIN`，断言仍会通过、编出来的却是 Windows 后端。
- 平台派生：Linux→`_USE_LINUX_`；Win→`_USE_WIN_`；MCU→`_USE_FREERTOS_`（并默认开 `_USE_FREERTOS_SYSTEM_MONITOR_`，`_USE_FREERTOS_MONITOR_` 默认注释）。

## 2. 功能 / 组件开关

| 宏 | 当前 | 作用 |
|---|---|---|
| `NOT_ALLOWED_SLEEP` | 定义 | 关闭 tickless 低功耗（MCU `configUSE_TICKLESS_IDLE=0`） |
| `_EXT_DATAFLASH_` | 定义 | 外部数据 Flash 设计开关 |
| `_USE_USERASSERT_` | 定义 | 用户断言机制 |
| `_USE_RING_` | 定义 | 环形缓冲区 |
| `_USE_UNITYTEST_` | 定义 | Unity 测试框架（当前无注册用例） |
| `_USE_CONSOLE_` | **注释关闭** | 控制台；[风险] 全树无实际编译守卫，宏名存实亡 |

## 3. 部门 TAG（字符串字面量）

锚点 [projDefine.h:40](../../arnics-os/Inc/projDefine.h)：

| 宏 | 字面量 | 注意 |
|---|---|---|
| `INIT_TAG` | `"init"` | |
| `EVENT_TAG` | `"evet"` | 非 event（源码拼写） |
| `MEDIA_TAG` | `"mdia"` | |
| `BUSINESS_TAG` | `"busi"` | |
| `AD_TAG` | `"admi"` | |
| `GUARD_TAG` | `"guad"` | 非 guard |
| `CONSOLE_TAG` | `"csle"` | |
| `DATAPLAT_TAG` | `"dplt"` | |
| `DEVICES_TAG` | `"devc"` | |
| `DRIVERS_TAG` | `"driv"` | |

## 4. 驱动启用宏

文件：[drivers_list.h](../../arnics-os/drivers/common/drivers_list.h)、[bsp_def.h](../../arnics-os/drivers/bsp/bsp_def.h)。

`DRIVERS_ENABLE_UART/GPIO/SPI/FLASH/IWDG/RTC/ADC/IICSOF/RNG/SDMMC/TIM/DELAY/LTDC/DMA2D/SDRAM/CAN` —— 共 16 个，**框架内默认全部注释关闭**，由产品工程开启。外设结构体/参数表仅在 `PLATFORM_MCU` 按 `MCU_STM32F1/L4/F4` 提供；主机分支为空。详见 [modules.md](modules.md) §7.4。

## 5. Flash / 分区

文件：[arnicsPort.h](../../arnics-os/port/arnicsPort.h)。

### 5.1 芯片识别与编程粒度

| 芯片宏 | HAL | 擦写粒度(bit) | Flash 总量 |
|---|---|---|---|
| `MCU_STM32F1` | `stm32f1xx_hal.h` | 32 | 256KB |
| `MCU_STM32L4` | `stm32l4xx_hal.h` | 64 | 256KB |
| `MCU_STM32F4` | `stm32f4xx_hal.h` | 8 | 512KB |

### 5.2 片内分区（256KB 系列）

| 分区 | 名称 | 尺寸 | 偏移 / 绝对地址 |
|---|---|---|---|
| Bootloader | `"bootloader"` | 40KB | `0x000000` / `0x08000000` |
| App | `"app"` | 204KB | `0x0A000` / `0x0800A000` |
| Test | `"test"` | 4KB | `0x3D000` / `0x0803D000` |
| RFCFG | `"rfcfg"` | 6KB | `0x3E000` / `0x0803E000` |
| RTSTAT | `"rtstat"` | 2KB | `0x3F800` / `0x0803F800` |

[风险] F4(512KB) 无此地址分支，上表绝对地址宏在 F4 下未定义。

### 5.3 片外 DataFlash 数据区

| 分区名 | 尺寸 | 地址区间 |
|---|---|---|
| `"arnicsPara"` | 4KB | `0x000000–0x001000` |
| `"systemCfg"` | 8KB | `0x001000–0x003000` |
| `"systemStatus"` | 8KB | `0x003000–0x005000` |

另有识别区 4KB、DB 40KB（`0x07E000`）、日志 400KB（`0x088000`）、OTA A/B 镜像；末址 `0x7FFFFF`（W25Q64 8MB）。DataPlat 数据区名与大小由这些宏决定；具体 MCU 工程还须选择芯片宏、提供 HAL/BSP，并自行实现 FAL 分区表。

## 6. CMake 构建

文件：[CMakeLists.txt](../../CMakeLists.txt)。

| 要点 | 值 |
|---|---|
| 最低版本 / 工程 | 3.8 / `project(arnics-os LANGUAGES C CXX)` |
| C 标准 | C11，REQUIRED ON，EXTENSIONS OFF |
| C++ 标准 | C++20（CMake>3.12），EXTENSIONS OFF |
| 源收集 | `GLOB_RECURSE CONFIGURE_DEPENDS arnics-os/**/*.c` 与 `.cpp` |
| 排除 | `document`、`thirdParty/packages` |
| 显式源 | `main.c` |
| Include 根 | `<root>/arnics-os`、`<root>/arnics-os/Inc` |
| MSVC | `/utf-8` |
| UNIX | 链接 `m` |
| 平台源码 | 不由 CMake 按宿主排除，而由各文件 `PLATFORM_*` 宏保护 |
| 特性宏 | 仅对 `arnics-os/rtosInterface/linux/*.c` 注入编译定义 `_GNU_SOURCE=1`（CMakeLists 第 6 节，按 glob 出的真实路径 `set_source_files_properties`）；找不到该后端时 `message(WARNING)` |

**为什么特性宏放在 CMake 而不是源码里**：`C_EXTENSIONS OFF` → `-std=c11` → `__STRICT_ANSI__` → glibc 不再默认开启 `_DEFAULT_SOURCE`，`usleep`/`clock_gettime`/`pthread_mutex_timedlock` 等 POSIX 原型被隐藏（隐式声明 → 返回值当 int）。而特性宏必须在**任何系统头文件之前**定义，写进 `.c` 顶部既易被后人挪动，也会污染所有包含者；用编译定义是唯一无副作用的做法。**禁止在 `.c` 里手写 `#define _GNU_SOURCE`**。

新增/删除源文件依赖 CMake re-configure（`CONFIGURE_DEPENDS` 通常自动触发）。平台 port、queue/互斥兼容 API 的归属须唯一，避免多重定义：队列公共 API 在 `queue/compat_queue.c`，互斥只在各平台 `mutex_*.c`（历史文件 `rtosInterface/compat_mutex.c` 已删除，勿恢复）。

## 7. Windows 已验证编译方法（Visual Studio / MSVC）

本工程在 Windows 上优先使用 Visual Studio 的 MSVC 编译链路，不默认改用 Ninja。以下流程已在 Visual Studio 2022、MSVC 19.44、Windows SDK 10.0.26100.0、x64 Debug 下验证成功。

**前置条件**：

- 安装 Visual Studio 2022，勾选“使用 C++ 的桌面开发”；
- 执行 `cmake --help` 能看到 `Visual Studio 17 2022` 生成器；
- [projDefine.h](../../arnics-os/Inc/projDefine.h) 无需手工修改：Windows 上自动识别为 `PLATFORM_WIN`（若手工取消注释了 `PLATFORM_LINUX`/`PLATFORM_MCU`，要先注释回去）。

**配置与编译**（仓库根目录）：

```powershell
cmake -S . -B build-vs -G "Visual Studio 17 2022" -A x64
cmake --build build-vs --config Debug --parallel 4
```

成功产物：`build-vs/arnics-os.sln`、`build-vs/Debug/arnics-os.exe`。也可直接用 VS 打开 `.sln`，选 x64 / Debug 编译 `arnics-os` 目标。

重新生成（不手删文件）：

```powershell
cmake --fresh -S . -B build-vs -G "Visual Studio 17 2022" -A x64
cmake --build build-vs --config Debug --parallel 4
```

**注意事项**：

1. VS 是多配置生成器，必须经 `--config Debug/Release` 指定配置。
2. 不在其他生成器已建目录中切换生成器；VS 固定用独立 `build-vs`。
3. 找不到 VS 生成器时先检查 C++ 工作负载，不用 MinGW 掩盖。
4. CMake 收集三平台源码；每个文件须自行用 `PLATFORM_*` 宏保护。
5. 新增/删除源文件后 `CONFIGURE_DEPENDS` 通常自动重配；异常时重跑配置命令。
6. 降低日志级别：`cmake --build build-vs --config Debug --parallel 4 -- /v:minimal`。

**典型问题**：

- `rtosPriority_e` / `BLOCK_DELAY` 未定义：公开 RTOS 头需含 `rtosInterface/rtosInterfacePublic.h`。
- X-macro 出现 `.AD_REQ` 等异常字段：宏形参不能命名为 `name`/`len` 等结构体字段名。
- `LNK2005`/`LNK1169` 多重定义：平台 port 不得保留队列/互斥兼容 API；公共队列 API 统一由 `rtosInterface/queue/compat_queue.c` 提供，公共互斥由各平台 `mutex_*.c` 提供。
- 报告 `gt`/`amp` 或大量语法错误：检查源码是否误含 `&gt;`/`&lt;`/`&amp;` 等 HTML 实体。

## 8. Linux 构建

脚本：[build-arnics-os.sh](../../build-arnics-os.sh)。

**前置**：无需手工切宏——`__linux__` 下自动识别为 `PLATFORM_LINUX`。脚本仅做文本断言（要求存在 `#define PLATFORM_LINUX 1` 这一行，自动识别块内已有），不满足时退出码 3。

```bash
./build-arnics-os.sh -t Debug       # 或 Release
```

| 参数 | 含义 | 默认 |
|---|---|---|
| `-t,--type <Debug/Release/RelWithDebInfo/MinSizeRel>` | 构建类型 | Debug |
| `-b,--build-dir <dir>` | 构建目录 | `out/<type>`；交叉编译为 `out/<type>-<前缀>`（如 `out/Debug-arm-linux-gnueabihf`） |
| `-c,--clean` | 构建前清理 | 关 |
| `-x,--cross <prefix>` | 交叉工具链前缀（设 `<prefix>gcc/g++`） | 无 |
| `-h,--help` | 用法 | —— |

产物即构建目录下的 `arnics-os`（例如 `out/Debug/arnics-os`），构建结束时会打印绝对路径与相对路径。

有 Ninja 用 `-G Ninja`；C/CXX/EXE 强加 `-pthread`；并行 `-j`。旧版默认目录 `out/build/linux-<type>` 已废弃，可直接删除。

## 9. FreeRTOS 配置

文件：[FreeRTOSConfig.h](../../arnics-os/rtosInterface/freertos/FreeRTOSConfig.h)。

| 关键项 | 值 | 含义 |
|---|---|---|
| `configUSE_PREEMPTION` | 1 | 抢占式 |
| `configTICK_RATE_HZ` | 1000 | 1 tick = 1ms（ms/tick 数值相等前提） |
| `configMAX_PRIORITIES` | 7 | 0..6 |
| `configTOTAL_HEAP_SIZE` | 20KB | FreeRTOS 堆 |
| `configMINIMAL_STACK_SIZE` | 128（字） | idle 栈 |
| `configUSE_MUTEXES` | 1 | 互斥（含优先级继承） |
| `configUSE_16_BIT_TICKS` | 0 | 32 位 tick |
| `configCHECK_FOR_STACK_OVERFLOW` | 1 | 栈溢出钩子（SYSTEM_MONITOR） |
| `configUSE_MALLOC_FAILED_HOOK` | 1 | 堆失败钩子 |
| `configUSE_TICKLESS_IDLE` | 0 | NOT_ALLOWED_SLEEP |

MCU 工程还需 CMSIS-OS、STM32 HAL、链接段（`._entry_*`）配置；`_USE_FREERTOS_MONITOR_` 的 CPU 利用率统计依赖产品侧 DWT（`dwt_init`/`dwt_time_get`），框架树无源码。

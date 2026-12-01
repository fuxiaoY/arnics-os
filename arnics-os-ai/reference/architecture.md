# A01 架构全景

> 本文回答四个问题：arnics-os 是什么、如何分层、层间如何依赖、靠哪些机制运转。细节（逐字段/逐函数）见 [modules.md](modules.md)，运行时先后见 [flows.md](flows.md)。

## 1. 定位

arnics-os 是面向**嵌入式裸机 / FreeRTOS / Linux / Windows** 的**社会仿生（Socialnics）业务系统架构**。核心主张：

- 以**部门（Department）**承载职责——把系统抽象为一个“企业社会”；
- 以**入口 API**隔离调用——跨部门协作走标准化“公文（消息）”与“职能（API）”；
- 以**表驱动内核 + X-macro**组织能力与注册——避免海量 `if/else`，能力即表项；
- 以**端口层 + OSAL**屏蔽平台差异——三平台同源、开发体验一致。

它**不是**一个黑盒 RTOS，而是一套包含执行内核、OS 抽象、驱动框架、数据平台、任务注册、第三方组件与业务部门的**基础软件层**。

## 2. 分层模型

### 2.1 层级总览（自上而下依赖）

```text
应用入口 main.c
  │
  ├─ rtosInterface（OSAL）
  │    ├─ entry_rtos_api ........ 函数指针表 tRTOSEntry，统一任务/延时/互斥/队列 API
  │    ├─ queue ................. 统一队列抽象：queue_t 描述符 + queue_ops_t 函数表
  │    │    └─ 平台 backend：queue_win.c / queue_linux.c / queue_freertos.c
  │    ├─ win / linux / freertos . 平台端口（线程/延时/互斥/队列/systick）
  │    └─ rtosTask.c ........... 统一 init 入口 + 部门任务壳
  │
  ├─ dePartment（六大业务部门）
  │    ├─ centerEvent ........... 事件中心：消息总线 + 三态 FSM + 员工调度（最复杂）
  │    ├─ centerBusiness ........ 决策层：产品业务编排（扩展点）
  │    ├─ centerMedia ........... 媒体中心：HMI / UI / 音频策略（扩展点）
  │    ├─ centerGuard ........... 督察中心：监控 / 看门狗 / 恢复（大部分扩展点）
  │    ├─ centerAdministrative .. 行政管理：休眠/唤醒、消息路由
  │    └─ centerConsole ......... 控制台：CLI / 运行时调试（占位）
  │
  ├─ core（执行底座）
  │    ├─ arnicsCore ............ 表驱动内核：建表 + 三种分发器
  │    ├─ separateSM ............ 分离式状态机：状态值与状态函数表解耦
  │    └─ ptThread .............. Protothreads 无栈协程（事件中心非阻塞延时）
  │
  ├─ routine（启动注册桥）
  │    └─ arnicsTaskManager ..... X-macro 注册表 + 三段任务清单
  │
  ├─ dataPlat（数据平面）
  │    └─ dataApi → dataCore → dataManager → dataObj（参数/配置/状态/JSON/事件/持久化）
  │
  ├─ drivers（类 Unix 设备框架）
  │    └─ common → component → bsp → HAL（dev_reg/open/read/write/ctl/irq）
  │
  ├─ port（基础适配）
  │    ├─ arnicsMalloc ........... 跨平台内存接口
  │    ├─ arnicsStore ............ DataPlat 物理落盘（MCU FAL / 主机 .bin 模拟）
  │    └─ portMcu ................ MCU 微秒/毫秒延时、printf 重定向
  │
  └─ thirdParty（cJSON / struct2json / uflog / ring / rollDB / Unity / CRC / modContact ...）
```

### 2.2 依赖方向（强约束）

- **单向自上而下单向**：上层 include 下层，下层绝不回调上层；跨层协作靠注入（如 component 经 `self->device` 拿 BSP 实例）而非全局耦合。
- **业务层禁令**：业务代码不得直接调用 Win32 / pthread / FreeRTOS 原生 API，必须经 `entry_rtos_api`；不得绕过驱动框架直接操作 HAL。
- **内核零归属**：`arnicsCore` 只持函数表指针与长度，不分配、不拷贝、不管理表生命周期。

## 3. 头文件聚合关系

`Inc/include.h` 是全局总包含入口，一次性聚合各层：

```text
Inc/include.h
  ├─ Inc/projDefine.h ........... 平台宏、组件开关、部门 TAG
  ├─ Inc/typedef.h .............. 基础类型、通用宏、函数指针表辅助宏
  ├─ core/coreInclude.h ......... arnicsCore + separateSM + ptThread
  ├─ common/commonInclude.h ..... TaskTimer
  ├─ rtosInterface/rtosInclude.h
  ├─ dataPlat/dataPlatInclude.h
  ├─ drivers/driversInclude.h
  ├─ port/portInclude.h
  ├─ routine/arnicsTaskManager.h
  └─ thirdParty/thirdPartyInclude.h
```

层内关键数据流：

```text
rtosTask.c ──include──▶ 六个 department entry_*_api ──▶ 各部门 *_process
arnicsTaskManager.c ──▶ arnicsCore 函数表 ──▶ driver / param / third 初始化
dataApi ──▶ dataCore / dataManager ──▶ port 存储（internal_plat_*）
drivers_common ──▶ device_map / device_type_maps ──▶ dev_operations ──▶ component ──▶ BSP
```

## 4. 核心设计机制

本节的类型片段用于定位既有源码。字段名和回调签名沿用现有接口，新增代码按 [C 编程风格规范](../05-编码约定.md) 编写。

### 4.1 表驱动内核（arnicsCore）

```c
typedef struct
{
    const char *department;    // 部门标识（*_TAG 字符串）
    const char       *name;    // 条目名，供 by_name 点名
    void            (*func)(void *argv);    // 回调，统一签名 void func(void *argv)
    int              level;    // 等级/阶段，供 by_level 匹配
} arnicsFuncItem_t;
```

| 分发器 | 匹配键 | 命中行为 |
|---|---|---|
| `arnics_kernel_execute_by_dept` | `department` | 遍历全表，执行**所有**匹配项（不 break） |
| `arnics_kernel_execute_by_name` | `department + name` | 执行**首个**匹配项后 break |
| `arnics_kernel_execute_by_level` | `department + level` | 执行**首个**匹配项后 break |

匹配一律 `strcmp(...)==0`（区分大小写）；调用前必须保证字符串指针有效，入参不做 NULL 检查。每次执行前有 `item->func != NULL` 保护。

### 4.2 X-macro 注册

能力清单只写一次，编译期自动生成函数原型、静态表、长度枚举与内核句柄。框架内五处使用 X-macro：

| 注册表（宏名） | 文件 | 生成内容 |
|---|---|---|
| `ARNICS_GLOBAL_REGISTRY` | `routine/arnicsTaskManager.c` | 启动初始化函数表 + `arnics_init()` 句柄 |
| `REGISTER_ENTRIES` | `dePartment/centerEvent/eventProcess/eventList.h` | 事件回调表、位图映射、偏移/大小 |
| `QUEUE_TABLE` | `rtosInterface/queue/queue_defs.h` | 队列 ID 枚举 + 描述符表 |
| `*_ENTRIES`（ARNICS_PARA / SYSTEM_CFG / SYSTEM_STATUS） | `dataPlat/dataObj/` | 数据索引枚举 + 参数表 |
| `DEVICE_MAP_X` / `*_PARAM_MAP_X` | `drivers/bsp/` | 设备树 + 参数反射表 |

> [风险] **X 形参命名污染**：消费宏的形参若叫 `name`/`len` 等通用名，可能遮蔽结构体字段。框架现有点位均已规避（位置初始化或形参重命名，如 `queue_port.c` 改写为 `queue_name/queue_len/queue_size`）。新增消费点须沿用规避策略。

### 4.3 入口 API 聚合（函数指针表）

公开 API 以结构体函数指针聚合，调用名经宏改写为表间接调用：

```text
业务调用 rtosThreadDelay(ms)
  └─ 宏展开 (entry_rtos_list).t_rtosThreadDelay(ms)   // OSAL
业务调用 ad_process()
  └─ 宏展开 (entry_ad_list).t_ad_process()           // 部门
```

- 拼装靠 `Inc/typedef.h` 三宏：`T_TYPEDEF(name)`→指针类型 `(*p##name)`；`T_STRUCT_MEMBER(name)`→成员 `p##name t_##name`；`INIT_MEMBER(name)`→`.t_##name = (&name)`。
- 切换平台只换 backend 编译单元，业务层零改动。
- [平台相关] MCU 下 OSAL 表与各部门 entry 表放入专属链接段（如 `._entry_rtos_api`、`._entry_event_api`、`._entry_media_api` 等），支持独立加载/整体替换。

### 4.4 数据公私有分离（DataPlat）

每个数据对象由 7 字段表项 `dataParaList_t` 描述：

```c
typedef struct
{
    uint32_t        auth;    // 权限位（R 可读 / W 可写 / S 可保存 / NA 无）
    uint32_t       index;    // 枚举索引 DATA(name)
    dataType_e      type;    // 主类型
    dataType_e  sub_type;    // 子类型（字符串元素为 TYPE_CHAR）
    void           *pVar;    // 变量地址
    uint32_t         len;    // 字节长度 sizeof
    const char      *key;    // JSON / 远程访问键名（跨版本最稳定契约）
} dataParaList_t;
```

业务经 `DATA_PTR / DATA_GET / DATA_SET` 按索引 O(1) 访问，或用强类型左值宏；数据可独立持久化（每字段带 CRC16）并支持 JSON 远程按 `key` / `"all"` 读写。私有结构与公开字段头（`*Public.h`）分离。

### 4.5 设备描述符模型（Drivers）

类 Unix 设备模型，应用只持 `device_t`：

```text
device_t{ ds 设备号, device 外设实例指针, dev_ops 操作向量 }
dev_operations{ ds_open, ds_close, ds_read, ds_write, ds_ctl, ds_irq }
```

按名字经 `device_map` 解析设备、按类型经 `device_type_maps` 绑定 `dev_operations`，再转发到 component 接口，最终到产品 BSP / MCU HAL。设备类型用**字符串**（`"uart_t"` 等）而非整型枚举匹配。

### 4.6 统一队列抽象（仿 Zephyr）

```text
queue_t{ name, item_size, len, handle, ops }   // 描述符
queue_ops_t{ create, send, recv, peek, count } // 平台 backend 函数表
```

`QUEUE_TABLE` X-macro 定义全部队列，`queue_port.c` 编译期把每个描述符绑定到当前平台 `queue_ops_*`，`queue_init_all()` 回填平台句柄；旧业务 API 由 `compat_queue.c` 统一桥接，避免改动调用方。

## 5. 数据流

```text
外部输入 / 控制台 / 设备中断
  ▼
部门消息队列（queue_t）或事件标志
  ▼
部门 *_process / separateSM 状态机 / 事件三态 FSM
  ▼
业务处理函数
  ├─▶ DataPlat 对象读写 ──▶ data_save/load ──▶ internal_plat_* ──▶ Flash/.bin
  └─▶ dev_read/dev_write/dev_ctl ──▶ dev_operations ──▶ component ──▶ BSP/HAL
  ▼
日志（uflog）/ 时序记录（rollDB）/ 远程应答（JSON/事件响应）
```

## 6. 并发模型

- **Windows / Linux**：各自端口把统一接口映射到线程原语（Win32 `_beginthreadex` / `pthread_create`），队列在主机端为自研定长环形缓冲 + 临界区/条件变量。
- **FreeRTOS(MCU)**：CMSIS `osThreadCreate`（底层 `xTaskCreate`），队列/互斥用原生 `xQueue`/`xSemaphore`。
- **部门任务**：由平台 `os_task_create()` 创建，设计周期为行政/控制台/事件 100ms、媒体/业务/督察 1000ms。

> [风险] **真实调度节拍误区**：除 `guard_process` 外，各 `*_process` 内部均为自身 `while(1)`（或经 separateSM 以 `autoLoop=1` 常驻），故任务壳外层的 `rtosThreadDelay(100/1000)` 不被执行，状态函数一旦进入即常驻，内核不周期重派。详见 [flows.md](flows.md) 与 [coverage.md](coverage.md)。

**事件中心额外能力**：可按注册项动态创建“雇佣工（hired task）”独立任务处理耗时事件，同名任务运行中拒绝重入。

## 7. 平台三选一

| 平台宏 | 派生宏 | 适用 |
|---|---|---|
| `PLATFORM_WIN`（`_WIN32` 下自动选中） | `_USE_WIN_` | Windows 主机开发、MSVC 编译 |
| `PLATFORM_LINUX`（`__linux__` 下自动选中） | `_USE_LINUX_` | Linux 主机，`build-arnics-os.sh` |
| `PLATFORM_MCU`（其它工具链自动选中） | `_USE_FREERTOS_` + `_USE_FREERTOS_SYSTEM_MONITOR_` | STM32 + FreeRTOS 固件 |

三者必须且只能启用一个，`projDefine.h` 内有编译期互斥与“未选”校验。平台不再硬编码，而是先看手工覆盖、再看编译器内建宏自动识别；**不要**再把某个平台宏写成 `#define ... 1`。详见 [configuration.md](configuration.md) §1。

## 8. 关键源码锚点

| 角色 | 锚点 |
|---|---|
| 顶层入口 | [main.c](../../main.c) |
| 全局头聚合 | [include.h](../../arnics-os/Inc/include.h) |
| 平台/组件宏 | [projDefine.h](../../arnics-os/Inc/projDefine.h) |
| 通用类型/宏 | [typedef.h](../../arnics-os/Inc/typedef.h) |
| 内核实现 | [arnicsCore.c](../../arnics-os/core/arnicsCore.c) |
| 内核协议 | [arnicsCore.h](../../arnics-os/core/arnicsCore.h) |
| 状态机 | [separate_core.c](../../arnics-os/core/separateSM/separate_core.c) |
| 启动注册 | [arnicsTaskManager.c](../../arnics-os/routine/arnicsTaskManager.c) |
| 任务壳 | [rtosTask.c](../../arnics-os/rtosInterface/rtosTask.c) |
| OSAL 表 | [entry_rtos_api.c](../../arnics-os/rtosInterface/entry_rtos_api.c) |
| 队列定义 | [queue_defs.h](../../arnics-os/rtosInterface/queue/queue_defs.h) |

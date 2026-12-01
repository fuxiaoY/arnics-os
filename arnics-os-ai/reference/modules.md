# A02 模块功能说明书

> 本文是按模块组织的**函数 / 结构体 / 宏全量参考**：每个模块给出文件清单、关键类型逐字段表、函数精确签名与真实行为、状态标注。流程性内容见 [flows.md](flows.md)，配置项见 [configuration.md](configuration.md)。
>
> 状态图例：[实现] 真实实现 ｜ [占位] 空函数 / 仅框架 ｜ [扩展点] 留给产品填充 ｜ [风险] 易踩坑 ｜ [平台相关] 仅特定平台。
>
> 锚点格式 `相对路径:行号`，相对源码根 `arnics-os/`。

## 模块总表

| 模块 | 目录 | 职责 | 关键入口 | 状态 |
|---|---|---|---|---|
| 执行内核 | `core/arnicsCore` | 函数表绑定、部门/名称/等级分发 | `arnics_kernel_*`、`arnics_core_init` | [实现] |
| 分离式状态机 | `core/separateSM` | 状态值与状态函数表解耦驱动 | `separate_kernel_loop`、`SEPARATE_*` | [实现] |
| 协程 | `core/ptThread` | Protothreads 无栈协程 | `PT_*`、`LC_*` | [实现]（第三方，事件中心二次封装使用） |
| 软定时器 | `common/TaskTimer` | 全局毫秒滴答、软定时器到期/剩余 | `arnics_getTick`、`halTimer*`、`findMinimum` | [实现] |
| 启动注册 | `routine` | X-macro 注册表、三段初始化清单 | `peripheralInit`、`preLoadInit`、`deviceInit` | [实现]，`driver_init`[占位] |
| OS 抽象层 | `rtosInterface` | 统一任务/延时/互斥/队列 API | `arnics_task_init`、`entry_rtos_list` | [实现] |
| 事件中心 | `dePartment/centerEvent` | 消息总线、三态 FSM、员工调度 | `event_process`、`SendEventCallToEventCenter` | [实现]，默认注册项为 NULL |
| 行政管理 | `dePartment/centerAdministrative` | separateSM 状态机、行政消息队列 | `ad_process`、`readAdReq`、`SendMsgToAdCenter` | [实现]，状态体[占位] |
| 决策层 | `dePartment/centerBusiness` | 产品业务周期编排 | `business_process` | [占位/扩展点] |
| 媒体中心 | `dePartment/centerMedia` | HMI / 媒体策略、媒体消息队列 | `media_process`、`readMediaReq` | [占位/扩展点] |
| 督察中心 | `dePartment/centerGuard` | 系统节拍巡检（监控/看门狗/恢复为扩展点） | `guard_process` | tick 巡检[实现]，其余[占位] |
| 控制台 | `dePartment/centerConsole` | CLI / 运行时控制 | `console_process` | [占位] |
| 数据平台 | `dataPlat` | 参数/配置/状态/JSON/事件/持久化 | `dataplat_instance`、`data_save/load` | [实现] |
| 驱动框架 | `drivers` | 类 Unix 设备打开/读写/控制/中断 | `dev_reg`、`dev_open/read/write/ctl/irq` | [实现]，由宏裁剪 |
| 端口层 | `port` | MCU / 内存 / Flash / 延时抽象 | `arnicsMalloc`、`internal_plat_*` | [实现]/[平台相关] |
| 第三方 | `thirdParty` | cJSON、uflog、ring、Unity、CRC、rollDB、modContact 等 | `thirdPartyInit` | [集成] |

---

# 1. core —— 执行底座

core 由三套相互独立、可单独使用的机制构成：arnicsCore 表驱动内核（V2.0.1）、separateSM 分离式状态机（1.0.2）、ptThread Protothreads 协程。

## 1.1 文件清单

| 路径 | 职责 | 关键导出 | 状态 |
|---|---|---|---|
| `core/arnicsCore.h` | 内核类型、X-macro、分发器原型、版本宏、便捷宏 | `arnicsFuncItem_t` `arnicsKernel_t` `tTaskFunc`；`arnics_kernel_*`；`ARNICS_EXECUTE_BY_*` | [实现] |
| `core/arnicsCore.c` | 内核绑定、三个分发器、Logo、全局启动入口 | `logo_print` `arnics_kernel_*` `arnics_core_init` | [实现] |
| `core/coreInclude.h` | core 层聚合头：separateSM + pt + core | 3 个 `#include` | [实现] |
| `core/separateSM/separate_core.h` | 状态机类型与全套初始化/建表宏 | `SEPARATE_STATE` `SEPARATE_KERNEL` `SEPARATE_INIT_KERNEL` | [实现] |
| `core/separateSM/separate_core.c` | 状态机驱动循环 | `separate_kernel_loop` | [实现] |
| `core/ptThread/pt.h` | Protothreads 主体 | `struct pt`；`PT_BEGIN/END/WAIT/YIELD/SPAWN` | [实现]（第三方 BSD） |
| `core/ptThread/pt-sem.h` | 协程计数信号量 | `struct pt_sem`；`PT_SEM_*` | [实现]（本工程未使用） |
| `core/ptThread/lc.h` | 本地延续分发头 | `LC_*` | [实现]（第三方） |
| `core/ptThread/lc-switch.h` | switch + `__LINE__` 实现（默认） | `lc_t`；`LC_*` | [实现]（第三方） |
| `core/ptThread/lc-addrlabels.h` | GCC labels-as-values 实现 | `lc_t`；`LC_*` | [实现]（仅 GCC，默认未启用） |

## 1.2 arnicsCore 类型（逐字段）

**funcPointer** — `core/arnicsCore.h:29`：`typedef void (*funcPointer)(void);` —— 无参无返回函数指针。

**tTaskFunc** — `core/arnicsCore.h:31`，部门内部二级任务清单项（不进主表）：

| 字段 | 类型 | 含义 |
|---|---|---|
| `func` | `funcPointer`（`void(*)(void)`） | 无参任务函数 |

配套宏 `TASK_FUNC(func)` → `{func}`（`arnicsCore.h:27`）。

**arnicsFuncItem_t** — `core/arnicsCore.h:40`，主函数表表项：

| 字段 | 类型 | 含义 |
|---|---|---|
| `department` | `const char*` | 部门标识，取 `projDefine.h` 的 `*_TAG` 字面量（如 `INIT_TAG`=`"init"`） |
| `name` | `const char*` | 条目名，供 `by_name` 点名（如 `"peripheralInit"`） |
| `func` | `void (*)(void* argv)` | 表项回调，**带一个 `void* argv`**，与 `funcPointer` 签名不同 |
| `level` | `int` | 等级/阶段，供 `by_level` 匹配（初始化条目均为 1） |

**arnicsKernel_t** — `core/arnicsCore.h:53`，内核实例（零分配句柄）：

| 字段 | 类型 | 含义 |
|---|---|---|
| `table` | `const arnicsFuncItem_t*` | 函数表指针（外部静态数组，内核不拥有/不拷贝） |
| `table_size` | `int` | 表项数量 |

## 1.3 arnicsCore 函数全量

| 函数（精确签名） | 锚点 | 行为 | 状态 |
|---|---|---|---|
| `void logo_print(void)` | `arnicsCore.c:3` | 打印 ASCII ARNICS 横幅，末行带版本号 | [实现] |
| `static void arnics_internal_bind(arnicsKernel_t* kernel, const arnicsFuncItem_t* table, int table_size)` | `arnicsCore.c:16` | `kernel==NULL` 直接返回，否则写 `table`/`table_size`；只挡 `kernel` 不挡 `table` | [实现] |
| `void arnics_kernel_init(arnicsKernel_t* kernel, const arnicsFuncItem_t* table, int table_size)` | `arnicsCore.c:29` | 转调 `arnics_internal_bind` | [实现]，**全工程无调用点**（建表走 X-macro 静态路径） |
| `void arnics_kernel_execute_by_dept(const arnicsKernel_t* kernel, const char* dept, void* argv)` | `arnicsCore.c:34` | 执行该部门全部匹配项 | [实现] |
| `void arnics_kernel_execute_by_name(const arnicsKernel_t* kernel, const char* dept, const char* name, void* argv)` | `arnicsCore.c:54` | 部门+name 命中首个后 break | [实现] |
| `void arnics_kernel_execute_by_level(const arnicsKernel_t* kernel, const char* dept, int level, void* argv)` | `arnicsCore.c:76` | 部门+level 命中首个后 break | [实现] |
| `void arnics_core_init(void)` | `arnicsCore.c:98` | `ARNICS_EXECUTE_BY_DEPT(arnics_init, INIT_TAG, NULL)` 后 `logo_print()` | [实现]，全局启动入口 |

**三种分发的精确差异**（入口护栏一致：`if (!kernel || !kernel->table || kernel->table_size <= 0) return;`，线性扫描，执行前判 `item->func != NULL`，匹配一律 `strcmp==0`）：

| 维度 | `by_dept` | `by_name` | `by_level` |
|---|---|---|---|
| 匹配条件 | `department` 相等 | `department` 且 `name` 相等 | `department` 且 `level` 相等 |
| 命中后 break | **否**，执行全部匹配 | 是，首个后 break | 是，首个后 break |
| argv | 透传给每个命中回调 | 透传给唯一回调 | 透传给唯一回调 |

[风险] `dept`/`name` 入参不做 NULL 检查，传 NULL 在 `strcmp` 处崩溃；同部门重复 `name`/`level` 静默只跑首个。

## 1.4 arnicsCore X-macro 宏

| 宏 | 锚点 | 形参 | 单条展开产物 |
|---|---|---|---|
| `ARNICS_KERNEL_DECLARE_ITEM` | `arnicsCore.h:63` | `(name, func, department, level)` | `extern void func(void* argv);`（仅用 `func`） |
| `ARNICS_KERNEL_TABLE_ITEM` | `arnicsCore.h:68` | 同上 | `{ department, name, func, level },`（宏内由 `name,func,department,level` 重排） |
| `ARNICS_KERNEL_DECLARE_FUNCS(REGISTRY)` | `arnicsCore.h:73` | REGISTRY | 为每条生成 extern 原型 |
| `ARNICS_KERNEL_BUILD_TABLE(table_name, REGISTRY)` | `arnicsCore.h:78` | 表名、REGISTRY | `static const ... _table[]` + 匿名枚举 `_size` |
| `ARNICS_KERNEL_DECLARE_AND_BUILD_TABLE(table_name, REGISTRY)` | `arnicsCore.h:85` | 表名、REGISTRY | 原型 + 静态表 + `_size` + 静态内核实例 + 同名访问函数 |
| `ARNICS_EXECUTE_BY_DEPT/NAME/LEVEL` | `arnicsCore.h:137/144/151` | 句柄函数名等 | `extern` 声明句柄函数并转调对应分发器 |

`DECLARE_AND_BUILD_TABLE` 的句柄参数（如工程中的 `arnics_init`）是**访问函数名**而非结构体变量。

## 1.5 separateSM 分离式状态机

版本宏 `SEPARATE_CORE_VERSION "1.0.2"`（`separate_core.h:8`）。

**类型**：

| 类型 | 锚点 | 字段 |
|---|---|---|
| `SEPARATE_STATE` | `separate_core.h:26` | `void* stateID`；`void (*execute)()`（无原型参数列表） |
| `SEPARATE_Callback` | `separate_core.h:32` | `typedef void (*SEPARATE_Callback)();` —— 未命中回调 |
| `SEPARATE_KERNEL` | `separate_core.h:35` | `const SEPARATE_STATE* states`；`int stateCount`；`void* (*getState)(void*)`；`void* context`；`SEPARATE_Callback onNotFound` |

**宏全量**：

| 宏 | 锚点 | 用途 |
|---|---|---|
| `SEPARATE_GET_STATE_FUNC(enum_type, func_name)` | `separate_core.h:11` | 生成从 context 枚举变量读当前值转 `void*` 的 static 函数 |
| `SEPARATE_DEFINE_GET_STATE_FUNC(enum_type)` | `separate_core.h:17` | 函数名固定为 `SEPARATE_GET_CURRENT_##enum_type##_STATE` |
| `SEPARATE_DEFINE_STATE(enum_value, execute_func)` | `separate_core.h:20` | 状态表初始化器 `{ (void*)enum_value, execute_func }` |
| `SEPARATE_STATE_ID_COMPARE(state_id, value)` | `separate_core.h:23` | `state_id == (void*)value` 相等比较 |
| `SEPARATE_INIT_KERNEL(list, enum_type, context, onNotFound)` | `separate_core.h:44` | 生成取状态函数并 static 定义 `separate_kernel` |
| `SEPARATE_RUN_KERNEL(autoLoop)` | `separate_core.h:58` | 调 `separate_kernel_loop(&separate_kernel, autoLoop)` |

**驱动函数** — `void separate_kernel_loop(SEPARATE_KERNEL* kernel, unsigned char autoLoop)`（`separate_core.c:4`）：

| 要点 | 说明 |
|---|---|
| 行为 | `do{ getState(context); 遍历全表比较命中则 execute() 并 break；未命中且 onNotFound 非空则 onNotFound(); }while(autoLoop)` |
| 未命中 | `onNotFound != NULL` 调之；为 NULL 则本轮空操作 |
| `autoLoop` | 非 0 死循环永不返回；0 执行一轮返回 |
| [风险] 空指针 | **无** NULL 检查：`kernel`/`getState`/`states` 为空即崩溃；仅 `onNotFound` 判空 |

> [风险] **框架不提供默认未命中回调**：`SEPARATE_DEFAULT_NOT_FOUND_CALLBACK` 由三个部门各自文件内 `static` 定义，职责为把状态复位到安全初态（行政 `ad_state=AD_SLEEP` `ad_process.c:27`；业务 `business_state=WORK_STATUS_INIT` `business_process.c:19`；事件 `event_state=OnWattingOutMsg` `eventCore.c:810`）。漏写即需显式传 NULL。

## 1.6 ptThread Protothreads 协程

来自 Adam Dunkels 的 Protothreads / Contiki（BSD 三句版许可），纯头文件、**无栈**：只保存程序位置（lc），不保存调用栈，跨等待保留的局部变量必须 `static` 或全局。

| 实现文件 | 机制 | `lc_t` | 关键限制 |
|---|---|---|---|
| `lc-switch.h`（默认） | `switch(s){case ...}` + `LC_SET: s=__LINE__; case __LINE__:` | `unsigned short` | [风险] 不能在嵌套 `switch` 内 `LC_SET`；同行不能两个 `LC_SET` |
| `lc-addrlabels.h`（需启用） | GCC `goto *s` + `&&label` | `void*` | [平台相关] 仅 GCC/Clang，非标准 C |

**核心宏**：

| 宏 | 锚点 | 用途 |
|---|---|---|
| `PT_INIT(pt)` | `pt.h:80` | 初始化 lc，调度前必调 |
| `PT_THREAD(name_args)` | `pt.h:100` | 声明返回 char 的协程 |
| `PT_BEGIN(pt)` | `pt.h:115` | 协程入口 |
| `PT_END(pt)` | `pt.h:127` | 收尾，return PT_ENDED |
| `PT_WAIT_UNTIL(pt, cond)` | `pt.h:148` | 阻塞直到 cond 真，否则 return PT_WAITING |
| `PT_WAIT_WHILE(pt, cond)` | `pt.h:167` | cond 真时阻塞 |
| `PT_WAIT_THREAD(pt, thread)` | `pt.h:192` | 等子协程跑完 |
| `PT_SPAWN(pt, child, thread)` | `pt.h:206` | 初始化并等子协程退出 |
| `PT_RESTART(pt)` | `pt.h:229` | 复位重启 |
| `PT_EXIT(pt)` | `pt.h:246` | return PT_EXITED |
| `PT_SCHEDULE(f)` | `pt.h:271` | 调度一次，返回非 0 表示仍运行 |
| `PT_YIELD(pt)` / `PT_YIELD_UNTIL(pt,cond)` | `pt.h:290/310` | 让出一次 / 让出直到 cond |

协程状态码：`PT_WAITING=0`、`PT_YIELDED=1`、`PT_EXITED=2`、`PT_ENDED=3`。

**在本工程的使用**：主体经事件中心二次封装——`EVET_START`（`eventCore.h:95`，建 `static struct pt` 并 `PT_BEGIN`）、`EVET_END`（`:96`，void 版收尾）、`EV_WAIT_UNTIL`（`:99`，不满足 `return ;`）、`EVET_DELAY(ms)`（`:112`，基于 tick 的非阻塞延时，**仅内部员工可用**）。`pt-sem.h` 与 `lc-addrlabels.h` 无使用点，属备用能力。

## 1.7 common/TaskTimer 软定时器

全局滴答变量 `volatile uint32_t arnics_systick`（定义 `dataPlat/dataObj/arnicsPara/arnicsPara.c:11`）。

| 函数（精确签名） | 锚点 | 行为 | 状态 |
|---|---|---|---|
| `uint32_t arnics_getTick(void)` | `TaskTimer.c:5` | 返回当前毫秒滴答 | [实现] |
| `void arnics_systick_handler(void)` | `TaskTimer.c:10` | `arnics_systick++`，供 1ms 中断调用 | [实现][平台相关] |
| `void arnics_addTick(uint32_t addTime)` | `TaskTimer.c:14` | 按差值累加，Win/Linux 端口用 | [实现][平台相关] |
| `void halTimerInterval(tSwTimer* t, uint32_t interval)` | `TaskTimer.c:25` | 设间隔并锚定 start | [实现] |
| `void halTimerRestart(tSwTimer* t)` | `TaskTimer.c:35` | start 重置为当前 tick | [实现] |
| `bool halTimerExpired(const tSwTimer* t)` | `TaskTimer.c:47` | 无符号回绕判定到期 | [实现] |
| `uint32_t halTimerRemainingCorrected(const tSwTimer* t)` | `TaskTimer.c:58` | 显式处理溢出，过期返 0 | [实现] |
| `uint32_t halTimerRemaining(const tSwTimer* t)` | `TaskTimer.c:99` | 简式回绕，不钳零 | [实现] |
| `uint32_t findMinimum(tSwTimer* a, tSwTimer* b, tSwTimer* c, uint32_t d)` | `TaskTimer.c:109` | 取三定时器与默认值最小剩余 | [实现] |

**tSwTimer** — `common/TaskTimer.h:44`：`uint32_t start`（起始滴答）；`uint32_t interval`（间隔 ms，`0xFFFFFFFF` 哨兵表示关闭）。

[风险] 滴答约 49.7 天回绕（软定时器已处理单次回绕）；`halTimerExpired` 的 `(elapsed)+1` 使 interval=0 首 tick 即到期；`findMinimum` 固定 3 个定时器。

---

# 2. routine —— 启动初始化清单

routine 是“架构 → 底层能力”的注册桥，不实现业务：① 用 `ARNICS_GLOBAL_REGISTRY` X-macro 生成可被内核按 department 检索的初始化表与句柄 `arnics_init()`；② 用三段 `tTaskFunc` 清单归并为三个阶段。

## 2.1 全局注册表（全量 3 条，逐字）

锚点 `routine/arnicsTaskManager.c:4`：

```c
#define ARNICS_GLOBAL_REGISTRY(X)                    \
    X("peripheralInit", peripheralInit, INIT_TAG, 1) \
    X("preLoadInit",    preLoadInit,    INIT_TAG, 1) \
    X("deviceInit",     deviceInit,     INIT_TAG, 1)

ARNICS_KERNEL_DECLARE_AND_BUILD_TABLE(arnics_init, ARNICS_GLOBAL_REGISTRY);
```

| # | name（字面量） | func（符号） | department | level |
|---|---|---|---|---|
| 1 | `"peripheralInit"` | `peripheralInit` | `INIT_TAG`(`"init"`) | 1 |
| 2 | `"preLoadInit"` | `preLoadInit` | `INIT_TAG` | 1 |
| 3 | `"deviceInit"` | `deviceInit` | `INIT_TAG` | 1 |

> 注意 X 首参是 **name**（易被误读为 department），部门由第 3 参 `INIT_TAG` 决定。三条同属 `"init"` 部门。`DECLARE_AND_BUILD_TABLE` 一次产出：3 个 extern 原型、静态表、`arnics_init_size=3` 枚举、内核实例 + `arnics_init()` 访问函数。

## 2.2 三段任务清单

| 清单（锚点） | 头文件 extern | 条目数 | TASK_FUNC 实参 | 语义 |
|---|---|---|---|---|
| `initTaskList[]` (`arnicsTaskManager.c:13`) | `arnicsTaskManager.h:13` | 1 | `driver_init` | 外设/底层驱动初始化 |
| `preloadTaskList[]` (`:19`) | `:14` | 1 | `param_init` | 参数与配置预加载 |
| `deviceTaskList[]` (`:26`) | `:15` | 1 | `third_init` | 第三方库初始化 |

三段各 1 项，长度运行时经 `eleof` sizeof 推导，**无 NULL 哨兵**。扩展：在对应清单追加 `TASK_FUNC(xxx),`。

## 2.3 函数全量

| 函数（逐字签名） | 锚点 | 行为 | 状态 |
|---|---|---|---|
| `void peripheralInit(void* argv)` | `:32` | 遍历 `initTaskList` 调 `func()`；argv 不透传 | [实现] |
| `void preLoadInit(void* argv)` | `:46` | 遍历 `preloadTaskList` | [实现] |
| `void deviceInit(void* argv)` | `:61` | 遍历 `deviceTaskList` | [实现] |
| `void driver_init(void)` | `:75` | 函数体为空 | [占位]，待产品填充 |
| `void param_init(void)` | `:79` | 顺序调 `arnics_para_load()`、`system_config_load()`；返回值被丢弃 | [实现][风险] |
| `void third_init(void)` | `:85` | 调 `thirdPartyInit()` | [实现] |

下游符号：`bool arnics_para_load(void)`（`arnicsPara.c:46`）、`bool system_config_load(void)`（`systemConfig.c:31`）、`void thirdPartyInit(void)`（`thirdParty/thirdPartyInit.c:22`）。

辅助宏：`eleof(x)`=`sizeof(x)/sizeof(x[0])`（`Inc/typedef.h:87`，仅对真实数组安全）；`uint8`=`unsigned char`（`typedef.h:22`）。

---

# 3. rtosInterface —— OS 抽象层

业务接触操作系统的**唯一合法边界**：上对业务暴露稳定 C API，下用函数指针表 + 描述符/ops 屏蔽三平台差异。

## 3.1 文件清单

| 文件 | 角色 | 关键产物 |
|---|---|---|
| `rtosInterface/rtosInterfacePublic.h` | 平台无关公共类型 | `BLOCK_DELAY`、`rtosPriority_e`、任务函数原型 |
| `rtosInterface/rtosInterface.h` | 对外 API 总声明 | 任务/延时 + 三组队列与互斥原型 |
| `rtosInterface/rtosInclude.h` | 聚合头 | include `entry_rtos_api.h` |
| `rtosInterface/entry_rtos_api.h` | OSAL 函数指针表定义 | `tRTOSEntry`、40 个 typedef 与转发宏 |
| `rtosInterface/entry_rtos_api.c` | OSAL 表实例化 | `const tRTOSEntry entry_rtos_list`（MCU 入段） |
| `rtosInterface/rtosTask.c` | init 入口 + 任务壳 | `arnics_task_init`、`Start*Task` |
| `rtosInterface/queue/queue_defs.h` | 队列清单 X-macro | `QUEUE_TABLE`、`queue_id_t` |
| `rtosInterface/queue/queue_port.h/.c` | 队列描述符/ops、注册表 | `queue_t`、`queue_ops_t`、`queue_get`、`queue_init_all` |
| `rtosInterface/queue/compat_queue.c` | 统一队列收发 API | 24 个 `rtos*`/`Check*` 桥接函数 |

## 3.2 OSAL 函数指针表

拼装三宏（`Inc/typedef.h`）：`T_TYPEDEF(name)`→`(*p##name)`（`typedef.h:214`）；`T_STRUCT_MEMBER(name)`→`p##name t_##name`（`:215`）；`INIT_MEMBER(name)`→`.t_##name =(&name)`（`:220`）。

调用重写：业务写 `rtosThreadDelay(ms)`，预处理经 `RTOS_MICRODEF` 改写为 `(&entry_rtos_list)->t_rtosThreadDelay(ms)`。切平台只换 backend，业务零改动。

[平台相关] MCU 下表加 `__attribute__((section("._entry_rtos_api")))`（`entry_rtos_api.c:47`）。

### tRTOSEntry 全字段（40 个函数指针，成员名 `t_<名>`）

**A. 内核/任务/延时（8）**

| 业务名 | 逐字签名 | 用途 |
|---|---|---|
| `arnics_task_init` | `void (void)` | 统一初始化入口 |
| `cpuInfo` | `void (void)` | 打印/获取 CPU 信息 |
| `rtosTaskSuspendAll` | `void (void)` | 挂起调度器/进入临界 |
| `rtosTaskResumeAll` | `void (void)` | 恢复调度器 |
| `rtosThreadDelayUntil` | `void (uint32_t time)` | 绝对时刻延时 |
| `rtosThreadDelay` | `void (uint32_t ms)` | 相对毫秒延时 |
| `rtosTaskCreate` | `void (char* name, rtosPriority_e priority, void* func, uint32_t stackSize, void* arg)` | 创建任务 |
| `rtosTaskSelfDelete` | `void (void)` | 删除自身任务 |

**B. 行政 AD（10）**：`rtosAdGetMsg`/`rtosAdSendMsg`/`rtosTakeMsgFromAd`/`rtosDeliverMsgToAd`（均 `bool (void* msg, uint32_t delay)`）；`TakeAdMsgQueueMutex(time_t)`→bool、`ReleaseAdMsgQueueMutex(void)`；`CheckAdRspMesgNum`/`CheckAdReqMesgNum`→uint32；`PeekAdRspMesg(void*)`→bool；`CheckAdQueueSpacesAvailable(void)`→bool。

**C. 事件 Eventos（11）**：`rtosEventosGetMsg`/`rtosEventosSendMsg`/`rtosTakeMsgFromEventos`/`rtosDeliverMsgToEventos`（`bool(void*,uint32)`）；`TakeEventosMsgQueueMutex(time_t)`/`ReleaseEventosMsgQueueMutex(void)`；`TakeEventosMutex(time_t)`/`ReleaseEventosMutex(void)`；`CheckEventRspMesgNum`→uint32；`PeekEventRspMesg(void*)`→bool；`CheckEventQueueSpacesAvailable(void)`→bool。

**D. 媒体 Media（11）**：`rtosMediaGetMsg`/`rtosMediaSendMsg`/`rtosTakeMsgFromMedia`/`rtosDeliverMsgToMedia`（`bool(void*,uint32)`）；`TakeMediaMutex(time_t)`/`ReleaseMediaMsgQueueMutex(void)`（命名不对称）；`CheckMediaRspMesgNum`/`CheckMediaReqMesgNum`→uint32；`PeekMediaRspMesg(void*)`→bool；`CheckMediaQueueSpacesAvailable(void)`→bool。

> [风险] `entry_rtos_api.c` 顶部与成员前的 `#undef` 是为让 `INIT_MEMBER` 的 `&name` 取到 backend 真实函数而非宏自身，修改须保留 undef 顺序。

## 3.3 公共类型

**BLOCK_DELAY** — `rtosInterfacePublic.h:9`：`#define BLOCK_DELAY 0xffffffffUL`，永久阻塞哨兵。

**rtosPriority_e** — `rtosInterfacePublic.h:11`，平台无关相对等级：

| 枚举 | 值 | | 枚举 | 值 |
|---|---|---|---|---|
| `rtosPriorityIdle` | -3 | | `rtosPriorityAboveNormal` | +1 |
| `rtosPriorityLow` | -2 | | `rtosPriorityHigh` | +2 |
| `rtosPriorityBelowNormal` | -1 | | `rtosPriorityRealtime` | +3 |
| `rtosPriorityNormal` | 0 | | `rtosPriorityError` | 0x84 |

到各平台原生优先级的映射全部下沉 backend（Linux 恒返回 0 被忽略，[风险]）。

## 3.4 统一队列抽象（仿 Zephyr）

**queue_t** — `queue/queue_port.h:19`：

| 字段 | 类型 | 含义 |
|---|---|---|
| `name` | `const char*` | 队列名（X-macro `#name`） |
| `item_size` | `uint32_t` | 单元素字节数 |
| `len` | `uint32_t` | 队列深度 |
| `handle` | `void*` | 平台句柄，初始 NULL，`queue_init_all` 回填 |
| `ops` | `const queue_ops_t*` | 当前平台操作集 |

**queue_ops_t** — `queue/queue_port.h:29`：

| 成员 | 逐字签名 | 语义 |
|---|---|---|
| `create` | `void* (*create)(uint32_t item_size, uint32_t len)` | 创建队列返回句柄 |
| `send` | `bool (*send)(void* q, const void* item, uint32_t delay)` | 入队 |
| `recv` | `bool (*recv)(void* q, void* out, uint32_t delay)` | 出队 |
| `peek` | `bool (*peek)(void* q, void* out)` | 窥探队首 |
| `count` | `uint32_t (*count)(void* q)` | 当前元素数 |

> [风险] ops 无 reset/destroy/空查询；桥接函数均三重空指针防御。

### QUEUE_TABLE 全量队列（`queue_defs.h:23`）

X 形参 `(name, len, size)`：

| name | len（深度） | size（元素） | 生成枚举 |
|---|---|---|---|
| `AD_REQ` | 1 | `sizeof(adMessage_t)` | `QUEUE_ID_AD_REQ` |
| `AD_RSP` | 1 | `sizeof(adMessage_t)` | `QUEUE_ID_AD_RSP` |
| `EVENTOS_REQ` | 3 | `sizeof(message_t)` | `QUEUE_ID_EVENTOS_REQ` |
| `EVENTOS_RSP` | 3 | `sizeof(message_t)` | `QUEUE_ID_EVENTOS_RSP` |
| `MEDIA_REQ` | 3 | `sizeof(mediaMessage_t)` | `QUEUE_ID_MEDIA_REQ` |
| `MEDIA_RSP` | 3 | `sizeof(mediaMessage_t)` | `QUEUE_ID_MEDIA_RSP` |

消费点：`queue_defs.h:34` 生成枚举 `queue_id_t`（6 ID + 哨兵 `QUEUE_ID_COUNT`）；`queue_port.c:29` 生成 `g_queues[]` 描述符（形参刻意重命名为 `queue_name/queue_len/queue_size` 防污染）。

`queue_init_all()`（`queue_port.c:42`）遍历调 `ops->create` 回填 handle；`queue_get(id)`（`:36`）返回描述符，越界返回 NULL。[风险] 不检查 create 返回 NULL。

## 3.5 compat_queue.c 桥接函数（24 个）

统一模式：`queue_get(id)` → 三重防御 → 调 ops。命名语义：`GetMsg`/`DeliverMsgToX`→ REQ；`SendMsg`/`TakeMsgFromX`→ RSP。

| 域 | 函数（队列 ID / ops / 锚点） |
|---|---|
| AD（8） | `rtosAdGetMsg`(AD_REQ/recv/:24)、`rtosAdSendMsg`(AD_RSP/send/:31)、`rtosTakeMsgFromAd`(AD_RSP/recv/:38)、`rtosDeliverMsgToAd`(AD_REQ/send/:45)、`CheckAdRspMesgNum`(:52)、`CheckAdReqMesgNum`(:59)、`PeekAdRspMesg`(:66)、`CheckAdQueueSpacesAvailable`(:73) |
| Eventos（7） | `rtosEventosGetMsg`(:78)、`rtosEventosSendMsg`(:85)、`rtosTakeMsgFromEventos`(:92)、`rtosDeliverMsgToEventos`(:99)、`CheckEventRspMesgNum`(:106)、`PeekEventRspMesg`(:113)、`CheckEventQueueSpacesAvailable`(:120) |
| Media（8） | `rtosMediaGetMsg`(:125)、`rtosMediaSendMsg`(:132)、`rtosTakeMsgFromMedia`(:139)、`rtosDeliverMsgToMedia`(:146)、`CheckMediaRspMesgNum`(:153)、`CheckMediaReqMesgNum`(:160)、`PeekMediaRspMesg`(:167)、`CheckMediaQueueSpacesAvailable`(:174) |

> [风险/边界] **6 个跨部门互斥量函数不在 compat_queue.c**，而由各平台 `mutex_*.c` 各提供一份 + `compat_init_mutexes()`，新增平台须手工补齐。队列存在新旧两条路径（OSAL 表指向 backend 同名函数 vs compat 走 queue_t），最终链入哪份由构建决定。

---

# 4. centerEvent —— 事件中心（最复杂部门）

事件中心是框架的“消息总线 + 执行调度器”。调用方把“事件位 + 可选消息体”投递给事件中心线程，事件中心以三态 FSM 运行，按**雇佣工 → 外部员工 → 内部员工**固定顺序分发回调，再把结果回填响应队列，调用方凭消息 ID 取回。事件模块版本 `EVENT_VERSION "1.0.4"`（`eventCore.h:42`）。

## 4.1 文件清单

| 文件 | 职责 | 状态 |
|---|---|---|
| `centerEvent/centerEvent.h` | 事件位图、`messge_deliver_t`、`messageUnion_u`、`eventFlag_t`、`message_t` | [实现] |
| `centerEvent/entry_event_api.h/.c` | 对外接口结构 `tEVENTEntry`、`entry_event_list`（MCU 入 `._entry_event_api`） | [实现] |
| `centerEvent/eventProcess/eventCore.h` | 注册/映射结构、状态枚举 `EVENT_STATE`、协程延时宏、函数声明 | [实现] |
| `centerEvent/eventProcess/eventCore.c` | **全部核心逻辑**：建表、位图、三态 FSM、雇佣任务、收发 API | [实现] |
| `centerEvent/eventProcess/eventList.h` | **产品注册入口**：雇佣常量、`REGISTER_ENTRIES`、`HIRD_EMPLOY_STATIC_REFERENCE` | [扩展点]，默认仅 NULL |
| `centerEvent/eventProcess/eventList.c` | 仅 include + MCU pragma | [占位] |

## 4.2 注册 X-macro（产品唯一必填扩展点）

`REGISTER_ENTRIES`（`eventList.h:50`）当前仅一条哨兵：

```c
#define REGISTER_ENTRIES \
    X(NULL, EVENT_EXTERNAL_EMPLOY, false)
```

X 形参（以 eventCore.c 真实消费为准）顺序固定为 3 个：

| 位 | 形参 | 含义 |
|---|---|---|
| 1 | `func` | 回调函数名；一名四用：`#func` 字符串、回调指针、`offsetof(...,func##_msg)`、`sizeof(func##_msg_t)` |
| 2 | `employ_kind` | 雇佣类型，决定调度方式 |
| 3 | `needRsp` | 是否回填响应队列 |

建表 X（`eventCore.c:29`）：`#define X(func, employ_kind, needRsp) {#func, func, employ_kind, offsetof(messge_deliver_t, func##_msg), (sizeof(func##_msg_t)), needRsp},`。

> **命名即路由**：产品必须在 `messge_deliver_t` 内存在同名字段 `func##_msg`，且类型名为 `func##_msg_t`，否则编译失败。形参名不得改（消费点写死 `func`），亦不可命名为 `name/len/size` 与字段冲突。

**消费点**：`eventCore.c:19` 计数 → `COUNT_TOTAL_ENTRIES`（默认 1）；`:29` 建 `registerTable[]`；`:57` 声明 `events[]`。

**HIRD_EMPLOY_STATIC_REFERENCE**（`eventList.h:55`）：`#define ... Y(NULL, rtosPriorityNormal, 0)`，Y 形参为雇佣函数名 / 优先级 / 栈大小，消费于 `eventCore.c:293` 建 `stack_ref[]`。未登记的雇佣事件运行时回退默认栈 256 / Normal（[风险] MCU 易溢出）。

## 4.3 雇佣类型常量（`eventList.h:37`，#define 整型，非 enum）

| 常量 | 值 | 含义 | 调度上下文 |
|---|---|---|---|
| `EVENT_INTERNAL_EMPLOY` | 1 | 内部员工：空闲轮询 + 收请求带参执行；唯一允许 `EVET_DELAY` | 主任务 |
| `EVENT_EXTERNAL_EMPLOY` | 2 | 外部员工：消息驱动带参执行一次 | 主任务 |
| `EVENT_HIRED_EMPLOY` | 3 | 雇佣工：每次新建独立任务；同名拒绝重入 | 独立任务 |

## 4.4 事件位与消息结构

位图常量（`centerEvent.h:10`）：`EVENT_MAX_EMPLOYEES=128`、`EVENT_FLAG_WORD_BITS=32`、`EVENT_FLAG_WORDS=4`；`eventBits_t` 含 `uint32_t words[4]`。事件位号 = 注册表下标，字=`index/32`、位=`index%32`。

**NULL_msg_t**（`centerEvent.h:24`）：`bool illegal_msg`（标记异常）。

**messge_deliver_t**（`centerEvent.h:37`，类型名 `messge` 为源码拼写）：首字段 `NULL_msg_t NULL_msg`，其后为产品扩展的各 `xxx_msg`。

**messageUnion_u**（`centerEvent.h:46`）：经 `SMALLOC(messge_deliver_t, message_deliver, MAX_MESSAGE_LENGTH)` 生成“投递体 + 定长缓冲”联合；`MAX_MESSAGE_LENGTH=40`（`:23`），投递体超 40 字节触发编译错误（编译期护栏）。

**eventFlag_t**（`centerEvent.h:51`）——调用方栈上构造：`eventBits_t event_flag`；`eventBits_t msg_flag`（决定回调是否收到非 NULL 参数）；`messageUnion_u msg`。辅助宏 `SET_MESSAGE(para,lambda)`。

**message_t**（`centerEvent.h:59`）——队列中按值传输的帧：`time_t ID_Ts`；`eventBits_t eventflag`；`eventBits_t msgflag`；`messageUnion_u message_union`。

> 偏移一致性：注册时 `offsetof`/`sizeof` 写入映射，执行与回拷贝均按同一偏移寻址；框架不做运行时越界校验（[风险]）。

## 4.5 函数全量

| 函数（精确签名） | 锚点 | 状态 |
|---|---|---|
| `static inline bool eventBitsIsEmpty(const eventBits_t* bits)` | `eventCore.h:43` | [实现] |
| `static uint32_t getRegisterTableNum(void)` | `eventCore.c:23` | [实现] |
| `static void execute_event_func(const char* name, int employ_kind, void* argv)` | `eventCore.c:40` | [实现] |
| `uint32_t combination(uint32_t n, uint32_t k)` | `eventCore.c:64` | [实现] 无调用（死代码） |
| `uint32_t update_combination_id(uint32_t event_num, uint32_t current_id)` | `eventCore.c:83` | [实现] 无调用 |
| `void id_to_event_combination(uint32_t id, uint32_t* output, uint32_t* count)` | `eventCore.c:213` | [实现] 无调用 |
| `void event_list_register(void)` | `eventCore.c:255` | [实现] |
| `void event_init(void)` | `eventCore.c:269` | [实现] |
| `void hird_employ(void* argument)` | `eventCore.c:302` | [实现] |
| `void hird_employ_no_argv(void* argument)` | `eventCore.c:315` | [实现] |
| `void event_hird_employ_task(uint8_t j, void* argv)` | `eventCore.c:328` | [实现] |
| `void hird_employ_message_handle(size_t mapping_id, messge_deliver_t* cache)` | `eventCore.c:390` | [实现] |
| `static bool eventBitsTestIndex(const eventBits_t* bits, uint32_t index)` | `eventCore.c:411` | [实现] |
| `static void eventBitsToIndices(const eventBits_t* bits, uint32_t* output, uint32_t* count)` | `eventCore.c:420` | [实现] |
| `void event_exec(const eventBits_t* ef, const eventBits_t* mf, messge_deliver_t* argv)` | `eventCore.c:432` | [实现] |
| `void event_internal_exec(void)` | `eventCore.c:478` | [实现] |
| `static int getRegisterEntryIndex(const char* name)` | `eventCore.c:488` | [实现] |
| `bool add_event_flag(eventFlag_t* ef, const char* name, bool ismsg)` | `eventCore.c:510` | [实现] |
| `bool set_event_flag(eventFlag_t* ef, const char* name, bool ismsg)` | `eventCore.c:533` | [实现] |
| `_WEAK void onWaittingOutMessage(void)` | `eventCore.c:560` | [实现][扩展点 weak] |
| `_WEAK void eventAction(void)` | `eventCore.c:590` | [实现][扩展点 weak] |
| `_WEAK void onResetState(void)` | `eventCore.c:602` | [实现][扩展点 weak] |
| `uint32_t SendEventCallToEventCenter(eventFlag_t eventflag, time_t wait)` | `eventCore.c:674` | [实现] |
| `bool GetResponseMessageFromEventCenter(time_t ID, time_t wait, void* argv)` | `eventCore.c:714` | [实现] |
| `void event_process(void)` | `eventCore.c:821` | [实现] |

## 4.6 entry_event_api 公开 API

`entry_event_list`（`entry_event_api.c:14`）经 `EVENT_MICRODEF(name)` 间接调用：

| 用户宏 | 函数指针类型 | 用途 |
|---|---|---|
| `event_process` | `void (*)(void)` | 线程入口 |
| `SendEventCallToEventCenter` | `uint32_t (*)(eventFlag_t, time_t)` | 投递请求返回 ID（0=失败） |
| `GetResponseMessageFromEventCenter` | `bool (*)(time_t, time_t, void*)` | 按 ID 取响应 |
| `add_event_flag` | `bool (*)(eventFlag_t*, const char*, bool)` | 追加事件（不清旧位） |
| `set_event_flag` | `bool (*)(eventFlag_t*, const char*, bool)` | 清位后仅设该事件 |

## 4.7 雇佣任务内存所有权

| 场景 | 分配者 | 释放者 / 时机 |
|---|---|---|
| 雇佣工 `needRsp=false` | 事件中心 | **任务自己**回调后 `arnicsFree`（`eventCore.c:310`） |
| 雇佣工 `needRsp=true` | 事件中心 | **主循环** `hird_employ_message_handle`（`:408`） |
| 内部/外部员工 | 无独立分配 | 在 `mesg_cache` 上按偏移调用，缓存由 FSM memset 复用 |

> [风险] 超时/创建失败返回路径中已 malloc 的参数块缺可靠回收（`eventCore.c:374`），存在泄漏与重复触发竞争。

## 4.8 响应关联

- ID 生成：`SendEventCallToEventCenter` 持 `TakeEventosMutex` 期间 `msg.ID_Ts = ++global_id_counter`（从 1 自增），失败返回 0。
- 请求队列 `QUEUE_ID_EVENTOS_REQ`；响应队列 `QUEUE_ID_EVENTOS_RSP`。
- `GetResponseMessageFromEventCenter` 逐个弹出按 `ID_Ts` 匹配（不匹配塞回队尾），支持 wait=0 / 正预算（10ms 粒度）/ `BLOCK_DELAY` 永久。[风险] 队满塞回可失败丢消息；返回 0 与 ID=0 不可区分。

---

# 5. 其余五个部门

## 5.1 部门总表

| 部门 | 目录 | process 锚点 | 设计周期 | 状态 |
|---|---|---|---|---|
| 行政管理 | `centerAdministrative` | `ad_process` `ad_process.c:35` | 100ms | 框架[实现]，状态体[占位] |
| 决策层 | `centerBusiness` | `business_process` `business_process.c:25` | 1000ms | [占位/扩展点] |
| 媒体中心 | `centerMedia` | `media_process` `media_process.c:15` | 1000ms | [占位]，策略[扩展点] |
| 督察中心 | `centerGuard` | `guard_process` `guard_process.c:24` | 1000ms | tick 巡检[实现]，其余[占位] |
| 控制台 | `centerConsole` | `console_process` `console_process.c:7` | 100ms | [占位] |

> [风险] 除 guard 外，各 process 内部自带 `while(1)`（或 separateSM `autoLoop=1`），任务壳外层 `rtosThreadDelay` 永不执行；当前不存在真实的 100/1000ms 调度节拍。

## 5.2 部门契约（统一三段式）

| 段 | 文件 | 职责 |
|---|---|---|
| 聚合头 | `center*.h` | 消息结构、状态枚举等数据契约 |
| 入口表 | `entry_*_api.h/.c` | 函数指针结构 `t*Entry` + 同名宏转发 |
| 内部实现 | `*_process.c`（+策略） | 真实状态机/行为、内部静态状态 |

入口表机制（`Inc/typedef.h:214`）：调用方写 `ad_process()` 编译为 `entry_ad_list.t_ad_process()`。[风险] `entry_*_api.c` 内 `#undef 函数名` 后再 include `*_process.h`，须保留 undef 顺序防宏自污染。任务层只 include `entry_*_api.h` 并调 `*_process()`，不碰部门内部状态。三平台均无条件创建全部 6 个业务任务（含控制台）。

## 5.3 centerAdministrative 行政管理

**数据契约**（`centerAdministrative.h`）：`adMessage_t`（`:11`）含 `time_t ID_Ts`（`:13`）、`uint32_t sleepTime_ms`（`:14`）；枚举 `administrativePart_t`（`:17`）当前仅 `AD_SLEEP`（`:19`）。

**entry 暴露**（`entry_ad_list` `entry_ad_api.c:13`）：

| 对外宏 | 精确签名 | 真实锚点 | 状态 |
|---|---|---|---|
| `ad_process` | `void ad_process(void)` | `ad_process.c:35` | [实现] |
| `readAdReq` | `bool readAdReq(adMessage_t* msg, time_t wait)` | `ad_process.c:50` | [实现]，无调用方 |
| `SendMsgToAdCenter` | `void SendMsgToAdCenter(adMessage_t* message)` | `ad_process.c:78` | [实现]，无调用方 |

**状态机装配**：状态变量 `ad_state=AD_SLEEP`（`ad_process.c:7`）；表 `adList[]`（`:22`）当前仅 `SEPARATE_DEFINE_STATE(AD_SLEEP, sleep_process)`；未命中回调复位 `AD_SLEEP`（`:27`）；`SEPARATE_INIT_KERNEL(...)`（`:32`）；`ad_process` 调 `SEPARATE_RUN_KERNEL(1)`（`:35`）。唯一状态函数 `sleep_process`（`ad_process.c:14`）为 `while(1){ rtosThreadDelay(1000); }`，不读消息、不改状态。当前无任何状态迁移。

**消息收发**：

| 函数 | 真实行为 | 锚点 |
|---|---|---|
| `readAdReq` | 队列空返回 false；取互斥后 `rtosAdGetMsg(msg,0)`；成败均释放互斥 | `ad_process.c:50` |
| `SendMsgToAdCenter` | 取互斥（`BLOCK_DELAY`）；队满丢最旧；`ID_Ts=++global_ad_id_counter`；投递；释放 | `ad_process.c:78` |

底层队列：`rtosAdGetMsg`/`rtosDeliverMsgToAd`→`QUEUE_ID_AD_REQ`；`rtosAdSendMsg`→`QUEUE_ID_AD_RSP`。队列深度仅 1。[风险] `ID_Ts` 仅发送侧写入，应答队列无调用方，请求-应答闭环未建立，且整条链路当前无人生产、无人消费。

## 5.4 centerBusiness 决策层

枚举 `wisdomStackPart_e`（`centerBusiness.h:11`）当前仅 `WORK_STATUS_INIT=0`。entry 仅暴露 `void business_process(void)`（`entry_business_api.c:8`）。装配同行政：状态变量 `business_state=WORK_STATUS_INIT`（`business_process.c:6`）；表 `BusinessList`（`:14`）仅 `business_init`；`business_init`（`:34`）为 `while(1){ rtosThreadDelay(1000); }`。无业务编排、无消息、无实质调用，整体 [占位/扩展点]。

## 5.5 centerMedia 媒体中心

**消息结构** `mediaMessage_t`（`centerMedia.h:10`）：`time_t ID_Ts`；`char buf[20]`；`int length`。无状态枚举。

**entry**：

| 对外宏 | 精确签名 | 锚点 | 状态 |
|---|---|---|---|
| `media_process` | `void media_process(void)` | `media_process.c:15` | [占位] |
| `readMediaReq` | `bool readMediaReq(mediaMessage_t* msg, time_t wait)` | `media_process.c:33` | [实现]，无调用方 |
| `SendMsgToMediaCenter` | `void SendMsgToMediaCenter(mediaMessage_t* message)` | `media_process.c:61` | [实现]，无调用方 |

`media_process` 为 `while(1){ rtosThreadDelay(1000); }`，**无策略选择**，不调用策略文件。消息队列与行政同构（`QUEUE_ID_MEDIA_REQ`），无生产者/消费者。[风险] `SendMsgToMediaCenter` 中 `oldMessage` 未初始化。

**mediaStrategy 策略文件**（均参与编译但无调用点）：

| 文件 | 函数 | 内容 | 状态 |
|---|---|---|---|
| `mediaStrategy/media_EventDrive.c:8` | `void processEventDrivenMode(void)` | 空 `while(1)`（无延时） | [占位] |
| `mediaStrategy/media_alwaysOn.c:8` | `void processAlwaysOnMode(void)` | 空 `while(1)`（无延时） | [占位] |

[风险] `media_EventDrive.c:3` 的 MCU pragma 多一个右括号，移 MCU 会编译失败；两策略体无延时，一旦调用占满 CPU。

## 5.6 centerGuard 督察中心

无 `centerGuard.h`、无消息结构、无心跳 API。entry 仅暴露 `void guard_process(void)`（`entry_guard_api.c:8`）。

`guard_process`（`guard_process.c:24`）为 `while(1){ arnics_sys_tick_check(); rtosThreadDelay(1000); }`；`arnics_sys_tick_check`（`:10`）比较 `arnics_getTick()` 与上次，相等则 `UFLOG_ERR` 报警。

[风险] **能力边界**：只检测全局系统节拍是否在走；**不喂硬件/软件看门狗、不接任务心跳、不监测内存/CPU、不做重启/复位**；任务卡死但 systick 仍走时无感知；报警仅一条日志。看门狗/心跳/分级恢复均 [占位/扩展点]。

## 5.7 centerConsole 控制台

entry 仅暴露 `void console_process(void)`（`entry_console_api.c:9`）；`console_process`（`console_process.c:7`）为 `while(1){ rtosThreadDelay(1000); }`，无命令读写/解析/回显。

[风险] **`_USE_CONSOLE_` 名存实亡**：全树无任何 `#if defined(_USE_CONSOLE_)` 守卫，控制台任务三平台均无条件创建，无法用该宏关闭。如需可裁剪，应在任务创建处与头文件补真正守卫。

---

# 6. dataPlat —— 数据平台

把全系统的运行参数 / 配置 / 状态抽象为一张表驱动、按索引 O(1) 访问、带权限位、可持久化、可 JSON 远程读写的统一数据平面。业务不直接持变量地址，而经 `DATA(ID)` 或字符串 `key` 间接访问。

## 6.1 分层与文件

严格四层单向：`dataApi → dataCore → dataManager → dataObj`。

| 层 | 文件 | 职责 |
|---|---|---|
| API | `dataApi/dataApi.h`、`dataPublic.h` | `DATA_PTR/GET/SET` 宏、强类型左值宏 |
| 核心 | `dataCore/dataCore.c/.h`、`dataStruct.h` | 按索引 memcpy 访问、`dataParaList_t` 模型地基 |
| 管理 | `dataManager/dataManagerList.*`、`dataStore.*`、`dataEvent.*`、`dataJson.*` | 公有列表、持久化、事件位、struct↔JSON |
| 对象 | `dataObj/dataObj.c/.h`、`dataClass.h`、三域目录 | X-macro 索引枚举、`para_table`、`dataplat_instance` |

`dataPlatInclude.h` 依次引入 dataApi → dataPublic → dataJson → dataEvent。三域结构体分离：公有头经 `DATA_PUBLIC_STRUCT`，全部经 `DATA_ALL_STRUCT`。

## 6.2 数据对象模型

**dataParaList_t**（`dataCore/dataStruct.h:40`）：

| 字段 | 类型 | 含义 |
|---|---|---|
| `auth` | `uint32_t` | 权限位 R/W/S 按位或，NA=0 |
| `index` | `uint32_t` | 枚举索引（X-macro index 实参） |
| `type` | `dataType_e` | 主类型 |
| `sub_type` | `dataType_e` | 子类型（字符串元素 TYPE_CHAR，其余 TYPE_NULL） |
| `pVar` | `void*` | 变量地址 |
| `len` | `uint32_t` | 字节长度 sizeof |
| `key` | `const char*` | JSON/远程键名（最稳定契约） |

**dataPlatInstance_t**（`dataStruct.h:51`）：`dataParaList_t* para_table`；`uint32_t max_count`。

**dataType_e**（`dataStruct.h:14`，共 21 值，0..20）：

| 值 | # | | 值 | # |
|---|---|---|---|---|
| `TYPE_NULL` | 0 | | `TYPE_DOUBLE` | 10 |
| `TYPE_INT8` | 1 | | `TYPE_BOOL` | 11 |
| `TYPE_UINT8` | 2 | | `TYPE_CHAR` | 12 |
| `TYPE_INT16` | 3 | | `TYPE_INT` | 13 |
| `TYPE_UINT16` | 4 | | `TYPE_STRING` | 14 |
| `TYPE_INT32` | 5 | | `TYPE_ARRAY` | 15 |
| `TYPE_UINT32` | 6 | | `TYPE_SIZE_T` | 16 |
| `TYPE_INT64` | 7 | | `TYPE_PTR` | 17 |
| `TYPE_UINT64` | 8 | | `TYPE_STRUCT` | 18 |
| `TYPE_FLOAT` | 9 | | `TYPE_ENUM`/`TYPE_UNION` | 19/20 |

**权限位**（`dataStruct.h:8`）：`NA=0`；`R=0x01`（可读）；`W=0x02`（可写）；`S=0x04`（可保存，**当前无消费点**）；由 `RW_MASK(x)=1<<x` 生成。

## 6.3 dataClass.h X-macro 调度

`dataClass.h` 本身不定义条目，按开关宏分发：`DATA_ALL_STRUCT`（include 三域完整头）、`DATA_CLASS`（展开三行 ENTRIES）、`DATA_PUBLIC_STRUCT`（include Public 头）、`DATA_LIST`（声明三公有列表）、`DATA_LIST_INSTANCE`（实例化三表 + NumGet）。

X 形参固定 7 个：`#define X(auth, index, type, subtype, var, len, key)`。表初始化消费为 `{auth,index,type,subtype,var,len,key},`（第 5 参 `var` 按位置填入字段 `pVar`，命名不同但位置正确）。

**消费生成物**：

| 位置 | 产物 | 数量 |
|---|---|---|
| `dataObj.h:16` | 枚举 `dataPlatParaIndex_e` + `MAX_COUNT` | 16 +1 |
| `dataObj.c:10` | `static dataParaList_t para_table[]` | 16 |
| `dataClass.h:27/32/37` | `unity_system_paralist` / `unity_global_cfg_paralist` / `unity_global_status_paralist` | 5 / 10 / 1 |

枚举值（index 显式给定）：`arnics_start=0, arnics_systick=1, sys_sleep_status=2, sys_allow_sleep=3, virtual_environment=4, g_system_status=5, g_system_cfg=6, device_name=7, server_url=8, server_port=9, update_url=10, update_port=11, mqtt_key=12, mqtt_secret=13, mqtt_keep_alive=14, mqtt_connect_timeout=15, MAX_COUNT=16`。三域 index 区间不重叠。

## 6.4 X-macro 全部条目

### ARNICS_PARA_ENTRIES（`arnicsParaPublic.h:46`，5 条）

| auth | index | type | subtype | var | len | key |
|---|---|---|---|---|---|---|
| `R\|W` | `arnics_start` | `TYPE_BOOL` | `TYPE_NULL` | `&arnics_start` | `sizeof(bool)` | `"arnics_start"` |
| `R\|W` | `arnics_systick` | `TYPE_UINT32` | `TYPE_NULL` | `&arnics_systick` | `sizeof(uint32_t)` | `"arnics_systick"` |
| `R` | `sys_sleep_status` | `TYPE_UINT32` | `TYPE_NULL` | `&sys_sleep_status.working_status` | `sizeof(sleepStatus_t)` | `"sys_sleep_status"` |
| `R\|W` | `sys_allow_sleep` | `TYPE_BOOL` | `TYPE_NULL` | `&sys_allow_sleep` | `sizeof(bool)` | `"sys_allow_sleep"` |
| `R\|W` | `virtual_environment` | `TYPE_UINT8` | `TYPE_NULL` | `&virtual_environment` | `sizeof(uint8_t)` | `"virtual_environment"` |

### SYSTEM_STATUS_ENTRIES（`systemStatusPublic.h:24`，1 条）

`NA | g_system_status | TYPE_STRUCT | TYPE_NULL | &g_system_status | sizeof(systemStatus_t) | "g_system_status"`

### SYSTEM_CFG_ENTRIES（`systemConfigPublic.h:31`，10 条）

| auth | index | type | subtype | var | len | key |
|---|---|---|---|---|---|---|
| `NA` | `g_system_cfg` | `TYPE_STRUCT` | `TYPE_NULL` | `&g_system_cfg` | `sizeof(g_system_cfg)` | `"g_system_cfg"` |
| `R\|W` | `device_name` | `TYPE_STRING` | `TYPE_CHAR` | `g_system_cfg.device_name` | `sizeof(...[20])` | `"device_name"` |
| `R\|W` | `server_url` | `TYPE_STRING` | `TYPE_CHAR` | `g_system_cfg.server_url` | `[128]` | `"server_url"` |
| `R\|W` | `server_port` | `TYPE_UINT16` | `TYPE_NULL` | `&g_system_cfg.server_port` | 2 | `"server_port"` |
| `R\|W` | `update_url` | `TYPE_STRING` | `TYPE_CHAR` | `g_system_cfg.update_url` | `[128]` | `"update_url"` |
| `R\|W` | `update_port` | `TYPE_UINT16` | `TYPE_NULL` | `&g_system_cfg.update_port` | 2 | `"update_port"` |
| `R\|W` | `mqtt_key` | `TYPE_STRING` | `TYPE_CHAR` | `g_system_cfg.mqtt_key` | `[36]` | `"mqtt_key"` |
| `R\|W` | `mqtt_secret` | `TYPE_STRING` | `TYPE_CHAR` | `g_system_cfg.mqtt_secret` | `[36]` | `"mqtt_secret"` |
| `R\|W` | `mqtt_keep_alive` | `TYPE_UINT16` | `TYPE_NULL` | `&g_system_cfg.mqtt_keep_alive` | 2 | `"mqtt_keep_alive"` |
| `R\|W` | `mqtt_connect_timeout` | `TYPE_UINT16` | `TYPE_NULL` | `&g_system_cfg.mqtt_connect_timeout` | 2 | `"mqtt_connect_timeout"` |

[风险] 字符串 var 为数组名首地址（无 `&`），数值为 `&member`；结构容器 `g_system_cfg`/`g_system_status` 权限 NA，远程不可整体读写，只能逐字段访问。

## 6.5 dataplat_instance 与业务宏

`dataObj.c`：`static dataParaList_t para_table[] = { #include "dataClass.h" };`，`const dataPlatInstance_t dataplat_instance = { para_table, MAX_COUNT };`（`:23`）。无运行时注册接口，编译期静态聚合。

业务宏（`dataApi.h:13`）：`DATA_PTR(ID)`→`dataParaGetPtrEx(...)`；`DATA_GET(ID,OUT,LEN)`→`dataParaGetEx(...)`；`DATA_SET(ID,IN,LEN)`→`dataParaSetEx(...)`。强类型左值宏（`dataPublic.h`）：`arnics_start`、`virtual_environment`、`g_system_cfg` 等。

## 6.6 函数全量

**核心层**：

| 签名（逐字） | 锚点 | 行为 | 状态 |
|---|---|---|---|
| `void* dataParaGetPtrEx(const dataPlatInstance_t* ins, uint32_t id)` | `dataCore.c:9` | assert id<max，返回 `pVar` | [实现] |
| `bool dataParaGetEx(const dataPlatInstance_t* ins, uint32_t id, void* out, uint32_t buf_len)` | `dataCore.c:15` | 按 min 拷出 | [实现][风险] |
| `bool dataParaSetEx(const dataPlatInstance_t* ins, uint32_t id, const void* data, uint32_t len)` | `dataCore.c:34` | 按 min 拷入，支持部分写 | [实现][风险] |
| `bool dataAuthCheck(void)` | `dataCore.c:52` | 恒 true | [占位] |

[风险] Get/Set 长度语义不对称：缓冲大于字段静默截断返 false；小于则部分写。Set 内强转去 const。

**持久化**：`bool value_pack_with_crc16(const store_operation_t* op, uint8_t* src, size_t len)`（`dataStore.c:9`）；`bool value_load_with_crc16(const store_operation_t* op, uint8_t* dest, size_t len)`（`:18`）；`bool data_save(const char* part, size_t off, uint8_t* buf, size_t len)`（`:35`）；`bool data_load(const char* part, size_t off, uint8_t* buf, size_t len)`（`:54`）。

**事件位**：`evt_state_get/set/clear/init`（`dataEvent.c:7/13/18/23`）。

**JSON**：`setToJson`/`packToJSON`/`jsonMethod`（`dataJson.c:13/158/271`）；`char* UnityParaInterfaceGetSet(...)`（`:330`，未在头声明 [风险]）；`UnitySystemInterface`/`UnityGlobalStatInterface`/`UnityGlobalCfgInterface`（`:367/382/397`）；`print_str_callback`（`:361`）。辅助：`jsonFomat_e{FORMAT,UNFORMAT}`；`typedef bool (*unityCb)(char*)`。

**对象层**：`arnics_para_save`/`arnics_para_load`（`arnicsPara.c:32/46`）；`system_config_save`/`system_config_load`（`systemConfig.c:19/31`）；systemStatus 无 save/load。

## 6.7 持久化机制

分区常量：`PARTITION_NAME_ARNICS_SYS_PARA="arnicsPara"`、`PARTITION_NAME_SYSTEM_CFG_PARA="systemCfg"`（`arnicsPort.h:109`）。

`data_save`：erase →（MCU `Delay_ms(20)`）→ write →（MCU `Delay_ms(20)`）；`data_load`：read →（MCU `Delay_ms(20)`）。延时仅 `PLATFORM_MCU` 编译。

CRC16 打包宏（`dataStore.h`）：

| 宏 | 锚点 | 作用 |
|---|---|---|
| `DATA_ADDR(struct,x)` | `:14` | offsetof |
| `STRUCT_WITH_CRC_NAME(var)` | `:16` | 类型名 `arnicsDataPlat##var##_t` |
| `STRUCT_WITH_CRC(type,var)` | `:21` | 定义 `{ uint16_t crc16; type var; }` |
| `SOTRE_SUPPORT(var)` | `:31` | 嵌入字段存储联合成员 |
| `operation_set(op,structs,var)` | `:36` | 填充 `store_operation_t` |
| `DEFINE_DATA_ACTION_FUNC(type_t,param)` | `:47` | 生成 param pack/load action |
| `DATA_ACTION_FUNC(store,param,action)` | `:67` | 调 param action |

`store_operation_t`（`:77`）：`void* data_struct_ptr; size_t data_len; uint16_t data_offset; uint16_t crc_offset;`。`dataAction_e{DATA_PACK,DATA_LOAD}`。

**CRC 报文布局**（每字段独立）：

```text
偏移 0 : uint16_t crc16;   // 头部 2 字节
偏移 2 : <真实数据>
```

pack 先 memcpy 值再算 `DL_CRC16` 回填；load 比较 CRC，不等打印 `CRC auth failed` 返 false。CRC 算法 `DL_CRC16=crc16_update_revtab(0,...)`（`thirdParty/AlgorithmLib/crc16.h:10`，初值 0 查表）。arnicsPara 用两个独立 CRC 成员拼成（单字段损坏可独立恢复）。

## 6.8 三数据域字段

**arnicsPara**：`arnics_start`(bool,false)、`arnics_systick`(volatile uint32)、`virtual_environment`(uint8,持久化)、`sys_allow_sleep`(bool,持久化)、`sys_sleep_status`(volatile sleepStatus_t)。

`sleepStatus_t`（`arnicsParaPublic.h:15`）：union，位域 `eventos/media/guard/console_is_working:1` 与 `uint32 working_status` 重叠。持久化结构 `dataStoreArnicsPara_t`（`arnicsPara.h:30`）仅含 virtual_environment + sys_allow_sleep 两 CRC 成员。

**systemCfg_t**（`systemConfigPublic.h:12`），实例 `g_system_cfg`：

| 字段 | 类型 | 含义 |
|---|---|---|
| `save_ts` | `uint32_t` | 保存时间戳（无 X 条目，远程不可见） |
| `device_name` | `char[20]` | 设备名 |
| `server_url` / `server_port` | `char[128]` / `uint16` | 业务服务器 |
| `mqtt_keep_alive` | `uint16` | MQTT keep-alive 秒 |
| `mqtt_key` / `mqtt_secret` | `char[36]` | MQTT 凭据 |
| `mqtt_connect_timeout` | `uint16` | MQTT 超时 |
| `update_url` / `update_port` | `char[128]` / `uint16` | OTA |

持久化结构 `dataStoreSysCfg_t` 仅含整结构一个 CRC。`system_cfg_reset()`（`systemConfig.c:12`）为**空函数** [占位]，CRC 失败无默认值。

**systemStatus_t**（`systemStatusPublic.h:16`）：当前仅 `save_ts uint32`，骨架，无方法。[占位/扩展点]

## 6.9 已知缺陷

| # | 位置 | 缺陷 | 后果 |
|---|---|---|---|
| 1 | `arnicsPara.c:51` | `data_load(..., sizeof(p_arnics_para_store))` 用**指针大小**而非 `sizeof(dataStoreArnicsPara_t)` | 仅读头部，字段 CRC 必失败，load 恒走 reset+回写 |
| 2 | `dataCore.c:52` | `dataAuthCheck` 恒 true 且无调用 | 权限闸门虚设 |
| 3 | `systemConfig.c:12` | `system_cfg_reset` 空 | CRC 失败无默认值 |
| 4 | `dataCore.c:15` | Get/Set 长度不对称、部分写 | 截断/半写 |
| 5 | `dataJson.c:116` | `strcpy` 无边界 | 超长串可溢出 |
| 6 | `dataJson.c:126` | ARRAY/STRUCT 处理不完整且应答矛盾 | 复杂类型异常 |

[风险] Flash 布局**无版本号/魔数/长度字段**，结构演进后旧文件 CRC 失配、配置静默丢失；远程一律以 `key` 匹配，改 key 即破坏兼容。

---

# 7. drivers —— 类 Unix 设备驱动框架

表驱动 + 名字寻址 + 统一操作向量的跨平台设备框架。应用只持 `device_t`，经五个动词操作硬件；外设逻辑下推 component 与产品 BSP，框架本体不内置外设实例与 BSP 实现。

## 7.1 四层模型

| 层 | 目录 | 角色 | 框架内含真硬件代码 |
|---|---|---|---|
| common | `drivers/common/` | 名字查表、绑定 ops、参数反射、API 转发 | 否 |
| component | `drivers/component/` | 每类外设一份 interface，翻译标准动词为 `bsp_*`/cmd | 桥接逻辑 |
| bsp | `drivers/bsp/` | 外设结构体、参数 X 表、设备树 | 仅 MCU 下结构体 |
| HAL | 产品工程 / thirdParty | STM32 HAL、ring、DWT、port 延时 | [平台相关] |

依赖自上而下单向，component 经 `self->device` 注入拿 BSP 实例。

**文件**：`driversInclude.h`（汇总）；common 含 `drivers_common.c/.h`、`drivers_list.c/.h`；bsp 含 `bsp_def.h`、`drivers_var.c/.h`；component 含 16 组 interface（`inc` + `src`）。

## 7.2 设备描述符模型

**device_t**（`drivers/common/drivers_list.h:40`）：

| 字段 | 类型 | 含义 |
|---|---|---|
| `ds` | `int` | 设备号 = device_map 下标；0 保留为空，interface 一律拒绝 ds==0 |
| `device` | `void*` | 外设实例指针（注册时由 device_map 注入） |
| `dev_ops` | `dev_operations*` | 操作向量（按类型从 device_type_maps 绑定） |

**dev_operations**（`drivers_common.h:39`），字段名固定 `ds_` 前缀：

| 槽 | 精确签名 | 语义 |
|---|---|---|
| `ds_open` | `int (*ds_open)(device_t* dev)` | 初始化/使能 |
| `ds_close` | `int (*ds_close)(device_t* dev)` | 去初始化 |
| `ds_read` | `int (*ds_read)(device_t* dev, void* buf, size_t count)` | 读 count 字节 |
| `ds_write` | `int (*ds_write)(device_t* dev, void* buf, size_t count)` | 写 count 字节 |
| `ds_ctl` | `int (*ds_ctl)(device_t* dev, int cmd, va_list ap)` | 命令分发（收已展开 va_list） |
| `ds_irq` | `void (*ds_irq)(device_t* dev)` | 中断回调 |

未实现槽组装时显式填 NULL；common 每 API 先判 ops 与槽，空槽安全返 -1（irq 静默返回）。

**三张映射类型**：

| 类型（锚点） | 字段 |
|---|---|
| `param_value_t` (`drivers_common.h:53`) | `const char* param_name`；`const void* value` |
| `param_map_t` (`:60`) | `const char* param_name`；`size_t offset`；`size_t size` |
| `device_type_map_t` (`:68`) | `const char* device_type`；`const param_map_t* param_map`；`size_t param_map_size`；`dev_operations* dev_ops` |
| `device_map_t` (`:77`) | `const char* name`；`void* device`；`const char* device_type` |

全局表：`device_map[]` + `device_map_size`（`drivers/bsp/drivers_var.c:4/9`，默认仅 `{"void",NULL,"void"}`）；`device_type_maps[]` + size（`common/drivers_list.c:311/363`，首项 `{"null_t",NULL,0,NULL}`）。

## 7.3 核心 API

| API（精确签名） | 锚点 | 行为 |
|---|---|---|
| `bool dev_reg(const char* name, device_t* device)` | `drivers_common.c:81` | 查 device_map 写 ds/device，再按 device_type 绑 ops；命中 true |
| `int dev_open(device_t* dev)` | `:114` | 调 `ds_open` |
| `int dev_close(device_t* dev)` | `:129` | 调 `ds_close` |
| `int dev_read(device_t* dev, void* buf, size_t count)` | `:146` | 调 `ds_read` |
| `int dev_write(device_t* dev, void* buf, size_t count)` | `:163` | 调 `ds_write` |
| `int dev_ctl(device_t* dev, int cmd, ...)` | `:180` | va_start 传 va_list 给 `ds_ctl` |
| `void dev_irq(device_t* dev)` | `:192` | 调 `ds_irq` |
| `int dev_params_set(device_t* dev, const param_value_t* params, size_t count)` | `:42` | 运行时反射写参数 |
| `void* dev_get(int index)` | 仅声明 `drivers_common.h:84` | [占位] **全仓库无定义**，链接缺失 |

便捷宏 `DEV_PARAMS_SET(dev, ...)`（`drivers_common.h:101`），用 `__LINE__` 生成唯一临时参数数组名。

[风险] `dev_params_set` 只判 `ds==0` 与上界，未判负数，`device_map[负]` 越界；`dev_reg` 失败时 ops 可能未绑定，调用方须查返回值。返回约定：open/close/ctl 成功 0，read/write 返回字节数，判空 -1。

## 7.4 启用宏（16 个，框架默认全关）

`DRIVERS_ENABLE_*` 在 `bsp_def.h:42` 全为注释，由产品工程开启。被 interface_Include.h、drivers_list.h/.c、bsp_def.h 四类消费。

| # | 宏 | interface | 类型串 | ops |
|---|---|---|---|---|
| 1 | `DRIVERS_ENABLE_UART` | interface_uart | `"uart_t"` | `uart_ops` |
| 2 | `DRIVERS_ENABLE_GPIO` | interface_gpio | `"io_t"` | `io_ops` |
| 3 | `DRIVERS_ENABLE_SPI` | interface_spi | `"spi_t"` | `spi_ops` |
| 4 | `DRIVERS_ENABLE_FLASH` | interface_flash | `"flash_t"` | `flash_ops` |
| 5 | `DRIVERS_ENABLE_IWDG` | interface_iwdg | `"iwdg_t"` | `iwdg_ops` |
| 6 | `DRIVERS_ENABLE_RTC` | interface_rtc | `"rtc_t"` | `rtc_ops` |
| 7 | `DRIVERS_ENABLE_ADC` | interface_adc | `"adc_t"` | `adc_ops` |
| 8 | `DRIVERS_ENABLE_IICSOF` | interface_iicSof | `"iicSof_t"` | `iicsof_ops` |
| 9 | `DRIVERS_ENABLE_RNG` | interface_rng | `"rng_t"` | `rng_ops` |
| 10 | `DRIVERS_ENABLE_SDMMC` | interface_sdmmc | `"sdmmc_t"` | `sdmmc_ops` |
| 11 | `DRIVERS_ENABLE_TIM` | interface_tim | `"tim_t"` | `tim_ops` |
| 12 | `DRIVERS_ENABLE_DELAY` | interface_delay | `"delay_t"` | `delay_ops` |
| 13 | `DRIVERS_ENABLE_LTDC` | interface_ltdc | `"ltdc_t"` | `ltdc_ops` |
| 14 | `DRIVERS_ENABLE_DMA2D` | interface_dma2d | `"dma2d_t"` | `dma2d_ops` |
| 15 | `DRIVERS_ENABLE_SDRAM` | interface_sdram | `"sdram_t"` | `sdram_ops` |
| 16 | `DRIVERS_ENABLE_CAN` | interface_can | `"can_t"` | `can_ops` |

[风险] 外设结构体/X 表仅在 `PLATFORM_MCU`（`bsp_def.h:59`）按 `MCU_STM32F1/L4/F4` 提供；主机分支（`:855/857`）为空，即便开宏也无类型可编。

## 7.5 设备类型表（字符串匹配）

`device_type_maps[]`（`drivers_list.c:311`）：索引 0 `"null_t"`（哨兵），1..16 依次为 `"uart_t"/"io_t"/"spi_t"/"flash_t"/"iwdg_t"/"rtc_t"/"adc_t"/"iicSof_t"/"rng_t"/"sdmmc_t"/"tim_t"/"delay_t"/"ltdc_t"/"dma2d_t"/"sdram_t"/"can_t"`，各绑对应 param_map 与 ops。设备树默认类型串 `"void"` 不匹配任何类型，注册拿不到 ops。

**CTL 命令枚举**（逐字，从 0）：

| 外设 | 枚举（锚点） | 命令 |
|---|---|---|
| UART | `UART_CTL` `interface_uart.h:12` | DSEND / WAKEUP_SET / WAKEUP_CLR |
| GPIO | `IO_CTL` `interface_gpio.h:11` | TOGGLE / SET / RESET / READ / FREECFG / NVIC_DISABLE |
| SPI | `SPI_CTL` `interface_spi.h:11` | GETSATATE |
| Flash | `FLASH_CTL` `interface_flash.h:10` | EREASE |
| IWDG | `IWDG_CTL` `interface_iwdg.h:11` | RELOAD |
| RTC | `RTC_CTL` `interface_rtc.h:11` | GETDATETIME / SETDATETIME / SECONDUPDATE / ALARM_SET / ALARM_CLEAR / WAKEUP_SET / WAKEUP_CLR |
| 软件 I2C | `IIC_CTL` `interface_iicSof.h:19` | WRITE / READ / WRITE16 / READ16 |
| SDMMC | `SDMMC_CTL` `interface_sdmmc.h:11` | READ / WRITE / ERASE / GET_CARD_INFO / GET_CARD_STATUS |
| TIM | `TIM_CTL` `interface_tim.h:12` | RELOAD |
| Delay | `DELAYCTL` `interface_delay.h:13` | MS / US / MONITOR_CAL/GET/CLR |
| DMA2D | `DMA_CTL` `interface_dma2d.h:10` | FILL / COPY / FREE_COPY / BLEND |

辅助：`addr_type_e{ADDR_8BIT,ADDR_16BIT}`；I2C 方向宏（Transmitter=0/Receiver=1）。

## 7.6 interface 实现大表

| 外设 | interface 源 | 实现回调 | BSP/HAL（产品侧头） | 状态 |
|---|---|---|---|---|
| UART | `interface_uart.c:10` | 全 6 | `usart.h`：bsp_usart_*；ring | [实现]，非 ring 分支有死代码 |
| GPIO | `interface_gpio.c:9` | open/close/ctl/irq | `gpio.h`：bsp_gpio_* | [实现] |
| SPI | `interface_spi.c:8` | open/close/read/write/ctl | `spi.h` | [实现]，irq NULL |
| Flash | `interface_flash.c:13` | read/write/ctl；open/close | `flash.h` | open/close[占位]，ctl 先 va_arg [风险] |
| IWDG | `interface_iwdg.c:6` | open/close/ctl | `iwdg.h` | [实现] |
| RTC | `interface_rtc.c:9` | open/close/ctl/irq | `rtc.h` | [实现] |
| ADC | `interface_adc.c:9` | open/close/read | `adc.h` | [实现]，close 缺 ds 保护，buf 须 uint16* |
| 软件 I2C | `interface_iicSof.c:9` | open/close/ctl（全套时序） | `gpio.h` + Delay_us | [实现]，指针经 int 取参 [风险] |
| RNG | `interface_rng.c:7` | open/close/read | `rng.h` | [实现]，buf 须 uint32* |
| SDMMC | `interface_sdmmc.c:8` | open/close/ctl | `sdmmc.h` | [实现] |
| TIM | `interface_tim.c:8` | open/close/irq；ctl | `tim.h` | ctl[占位] |
| Delay | `interface_delay.c:8` | open/close/ctl | `dwt.h`/bsp_delay | [实现] |
| LTDC | `interface_ltdc.c:7` | open/close | `ltdc.h` | [实现]，其余槽 NULL |
| DMA2D | `interface_dma2d.c:9` | open/close/ctl | `dma2d.h` | [实现] |
| SDRAM | `interface_sdram.c:9` | open/close | `fmc.h` | [实现] |
| CAN | `interface_can.c:10` | open/close/read/write/irq | `can.h` + ring | [实现]，未被收编，ring 无条件 [风险] |

## 7.7 BSP：主机 stub vs MCU 真件

框架 `drivers/bsp` **不提供外设实例变量也不提供 `bsp_*` 实现**，只给结构体描述与设备树槽位。

| 能力 | 主机（WIN/LINUX） | MCU |
|---|---|---|
| 结构体/X 表 | 无（分支空） | 有，按 F1/L4/F4 |
| device_map | 仅 void 占位 | 同；产品在 DEVICE_MAP_X 追加真件 |
| bsp_* 实现 | 框架无 | 框架无，产品工程实现 |

芯片分支差异：F1（Flash X 表含 PageAddress/NbPages，无 RNG/SDMMC/LTDC/DMA2D/SDRAM/TIM）；L4（Flash 精简 TypeErase/Banks，有 RNG/SDMMC/TIM，无 CAN/LTDC/DMA2D/SDRAM）；F4（覆盖最全）。HAL 句柄以值内联（如 `UART_HandleTypeDef huart`），参数表能反射 `huart.Init.BaudRate` 等嵌套字段。

`DEVICE_MAP_X`（`drivers_var.h:28`）默认 `X("void",NULL,"void")`，是设备树扩展点；`drivers_var.c` 尾部留有样例。产品 BSP 真实样例见 `document/templete/STM32L431/Core/Inc/usart.h`。

## 7.8 风险清单

| # | 类别 | 说明 |
|---|---|---|
| 1 | [占位] | `dev_get` 无定义，链接缺失，文档却当可用 |
| 2 | [风险] | ds 未判负，可越界 |
| 3 | [风险] | CAN 未被 `interface_Include.h` 收编（漏项） |
| 4 | [风险] | CAN open 无条件 ring_init（无 _USE_RING_ 判断，对比 UART 有） |
| 5 | [风险] | ADC close 缺 ds 保护 |
| 6 | [风险] | Flash ctl 在 ds 校验前 va_arg |
| 7 | [风险] | RNG/ADC buf 类型错配不报错但内存覆写 |
| 8 | [风险] | DMA2D 参数表 dst_addr 字段类型写为 uint32*（实际 uint16*） |
| 9 | [平台相关] | 主机无外设结构体，无法端到端跑真驱动 |
| 10 | [风险] | ring_init 依赖实例缓冲指针就绪，须先静态初始化再 open |

---

# 8. port —— 基础端口层

## 8.1 文件清单

| 文件 | 职责 | 状态 |
|---|---|---|
| `port/arnicsPort.h` | 芯片识别、Flash 编程粒度、片内/片外分区地址与名称、`internal_plat_*` 原型 | [实现] |
| `port/arnicsMalloc.h` | `arnicsMalloc`/`arnicsFree` 跨平台内存宏 | [实现] |
| `port/arnicsStore.c` | `internal_plat_erase/write/read`：MCU 走 FAL，主机走 `.bin` | [实现]（MCU 依赖外部 FAL） |
| `port/portMcu/arnicsMcu.h/.c` | `Delay_us/ms`、printf 重定向、延时自检 | [实现][平台相关] |
| `port/portInclude.h` | port 聚合头 | [实现] |

## 8.2 芯片识别与编程粒度

`arnicsPort.h:22` 由 `MCU_STM32F1/L4/F4` 三选一命中定义 `STM32CHIP` 并含对应 HAL：

| 芯片 | HAL | MCU_GRAN(bit) | 起始地址 | Flash 总量 |
|---|---|---|---|---|
| F1 | `stm32f1xx_hal.h` | 32 | `0x08000000` | 256KB |
| L4 | `stm32l4xx_hal.h` | 64 | `0x08000000` | 256KB |
| F4 | `stm32f4xx_hal.h` | 8 | `0x08000000` | 512KB |

**片内地址（256KB 系列，`:56`）**：`BOOTLOAD_ADDR 0x08000000`；`USER_APP_ADDR 0x0800A000`；`USER_APP_INFO 0x0803D000`；`USER_APP_CFG 0x0803E000`；`USER_APP_STAT 0x0803F800`；`USER_APP_MAXSIZE 208896`。[风险] F4(512KB) 无此分支，宏未定义引用即编译错误。

**片内分区尺寸（`:68`）**：Boot 40KB、App 204KB、Test 4KB、RFCFG 6KB、RTSTAT 2KB。

**片内分区名（`:93`）**：`"bootloader"`、`"app"`、`"test"`、`"rfcfg"`、`"rtstat"`。

**OTA A-B 分区名（`:99`）**：`fw_identifer_boot_a/b`、`fw_boot_a/b`、`fw_identifer_app_a/b`、`fw_app_a/b`（源码拼写 IDENTIFER）。

## 8.3 片外 DataFlash 数据区

| 分区名 | 字面量 | 尺寸 |
|---|---|---|
| `PARTITION_NAME_ARNICS_SYS_PARA` | `"arnicsPara"` | 4KB |
| `PARTITION_NAME_SYSTEM_CFG_PARA` | `"systemCfg"` | 8KB |
| `PARTITION_NAME_SYSTEM_STATUS_PARA` | `"systemStatus"` | 8KB |

地址（链式 `:117`）：arnicsPara `0x000000–0x001000`；systemCfg `0x001000–0x003000`；systemStatus `0x003000–0x005000`。

片外其它（`:128`）：识别区 4KB、DB 40KB（`0x07E000`）、日志 400KB（`0x088000`）；OTA 镜像 A/B；末址 `0x7FFFFF`（W25Q64 8MB）。

## 8.4 内存接口

`arnicsMalloc.h` 仅宏，本头不内置固定保留堆（35KB 堆属 MCU/FreeRTOS 工程侧）：

| 宏 | PLATFORM_MCU | 主机 |
|---|---|---|
| `arnicsMalloc` | `pvPortMalloc`（含 FreeRTOS.h） | `malloc` |
| `arnicsFree` | `vPortFree` | `free` |

## 8.5 arnicsStore 物理落盘

MCU 段（`arnicsStore.c:6`，include FAL）：

| 函数（精确签名） | FAL 调用 | 锚点 |
|---|---|---|
| `bool internal_plat_erase(const char* part, size_t off, size_t len)` | `fal_partition_erase` | `:9` |
| `bool internal_plat_write(const char* part, size_t off, const uint8_t* buf, size_t len)` | `fal_partition_write` | `:19` |
| `bool internal_plat_read(const char* part, size_t off, uint8_t* buf, size_t len)` | `fal_partition_read` | `:29` |

[风险][扩展点] 仓库顶层无 `thirdParty/fal/`，FAL 仅以 `packages/fal.7z` 提供，须解压并建分区表（arnicsPara/systemCfg/systemStatus/rolldb_tsdb），否则 `fal_partition_find` 返回 NULL 静默失败。

主机段（`:42`）：文件 I/O 模拟 `./<part>.bin`；erase 逐字节写 0xFF；write 经 fwrite；read 文件不存在/短补 0xFF 恒 true。[风险] erase 无扇区对齐；运行目录残留 `.bin` 须清理。

## 8.6 portMcu

| 函数（精确签名） | 锚点 | 实现 |
|---|---|---|
| `void Delay_us(uint32_t us)` | `arnicsMcu.c:38` | `dev_ctl(&delay_ds, DELAY_US, us)` |
| `void Delay_ms(uint32_t ms)` | `:42` | `dev_ctl(&delay_ds, DELAY_MS, ms)` |
| `void test_delay_check(void)` | `:47` | 包 10ms 实测并 printf |

printf 重定向（仅 `_USE_REPRINTF_`）：无半主机桩、`fputc`→`dev_ctl(&debug_ds,UART_DSEND,...)`。[平台相关][风险] 依赖 debug_ds，未定义宏时整段不编译。

---

# 9. thirdParty —— 第三方组件

聚合头 `thirdParty/thirdPartyInclude.h`（include 顺序见 `:7`），所有顶层 `.c` 递归 glob 收录（除 packages）。

## 9.1 组件总表

| 组件 | 许可证 | 用途 | 关键入口 | 平台 |
|---|---|---|---|---|
| AlgorithmLib | 无独立 LICENSE | crc16（反转表）+ ymodem | `crc16_update_revtab`、`ymodem_*` | 纯 C |
| Assert | 无独立 LICENSE | 用户断言 + 临界 | `USER_ASSERT`、`user_port_assert` | 分平台 |
| Runonce | MIT (Arong 2025) | 每函数只执行一次 | `RUN_ONCE_INIT`/`RUN_ONCE` | 依赖 GNU 语句表达式 |
| ring | Apache-2.0 + 包装 | 环形缓冲（参考 kfifo） | `ring_init`、`ring_put/get` | 平台无关 |
| rollDB | MIT (Arong 2025) | 滚动时序数据库（自动回滚） | `ts_init`、`ts_record`、`ts_read_*` | flash_ops 接 internal_plat |
| softMutex | 无独立 LICENSE | 软件互斥 | `soft_mutex_*` | 仅 MCU |
| struct2json | MIT (Armink) + cJSON | 结构体 ↔ JSON | `s2j_init` | hook 注入 |
| uflog | MIT (Arong 2025) | 分级/格式化/落盘日志 | `uflog_init` | Port 取时间戳 |
| unity | MIT (Karlesky 等) | 单元测试 | `UNITY_BEGIN/END` | 平台无关 |
| modContact | MIT (Arong 2024) | 模组通讯协议（命令/帧/粘帧） | `mct_init`、`mct_reg` | port + 读写回调 |
| packages | 压缩包 | fal / fatfs / lvgl / nnom / sfud | 无 | 按需解压，不进 CMake |

> AlgorithmLib 不经聚合头，由使用方自行 include。

## 9.2 thirdPartyInit 初始化顺序

`void thirdPartyInit(void)`（`thirdParty/thirdPartyInit.c:22`）固定顺序：

| 序 | 调用 | 定义锚点 |
|---|---|---|
| 1 | `ts_init()` | `rollDB/rolldbPort.c:85` |
| 2 | `uflog_init(UFLOG_LEVEL_NORMAL, UFLOG_SHOW_FULL)` | `uflog.h:217` |
| 3 | `unity_test()`（`_USE_UNITYTEST_` 内） | `thirdPartyInit.c:6` |

`unity_test` 无注册用例（RUN_TEST 全注释）。[风险] `ts_init` 内部已 log_info，早于 uflog_init，存在早期日志窗口。

**rollDB 状态**（`rolldbPort.c`）：版本 `ROLLDB_VERSION "1.0.1"`；挂 erase/write/read + 空的 mutex 回调。多数辅助函数已实现，`ts_read_latest`/`ts_repair`/`ts_read_sysinfo`/`ts_record_timestamp`/`iwdg_reload_counter` 为 [占位]。[风险] `ts_deinit` 声明无定义（链接错误）；互斥回调为空，并发写无临界。常量：`MIN_ERASE_UNIT_SIZE=4KB`、`ROLLTS_MAX_SIZE=400KB`、`ROLLTS_MAX_BLOCK_NUM=100`。

**其它入口**：`s2j_init(S2jHook*)`（`S2J_SW_VERSION "1.0.2"`）；uflog Port 的 `uflog_get_timestamp`（MCU TODO [风险] 落盘日志无时间戳）、`log_auto_store`→ts_record；`mct_init(...)`、`mct_reg(...)`，port `MCT_*` [扩展点]；Assert 的 `critical_enter` MCU=__disable_irq、主机空；softMutex 用 SuspendAll + 延时自旋；Runonce 用 GNU `({})`（[风险] MSVC 纯 C 不支持）。

---

# 10. Inc 全局头

## 10.1 include 树

`Inc/include.h` 依次：`projDefine.h`、`typedef.h`、`core/coreInclude.h`、`common/commonInclude.h`、`rtosInterface/rtosInclude.h`、`dataPlat/dataPlatInclude.h`、`drivers/driversInclude.h`、`port/portInclude.h`、`routine/arnicsTaskManager.h`、`thirdParty/thirdPartyInclude.h`。

## 10.2 typedef.h 关键宏

| 宏 | 定义 | 用途 | 锚点 |
|---|---|---|---|
| `SMALLOC(t,n,l)` | union 含 `t n` 与定长 `n##_buf` | 带后备缓冲联合体 | `:19` |
| `eleof(x)` | `sizeof(x)/sizeof(x[0])` | 元素数 | `:87` |
| `offsetof(T,m)` | 手工零地址转换 | 成员偏移 | `:97` |
| `alignof(x,s)` | `s*((x+s-1)/s)` | 向上对齐 | `:106` |
| `boolof(x)` | 三元转 bool | 布尔化 | `:78` |
| `ctz(u)` | 条件展开 | 尾零 | `:115` |
| `st(x)` | do-while 包裹 | 语句宏 | `:60` |
| `_SECTION/_WEAK/_UNUSED/_USED/_ALIGN` | GCC/ARMCC 属性，IAR 对应 | 属性抽象 | `:194` |
| `T_TYPEDEF/T_STRUCT_MEMBER/T_STRUCT_VAR/INIT_MEMBER` | `p##name` 拼装 | 函数指针表辅助 | `:214` |

基础类型：`int8..uint64`、`fp32/fp64`、`S8/U8` 等；非 Windows 定义 `BOOL`。[风险] 无 bool 时 `#define bool BYTE` 而 `BYTE` 未在本文件定义，注意与 stdbool 包含顺序。

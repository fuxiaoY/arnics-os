# A07 覆盖矩阵与已知边界

> 本文回答“当前是否真的实现”：源码覆盖矩阵、明确的实现边界、按严重度排序的已确认缺陷与风险。扩展规范见 [extension.md](extension.md)。
>
> 所有缺陷均已在源码逐条确认，锚点格式 `相对路径:行号`。

## 1. 覆盖矩阵

| 领域 | 主要目录 | 已分析内容 | 备注 |
|---|---|---|---|
| 入口 / 构建 | 根目录、`CMakeLists.txt`、`build-arnics-os.sh` | main、源收集、标准、平台宏、三平台构建 | 已覆盖 |
| 核心内核 | `core/arnicsCore` | 类型、X-macro、三种分发、启动 | 已覆盖 |
| 状态机 / 协程 | `core/separateSM`、`core/ptThread` | 类型、宏、驱动模型、二次封装使用 | 已覆盖 |
| 软定时器 | `common/TaskTimer` | 滴答、到期/剩余、回绕 | 已覆盖 |
| 任务 / OS | `rtosInterface`、`routine` | 平台选择、启动、任务、OSAL、队列、初始化表 | 已覆盖 |
| 事件中心 | `dePartment/centerEvent` | 注册、位图、三态 FSM、雇佣任务、收发 | 已覆盖，默认注册为 NULL |
| 其余部门 | `dePartment/center{Business,Media,Guard,Administrative,Console}` | 契约、状态机、消息、tick 巡检 | 业务细节多为扩展点 |
| 数据平台 | `dataPlat` | 对象表、参数/配置/状态、存储、CRC、JSON | 已覆盖主要路径 |
| 驱动 | `drivers`、`port` | 描述符、映射、操作转发、分区 | 框架已覆盖；BSP 依芯片模板 |
| 第三方 | `thirdParty` | 组件类别、许可证、初始化顺序、接入边界 | 第三方内部算法未逐函数建模 |
| 模板 / 文档 | `document` | 四个 STM32 模板、BSP 文档、图纸 | [模板] 参考实现，不进构建 |

## 2. 明确的实现边界（不推断未完成业务）

1. **`driver_init` 是空函数**：`routine/arnicsTaskManager.c:75`，init 链外设初始化占位。
2. **`arnics_kernel_init` 无调用方**：手工绑定 API 保留为死代码，实际建表全走 X-macro。
3. **业务/媒体/控制台状态体空转**：`centerBusiness`、`centerMedia`、`centerConsole` 内为 `while(1){delay}`，无业务逻辑；`mediaStrategy` 两策略文件无调用点且为空 `while(1)`。
4. **督察仅 tick 巡检**：`guard_process` 只检测全局 systick 是否变化，不喂狗、不接心跳、不监测内存/CPU、不做重启。
5. **事件注册表是 NULL 哨兵**：`REGISTER_ENTRIES` 默认 `X(NULL, EVENT_EXTERNAL_EMPLOY, false)`，须产品替换；默认无任何业务回调。
6. **行政/媒体消息链路无生产无消费**：`SendMsgToAdCenter`/`readAdReq`、媒体对应 API 全树无调用方；应答 ID 闭环未建立。事件中心是唯一活跃消息路径。
7. **`_USE_CONSOLE_` 无实际守卫**：全树无 `#if defined(_USE_CONSOLE_)`，控制台任务无条件创建，宏无法关闭。
8. **`dataAuthCheck` 恒 true**：核心权限闸门虚设，实际权限仅在 JSON 层逐字段 R/W 检查。
9. **MCU 存储依赖外部 FAL**：仓库无 `thirdParty/fal/`，仅 `packages/fal.7z`，须解压并实现分区表，否则读写静默失败。
10. **主机默认平台由编译器决定**：`_WIN32`→Windows、`__linux__`→Linux，其余按 MCU 处理；MCU 模板不能仅凭仓库根 CMake 视为完整固件；主机无外设结构体，无法端到端跑真实驱动。

## 3. 已确认缺陷（按严重度）

| # | 严重度 | 位置 | 缺陷 | 后果 |
|---|---|---|---|---|
| 1 | 高 | `dataPlat/dataObj/arnicsPara/arnicsPara.c:51` | `data_load` 长度用 `sizeof(p_arnics_para_store)`（**指针大小**）而非 `sizeof(dataStoreArnicsPara_t)` | 仅读头部，字段 CRC 必失败，arnicsPara load 恒走 reset+回写 |
| 2 | 高 | `dataPlat/dataManager/dataJson.c:116` | `strcpy` 写字符串无长度边界 | 超长 JSON 串可缓冲区溢出 |
| 3 | 高 | `dePartment/centerEvent/eventProcess/eventCore.c:374` | 雇佣任务超时/创建失败路径已 malloc 参数块缺可靠回收 | 内存泄漏 + 重复触发竞争 |
| 4 | 中 | `drivers/common/drivers_common.c:44` | `dev_params_set` 未判 `ds` 负数（只判 0 与上界） | `device_map[负]` 越界读 |
| 5 | 中 | `drivers/component/inc/interface_Include.h` | 收编 15 个 interface，**漏掉 CAN** | CAN 原型默认不可见 |
| 6 | 中 | `drivers/component/src/interface_can.c:18` | `can_open` 无条件 `ring_init`（无 `_USE_RING_` 判断，对比 UART 有） | 实例未配 ring 则空指针 |
| 7 | 中 | `dataPlat/dataCore/dataCore.c:15` | Get/Set 长度语义不对称，Set 支持部分写 | 截断 / 半写数据 |
| 8 | 中 | `dataPlat/dataObj/systemCfg/systemConfig.c:12` | `system_cfg_reset` 空实现 | CRC 失败无默认值兜底 |
| 9 | 中 | 平台 backend | BLOCK_DELAY 在 FreeRTOS 路径不翻译（当 tick 透传 ≈49.7 天），非 portMAX_DELAY | 永久等待语义失效 |
| 10 | 低 | `drivers/component/src/interface_flash.c:47` | `va_arg` 在 `ds` 校验之前 | 空命令触发未定义读 |
| 11 | 低 | `drivers/component/src/interface_adc.c:19` | `adc_close` 缺 `ds==0` 保护 | 空件可下探 BSP |
| 12 | 低 | `drivers/common/drivers_common.h:84` | `dev_get` 只声明、全仓库无定义 | 调用即链接失败 |
| 13 | 低 | `dePartment/centerMedia/mediaStrategy/media_EventDrive.c:3` | MCU pragma 多一个右括号 | 移 MCU 编译错误 |
| 14 | 低 | `thirdParty/rollDB` | `ts_deinit` 声明无定义；mutex 回调为空 | 链接错误；并发写无临界 |
| 15 | 低 | `thirdParty/uflog` Port | `uflog_get_timestamp` MCU TODO | 落盘日志无时间戳 |

### 3.1 2026-11 已修复（本表快照之后）

| 位置 | 原缺陷 | 修复方式 |
|---|---|---|
| `arnics-os/Inc/projDefine.h` | 平台宏硬编码 `#define PLATFORM_LINUX 1`，Windows(MSVC) 上把 Linux 后端也编进去 → `无法打开包括文件: "pthread.h"` | 改为"手工覆盖优先、否则按 `_WIN32`/`__linux__` 自动识别" |
| `rtosInterface/linux/queue_linux.c` | 未包含 `rtosInterfacePublic.h` → `BLOCK_DELAY` 未定义 | 补包含 |
| `rtosInterface/linux/queue_linux.c` | 未包含 `<errno.h>` → `ETIMEDOUT` 未定义 | 补包含 |
| `rtosInterface/linux/{linuxPort,queue_linux,mutex_linux}.c` | `-std=c11` 下 `usleep`/`clock_gettime`/`pthread_mutex_timedlock` 原型被隐藏 → 隐式声明 | 不再在源码写特性宏，由 CMakeLists 第 6 节对这三个文件注入 `_GNU_SOURCE=1` |
| `rtosInterface/linux/{queue_linux,mutex_linux}.c` | 把**相对**毫秒直接填进 `timespec` 传给 `pthread_cond_timedwait`/`pthread_mutex_timedlock`（POSIX 要绝对时刻）→ 任何超时都立即返回 ETIMEDOUT | 新增 `linux_abs_timespec()`，按 `CLOCK_REALTIME` 换算并处理纳秒进位；`linux_now_ms()` 改用 `CLOCK_MONOTONIC` |
| `rtosInterface/linux/linuxPort.c` | `usleep(ms*1000)` 在 32 位 `useconds_t` 上溢，且严格 C11 下无原型 | 替换为 `nanosleep` 封装 `linux_sleep_ms()`，循环处理 `EINTR` |
| `rtosInterface/compat_mutex.c` | 与三个分平台 `mutex_*.c` 重复定义 `compat_init_mutexes`/`Take*`/`Release*` → 合并后 LNK2005/多重定义 | 删除该文件；`tests/CMakeLists.txt` 改为引用 `rtosInterface/win/mutex_win.c` |

> 仍未修复（存在于上表）：FreeRTOS 路径不翻译 `BLOCK_DELAY`（缺陷 #9）、`arnicsPara.c:51` 的 `sizeof(指针)`（#1）、`dataJson.c:116` 的 `strcpy`（#2）等。另有 `linuxPort.c` 的 `pthread_attr_setstacksize(..., 128~1024)` 小于 `PTHREAD_STACK_MIN`(16KB) 且未检查返回值——目前表现为"该调用失败但线程以默认 8MB 栈创建"，属静默忽略，未修。

## 4. 结构性风险（设计层）

| 主题 | 风险 |
|---|---|
| 调度节拍 | 5 个 process 内部常驻（`while(1)`/separateSM `autoLoop=1`），任务壳外层 delay 永不执行；内核不周期重派，状态切换出口靠状态函数自管 |
| separateSM 防护 | `separate_kernel_loop` 对 `kernel/getState/states` 无 NULL 检查；框架不提供默认未命中回调（各部门自带 static） |
| 分发入参 | `dept/name` 不判 NULL，传 NULL 在 strcmp 崩溃；重复 name/level 静默只跑首个 |
| Flash 兼容 | 持久化布局无版本号 / 魔数 / 长度字段；结构演进后旧文件 CRC 失配，配置静默丢失；远程 key 改即破坏兼容 |
| 时间回绕 | `arnics_systick` 32 位约 49.7 天回绕（软定时器已处理单次）；运行时统计计数器高精度下约 59.6 分钟溢出 |
| 平台语义 | win/linux Suspend/Resume 非真临界；Linux 优先级恒 0；DelayUntil 跨平台存储期不一致；阻塞单位 ms vs tick 仅在 1000Hz 巧合相等 |
| 类型契约 | RNG/ADC 等缓冲类型错配不报错但内存覆写；IIC 指针经 int 取参不可移植 |
| 擦除对齐 | `data_save` 按 len 擦除，未对齐会越界擦相邻数据；MCU 用固定 Delay_ms(20) 非状态轮询 |

## 5. AI 维护注意事项

- 先确认目标平台与副本，再改 OS、HAL、链接段或存储；本仓库为独立开源仓库，产品内为分叉副本，公共修改不自动同步。
- 改 X-macro 同步检查所有消费点：声明、表实例、数量、偏移、权限、索引。
- 改事件消息必查 `messge_deliver_t`、命名规则、偏移映射、响应复制、内存所有权。
- 改持久化必查分区名、偏移、长度、擦写粒度、CRC、旧数据兼容。
- 改驱动沿 `device_map → device_type_maps → dev_operations → interface → BSP` 全链路验证。

## 6. 未建模的低层细节

- 第三方库内部算法、STM32 HAL CubeMX 生成代码未逐函数建模；
- drawio / 图片、压缩包（`thirdParty/packages`）内代码未展开；
- 它们被索引为外部 / 模板资产；需要修改时直接读源文件或解压后重新扫描。

# A03 核心流程与时序

> 本文描述运行时的真实先后：启动、周期任务、事件处理、数据持久化、设备访问。符号锚点与逐函数表见 [modules.md](modules.md)。
>
> 关键提醒：当前实现下，除 guard 外各部门 process 均自带 `while(1)` 常驻，所谓 100/1000ms “设计周期”不构成真实节拍（见 §2.2）。

## 1. 启动时序

### 1.1 主链

```text
main()
  └─ arnics_task_init()                         // rtosTask.c:24，按平台宏分发
       ├─ [PLATFORM_WIN]   win_os_init()         // winPort.c:252
       ├─ [PLATFORM_LINUX] linux_os_init()       // linuxPort.c:264
       └─ [PLATFORM_MCU]   freertos_task_init() // freertosPort.c:220
            │
            └─ 创建 StartInitTask（三平台统一参数，见下）
                 └─ arnics_core_init()           // arnicsCore.c:98
                      └─ ARNICS_EXECUTE_BY_DEPT(arnics_init, INIT_TAG, NULL)
                           ├─ peripheralInit() ─▶ initTaskList ─▶ driver_init()   // [占位]空操作
                           ├─ preLoadInit()   ─▶ preloadTaskList ─▶ param_init()
                           │                     ├─ arnics_para_load()
                           │                     └─ system_config_load()
                           └─ deviceInit()     ─▶ deviceTaskList ─▶ third_init()
                                                 └─ thirdPartyInit()
                                                      ├─ ts_init()
                                                      ├─ uflog_init(...)
                                                      └─ unity_test()
                      └─ logo_print()
                 └─ os_task_create()             // 创建 6 个部门任务
                 └─ rtosTaskSelfDelete()         // 初始化任务自删除
```

### 1.2 三平台启动差异

| 平台 | 入口 | systick 来源 | StartInitTask 创建参数 |
|---|---|---|---|
| Windows | `win_os_init` `winPort.c:252` | 独立 1ms 线程（`arnics_systick_start`，单次保障） | `"initTask"`, Realtime, 栈 500 |
| Linux | `linux_os_init` `linuxPort.c:264` | timerfd 独立线程（pthread_once） | `"initTask"`, Realtime, 栈 500 |
| FreeRTOS | `freertos_task_init` `freertosPort.c:220` | 复用内核 1ms tick（无独立线程） | 先建 initTask，再 `osKernelStart()` |

初始化任务 `StartInitTask`（`rtosTask.c:46`）三平台一致：`arnics_core_init()` → `os_task_create()` → `rtosTaskSelfDelete()`，做完即自删除。

> 注意：`os_task_create()` 在初始化任务内部被调用，此时才批量创建部门任务；它返回后初始化任务立即自删除。启动严格串行，无 level 排序（三注册条目同 level=1，顺序等于注册表书写顺序）。

## 2. 周期任务时序

### 2.1 设计意图（任务壳定义）

```text
os_task_create()
  ├─ StartAdTask      -> while(1){ ad_process();      rtosThreadDelay(100);  }
  ├─ StartConsleTask  -> while(1){ console_process(); rtosThreadDelay(100);  }
  ├─ StartEventTask   -> while(1){ event_process();   rtosThreadDelay(100);  }
  ├─ StartMediaTask   -> while(1){ media_process();   rtosThreadDelay(1000); }
  ├─ StartMaintTask   -> while(1){ business_process();rtosThreadDelay(1000); }
  └─ StartGuardTask   -> while(1){ guard_process();   rtosThreadDelay(1000); }
```

任务创建参数（三平台一致）：

| 任务名 | 优先级 | 栈 | 入口 |
|---|---|---|---|
| `"ConsleTask"` | Normal | 1024 | `StartConsleTask` |
| `"EventTask"` | Normal | 640 | `StartEventTask` |
| `"MediaTask"` | Normal | 640 | `StartMediaTask` |
| `"MainTask"` | Normal | 640 | `StartMaintTask` |
| `"GuardTask"` | High | 512 | `StartGuardTask` |
| `"AdTask"` | High | 128 | `StartAdTask` |

win/linux 固定 6 个；FreeRTOS 同，开启 `_USE_FREERTOS_MONITOR_` 时多一个 `CPUTask`。

### 2.2 [风险] 真实调度节拍误区

各 `*_process` 的真实内部结构：

| process | 内部结构 | 外层 delay 是否执行 |
|---|---|---|
| `ad_process` | `SEPARATE_RUN_KERNEL(1)` 常驻；唯一状态 `sleep_process` 自身 `while(1)` | 否 |
| `business_process` | separateSM `autoLoop=1`；`business_init` 自身 `while(1)` | 否 |
| `event_process` | `event_init()` 后 separateSM `autoLoop=1` 跑三态 FSM | 否 |
| `media_process` | 直接 `while(1){ rtosThreadDelay(1000); }` | 否（任务壳 delay） |
| `console_process` | 直接 `while(1){ rtosThreadDelay(1000); }` | 否 |
| `guard_process` | `while(1){ tick_check(); rtosThreadDelay(1000); }` | —— delay 在内部，真实约 1s |

结论：任务壳的外层 `rtosThreadDelay` 在五个部门里永不抵达；只有 guard 维持真实约 1000ms 节拍。状态一旦进入某状态函数即常驻，状态机内核不周期性抢占重派——状态切换出口必须由状态函数内部自行设计。

## 3. 事件处理时序

### 3.1 投递与回收

```text
发送者
  └─ 在栈上构造 eventFlag_t（event_flag + msg_flag + msg）
  └─ SendEventCallToEventCenter(eventflag, wait)      // eventCore.c:674
       ├─ TakeEventosMutex(wait)                       // id 互斥
       ├─ msg.ID_Ts = ++global_id_counter             // 生成唯一 ID
       ├─ rtosDeliverMsgToEventos(msg) ─▶ QUEUE_ID_EVENTOS_REQ
       └─ 返回 ID_Ts（0=失败）

事件任务 event_process
  └─ 三态 FSM（见 §3.2）
       └─ event_exec 按 雇佣工→外部员工→内部员工 顺序分发
            ├─ 雇佣工：event_hird_employ_task 新建独立任务
            ├─ 外部员工：execute_event_func(EVENT_EXTERNAL_EMPLOY)
            └─ 内部员工：event_internal_exec 轮询 + execute_event_func(EVENT_INTERNAL_EMPLOY)
       └─ 需要响应：rtosEventosSendMsg ─▶ QUEUE_ID_EVENTOS_RSP

接收者
  └─ GetResponseMessageFromEventCenter(ID, wait, argv) // eventCore.c:714
       └─ 从 RSP 队列逐个弹出按 ID_Ts 匹配（不匹配塞回队尾）
       └─ 匹配则把 message_union 拷入 argv 返回 true
```

### 3.2 event_process 三态 FSM

状态枚举 `EVENT_STATE`：`OnWattingOutMsg=1`、`ActionMsg=2`、`SendingRspMsg=3`（`eventCore.h:85`）。经 separateSM 挂载，`autoLoop=1`。三个状态函数均为 `_WEAK`，产品可覆盖。

| 当前状态 | 动作函数（锚点） | 主要动作 | 迁移 |
|---|---|---|---|
| `OnWattingOutMsg` | `onWaittingOutMessage` `eventCore.c:560` | 清缓存；`rtosEventosGetMsg(&cache,100)` 等请求；无消息则 `event_internal_exec()` 轮询内部员工后 delay(10) | 收到请求：拷入 FLAG → `ActionMsg` |
| `ActionMsg` | `eventAction` `eventCore.c:590` | `event_exec(&EVENT_FLAG,&MSG_FLAG,&cache...)` 完成三类分发；delay(10) | 无条件 → `SendingRspMsg` |
| `SendingRspMsg` | `onResetState` `eventCore.c:602` | 若任一 needRsp：先收雇佣工结果；清 FLAG | 无 needRsp → `OnWattingOutMsg`；有：持锁 `rtosEventosSendMsg`，成功 → `OnWattingOutMsg`，失败重试 + 内部轮询 |
| 未找到状态 | `SEPARATE_DEFAULT_NOT_FOUND_CALLBACK` `eventCore.c:810` | 强制 `event_state=OnWattingOutMsg` | → `OnWattingOutMsg` |

### 3.3 event_exec 分发顺序

`event_exec`（`eventCore.c:432`）先把事件位解码为下标数组，再三轮**独立循环**严格按序执行；每位是否在 `msg_flag` 决定传偏移参数还是 NULL：

| 轮 | 调用 | 调度 |
|---|---|---|
| 1 | `event_hird_employ_task(j, argv 或 NULL)` | 雇佣工，独立任务 |
| 2 | `execute_event_func(name, EVENT_EXTERNAL_EMPLOY, argv+offset 或 NULL)` | 外部员工，主任务 |
| 3 | `execute_event_func(name, EVENT_INTERNAL_EMPLOY, argv+offset 或 NULL)` | 内部员工，主任务 |

> [风险] 默认 `REGISTER_ENTRIES` 仅 `X(NULL, EVENT_EXTERNAL_EMPLOY, false)` 哨兵，产品必须整表替换并在 `messge_deliver_t` 按命名规则补字段，否则无任何业务回调执行。

## 4. 雇佣任务（hired task）时序

```text
event_hird_employ_task(j, argv)                    // eventCore.c:328
  ├─ 仅 employ_kind==EVENT_HIRED_EMPLOY 处理
  ├─ 若 is_running：UFLOG_ERR，拒绝重入
  ├─ arnicsMalloc(sizeof(hird_employ_t))           // 参数块
  ├─ 查 stack_ref[]（Y 表）取栈/优先级；未登记默认 256/Normal
  ├─ is_running=true
  │    ├─ argv!=NULL：memcpy 投递体 → rtosTaskCreate(..., hird_employ, ...)
  │    └─ argv==NULL：rtosTaskCreate(..., hird_employ_no_argv, ...)
  └─ 每 100ms 轮询 hird_task_id，超 2s 判超时返回

任务体
  ├─ hird_employ / hird_employ_no_argv             // eventCore.c:302/315
  │    ├─ hird_task_id++
  │    ├─ execute_event_func(name, EVENT_HIRED_EMPLOY, offset 参数 或 NULL)
  │    ├─ 若 needRsp=false：arnicsFree(param)      // 任务自释放
  │    ├─ is_running=false
  │    └─ rtosTaskSelfDelete()
  └─ needRsp=true 时：
       hird_employ_message_handle(mapping_id, cache) // eventCore.c:390
         ├─ 等 is_running=false
         ├─ 从任务 data 回拷结果到 cache
         ├─ arnicsFree(task_argv)                  // 主循环释放
         └─ 设 illegal_msg
```

**内存所有权**：`needRsp=false` 任务自释放；`needRsp=true` 主循环 `hird_employ_message_handle` 释放；内部/外部员工无独立分配。[风险] 超时/创建失败路径已 malloc 参数块缺可靠回收。

## 5. 数据持久化时序

### 5.1 保存 / 加载

```text
业务
  └─ arnics_para_save() / system_config_save()
       └─ data_save(part_name, offset, buf, len)     // dataStore.c:35
            ├─ internal_plat_erase(part, off, len)
            │    └─ [MCU] Delay_ms(20)
            ├─ internal_plat_write(part, off, buf, len)
            │    └─ [MCU] Delay_ms(20)
            └─ 返回成败

加载
  └─ arnics_para_load() / system_config_load()
       └─ data_load(part, off, buf, len)             // dataStore.c:54
            ├─ internal_plat_read(part, off, buf, len)
            │    └─ [MCU] Delay_ms(20)
            └─ 上层逐字段 CRC 校验，失败字段 reset 默认并按需回写
```

Delay_ms(20) 仅 `PLATFORM_MCU` 编译，主机无延时。

### 5.2 CRC16 打包 / 校验

```text
打包  value_pack_with_crc16(op, src, len)
  ├─ memcpy src ─▶ data_offset
  └─ DL_CRC16(data, data_len) ─▶ crc_offset（头部）

校验  value_load_with_crc16(op, dest, len)
  ├─ 重算 CRC 与存储 CRC 比较
  ├─ 不等：printf("CRC auth failed") 返回 false
  └─ 通过：memcpy ─▶ dest
```

单字段报文布局：`[uint16 crc16][真实数据]`，CRC 仅覆盖数据区（初值 0、查表法 `DL_CRC16`）。arnicsPara 两字段各带独立 CRC，单字段损坏可独立恢复。

> [风险/已确认 bug] `arnics_para_load`（`arnicsPara.c:51`）传给 `data_load` 的长度是 `sizeof(p_arnics_para_store)`（**指针大小**），不是 `sizeof(dataStoreArnicsPara_t)`，导致仅读头部、字段 CRC 必失败，arnicsPara load 实际恒走 reset+回写。save 与 systemConfig 用法正确。

## 6. 设备访问时序

```text
注册
  dev_reg(name, &ds)                                // drivers_common.c:81
    ├─ device_map 按 name strcmp 查找
    │    ├─ 写 ds.ds = 下标
    │    └─ 写 ds.device = device_map[i].device
    └─ device_type_maps 按 device_map[i].device_type strcmp
         └─ 绑 ds.dev_ops = device_type_maps[j].dev_ops

使用
  dev_open(&ds)            ─▶ ds_open  ─▶ interface(如 uart_open) ─▶ bsp_* ─▶ HAL
  dev_read/write(&ds,...)  ─▶ ds_read/write
  dev_ctl(&ds, cmd, ...)   ─▶ ds_ctl(cmd, va_list) ─▶ interface cmd 分发
  dev_irq(&ds)             ─▶ ds_irq ─▶ bsp_*_irq（ISR 上下文）
  dev_close(&ds)           ─▶ ds_close
```

[风险] `ds==0` 为保留空项，各 interface 拒绝；但 `dev_params_set` 未判 ds 负数。设备树默认仅 `{"void",NULL,"void"}`，其类型不匹配任何 device_type，真实设备须产品在 `DEVICE_MAP_X` 追加。

## 7. 队列收发时序

```text
发送端（如 SendMsgToAdCenter）
  ├─ TakeAdMsgQueueMutex(BLOCK_DELAY)
  ├─ 队满（CheckAdQueueSpacesAvailable==0）：rtosAdGetMsg 丢最旧
  ├─ message.ID_Ts = ++counter
  └─ rtosDeliverMsgToAd(message) ─▶ queue_get(QUEUE_ID_AD_REQ) ─▶ ops->send

接收端（如 readAdReq）
  ├─ 队列空（CheckAdReqMesgNum==0）返回 false
  ├─ TakeAdMsgQueueMutex(wait)
  ├─ rtosAdGetMsg(msg,0) ─▶ ops->recv
  └─ ReleaseAdMsgQueueMutex()
```

AD_REQ/RSP 深度 1，EVENTOS/MEDIA 深度 3。

> [风险] 当前行政/媒体消息链路**无生产者、无消费者**（send/read API 全树无调用方），事件中心是唯一活跃的消息路径。行政应答队列虽有 API 但无回填调用，请求-应答 ID 闭环未建立。

# A04 代码调用链图谱

> 本文把跨层关键路径压缩成可 grep 的调用链与锚点，便于排错与定位。时序细节见 [flows.md](flows.md)，逐函数签名见 [modules.md](modules.md)。
>
> 约定：`A → B` 表示源码中可确认的调用/转发关系；锚点格式 `相对路径:行号`。

## 1. 启动主链

```text
main
  → arnics_task_init                         rtosInterface/rtosTask.c:24
    → win_os_init | linux_os_init | freertos_task_init
      → rtosTaskCreate("initTask", ..., StartInitTask, 500, NULL)
        → StartInitTask                      rtosTask.c:46
          → arnics_core_init                 core/arnicsCore.c:98
            → ARNICS_EXECUTE_BY_DEPT(arnics_init, INIT_TAG, NULL)
              → arnics_kernel_execute_by_dept
                → peripheralInit → driver_init        (空)
                → preLoadInit    → param_init
                  → arnics_para_load
                  → system_config_load
                → deviceInit     → third_init
                  → thirdPartyInit
                    → ts_init → uflog_init → unity_test
            → logo_print
          → os_task_create                    (创建 6 部门任务)
          → rtosTaskSelfDelete
```

锚点：[main.c](../../main.c)、[rtosTask.c](../../arnics-os/rtosInterface/rtosTask.c)、[arnicsCore.c](../../arnics-os/core/arnicsCore.c)、[arnicsTaskManager.c](../../arnics-os/routine/arnicsTaskManager.c)。

## 2. OSAL 适配链

```text
arnics_task_init
  → freertos_task_init | linux_os_init | win_os_init
    → rtosTaskCreate                        OSAL: entry_rtos_list.t_rtosTaskCreate
      → backend 原生创建
          win:     _beginthreadex (winPort.c:130)
          linux:   pthread_create (linuxPort.c:110)
          freertos: osThreadCreate (freertosPort.c:71)

业务调用任意 rtos* API
  → 宏 RTOS_MICRODEF(name)
    → entry_rtos_list.t_<name>               rtosInterface/entry_rtos_api.c:50
      → backend 同名真实函数
```

公开 API 由 `entry_rtos_api.c` 聚合为 `entry_rtos_list`；底层实现在 `freertosPort.c` / `linuxPort.c` / `winPort.c`。

## 3. 核心内核链

```text
ARNICS_EXECUTE_BY_DEPT(arnics_init, dept, argv)
  → arnics_init()                           返回 &arnics_init_kernel
  → arnics_kernel_execute_by_dept
    → 线性扫描 arnics_init_table
      → strcmp(item->department, dept)==0
        → item->func(argv)                  (全部匹配，不 break)

ARNICS_EXECUTE_BY_NAME / _BY_LEVEL
  → 对应 dispatcher
    → 匹配 department + name/level
      → item->func(argv); break             (首个匹配)
```

表由 `routine/arnicsTaskManager.c:10` 经 `ARNICS_KERNEL_DECLARE_AND_BUILD_TABLE` 静态生成。

## 4. 事件中心链

```text
SendEventCallToEventCenter(eventflag, wait)          eventCore.c:674
  → TakeEventosMutex
  → ID_Ts = ++global_id_counter
  → rtosDeliverMsgToEventos              (QUEUE_ID_EVENTOS_REQ)

event_process                              eventCore.c:821
  → event_init
  → SEPARATE_RUN_KERNEL(1)  → separate_kernel_loop
    → onWaittingOutMessage → eventAction → onResetState
        eventAction:
          → event_exec                    eventCore.c:432
            第1轮 → event_hird_employ_task
            第2轮 → execute_event_func(EVENT_EXTERNAL_EMPLOY)
            第3轮 → execute_event_func(EVENT_INTERNAL_EMPLOY)
        onResetState:
          → rtosEventosSendMsg            (QUEUE_ID_EVENTOS_RSP)

GetResponseMessageFromEventCenter(ID, wait, argv)    eventCore.c:714
  → 弹 RSP 队列按 ID_Ts 匹配，不匹配塞回
```

雇佣工分支：

```text
event_hird_employ_task                     eventCore.c:328
  → arnicsMalloc(sizeof(hird_employ_t))
  → stack_ref[] 取栈/优先级（未登记默认 256）
  → rtosTaskCreate(name, prio, hird_employ | hird_employ_no_argv, stack, block)
    → hird_employ                          eventCore.c:302
      → execute_event_func(EVENT_HIRED_EMPLOY)
      → (needRsp=false) arnicsFree
      → rtosTaskSelfDelete
  → (needRsp=true) hird_employ_message_handle  eventCore.c:390
      → 回拷结果 → arnicsFree
```

## 5. 统一队列抽象链

```text
rtosAdGetMsg / rtosEventosGetMsg / rtosMediaGetMsg ...
  → compat_queue.c                         rtosInterface/queue/compat_queue.c
    → queue_get(QUEUE_ID_*)                queue_port.c:36
      → queue_t 描述符
        → queue_ops_t->recv | send | peek | count
          → 平台 backend
              queue_win.c     (自研环形缓冲 + CRITICAL_SECTION/CONDITION_VARIABLE)
              queue_linux.c   (环形缓冲 + pthread_mutex/cond)
              queue_freertos.c (xQueue 原生)
            → 底层 OS/RTOS 原语
```

队列 ID 与描述符由 `QUEUE_TABLE` X-macro（`queue_defs.h:23`）生成；backend ops 在 `queue_port.c:13` 编译期绑定。

## 6. 行政 / 媒体消息链

```text
SendMsgToAdCenter(message)                 ad_process.c:78
  → TakeAdMsgQueueMutex(BLOCK_DELAY)
  → 队满：rtosAdGetMsg 丢最旧
  → ID_Ts = ++global_ad_id_counter
  → rtosDeliverMsgToAd          (QUEUE_ID_AD_REQ)
  → ReleaseAdMsgQueueMutex

readAdReq(msg, wait)                       ad_process.c:50
  → CheckAdReqMesgNum
  → TakeAdMsgQueueMutex
  → rtosAdGetMsg               (QUEUE_ID_AD_REQ)
  → ReleaseAdMsgQueueMutex
```

媒体版 `SendMsgToMediaCenter` / `readMediaReq`（`media_process.c:61/33`）同构，走 `QUEUE_ID_MEDIA_REQ`。[风险] 这些 API 当前全树无调用方。

## 7. 数据链

```text
system_config_load/save, arnics_para_load/save
  → data_load / data_save                  dataManager/dataStore.c:54/35
    → internal_plat_read/write/erase        port/arnicsStore.c
        MCU:  fal_partition_read/write/erase
        主机: ./<part>.bin 文件 I/O
```

对象地址与长度由 `dataClass.h` 经 X-macro 生成 `para_table`；访问入口 `DATA_PTR/GET/SET` → `dataParaGetPtrEx/GetEx/SetEx`（`dataCore.c`）。JSON 远程：`UnitySystemInterface` / `UnityGlobalCfgInterface` / `UnityGlobalStatInterface`（`dataJson.c:367/397/382`）。

## 8. 驱动链

```text
dev_reg(name, &ds)                         drivers_common.c:81
  → device_map 按 name 查找
  → device_type_maps 按 device_type 查找
    → 绑 ds.device + ds.dev_ops

dev_open/read/write/ctl/irq
  → dev->dev_ops->ds_*                     common 转发
    → component interface (interface_*.c)
      → bsp_*                              产品 BSP
        → STM32 HAL
```

`DRIVERS_ENABLE_*` 宏决定具体 interface 是否编入；`device_type_maps` 字符串类型映射在 `drivers_list.c:311`。

## 9. 跨平台原语映射

| 统一接口 | Win | Linux | FreeRTOS |
|---|---|---|---|
| 任务创建 | `_beginthreadex` | `pthread_create` | `osThreadCreate` |
| 相对延时 | `Sleep` | `usleep` | `osDelay` |
| 周期延时 | thread-local + Sleep | static + usleep | `vTaskDelayUntil` |
| 挂起/恢复 | 假临界（独立锁） | 仅锁自身 | `vTaskSuspendAll`/`xTaskResumeAll` |
| 互斥 | `CreateMutexA` | `pthread_mutex_*` | `xSemaphoreCreateMutex` |
| 队列 | 环形缓冲+CS/CV | 环形缓冲+pthread | `xQueue` |
| systick | waitable timer 线程 | timerfd 线程 | 内核 tick |

## 10. 检索关键词（grep 锚点）

| 类别 | 关键词 |
|---|---|
| 内核 | `arnics_task_init` `arnics_core_init` `arnics_kernel_execute` `ARNICS_GLOBAL_REGISTRY` |
| 状态机 | `SEPARATE_INIT_KERNEL` `SEPARATE_RUN_KERNEL` `SEPARATE_DEFINE_STATE` `separate_kernel_loop` |
| 协程 | `PT_BEGIN` `PT_WAIT_UNTIL` `EVET_START` `EVET_DELAY` `LC_SET` |
| 事件 | `SendEventCallToEventCenter` `GetResponseMessageFromEventCenter` `REGISTER_ENTRIES` `HIRD_EMPLOY_STATIC_REFERENCE` `event_exec` |
| OSAL/队列 | `entry_rtos_list` `RTOS_MICRODEF` `QUEUE_TABLE` `queue_get` `queue_init_all` `queue_ops_` |
| 数据 | `dataplat_instance` `dataParaList_t` `DATA_PTR` `ARNICS_PARA_ENTRIES` `SYSTEM_CFG_ENTRIES` `value_pack_with_crc16` |
| 驱动 | `dev_reg` `device_map` `device_type_maps` `dev_operations` `DRIVERS_ENABLE_` `DEV_PARAMS_SET` |
| 端口 | `internal_plat_erase` `internal_plat_write` `arnicsMalloc` `Delay_us` `fal_partition` |

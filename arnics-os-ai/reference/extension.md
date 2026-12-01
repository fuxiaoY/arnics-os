# A06 扩展开发规范

> 本文回答“应该如何扩展”：新增部门、事件员工、数据对象、设备驱动、平台移植的标准步骤与必检清单。当前实现状态与缺陷见 [coverage.md](coverage.md)。
>
> 总原则：优先 X-macro 单处注册；保持命名与层次边界；改完沿完整链路验证。代码风格：大括号 Allman 换行；行尾注释只用 `//`。

## 1. 新增部门

1. 新建 `dePartment/centerX/`，至少包含：
   - `centerX.h`：消息结构体、状态枚举等数据契约；
   - `entry_x_api.h/.c`：函数指针结构 `tXEntry` + 同名宏转发 + `entry_x_list` 实例；
   - `x_process.h/.c`：周期处理 / 状态机与内部静态状态。
2. 公开函数只经 `entry_x_api` 暴露；内部状态留在部门目录，不外泄。
3. 在 `rtosTask.c` 增加 `StartXTask` 任务壳（明确周期），并在平台 `os_task_create()` 增加创建项。
4. 把入口声明接入对应聚合头；如需在启动期初始化，新增 `ARNICS_GLOBAL_REGISTRY` 条目或在部门 process 内自做。
5. 明确消息协议、线程安全、响应 ID 关联、周期与资源释放规则。
6. MCU 下若需独立加载，给 entry 表加专属链接段（命名风格 `._entry_x_api`），并在移植处同步段名。

**入口表拼装**（`Inc/typedef.h:214`）：用 `T_TYPEDEF` 声明指针类型、`T_STRUCT_MEMBER` 加成员、`INIT_MEMBER` 绑真实函数；`entry_x_api.c` 中先 `#undef 函数名` 再 include `x_process.h`，保留 undef 顺序防自污染。

> [风险] 不要让 process 内部默认 `while(1)` 常驻却又在任务壳依赖外层 delay——参考 guard 的“delay 在循环内部”写法以维持真实节拍。

## 2. 新增事件员工

1. 在 `eventList.h` 修改 `REGISTER_ENTRIES`，用 `X(func, employ_kind, needRsp)` 建立条目（替换默认 NULL 哨兵）。
2. 按 **命名即路由** 规则，在 `messge_deliver_t`（`centerEvent.h`）内追加：
   - 消息字段 `func##_msg`；
   - 其类型 `func##_msg_t`（请求结构命名约定 `{函数名}_msg_t`）。
3. 选择雇佣类型：
   - `EVENT_INTERNAL_EMPLOY(1)`：空闲轮询 + 带参执行，唯一可用 `EVET_DELAY`；
   - `EVENT_EXTERNAL_EMPLOY(2)`：消息驱动执行一次；
   - `EVENT_HIRED_EMPLOY(3)`：新建独立任务，同名拒绝重入。
4. 若用雇佣任务，在 `HIRD_EMPLOY_STATIC_REFERENCE` 用 `Y(name, priority, stack_size)` 显式登记栈与优先级（未登记静默回退 256/Normal，MCU 易溢出）。
5. 回调参数生命周期：
   - `needRsp=false`：雇佣参数由任务自己释放；
   - `needRsp=true`：由主循环 `hird_employ_message_handle` 回收。
   两者不可混用，保证恰好释放一次。
6. 同步检查全部消费点：`event_list_register` 的映射、`offsetof/sizeof`、发送 API 与响应回收 API。
7. 不要绕过事件中心直接改其静态标志或映射表。

> [风险] 事件位号 = 注册表下标，重排即改变全部位号，无版本兼容；调用方与事件中心须用同一份 `eventList.h` 重新编译。

## 3. 新增数据对象

1. 在对象 public/private 头中定义结构与公开 API：跨模块共享放 `*Public.h`，内部实现放私有 `.h/.c`。
2. 用 `X(auth, index, type, subtype, var, len, key)` 加入对应 `*_ENTRIES`：
   - `auth`：R/W 权限位（结构容器可用 NA）；
   - `index`：经 `DATA(name)` 显式给定；
   - `var`：变量地址（字符串字段传数组名首地址，数值传 `&member`）；
   - `len`：真实 sizeof；
   - `key`：远程字符串键（**一旦发布勿改**）。
3. 确保地址、长度、类型、权限一致；字符串元素 `subtype=TYPE_CHAR`。
4. 若持久化：
   - 在域 `.h` 的 store 结构用 `SOTRE_SUPPORT(var)` 加 CRC 成员；
   - 在 `.c` 用 `DEFINE_DATA_ACTION_FUNC(store_type, var)` 生成 action；
   - 在 save/load 中 `DATA_ACTION_FUNC(store, var, DATA_PACK/DATA_LOAD)`；
   - 选对分区名（`"arnicsPara"` / `"systemCfg"` / ...）。
   缺任一步则不保存。
5. 数据索引须稳定：`DATA(name)` 显式值不变则重排不影响索引；新增/删改 `DATA(name)` 影响枚举与 `MAX_COUNT`。
6. 远程以 `key` 匹配，是跨版本最稳定契约；结构体演进需自行引入版本号（框架当前不提供）。
7. CRC 失败要提供 reset 默认值实现（勿学 `system_cfg_reset` 留空）。

## 4. 新增设备 / 驱动

1. 在 BSP 提供外设实例与 `bsp_*` 函数实现（产品工程侧）。
2. 在 `drivers/bsp/drivers_var.c` 的 `DEVICE_MAP_X` 追加 `X("逻辑名", &实例, "类型串")`。
3. 在 `bsp_def.h` 的对应 MCU 分支：
   - 定义外设结构体；
   - 用参数 X 表 `*_PARAM_MAP_X` 描述可反射字段（支持嵌套路径 `huart.Init.BaudRate`）。
4. 新建 `component/inc/interface_x.h` 与 `component/src/interface_x.c`：
   - 实现 `dev_operations` 各回调（open/close/read/write/ctl/irq，不实现填 NULL）；
   - 定义 CTL 命令枚举（从 0）；
   - 用 `DRIVERS_ENABLE_X` 宏保护。
5. 在 `drivers_list.h/.c` 声明并组装 param_map 与 ops，加入 `device_type_maps`；在 `interface_Include.h` 收编头（**勿漏，参考 CAN 漏收编事故**）。
6. 上层只用 `dev_reg` 与 `dev_*`，不直接依赖 HAL。
7. 必检：`ds==0` 保留项与负值边界、操作函数空指针、缓冲指针类型契约（如 RNG 须 uint32*）、初始化顺序（实例缓冲先就绪再 open）。
8. 验证全链路：`device_map → device_type_maps → dev_operations → interface → BSP → HAL`。

## 5. 新增平台 / 移植

1. 在 `rtosInterface/<platform>/` 实现：
   - 启动入口 `<platform>_os_init`（创建 StartInitTask）；
   - 任务 / 延时 / 周期延时 / 互斥 / 队列 API。
2. 提供一份 `const queue_ops_t queue_ops_<platform>`（create/send/recv/peek/count）及队列 backend 控制块。
3. **手工补齐 6 个跨部门互斥量函数** + `compat_init_mutexes()`：
   `TakeAdMsgQueueMutex/ReleaseAdMsgQueueMutex`、`TakeEventosMsgQueueMutex`（+ Release）、`TakeEventosMutex`（+ Release）、`TakeMediaMutex/ReleaseMediaMsgQueueMutex`。
4. 在 `projDefine.h` 增加互斥平台选择（保持三选一校验），并让 `queue_port.c` 的 `CURRENT_QUEUE_OPS` 能选到新 ops。
5. 处理 `port` 的内存、tick、存储与日志依赖：
   - 落盘：实现 `internal_plat_erase/write/read`（或给出 .bin 模拟）；
   - 时间：明确 delay 单位统一为 ms；
   - 日志时间戳：实现 `uflog_get_timestamp`。
6. 保持公共 API 签名与时间单位一致；验证线程自删除、队列容量、互斥语义、BLOCK_DELAY 是否正确翻译为真永久等待。

> [风险] win/linux 的 Suspend/Resume 非真临界，移植时不应假设为全局关调度；优先级相对等级到原生值的映射必须实测。

## 6. 代码与验证规则

- 头文件先声明公共契约，C 文件实现；C/C++ 混编入口用 `extern "C"`。
- 注册表优先 X-macro，避免声明/定义/数量重复维护；新增消费宏时形参避开 `name/len/size` 等通用名，或在点位重命名。
- 不把业务逻辑下沉到 drivers/core，不把平台原生 API 上浮到业务部门。

**每次扩展至少验证**：

- [ ] CMake 是否收集到源文件（必要时 re-configure）；
- [ ] 平台宏唯一；
- [ ] 初始化顺序成立；
- [ ] 空指针 / 边界（含 ds 负值、字符串 NULL）；
- [ ] 资源恰好释放一次；
- [ ] 消息响应 ID 闭环；
- [ ] 持久化分区名 / 偏移 / 擦写粒度 / CRC；
- [ ] 设备全链路；
- [ ] 主机与 MCU 分别用对应工具链验证（主机 CMake 不替代 MCU 编译）。

设计文档不能替代源码证据；功能仍为空函数应标 [占位]，不对外宣称已实现。

# arnics-os AI 知识库

> 本目录是 arnics-os 的**机器可读知识底座**：把框架的架构、模块、流程、调用链、配置与扩展规范固化为高信息密度的表格，让新接手的 AI（或开发者）不读全量源码即可建立精确心智模型，并能直接据此定位文件、符号与扩展点。
>
> 阅读策略：先读本 README 建立全局，再按任务类型跳转对应文档；动手修改前务必回到源码锚点二次确认。
>
> **位置说明**：本目录位于 `arnics-os-ai/reference/`，文中指向仓库源码的链接统一用 `../../`（如 [`arnicsCore.h`](../../arnics-os/core/arnicsCore.h)），同目录文档之间用文件名直链。上层的入门与规则文档（`01`~`06`、`AGENTS.md`）见 [../README.md](../README.md)。

引用代码用于说明现有实现。原有标识符按源码保留，新建模板和示例按 [C 编程风格规范](../05-编码约定.md) 编写。

## 资料元数据

| 字段 | 值 |
|---|---|
| `schema_version` | 1.0（本知识库的格式版本，与软件无关） |
| `source_root` | `arnics-os/` |
| `analysis_scope` | C/C++ 源码、头文件、CMake、构建脚本、README、已有设计文档 |
| `snapshot` | 2026-09-21（基于仓库历史副本） |
| `reconciled` | 2026-11-24 按仓库当前 `develop` 校对：平台宏自动识别、`_GNU_SOURCE` 由 CMake 注入、Linux 构建目录 `out/<type>`、`coverage.md` §3.1 已修复项 |
| `platform_default` | 无固定默认，按编译器内建宏自动识别（`_WIN32`→WIN、`__linux__`→LINUX、其它→MCU） |
| `code_scale` | 约 4.4 万行 C/C++（不含 `thirdParty/packages`） |
| `truth_policy` | **以源码实现为唯一事实来源**；设计文档仅作补充，冲突时以代码为准 |

## 版本说明（务必先读，避免混淆）

arnics-os **没有单一的“整体版本号”**。所谓版本分散在三处，且互不一致，引用时必须指明是哪一个：

**1. 框架内核版本（主版本，通常说的“arnics 版本”指它）**

| 组件 | 版本 | 宏 / 锚点 |
|---|---|---|
| **arnicsCore 执行内核** | **V2.0.1** | `ARNICS_CORE_VERSION_NUMBER` [`arnicsCore.h:21`](../../arnics-os/core/arnicsCore.h#L21) |

**2. 子模块各自的独立版本号（与内核版本无关，独立演进）**

| 子模块 | 版本 | 锚点 |
|---|---|---|
| separateSM 分离式状态机 | 1.0.2 | [`separate_core.h:8`](../../arnics-os/core/separateSM/separate_core.h#L8) |
| centerEvent 事件模块 | 1.0.4 | [`eventCore.h:42`](../../arnics-os/dePartment/centerEvent/eventProcess/eventCore.h#L42) |
| rollDB 时序数据库 | 1.0.1 | [`rollTs.h:73`](../../arnics-os/thirdParty/rollDB/core/rollTs.h#L73) |
| struct2json | 1.0.2 | [`s2j.h:41`](../../arnics-os/thirdParty/struct2json/inc/s2j.h#L41) |
| modContact 模组通讯 | 1.0.4 | [`mctCore.h:36`](../../arnics-os/thirdParty/modContact/core/mctCore.h#L36) |
| Unity 测试框架 | 2.6.0（第三方） | [`unity.h:12`](../../arnics-os/thirdParty/unity/unity.h#L12) |
| uflog 日志 | 1 | [`uflog.h:13`](../../arnics-os/thirdParty/uflog/uflog.h#L13) |

**3. Git 标签（仓库历史快照，≠ 软件版本）**

| Git tag | 日期 | 说明 |
|---|---|---|
| `V1.0.1` | 2025-05-26 | 旧快照标签 |
| `V1.0.2` | 2025-06-29 | 旧快照标签 |

> [风险] **不要把 git tag `V1.0.x` 与内核 `V2.0.1` 或任何子模块版本对应**——它们只是历史提交标记，命名巧合但无版本映射关系。判断当前代码版本，一律以源码中的版本宏为准（内核看 `arnicsCore.h:21`），不看 `git tag`。
>
> 文档中单独写“arnics V2.0.1”时，默认指**内核版本 V2.0.1**。

## 文档导航

| ID | 文档 | 用途 | 何时读 |
|---|---|---|---|
| A01 | [architecture.md](architecture.md) | 全景架构、分层、依赖方向、核心机制与数据流 | 第一次接触；建立全局观 |
| A02 | [modules.md](modules.md) | 模块/文件清单、全量函数表、结构体字段表、状态标注 | 定位符号、判断某能力是否实现 |
| A03 | [flows.md](flows.md) | 启动、周期任务、事件、数据持久化、设备访问时序 | 理解运行时行为与先后次序 |
| A04 | [callgraph.md](callgraph.md) | 关键调用链、跨层映射、检索关键词 | 追调用、排错、grep 锚点 |
| A05 | [configuration.md](configuration.md) | 平台宏、组件开关、Flash 分区、驱动启用宏、构建方法 | 切平台、裁剪、移植、构建 |
| A06 | [extension.md](extension.md) | 新增部门/事件/数据对象/设备/平台的标准规范与清单 | “应该怎么做”的扩展任务 |
| A07 | [coverage.md](coverage.md) | 覆盖矩阵、空实现、已知缺陷与风险 | “当前是否真的实现”、风险评估 |
| — | [entities.jsonl](entities.jsonl) | 每行一个可检索实体，字段稳定，便于向量/关键词索引 | 程序化检索、构建索引 |

### Skill（过程性执行手册）

> 文档回答「是什么/规范条文」；skill 回答「某任务该按什么步骤做、跑什么命令、过什么门、产出什么」。按任务类型读取对应 [skills/](skills/) 下的 `SKILL.md`。

| Skill | 何时用 |
|---|---|
| [new-data-domain](skills/new-data-domain/SKILL.md) | 在 dataPlat 新增一整套 dataObj，并在 dataManager 接入类似 dataJson 的打包流（在线 JSON 读写 + 落盘 CRC16 持久化） |

## 一分钟架构速览

**定位**：arnics-os 不是单一黑盒 RTOS，而是一个以**表驱动内核**为中心、社会仿生“部门”组织业务、跨 Windows / Linux / FreeRTOS(MCU) 的嵌入式系统框架。

**分层（自下而上）**：

```text
BSP / HAL / MCU 硬件 / Flash / 外设
  ▲
port（内存 / 存储 / Tick / MCU 适配） + rtosInterface（OSAL：Win / Linux / FreeRTOS）
  ▲
drivers（类 Unix 设备模型 dev_reg/open/read/write/ctl/irq）
dataPlat（dataApi → dataCore → dataManager → dataObj，经 port 落盘）
  ▲
routine（初始化/任务清单 X-macro 注册表）
  ▲
arnicsCore（按 department / name / level 分发的表驱动内核）
  ▲
六大部门（centerEvent / centerBusiness / centerMedia / centerGuard / centerAdministrative / centerConsole）
```

**六条核心机制**：

1. **表驱动内核**：能力注册为 `arnicsFuncItem_t{department, name, func, level}`，按 `department / name / level` 检索执行，内核只持表指针与长度，零内存分配。
2. **X-macro 注册**：初始化表、数据对象表、事件注册表、队列清单、设备树均由 X-macro 一处定义、编译期生成原型/表/枚举/字符串，避免重复维护。
3. **入口 API 聚合**：部门与 RTOS 的公开 API 以函数指针结构体（`tRTOSEntry`、`t*Entry`）聚合，调用名经宏改写为表间接调用；MCU 下放入指定链接段，形成可替换的跨模块边界。
4. **数据公私有分离**：数据对象的私有结构与公开字段分离，`dataParaList_t` 保存权限、索引、类型、地址、长度、键名；按索引 O(1) 访问，可持久化、可 JSON 远程读写。
5. **设备描述符模型**：设备按名字注册为描述符，操作经 `dev_operations` 向量转发到 component 接口，再到产品 BSP / MCU HAL。
6. **统一队列抽象**：仿 Zephyr 的 `queue_t` 描述符 + `queue_ops_t` 函数表，`QUEUE_TABLE` X-macro 定义全部队列，平台 backend 实现各自原语，旧 API 经 `compat_queue.c` 桥接。

## 统一实体关系（贯穿全部文档）

```text
main → arnics_task_init（OSAL）→ StartInitTask → arnicsCore → routine/任务管理器 → 六大部门
department → entry_*_api（函数指针表）→ *_process / 状态机 / 消息实现
data object → dataClass X-macro → dataplat_instance → dataApi/dataManager → port 存储
device → dev_reg → device_map → device_type_maps → dev_operations → component interface → BSP/MCU HAL
queue → QUEUE_TABLE X-macro → queue_id_t → queue_t 描述符 → queue_ops_t → 平台队列原语
```

## AI 检索规则

1. **先定位再读码**：按 `entity_id`、模块目录或符号名定位，再读源文件锚点（`相对路径:行号`）确认。
2. **区分“应该如何”与“当前是否实现”**：规范问题查 [extension.md](extension.md)；实现状态与缺陷查 [coverage.md](coverage.md)。
3. **跨平台必双查**：任何平台相关问题同时查 [configuration.md](configuration.md) 与对应 `rtosInterface/<platform>/`。
4. **不据命名推断**：所有调用链以源码真实函数名为准，不依据部门/文件命名臆测未完成的业务。
5. **修改前确认四问**：目标产品/副本、目标层（驱动/平台/数据/任务/事件/三方）、平台、验证方式。本仓库为独立开源仓库；产品内存在分叉副本，公共修改不会自动同步。

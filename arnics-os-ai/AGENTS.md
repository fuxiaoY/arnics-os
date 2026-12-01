# AGENTS.md — arnics-os 给 AI 助手的规则卡

> 本文件位于 `arnics-os-ai/`。如果工具只读取仓库根目录的规则文件，请在根目录放一行指针：
> `详见 arnics-os-ai/AGENTS.md 与 arnics-os-ai/README.md。`
>
> 详细内容见同目录 `README.md`（索引）、`01`~`06` 六份文档；逐符号的模块/流程/缺陷明细在 `reference/`（`A01`~`A07` + `entities.jsonl`）。下面是必须遵守的硬规则。

## 硬规则

1. **先读再改**：改任何代码前，读同目录的 `06-AI改代码指南.md` 第 1 节与第 3 节（已知陷阱），并遵守 [C 编程风格规范](05-编码约定.md)。该规范也适用于设计文档中的 C 示例。
2. **三平台同构**：`rtosInterface/` 下任何改动，Linux / Windows / FreeRTOS 三个后端必须同步。只改一个后端 = 未完成。
3. **平台守卫**：每个后端 `.c` 整个文件包在 `#if PLATFORM_LINUX` / `PLATFORM_WIN` / `PLATFORM_MCU` 里。CMake 会把三套全部收进编译，靠宏隔离。
4. **不写死平台宏**：`Inc/projDefine.h` 的自动识别块（第 16-24 行）是唯一判定点。禁止硬编码 `#define PLATFORM_LINUX 1`。
5. **不手写特性宏**：Linux 后端的 `_GNU_SOURCE` 由 `CMakeLists.txt` 第 6 节按文件注入。禁止在 `.c` 里 `#define _GNU_SOURCE`。
6. **不碰第三方**：`arnics-os/thirdParty/` 只读；需要适配就在包装层做。
7. **类型字宽**：需要确定位宽时用 `<stdint.h>`（`uint32_t`），因为 `int32` 是 `signed long`，LP64 下为 64 位。
8. **改 API 表三处同步**：`entry_xxx_api.h` 的类型与成员、`entry_xxx_api.c` 的 `INIT_MEMBER`、`rtosInterface.h`（或部门头）的声明。漏初始化只会运行时空指针。
9. **验证后才说完成**：至少 Windows(MSVC)+Linux 构建通过，且与基线比没有新增告警。无法验证就明说"未验证"。
10. **提交与推送**：默认只本地提交。用户明确要求时按指定分支推送。commit message 单行中文 `【模块】:描述`，无 body。

## 快速定位

| 想知道 | 看 |
|---|---|
| 系统怎么启动的 | `01-架构总览.md` 第 4 节；`reference/flows.md` §1 |
| 内核注册表怎么写 | `02-内核与部门协作.md` 第 1 节；`reference/modules.md` §1 |
| 队列/互斥怎么加 | `03-操作系统抽象层.md` 第 7 节；`reference/extension.md` |
| 编译不过 | `04-构建与运行.md` 第 6 节；`reference/configuration.md` |
| 命名/类型/注释规范 | `05-编码约定.md` |
| 踩过的坑 | `06-AI改代码指南.md` 第 3 节；`reference/coverage.md` §3.1（已修复） |
| 某功能到底实现没有 | `reference/coverage.md` |
| 某符号/结构体字段在哪 | `reference/modules.md`、`reference/entities.jsonl` |

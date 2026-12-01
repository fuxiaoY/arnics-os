---
name: new-data-domain
description: 在 dataPlat 中从零建立一整套 dataObj（Public/私有/.c 三件套 + X 七字段元数据），并在 dataManager 中接入一套类似 dataJson 的数据打包格式流（在线 JSON 序列化 + 落盘 CRC16 打包）。当用户要"新增一个参数/配置/状态域、加一组能远程读写或掉电保存的数据"时使用。
---

# 新建 dataPlat 数据域（dataObj + dataManager 打包流）

> **用途**：这是在 dataPlat 里新增一个数据域（一组相关参数/配置/状态）的唯一执行手册。照此可一次建出 dataObj 三件套，并让这组数据同时具备 **在线 JSON 读写** 与 **掉电 CRC 持久化** 两种打包能力。
>
> **事实原则**：框架已有宏和符号以当前源码为准。新增文件、函数及变量按 [C 编程风格规范](../../../05-编码约定.md) 编写。行号会漂移，定位用符号名和搜索。

---

## 0. 你将产出什么

一个新域（示例用短名 `netCfg`）= **3 个新文件 + 2~4 处接线**：

| 类型 | 文件 | 职责 |
|---|---|---|
| 公有头 | `dataPlat/dataObj/netCfg/net_cfg_public.h` | 公有结构体 + 本域 `X` 七字段条目宏 |
| 私有头 | `dataPlat/dataObj/netCfg/net_cfg.h` | 实例声明 + CRC 打包空间类型 |
| 实现 | `dataPlat/dataObj/netCfg/net_cfg.c` | 实例定义 + action + save/load |
| 接线 | `dataObj/dataClass.h` | 3 个分支各加 1 行（结构体/条目/公有头）+ 可选第 4 域 paralist |
| 打包 | `dataManager/dataJson.h` 补 1 个声明 + 新建 `dataManager/data_net_cfg_pack.c` | 类似 dataJson 的域打包接口 |

---

## 1. 核心心智模型：两种"打包格式流"，同一份元数据

dataPlat 的数据只有**一份描述**——`X(七字段)` 元数据；它同时驱动两条打包流：

```text
                      ┌──────── 同一份 X(七字段) 元数据 ────────┐
                      │                                          │
 在线请求 ArgReq      │ jsonMethod()        dataJson.c            │
  {"key":"~"/value} ──▶│  按 key 匹配 → packToJSON / setToJson     │──▶ JSON 文本（在线序列化流）
                      │  读 R / 写 W，结果字符串                   │
                      │                                          │
 落盘 save/load       │ DATA_ACTION_FUNC    dataStore.h           │
                      │  pack: memcpy 值 → 回填 CRC16              │──▶ [uint16 crc16][data]
 ───────────────────▶│  load: 校验 CRC16 → memcpy 取 值           │     二进制持久化流
                      └──────────────────────────────────────────┘
```

- **在线流（dataJson，仿 JSON-RPC）**：入参是请求字符串，出参是 JSON 文本。
- **落盘流（dataStore，CRC16 帧）**：单字段布局恒为 `[uint16 crc16][真实数据]`，CRC 只覆盖数据区，初值 0、查表法 `DL_CRC16`。

**结论**：你要做的不是再写一套引擎，而是**建出本域的 X 元数据，再把它绑定到现成的通用打包引擎上**。

### 现有三域与文件锚点（先读它们再动手）

| 域 | 目录 | 打包范本 | 特点 |
|---|---|---|---|
| arnicsPara | `dataObj/arnicsPara/` | 多字段各一个 CRC | 含已知 load 长度 bug（见 §7） |
| systemCfg | `dataObj/systemCfg/` | 整结构一个 CRC | **最完整、最该照抄的模板** |
| systemStatus | `dataObj/systemStatus/` | 无 save/load | 最小骨架 |

通用引擎在 `dataManager/dataJson.c`（`jsonMethod` / `packToJSON` / `setToJson` / `UnityParaInterfaceGetSet`）。

---

## 2. 开工前先确认（向用户问清，别臆测）

1. **域短名** `D`（决定文件名/宏名）与**实例名**（如 `g_net_cfg`）。
2. **结构体字段**：每个字段名、类型、数组长度；哪些对外可见。
3. **每个字段权限**：`R` 只读 / `R|W` 可读写 / 容器用 `NA`。
4. **是否掉电保存**；保存就需要确认**分区名**（复用既有分区还是新增分区）。
5. 数据模型属于：参数(arnicsPara) / 配置(systemCfg) / 状态(systemStatus) 哪一类，决定要不要进 boot load。

---

## 3. 七字段契约（核心，逐条记牢）

`X(auth, index, type, subtype, var, len, key)` 被消费成 `dataParaList_t`：

| 位 | 字段 | 填什么 | 易错点（编译器不报错） |
|---|---|---|---|
| 1 | `auth` | `R` / `R\|W` / 容器 `NA` | 位掩码，不是字符 |
| 2 | `index` | **`DATA(成员名)`** → `DATA_PLAT_成员名` | 靠枚举**位置**取值，重排即漂移 |
| 3 | `type` | `TYPE_STRING`/`TYPE_UINT16`/`TYPE_BOOL`/`TYPE_STRUCT`… | 必须与真实 C 类型一致 |
| 4 | `subtype` | 字符串元素填 `TYPE_CHAR`，其余 `TYPE_NULL` | 数组元素类型看这里 |
| 5 | `var` | **字符串=数组名首地址（无 `&`）**；**数值=`&成员`**；容器=`&实例` | 漏/多 `&` 会取错地址 |
| 6 | `len` | **`sizeof(字段)`** 真实字节数 | 禁止用 `sizeof(指针)` |
| 7 | `key` | 远程字符串键，**全局唯一、发布后不可改** | 改 key 即破坏远程兼容 |

> 类型枚举全集见 `dataCore/dataStruct.h` 的 `dataType_e`（`TYPE_UINT8/UINT16/UINT32/INT/FLOAT/BOOL/STRING/STRUCT/ARRAY…`）。

---

## 4. 实施步骤（按序）

下文以 `netCfg` / 实例 `g_net_cfg` 为例，照抄改名即可。

### 4.1 公有头 `net_cfg_public.h`

```c
#ifndef ARNICS_NET_CFG_PUBLIC_H
#define ARNICS_NET_CFG_PUBLIC_H

#include <stdbool.h>
#include <stdint.h>

#ifdef __cplusplus
extern "C"
{
#endif

/* 对外公有结构体 */
typedef struct
{
    uint32_t       save_ts;        /* 无 X 条目，仅作保存时间戳 */

    char         wifi_ssid[32];
    char     wifi_password[64];
    uint16_t     mqtt_port;
    bool           dhcp_en;
} netCfg_t;

extern bool net_cfg_save(void);
extern bool net_cfg_load(void);

/* 本域 X 条目：被 dataObj 总表、域 paralist、JSON/CRC 打包共同消费 */
#undef X
#define X(auth, index, type, subtype, var, len, key) + 1
#define NET_CFG_ENTRIES                                                                                                              \
    X(NA,    DATA(g_net_cfg),     TYPE_STRUCT, TYPE_NULL, &g_net_cfg,              sizeof(g_net_cfg),               "g_net_cfg")     \
    X(R | W, DATA(wifi_ssid),     TYPE_STRING, TYPE_CHAR, g_net_cfg.wifi_ssid,     sizeof(g_net_cfg.wifi_ssid),     "wifi_ssid")     \
    X(R | W, DATA(wifi_password), TYPE_STRING, TYPE_CHAR, g_net_cfg.wifi_password, sizeof(g_net_cfg.wifi_password), "wifi_password") \
    X(R | W, DATA(mqtt_port),     TYPE_UINT16, TYPE_NULL, &g_net_cfg.mqtt_port,     sizeof(g_net_cfg.mqtt_port),     "mqtt_port")    \
    X(R | W, DATA(dhcp_en),       TYPE_BOOL,   TYPE_NULL, &g_net_cfg.dhcp_en,       sizeof(g_net_cfg.dhcp_en),       "dhcp_en")

#ifdef __cplusplus
}
#endif
#endif
```

### 4.2 私有头 `net_cfg.h`

```c
#ifndef ARNICS_NET_CFG_H
#define ARNICS_NET_CFG_H

#ifdef __cplusplus
extern "C"
{
#endif
#include "Inc/typedef.h"
#include "Inc/projDefine.h"

#include "dataPlat/dataObj/netCfg/net_cfg_public.h"
#include "dataPlat/dataManager/dataStore.h"

/* 实例 */
extern netCfg_t g_net_cfg;

/* 持久化打包空间：整结构一个 CRC（同 systemCfg 写法） */
STRUCT_WITH_CRC(netCfg_t, g_net_cfg);   /* 生成 arnicsDataPlatg_net_cfg_t { uint16 crc16; netCfg_t g_net_cfg; } */

typedef struct
{
    SOTRE_SUPPORT(g_net_cfg);          /* 嵌入上面的 CRC 结构联合体，成员名 g_net_cfg_store */
} dataStoreNetCfg_t;

#ifdef __cplusplus
}
#endif
#endif
```

> 需要"每字段独立 CRC、单字段损坏独立恢复"时，改用 arnicsPara 写法：对每个字段 `STRUCT_WITH_CRC(类型, 字段)` 并在 `dataStore..._t` 里逐个 `SOTRE_SUPPORT(字段)`。

### 4.3 实现文件 `net_cfg.c`

```c
#include "net_cfg.h"
#include "port/portInclude.h"
#if PLATFORM_MCU
#pragma arm section code = "._entry_dataplat_api"
#endif

netCfg_t g_net_cfg = {0};

/* CRC 失败时的默认值：必须实现，勿学 system_cfg_reset 留空 */
static void net_cfg_reset(void)
{
    g_net_cfg = (netCfg_t){0};
}
DEFINE_DATA_ACTION_FUNC(dataStoreNetCfg_t, g_net_cfg)   /* 生成 g_net_cfg_data_action() */

bool net_cfg_save(void)
{
    bool result = false;
    dataStoreNetCfg_t net_cfg_store;
    DATA_ACTION_FUNC(&net_cfg_store, g_net_cfg, DATA_PACK);                       /* 打包：memcpy + 回填 CRC */
    result = data_save(PARTITION_NAME_NET_CFG, 0, (uint8_t *)&net_cfg_store, sizeof(net_cfg_store));
    return result;
}

bool net_cfg_load(void)
{
    bool result = false;
    bool need_reset_load = false;
    dataStoreNetCfg_t net_cfg_store;
    data_load(PARTITION_NAME_NET_CFG, 0, (uint8_t *)&net_cfg_store, sizeof(net_cfg_store));
    result = DATA_ACTION_FUNC(&net_cfg_store, g_net_cfg, DATA_LOAD);              /* 校验 CRC 并取值 */
    if (!result)                       /* CRC 失配 → 默认值恢复 + 回写 */
    {
        need_reset_load = true;
        net_cfg_reset();
    }
    if (need_reset_load)
    {
        result = net_cfg_save();
    }
    return result;
}
```

### 4.4 接线 `dataObj/dataClass.h`（3 个必改 + 可选 paralist）

```c
#ifdef DATA_ALL_STRUCT
...
#include "dataPlat/dataObj/netCfg/net_cfg.h"          /* ① 私有序列化结构 */
#endif

#ifdef DATA_CLASS
...
NET_CFG_ENTRIES                                      /* ② 并入全局 para_table */
#endif

#ifdef DATA_PUBLIC_STRUCT
...
#include "dataPlat/dataObj/netCfg/net_cfg_public.h"    /* ③ 公有结构 */
#endif
```

**可选但推荐（为新域建独立 paralist，供域打包接口使用）**——同文件再加：

```c
#ifdef DATA_LIST
...
extern const dataParaList_t UNITY_NET_CFG_PARALIST[];
extern uint16_t unity_net_cfg_para_num_get(void);

#elif defined(DATA_LIST_INSTANCE)
...
const dataParaList_t UNITY_NET_CFG_PARALIST[] =
{
    NET_CFG_ENTRIES
};
uint16_t unity_net_cfg_para_num_get(void)
{
    return (sizeof(UNITY_NET_CFG_PARALIST) / sizeof(dataParaList_t));
}
#endif
```

> `dataManager/dataManagerList.h/.c` 已分别触发 `DATA_LIST` / `DATA_LIST_INSTANCE`，所以上面的 paralist 会自动生成，无需额外注册。

### 4.5 在 dataManager 接入"类似 dataJson"的打包接口

关键事实：通用引擎 `UnityParaInterfaceGetSet()` 已能对**任意** paralist 打包，但它**当前没在 `dataJson.h` 声明**。先补声明：

```c
/* dataManager/dataJson.h，与其它 Unity* 声明并列 */
extern char *UnityParaInterfaceGetSet(const char          *p_request,
                                      const dataParaList_t *p_parameters,
                                      uint16_t              length,
                                      jsonFomat_e           format);
```

然后新建域打包文件 `dataManager/data_net_cfg_pack.c`（薄绑定：域 paralist → 通用引擎，**不重复实现引擎**）：

```c
#include "dataPlat/dataManager/dataJson.h"
#include "dataPlat/dataManager/dataManagerList.h"
#include "port/arnicsMalloc.h"
#if PLATFORM_MCU
#pragma arm section code = "._entry_dataplat_api"
#endif

void unity_net_cfg_interface(const char *p_request, unityCb cb)
{
    char *p_json_out = NULL;

    if (p_request != NULL)
    {
        const char *p_normalized_request = (strstr(p_request, "{all}") != NULL) ? "all" : p_request;
        p_json_out = UnityParaInterfaceGetSet(p_normalized_request,
                                              UNITY_NET_CFG_PARALIST,
                                              unity_net_cfg_para_num_get(),
                                              FORMAT);
    }

    if (p_json_out != NULL)          /* 解析失败引擎返回 NULL，必须挡（RISK-008） */
    {
        cb(p_json_out);
        arnicsFree(p_json_out);      /* cJSON_Print 的结果由调用方释放 */
    }
    else
    {
        cb("{\"error\":\"parse failed\"}");
    }
}
```

在 `dataJson.h`（或聚合头）追加 `extern void unity_net_cfg_interface(const char *p_request, unityCb cb);`。

> **零代码替代方案**：`key` 全局唯一时，直接对全局 `dataplat_instance.para_table` 调 `UnityParaInterfaceGetSet(req, ..., max_count, FORMAT)` 即可按 key 打包新域字段，不必建 paralist/接口。需要清晰域边界时才用上面的薄接口。

### 4.6 分区（仅掉电保存时）

- 主机：`PARTITION_NAME_NET_CFG` 取任意名，运行时自动生成 `./netCfg.bin`。
- MCU：在 `port/arnicsPort.h` 加 `#define PARTITION_NAME_NET_CFG "netCfg"`，并在 **FAL 分区表里建同名分区**（名字必须逐字一致），偏移不得与现有域重叠（arnicsPara/systemCfg/systemStatus 已占 `0x0–0x5000`，新区从 `0x5000` 起）。FAL 缺失则 `fal_partition_find` 静默返回 NULL。
- 若要开机自动加载，在 `routine/arnicsTaskManager.c` 的 `param_init()` 里追加 `net_cfg_load();`。

---

## 5. 请求/响应协议（打包流的使用契约）

| 请求 | 含义 | 响应 |
|---|---|---|
| `"all"` 或 `"{all}"` | 读全部 R 字段 | `{...字段值}` |
| `{"wifi_ssid":"~"}` | 读字段（值 `"~"`=取） | `{"wifi_ssid":"home"}` |
| `{"mqtt_port":1883}` | 写字段 | `{"mqtt_port":"OK"}` |
| 写只读字段 | 权限拒绝 | `{"key":"auth W denied"}` |

---

## 6. 门检清单（没过不算完成）

**编译前（机械可判）**
- [ ] dataClass.h 三个分支的 include 齐全；`NET_CFG_ENTRIES` 宏名在定义处与所有使用处逐字一致。
- [ ] 每条 `X`：`var` 取址形式正确（字符串无 `&`、数值/容器有 `&`）；`len` 是字段真实 `sizeof`；`key` 全局唯一非空。
- [ ] 索引只**追加**、不插入/重排（见 §7）。
- [ ] 持久化四钩齐全：`STRUCT_WITH_CRC` + `SOTRE_SUPPORT` + `DEFINE_DATA_ACTION_FUNC` + save/load 里的 `DATA_ACTION_FUNC`。
- [ ] `reset()` 非空。

**编译门**
- [ ] 主机 `PLATFORM_WIN` 下构建通过（新 .c 由 CMake `GLOB_RECURSE` 自动收，必要时 re-configure）：
  ```powershell
  cmake -S . -B build-vs -G "Visual Studio 17 2022" -A x64
  cmake --build build-vs --config Debug --parallel 4
  ```

**运行门（必须真跑，禁止只编译就宣称完成）**
- [ ] 读：`{"key":"~"}` 与 `{all}` 返回正确值。
- [ ] 写：`{"key":v}` 返回 `"OK"`，对应变量确实改变。
- [ ] 持久化往返：save → 改值 → load，值被正确恢复。
- [ ] CRC 注入：破坏一个字节后 load 报 `CRC auth failed`、走 reset 默认值并回写。

---

## 7. 反模式与已确认缺陷规避

1. **禁止 `sizeof(指针)` 当结构长度**——arnicsPara 的 load 正因 `sizeof(p_store)`（指针大小，`arnicsPara.c` load 处）只读到头部，字段 CRC 恒失败、每次 reset。一律用栈上结构实例 + `sizeof(store类型)`。
2. **禁止重排 X 条目**——`index` 是枚举位置值，重排静默改变全部索引；要改只能在末尾追加，且调用方与本域用同一份头全量重编。
3. **禁止改 `key`**——`key` 是跨版本最稳定远程契约；持久化布局无版本号/魔数，结构演进后旧数据 CRC 必失配，需自行设计迁移。
4. **字符串拷贝**：引擎 `setToJson` 用的是无界 `strcpy`（已知缺陷）；加固时用 `strncpy(..., len-1)` 并保证结尾 `\0`，或写入前先判 `valuestring` 长度。
5. **NULL 防护**：`UnityParaInterfaceGetSet` 解析失败返回 NULL，回调前必须判空（RISK-008）。
6. **reset 不能留空**（勿学 `system_cfg_reset`）。
7. 业务侧不直接调原生 OS/文件 API，不经 `main` 传参假设自测开关（`main.c` 无 argv 处理）。

---

## 8. 源码锚点（按符号搜索，行号会漂移）

| 角色 | 文件 | 关键符号 |
|---|---|---|
| 最完整域模板 | `dataPlat/dataObj/systemCfg/` | `systemCfg_t` `SYSTEM_CFG_ENTRIES` `system_config_save/load` |
| 多 CRC 域模板 | `dataPlat/dataObj/arnicsPara/` | `ARNICS_PARA_ENTRIES` |
| 最小骨架 | `dataPlat/dataObj/systemStatus/` | `SYSTEM_STATUS_ENTRIES` |
| 全局注册/聚合 | `dataPlat/dataObj/dataClass.h`、`dataObj.c/.h` | `DATA_ALL_STRUCT/CLASS/PUBLIC_STRUCT/LIST` |
| 通用 JSON 引擎 | `dataPlat/dataManager/dataJson.c/.h` | `jsonMethod` `packToJSON` `setToJson` `UnityParaInterfaceGetSet` |
| CRC 打包宏/帧 | `dataPlat/dataManager/dataStore.h/.c` | `STRUCT_WITH_CRC` `SOTRE_SUPPORT` `DEFINE_DATA_ACTION_FUNC` `DATA_ACTION_FUNC` |
| 字段访问 | `dataPlat/dataCore/dataCore.c/.h`、`dataApi/dataApi.h` | `dataParaGetPtrEx` `DATA_PTR/GET/SET` `DATA()` |
| 分区/落盘 | `port/arnicsPort.h`、`port/arnicsStore.c` | `PARTITION_NAME_*` `internal_plat_*` |

# UFS 节点 RemoteStorage 数据格式

本文档描述 [vue-element-admin](https://github.com/weijia/vue-element-admin) 项目中 `nodes.vue` 页面通过 RemoteStorage 保存的节点数据结构。

> 同一个 `/ufs-nodes/` 目录里还有别的写端留下的文件（磁盘遥测、磁盘 SMART、规划中的挂载快照）。它们与节点对象**互不覆盖**，读端要按文件分类，见下一节。

## 存储路径

| 项目 | 说明 |
|------|------|
| **存储目录** | `/ufs-nodes/` |
| **单文件命名** | `{uuid}.json`（本文档主体，节点对象）；同目录还有另外三类文件，见下 |
| **Scope** | `remoteStorage.scope('/ufs-nodes/')` |

## 目录里同时存在的四类文件

`/ufs-nodes/` 是多写端共用的目录：节点控制、磁盘遥测、磁盘 SMART 各自成文件，**互不覆盖**。读端不能假设「一个 uuid 一个文件」，要按内容形态分类。

| 文件 | 生产者 | 内容 | 格式定义 |
|------|--------|------|----------|
| `{device_uuid}.json` | vue-element-admin `nodes.vue` / home_cloud `update_my_status()` / cpp-daemon | 节点对象（本文档），含 `capabilities` / `inbox` / `mqtt` 等控制字段 | 本文档 |
| `{device_uuid}_disks.json` | cpp-daemon `reporter.cpp`（启动时 + 每 24h）／zip-browser「上报遥测」 | 主机信息 + 物理/逻辑磁盘 + 分区映射，**含每个逻辑盘的 `SizeGB` / `FreeSpaceGB` / `UsedSpaceGB` / `UsagePercent`** | [host-disk-info-format.md](./host-disk-info-format.md) §3、§3.3–§3.6 |
| `{disk_serial}.json` | home_cloud `scripts/disk_info.py`（SMART 原始字段）；zip-browser 手工补写卷级扩展块 | 单块磁盘的 SMART 信息（`type:"disk"`，键名为磁盘序列号）；**2026-12-23 起其中 2 份带 `statsV` / `volumes[]`**（卷容量、逐卷在线），另新建 1 份 | [host-disk-info-format.md](./host-disk-info-format.md) §2；扩展字段与落地记录见 [disk-serial-file-format.md](./disk-serial-file-format.md) §2.1 |
| `{device_uuid}_mounts.json` | **已取消**（原计划 zip-browser）：本机当前挂载快照 | 不再单独成文件：盘符→`volumeId` 的挂载关系已由数据组的身份注册表承载（`volume` 实体的 `driveLetter` + `hostname` 别名），见 [device-identity-registry.md](./device-identity-registry.md) §4.6 | 不适用 |

分类判据（按顺序看，命中即止）：

1. 有 `host_info` / `physical_disks` → 主机+磁盘明细（`{device_uuid}_disks.json`）；
2. 有 `type: "disk"` 且有 `serial` / `attributes` → 单盘 SMART（`{disk_serial}.json`）；
3. 有 `uuid` + `last_access`（可能还带 `capabilities` / `inbox` / `mqtt`）→ 节点对象（`{device_uuid}.json`）。

> 注意：`listAllClients()` 之类「遍历 `/ufs-nodes/` 下所有 `.json`」的逻辑会把后几类文件一并读进来，必须用字段区分；SMART 记录里的 `uuid` 每次采集都会变，不能当主机身份用。
>
> 磁盘明细的刷新频率是**启动时 + 每 24 小时**（cpp-daemon 侧），不要当作实时指标使用。
>
> **两个 uuid 不是一回事**：`{device_uuid}.json` / `{device_uuid}_disks.json` 的 `device_uuid` 与 `{disk_serial}.json` 的 `host_uuid` 来自不同写端，同一台机器的这两个值通常**不相等**；同一块盘的 SN 在两套写端里也常是两种写法（WMI 在 NVMe 上给 EUI64，不是厂商串）。按 uuid 相等或 SN 字符串相等去关联，会得到「一块盘算成两条、两台机并成一台」的结果，详见 [host-disk-info-format.md](./host-disk-info-format.md) §3.6。
>
> **读端认领口径（已实现）**：zip-browser 不再用 `host_uuid` 造主机、也不再要求 SN 字符串相等，而是把两组 `{disk_serial}.json` 先收成一个「未认领 SMART 池」，再按身份注册表的别名去认：注册表里 `host_uuid` 是某主机的别名 → 挂到那台机；SMART 的厂商 SN 是某磁盘的别名 → 补到那块盘；两者都不认识才用 `host_name` 建一台标 `smartOnly` 的临时主机。池子清空是验收标准——未登记的 SMART 会以 `smartLeftovers` 计数暴露出来，而不是静默变成幽灵主机。

#### 目录实况（2026-12-23 盘点）

目录共 24 个文件，按类别：

| 类别 | 数量 | 备注 |
|------|------|------|
| 主机明细 `{device_uuid}_disks.json` | 若干（每台跑 cpp-daemon 的机器一个） | 本机那份 `8694cae7-…_disks.json` 当天被覆盖过两次，见下 |
| 节点心跳 / 节点控制 `{uuid}.json` | 多数 | **不含磁盘容量字段**（`build_time` / `capabilities` / `external_ip` / `hostname` / `inbox` / `internal_ips` / `mqtt` / `name` / `os` / `status` / `version`） |
| SMART 档案 `{serial}.json` | 5（`WD-WCAZAK926835` / `W620SWSM` / `MP51B95306882` / `S33JNY1J589326` / `93R7SZ7KS`），**另有 1 份 2026-12-23 新建**（`080305BB2200WBCVZR5C`） | 5 份的 Last-Modified 全在 2026-06-08 / 06-10，已停更；其中 `WD-WCAZAK926835` 与新建那份已追加 `statsV:1` / `volumes[]` 扩展块（手工补写）。字段局限见 [host-disk-info-format.md](./host-disk-info-format.md) 第 2 节，扩展见 [disk-serial-file-format.md](./disk-serial-file-format.md) 第 2.1 节 |

#### 谁写谁覆盖：`{device_uuid}_disks.json` 是单写者文件，但有两个写端

这个文件是**整份 PUT 覆盖**（不做读-合并，除非写端自己先 GET 再合并），而写它的不止一个程序：cpp-daemon 的定时上报、zip-browser 面板的「上报遥测」按钮。因此「这台机有几块盘」实际由**最后写的那次采集**决定。2026-12-23 在本机实测到一次完整覆盖：09:58 zip-browser 写入 3 盘 7 卷 → 10:21:39 旧版 daemon 整份覆盖回 1 盘 1 卷 → 10:25:15 已带离线保留的新版 daemon 启动，`keptOffline=0/0/0`（上一份里已经没有那两块盘，无对象可保）。

两个写端自 12-14 起共用同一套离线字段：`Online`（本次是否采到）/ `LastSeenAt`（最后真实采到的时间）/ `OfflineSince`（从何时起看不见），三张列表各记一套；`host_info.device_uuid` 不一致时绝不合并。细节见 [host-disk-info-format.md](./host-disk-info-format.md) 第 3.3 节末尾的「离线保留字段」。

> 单文件的根本限制：离线保留只能保「上一份里已经有」的条目，被整份覆盖抹掉的盘不会自己回来。改造方向（复用 `{serial}.json` 做按盘分片）见 [disk-serial-file-format.md](./disk-serial-file-format.md)，落点与覆盖全景见 [host-disk-data-map.md](./host-disk-data-map.md)。

2026-12-23 11:17 已按 09:58 快照把本机那份明细重建回 3 盘 7 卷（两块 USB 盘 `Online:false`，顶层带 `restored_at` / `restored_by` / `restored_note`），并给 `WD-WCAZAK926835.json` / `080305BB2200WBCVZR5C.json` 补上了卷级扩展块；重建后能否继续留得住，见 [host-disk-data-map.md](./host-disk-data-map.md) 第 3 节。

## 节点数据对象 (Node Object)

每个节点对应一个 JSON 文件，数据结构如下：

```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "name": "My Node Name",
  "status": "online",
  "last_access": 1719876543210
}
```

### 字段说明

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|------|------|------|--------|------|
| `uuid` | `string` | 是 | - | 节点唯一标识符，使用 UUID v4 格式 |
| `name` | `string` | 否 | `"New Client"` | 节点显示名称，可在 UI 中编辑 |
| `status` | `string` | 否 | `"active"` | 节点状态。存储时初始为 `active`，运行时被判断为 `online` / `offline` |
| `last_access` | `number` / `string` | 是 | `Date.now()` | 最后访问时间。存储时为时间戳(`number`)，读取后转换为浏览器本地时间字符串 |
| `capabilities` | `array` | 否 | `[]` | 该节点对外暴露的可被控制能力清单，详见[控制能力](#控制能力-capabilities) |
| `inbox` | `array` | 否 | `[]` | 发往本节点的命令队列，由控制端写入、被控端读取执行，详见[命令队列](#命令队列-inbox) |
| `mqtt` | `object` | 否 | - | MQTT 远程命令通道配置；节点启用 MQTT 时上报，供控制端定位发布地址与加密密钥，详见[MQTT 远程命令通道](#mqtt-远程命令通道-mqtt) |

### 状态流转

```
创建节点 -> status: "active"
定期更新 -> status: "online"  (最后访问时间在 30 分钟内)
超时离线 -> status: "offline" (最后访问时间超过 30 分钟)
```

### 前端运行时扩展字段

以下字段仅在 Vue 组件运行时使用，**不会**持久化到 RemoteStorage：

| 字段 | 类型 | 说明 |
|------|------|------|
| `connecting` | `boolean` | 是否正在尝试连接该节点，用于 UI 加载状态展示 |

## 设备控制 (Device Control)

在原有"节点上报状态"的基础上，扩展出**节点间互相下发指令**的能力：一个节点（控制端）可以向另一个节点（被控端）发送控制命令，被控端执行后回填状态与结果，实现双向回执。

命令通道复用节点自身的 JSON 文件：控制端向目标节点的 `inbox` 追加命令，被控端在自己的刷新周期读取并执行，结果写回同一条命令记录。

> 设计取舍：命令直接写在 `{uuid}.json` 内（无需新增目录），但意味着控制端的写操作与被控端的心跳/遥测写操作会落在**同一个文件**上。双方都必须遵守"读取-合并-写回"原则（见[并发与一致性](#并发与一致性)），不可整文件覆盖。

### 控制能力 (Capabilities)

`capabilities` 为被控端对外声明的**可被执行的能力清单**，控制端据此知道能下发哪些动作。数组中每个元素：

```json
{
  "id": "relay1",
  "type": "switch",
  "label": "继电器1",
  "params": { "state": ["on", "off"] }
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | `string` | 是 | 能力唯一标识，命令的 `action` 必须与之匹配 |
| `type` | `string` | 否 | 能力类型，如 `switch`(开关) / `action`(一次性动作) / `range`(数值范围) / `trigger`(触发) |
| `label` | `string` | 否 | UI 展示名称 |
| `params` | `object` | 否 | 该能力接受的参数 schema（如枚举值、取值范围），供控制端构造命令与 UI 渲染 |

> **标准能力命名约定（建议）**：为让不同节点互相识别，建议对常见能力使用固定的 `id`。已约定的有：
>
> | `id` | `type` | `label` | `params` | 说明 |
> |------|--------|---------|----------|------|
> | `power` | `action` | 电源控制 | `{"mode":["sleep","hibernate","shutdown","restart"]}` | 电源管理；`mode="hibernate"` 即休眠，`"sleep"` 即睡眠（挂起） |
> | `relayN` | `switch` | 继电器N | `{"state":["on","off"]}` | 受控开关，N 为编号 |
> | `snapshot` | `action` | 拍照 | - | 触发一次拍照/截图 |
>
> 其它能力可自行扩展 `id`，但建议全局唯一且语义稳定。

### 命令队列 (Inbox)

`inbox` 为发往本节点的命令数组。每条命令对象：

```json
{
  "cmd_id": "7f3b1c2e-8a3d-4f5a-9b2c-1d2e3f4a5b6c",
  "from": "550e8400-e29b-41d4-a716-446655440000",
  "action": "relay1",
  "params": { "state": "on" },
  "created_at": 1719876543210,
  "status": "pending",
  "result": null,
  "updated_at": 1719876600000
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `cmd_id` | `string` | 是 | 命令唯一标识（UUID v4），用于幂等去重与回执查询 |
| `from` | `string` | 是 | 控制端节点的 `uuid` |
| `action` | `string` | 是 | 要执行的能力 `id`，必须存在于目标节点 `capabilities` |
| `params` | `object` | 否 | 命令参数，需符合该能力 `params` 约定 |
| `created_at` | `number` | 是 | 命令创建时间（时间戳） |
| `status` | `string` | 是 | 命令状态，状态机见下 |
| `result` | `any` | 否 | 执行结果；`pending`/`executing` 时为 `null`，`done` 时为结果值，`failed` 时为错误原因 |
| `updated_at` | `number` | 否 | 状态最后变更时间（时间戳） |

#### 命令状态机

```
控制端写入        -> status: "pending"
被控端开始执行   -> status: "executing"
执行成功         -> status: "done"      (填写 result)
执行失败         -> status: "failed"    (result 为错误原因)
动作不存在/无权限 -> status: "rejected"
```

#### 完整节点对象示例（含控制字段）

```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "name": "客厅控制板",
  "status": "online",
  "last_access": 1719876543210,
  "capabilities": [
    { "id": "relay1", "type": "switch", "label": "继电器1", "params": { "state": ["on", "off"] } },
    { "id": "snapshot", "type": "action", "label": "拍照" }
  ],
  "inbox": [
    {
      "cmd_id": "7f3b1c2e-8a3d-4f5a-9b2c-1d2e3f4a5b6c",
      "from": "660f9500-e29b-41d4-a716-446655440001",
      "action": "relay1",
      "params": { "state": "on" },
      "created_at": 1719876543210,
      "status": "done",
      "result": { "state": "on" },
      "updated_at": 1719876600000
    }
  ]
}
```

#### Windows 节点示例（电源控制 / 休眠）

Windows 节点通常用**统一的 `power` 能力**暴露电源管理，以 `mode` 参数区分睡眠、休眠、关机、重启，避免为每种状态各建一条能力：

`capabilities` 中声明：

```json
{ "id": "power", "type": "action", "label": "电源控制", "params": { "mode": ["sleep", "hibernate", "shutdown", "restart"] } }
```

控制端下发**休眠**命令（`mode: "hibernate"`）：

```json
{
  "cmd_id": "9a2c1d3e-8a3d-4f5a-9b2c-1d2e3f4a5b6c",
  "from": "controller-uuid",
  "action": "power",
  "params": { "mode": "hibernate" },
  "created_at": 1719876543210,
  "status": "pending",
  "result": null,
  "updated_at": null
}
```

被控端执行完成后回填：

```json
{
  "status": "done",
  "result": { "mode": "hibernate", "ok": true },
  "updated_at": 1719876600000
}
```

> 说明：Windows 下休眠对应 Hibernate（S4，需 `powercfg -h on` 启用），由被控端以具备权限的进程执行（如 `shutdown /h` 触发休眠）；若只需挂起内存可用 `mode: "sleep"`（S3，如 `rundll32.exe powrprof.dll,SetSuspendState 0,1,0`）。被控端实现 `execInbox` 时按 `mode` 映射到底层系统命令即可。

### 控制流程

1. **控制端下发命令**：读取目标节点 `{uuid}.json` → 在 `inbox` 追加一条 `status:"pending"` 的命令（以 `cmd_id` 去重，避免重复下发）→ 写回文件。
2. **被控端轮询执行**：被控端在本节点的刷新周期（建议复用 `updateTimer` 或新增 `commandTimer`）扫描 `inbox` 中 `status:"pending"` 的命令，按 `action` 匹配 `capabilities` 执行；执行中置 `executing`，完成后置 `done`/`failed` 并填 `result`、`updated_at`，写回自身文件。
3. **控制端查询回执**：控制端按 `cmd_id` 读取目标节点 `inbox` 中对应命令的 `status`/`result` 获取执行结果（双向回执）。

### 并发与一致性

由于命令与被控端心跳/遥测写入同一文件，**任意一方都不得整文件覆盖**：

- **控制端追加命令**：先读取现有节点文件，仅向 `inbox` 追加新 `cmd_id`，保留原 `capabilities`、其它 `inbox` 项及遥测字段，再写回。
- **被控端更新自身**：更新 `last_access`/`status` 及执行回执时，必须保留 `inbox`、`capabilities` 中由控制端写入的内容。
- **幂等去重**：以 `cmd_id` 去重，重复写入同一 `cmd_id` 应被忽略。
- **冲突处理**：若出现并发写冲突（last-writer-wins），以 `updated_at` / `cmd_id` 较晚者为准；业务层可对关键命令加重试。

同一条原则也适用于 `{uuid}_disks.json`，而且更强一条：**整份写入不等于「只写自己认识的字段」**。

- 这一类文件有多个写端（daemon、zip-browser，将来还可能加）。写端必须先 GET 上一份 → 合并 → PUT，且把**自己不产出、但上一份里存在的顶层字段与 `host_info` 字段原样保留**，只让本次采到的同名键覆盖。因为一次「只写我认识的四个数组」的覆盖，等于把别的写端加的东西（例如挂载快照、SMART 汇总）静默删掉。
- 反之，「不同数据塞进同一个文件」也是错的：磁盘明细（`{uuid}_disks.json`）与已取消的挂载快照（`{uuid}_mounts.json`）本来也要分文件，各自只有一个写端，才不用靠约定去防覆盖。挂载关系最终没有进这个目录，而是进了数据组的身份注册表（见 [device-identity-registry.md](./device-identity-registry.md) §4.6），所以这条约束现在只剩 `{uuid}_disks.json` 一个适用对象。
- `device_uuid` 不一致的两份 `{uuid}_disks.json` 绝不合并——合并会把别人的盘搬到这台机下面。

## MQTT 远程命令通道 (mqtt)

节点可额外暴露一个基于 MQTT 的**远程命令通道**：控制端将命令以 AES 加密后发布到 MQTT 主题，被控端订阅主题、解密后在本地 shell 执行。节点将其 MQTT 连接信息随心跳上报到 RemoteStorage（**仅启用时**，未启用则字段整体省略），使控制端无需额外约定即可知道往何处发布、用什么密钥加密。

> 与 `inbox` 的区别：`inbox` 走 RemoteStorage 文件（双向回执、轮询），`mqtt` 通道走 MQTT Broker（近实时、单向推送命令）。两者可并存：控制端既能在 `inbox` 留痕，也能经 MQTT 即时下发。

节点 `mqtt` 字段结构（位于节点对象根级）：

```json
{
  "mqtt": {
    "enabled": true,
    "broker": "tcp://broker.emqx.io:1883",
    "topic": "ufsd/cmd",
    "username": "device-001",
    "password": "broker-pass",
    "secret": "aes-decrypt-key",
    "client_id": "go-daemon-550e8400"
  }
}
```

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `enabled` | `boolean` | 是 | 是否启用 MQTT 远程命令通道；`false` 时本字段整体省略 |
| `broker` | `string` | 启用时必填 | MQTT Broker 地址，如 `tcp://host:1883`、`ssl://host:8883`、`wss://host:8084/mqtt` |
| `topic` | `string` | 启用时必填 | 控制端发布命令、被控端订阅的主题 |
| `username` | `string` | 否 | Broker 登录用户名 |
| `password` | `string` | 否 | Broker 登录密码（明文，注意存储安全） |
| `secret` | `string` | 启用时必填 | AES 解密密钥，对应发送端 `CryptoJS.AES.encrypt(text, password)` 中的 `password`；控制端须用同一密钥加密命令 |
| `client_id` | `string` | 否 | 自定义 MQTT ClientID；留空时由被控端按节点 UUID 自动生成 |

### 消息格式与执行

控制端向 `topic` 发布的消息为 **CryptoJS 兼容的 OpenSSL 格式密文**（前缀 `Salted__` + 随机 salt + Base64，内部为 AES-256-CBC，密钥由 `EVP_BytesToKey`(MD5) 从 `secret` 派生）。被控端解密后：

- 若明文为 JSON 且含 `msg` 字段，则取 `msg` 作为命令执行；
- 否则整段明文作为命令执行。

被控端在本地 shell 执行命令：`sh -c "<cmd>"`（Linux）/ `cmd /C "<cmd>"`（Windows）。

### 下发报文字段约定（请求 / 回执配对）

协议已正向约定「如何提取要执行的命令」（规则 A）：解密后明文若为 JSON 且含 `msg` 字段，则执行 `msg`；否则整段明文作为命令执行。

但若控制端**需要接收执行回执**，下发报文必须能标识「这是哪条请求」——回执（见下节）会原样回带 `id` / `msgId` / `user` 以便配对，因此必须在**发送侧**正向约束这些字段，而非仅在回执侧要求「原样回传」。

当控制端下发 **JSON 格式明文**且需要回执时，建议携带：

- `msgId`：全局唯一字符串，作为请求与回执匹配的主键（**如需回执则为必填**）；
- `id`：可选业务标识；
- `user`：可选，操作来源标识（如 `web-console`）；
- `msg`：真正的命令字符串（见规则 A）。

示例下发明文：

```json
{
  "msgId": "uuid-xxxx",
  "id": "",
  "user": "web-console",
  "msg": "shutdown /h"
}
```

> **边界说明**：若下发明文为**纯文本（非 JSON）**，被控端仍会按规则 A 正常执行命令，但纯文本无法携带 `msgId` 等关联字段，回执中也将缺失这些字段、控制端无法将其与某条下发命令匹配。因此**需要等待执行结果的场景，建议使用携带 `msgId` 的 JSON 格式，不要使用裸文本**。

### 执行结果回复（`<topic>/reply`）

命令执行完毕后，被控端将结果**加密后发布到 `<topic>/reply`**（即在命令主题后追加 `/reply`，如 `ufsd/cmd` → `ufsd/cmd/reply`），控制端订阅该主题即可收取，无需轮询 RemoteStorage。

回复消息与入站命令**对称**：同样采用 CryptoJS/OpenSSL 兼容的 AES-256-CBC 格式，使用同一个 `secret` 加密；控制端用相同的 `secret` 解密（对应 `CryptoJS.AES.decrypt(cipher, password)`）。解密后的明文为如下 JSON：

```json
{
  "id": "与下发时一致",
  "msgId": "与下发时一致，控制端据此关联请求与回执",
  "user": "与下发时一致",
  "ok": true,
  "output": "命令的 stdout + stderr 合并输出",
  "error": "仅执行失败时为错误描述，成功时省略",
  "time": 1719876543210
}
```

- `id` / `msgId` / `user` 原样回带下发消息中的同名字段，便于控制端把回执与请求对应（建议下发时为每条命令生成唯一 `msgId`）。
- `ok` 表示命令是否成功退出（`exec.CommandContext` 返回 `nil` 即为成功）。
- `output` 为合并后的输出；命令超时（默认 5 分钟）或被控端退出时会被取消，结果仍可回传。
- 回复发布 QoS=1、不保留（retained=false）；若发布时 MQTT 连接已断开，则跳过并记入本地日志。

> 安全提示：`mqtt` 中的 `password` 与 `secret` 均为敏感明文，随节点文件持久化于 RemoteStorage。请确保 RemoteStorage 的访问权限（token / ACL）严格受限，否则拿到存储的人即可向该节点下发任意命令。建议 Broker 启用 TLS（`ssl://` 或 `wss://`）并配置订阅 ACL；命令输出可能含敏感信息，回复同样建议经 TLS 传输。

### 完整节点对象示例（含 MQTT 通道）

```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "name": "客厅控制板",
  "status": "online",
  "last_access": 1719876543210,
  "capabilities": [
    { "id": "power", "type": "action", "label": "电源控制", "params": { "mode": ["sleep","hibernate","shutdown","restart"] } }
  ],
  "mqtt": {
    "enabled": true,
    "broker": "tcp://broker.emqx.io:1883",
    "topic": "ufsd/cmd",
    "username": "device-001",
    "password": "broker-pass",
    "secret": "aes-decrypt-key",
    "client_id": "go-daemon-550e8400"
  },
  "inbox": []
}
```

## 本地存储 (localStorage)

当前节点自身的标识保存在浏览器 `localStorage` 中：

| Key | 类型 | 说明 |
|-----|------|------|
| `web-uuid` | `string` | 当前浏览器/节点的 UUID，首次访问时自动生成并持久化 |

> 获取方式：`localStorage.getItem('web-uuid')`，生成方式：`uuidv4()`

## 核心操作 API

| 操作 | 函数 | 说明 |
|------|------|------|
| 获取/创建自身 UUID | `getOrCreateWebUUID()` | 从 localStorage 读取或生成新 UUID |
| 获取或注册节点 | `fetchClients(this)` | 读取自身节点文件，不存在则创建 |
| 列出所有节点 | `listAllClients()` | 遍历 `/ufs-nodes/` 目录下所有 `.json` 文件 |
| 更新节点 | `updateClient(node)` | 更新节点名称和最后访问时间 |
| 更新最后访问 | `updateClientLastAccess()` | 仅更新自身节点的 `last_access` 和 `status` |
| 删除节点 | `remove(filePath)` | 从 RemoteStorage 删除指定节点文件 |
| 下发命令 | `sendCommand(targetUuid, cmd)` | 向目标节点 `inbox` 追加一条 `pending` 命令（按 `cmd_id` 去重） |
| 查询回执 | `pollCommand(targetUuid, cmdId)` | 按 `cmd_id` 读取目标节点 `inbox` 中命令的 `status` / `result` |
| 执行命令队列 | `execInbox(this)` | 被控端扫描自身 `inbox` 的 `pending` 命令并执行，回填 `status` / `result` |

## 自动刷新机制

| 定时器 | 间隔 | 职责 |
|--------|------|------|
| `refreshTimer` | 5 分钟 | 重新拉取所有节点列表 |
| `updateTimer` | 15 分钟 | 更新自身节点的 `last_access` |
| `commandTimer` | 5 分钟 | 被控端执行自身 `inbox` 中的 `pending` 命令并回填结果（可与 `refreshTimer` 合并） |

## 在线状态判定

节点在线状态由前端根据 `last_access` 计算：

```javascript
const diffMinutes = (now - lastAccessTime) / (1000 * 60)
status = diffMinutes <= 30 ? 'online' : 'offline'
```

即：最后访问时间在 **30 分钟以内** 视为在线，否则视为离线。

## 数据来源

- **源码文件**: `src/views/login-db/nodes.vue`
- **RemoteStorage 模块**: `src/views/login-db/remotestorage.js`
- **Git Commit**: `f3bc6ac37e0f2eae4079edc29944947a35705c93`

# 磁盘 / 目录 / 文件数据总览

本文是 my-data 中与「磁盘、目录、文件」相关数据的**全局视图**：说明有几套体系、各自描述什么、靠什么身份标识关联、当前哪里还没打通。字段级细节见各格式文档，本文只讲「关系」。

> 结论先行：`volumeId` 已经是**文件语义层**（目录树 / 文件列表 / 标签 / 深挖标记 / 本机缓存）的统一主键，但还不是**全局主键**——home_cloud 的磁盘遥测使用另一套身份，尚未接入。
>
> 「容量」是另一条链：卷容量只有一个来源——主机上报的 `ufs-nodes/{device_uuid}_disks.json` 里的 `logical_disks[].SizeGB`；而这个文件是「一台机的全部盘挤在一个文件里、整份覆盖」。谁漏采、谁后写，结果就是谁说了算。落点与覆盖的完整台账在 [host-disk-data-map.md](./host-disk-data-map.md)（唯一入口），本文只在第 7–8 节留结论与改造方向。
>
> 把各系统里的不同名字归并到同一真实设备的格式已定义：[device-identity-registry.md](./device-identity-registry.md)（`volumeId` > `device_uuid` > 后端 `id` 的规范 ID 选择、多 alias 映射、zen-fs-config 配置键存储）。**已有 zip-browser 手工 SN→volumeId 的生产者/消费者实现**（见该文档第 9 节），自动归并与其它来源写入仍待实现。

---

## 1. 四套体系

| 体系 | 生产者 | 主要消费者 | 描述对象 | 格式文档 |
|------|--------|-----------|----------|----------|
| 主机与磁盘遥测 | home_cloud 采集脚本 | vue-element-admin 节点页 / 监控看板 | 主机状态、物理盘、逻辑盘、分区映射、SMART | [host-disk-info-format.md](./host-disk-info-format.md) |
| 目录结构清单 `struct/` | dir-struct-gen（FluentOS-On-Web） | onenav 文件浏览器、FluentOS 文件管理器 | **仅文件夹**的目录树 + 自动/手动标签 + 体积 | [dir-struct-manifest-format.md](./dir-struct-manifest-format.md) |
| 文件列表 `file-list/` | zip-browser | 暂无读取侧（契约由文档定义） | 选中目录下的**扁平文件元数据** | [file-list-format.md](./file-list-format.md) |
| 网盘信息缓存 `cached/` | zip-browser | zip-browser 本地磁盘列表 | 手工登记的网盘元信息 + 从清单导入的卷 | [drive-cache-format.md](./drive-cache-format.md) |

另有一套与遥测**共存于 `ufs-nodes/` 目录、但语义不同**的节点控制对象（键名为浏览器节点 `uuid`，含 `capabilities` / `inbox` / `mqtt`），见 [ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md)。它与遥测数据字段互不冲突，但不属于「磁盘身份」体系。

---

## 2. 统一主键：`volumeId`

`volumeId` = 磁盘根目录 `.dir-struct-id` 文件中的 **UUID v4**。生成器首次见盘时写入，之后跨 OS / 跨协议（含云盘）读到同一串字节，是「同一块物理盘跨主机一致」的稳定身份。

它已经被下列格式统一采用，因此从「一块盘」出发可以把这些数据的对应部分拼起来：

| 消费方 | 如何使用 `volumeId` |
|--------|--------------------|
| `struct/` 卷分片 | 分片文件名 `<volumeId>.<createdTime>.json` |
| `struct/` 主机索引 | `mounts[].volumeId` |
| `struct/` 分片节点 | 顶层 `volumeId`、`sources[]` |
| `file-list/` | 目录段 `file-list/<volumeId>/…` + 片内 `volumeId` 字段 |
| `file-tags/` | 文件名 `<key>.json` 的 key |
| `folder-deepen/` | 文件名 `<key>.json` 的 key（与上面两者**同一命名空间**） |
| `drive-cache` | 导入卷时 `backend = sanitizeKey(volumeId)`，`info.json` 另存 `volumeId` 原值 |

```
物理卷（盘根 .dir-struct-id = UUID）
   ├── struct/<volumeId>.<time>.json        目录树
   ├── file-list/<volumeId>/…/files.json   文件列表
   ├── file-tags/<volumeId>.json           用户标签
   ├── folder-deepen/<volumeId>.json       深挖标记
   └── cached/<volumeId>-<n>/info.json     本机磁盘 Cache 条目
```

**稳定身份的前提**：盘上没有 `.dir-struct-id` 时，回退顺序为「卷序列号 → `主机::盘符`」。后两者经过 `sanitizeKey`（`[^A-Za-z0-9._-]` → `_`）后可能跨主机不一致或发生命名空间碰撞。因此可靠关联只在确实写入了 `.dir-struct-id` 的盘上成立。

---

## 3. 身份标识对照（现状）

下表把散落在各格式文档里的身份字段整理成一张对照表。**这张表本身不是任何数据文件里的实体**——它是从各文档中同名/同源字段归纳出的关系，用于说明「哪套数据用哪个键」。若要让这些名字真正可查询地归并到同一设备，使用 [device-identity-registry.md](./device-identity-registry.md) 定义的注册表（其中每种标识都对应一个 `alias.kind`）。

| 标识 | 来源 / 生成方式 | 稳定性 | 出现在哪些格式 | 可否跨系统关联 |
|------|----------------|--------|---------------|---------------|
| `volumeId` / `.dir-struct-id` | 盘根 UUID v4，生成器首次写盘 | 稳定，跨 OS / 协议 | struct 清单、file-list、file-tags、folder-deepen、drive-cache | **是**（文件语义层主键） |
| `device_uuid` / `host_uuid` | `UfsConfig.get_device_uuid()` | 稳定，主机级 | 遥测心跳 `ufs-nodes/{uuid}.json`、磁盘记录 `host_uuid`、`host_info.device_uuid` | 仅遥测体系内部 |
| `hostname` / `device_name` / `source` / `part.id` | `os.hostname()` / 设备名 | 半稳定，可能重名 | 清单 `source`、分片 `part.id`、file-list `source`、遥测 `host_name` / `hostname` | 否（重名即混） |
| 磁盘 `serial` / `SerialNumber` | SMART 序列号 | 稳定，物理盘级 | 遥测文件名 `ufs-nodes/{serial}.json`、`physical_disks[].SerialNumber` | 仅遥测体系内部 |
| `web-uuid` / 节点 `uuid` | 浏览器 `localStorage` 生成 UUID v4 | 稳定，浏览器节点级 | 节点控制对象 `ufs-nodes/{uuid}.json` | 否（与主机/磁盘无关） |
| `DeviceID` / 盘符（`C:`） | 操作系统分配 | 不稳定，同盘在不同主机盘符可不同 | 遥测 `logical_disks[]`、清单 `name`、file-list 片内 `letter` | 否 |
| `volumeKey` / `<key>` | `sanitizeKey(volumeId)`，无 volumeId 时回退 | 随 volumeId 稳定 | 清单分片文件名前缀、file-tags / folder-deepen 文件名 | 是（即 volumeId 的安全化形式） |
| 主板 `serial_number` | `Win32_BIOS.SerialNumber` | 稳定，主机级 | 遥测 `host_info.serial_number` | 否（未与 device_uuid 建映射） |

**两套 uuid 不要混淆**：

- `volumeId`（`.dir-struct-id`）：**磁盘**的稳定身份，用于文件语义层关联。
- 遥测磁盘记录里的 `uuid`：随机 `uuid4()`，**每次采集都会变化**（`host-disk-info-format.md` 明确注明），不是稳定身份，也不是 volumeId。
- 节点 `uuid` / `web-uuid`：**浏览器节点**身份，属于远程控制体系，与主机、磁盘都无关。

---

## 4. 当前断点

1. **遥测未接入 volumeId**：`host-disk-info` 的磁盘记录按 `serial` + `device_uuid` 索引，没有 `volumeId` 字段。SMART 健康度、温度、容量使用率仍是孤岛，无法靠 volumeId 挂到清单树上。
2. **主机身份两套**：清单侧 `source = os.hostname()`，遥测侧主机 = `device_uuid`，缺少自动映射；同一主机名重名即混淆。归并格式见 [device-identity-registry.md](./device-identity-registry.md)，已有手工写入路径（用户把 SN 映射到 volumeId 时一并记录 hostname / deviceUuid），但自动映射仍未实现。
3. **回退链不稳定**：见第 2 节，回退到「卷序列号 / 主机::盘符」的条目不具备跨主机一致性。
4. **配置键是另一套索引**：zen-fs-config 的 `/drive-cache`、`/file-copy-refs`、`/file-list-selection`、`/manifest-selection` 按配置键或路径索引，不走 volumeId（虽然 `/drive-cache` 的每条 entry 带 `volumeId` 字段）。
5. **写入模型是「单文件 + 整份覆盖」**：一台主机的全部盘挤在一个 `ufs-nodes/{device_uuid}_disks.json` 里，任何写端漏采一块盘，就等于对这台机做了一次「少了一块盘」的删减声明。离线保留只能保住**上一份里已经存在**的条目，被覆盖抹掉之后再也补不回来（2026-12-23 实测，见第 8 节）。
6. **盘身份用会复用的序号**：合并 key 是 `DeviceID`（`\\.\PHYSICALDRIVE1`）与盘符，插拔顺序一变就张冠李戴；两个写端的 key 策略还不一致（zip-browser 优先 SN，cpp-daemon 优先 DeviceID），同一块盘可能被记成两条（`reporter.cpp` 的注释称之为「幽灵盘」）。
7. **离线条目没有 TTL**：`Online:false` 的盘 / 卷没有过期时间，也没有负责清理的一方，条目只增不减。

---

## 5. 让各部分真正关联起来

要让「所有部分靠 volumeId 串成一体」，需要补齐两件事：

1. **给遥测磁盘记录补 `volumeId` 字段**（**未实现，待办**）：home_cloud 采集时读取盘根 `.dir-struct-id`（或用 SMART `serial` 与清单侧对齐），写入 `ufs-nodes/{serial}.json` 与 `O:\app_data\disks\*.json`，使 SMART / 容量数据可按 volumeId join。
2. **一张机器可读的身份映射表**（**格式已定义，手工路径已实现**）：见 [device-identity-registry.md](./device-identity-registry.md)。它把 `volumeId` / `device_uuid` / 后端 `id` 作为规范 ID，把 hostname、serial、卷标、盘符、网盘名等登记为 alias，存于 `/device-registry/identities`。zip-browser 已实现手工 `SN → volumeId` 的生产者（第 9 节），**但需用户逐条确认**；采集侧自动写入与自动归并策略仍未定论。第 3 节表格仍只是人工对照，注册表才是可消费的数据文件。

---

## 6. 消费侧归并链路（zip-browser，已实现）

zip-browser 新增「主机磁盘」能力，把遥测与清单在**消费侧**归并，不改动任何生产端格式：

1. **读 RS 遥测**：复用同步组已连的 RemoteStorage 后端凭据（href/token），直连账户根 `ufs-nodes/`，读取全部 JSON（home_cloud 心跳 / SMART / cpp-daemon `{uuid}_disks.json` / 节点控制对象），按 [host-disk-info-format.md](./host-disk-info-format.md) 第 1–3 节归一化为主机视图。（数据组 fs 挂载在 basePath，读不到账户根 `ufs-nodes/`，故走独立 RS 客户端。）
2. **读清单卷**：从同一同步组数据组的 `struct/` 读 v2 清单，经 `collectVolumes()` 得到卷列表（`volumeId` + 盘符 + 来源主机）。
3. **两级关联**：① **手工映射优先**——用户在「SN 映射」视图把磁盘 SN 显式绑定到 `volumeId`（写入 [device-identity-registry.md](./device-identity-registry.md) 注册表，见第 9 节），命中标注 `manual-sn`（`confidence: high`），有映射但遥测中无此 SN 标 `manual-sn-unverified`；② **主机名 + 盘符软关联**作为兜底（清单 `sources` ↔ 遥测 `hostname`，清单 `drive` ↔ `logical_disks[].DeviceID`），标注 `host+drive` / `host-only` / `unmatched`。未经人工确认时 SMART `serial` 仍**不自动用于 join**。
4. **产出双视图**：卷视图（`volumes[]`，逐卷列遥测字段）与主机层级树（`hosts[] → disks[] → volumes[]`，外加 `orphans[]`），一并作为综合文档写回数据组 `/host-disks/host-disks.json`（v2：version/source/generatedAt/volumes/hosts/orphans/stats），随同步组分发出去。这样「主机 → 磁盘 → 卷 → 文件列表 / 标签 / 缓存」在同一 `volumeId` 上贯通。
5. **候选 → 确认**：软关联先产出带 `serial` 的 alias 候选（`confidence: medium`），用户可点「采纳为 SN 映射」升级为手工映射（`confidence: high`），不自动归并。

> `{uuid}_disks.json` 由 cpp-daemon **整份覆盖写**，节奏是"进程启动时一次 + 每 24 小时一次"（节流状态在内存，重启会立刻再报一次），关闭 `report.disk_info` 后不再更新。所以容量数字最长可能滞后约一天，合成结果里的 `generatedAt` 只代表**合成时间**，不能当作遥测采集时间使用；实时告警不要依赖这条链路。采集口径（GiB、物理盘不筛选、NVMe 真实 SN）见 [host-disk-info-format.md](./host-disk-info-format.md) 第 3.3 节。

> 注意：手工映射是在**展示/查询层**用人工确认补上的强关联，并未消除第 4 节的根本断点——采集端仍未给遥测补 `volumeId`，主机身份仍需人工对齐；映射需用户逐条维护。

---

## 7. 磁盘数据落点与覆盖（已独立成唯一入口）

「谁存在哪儿、谁覆盖谁」不再在本篇维护，统一见 [host-disk-data-map.md](./host-disk-data-map.md)（唯一入口，含四组落点表与写端覆盖矩阵）。这里只留三条与身份相关的结论：

1. **容量只有一个真身**：`ufs-nodes/{device_uuid}_disks.json`，整份覆盖、无副本；数据组 `host-disks/*`、浏览器缓存全是它的合成物或缓存。
2. **覆盖是实测过的**：2026-12-23 09:58 写进去的 3 盘 7 卷，被 10:21:39 的 daemon 整份覆盖回 1 盘 1 卷；带离线保留的新版 10:25:15 启动时 `keptOffline=0/0/0` —— 上一份里已经没有那两块盘，无对象可保。
3. **「别的机器看不到」不是同步问题**：换台机器读的是同一份云端文件，记录不在云端就不存在。

---

## 8. 改造方向：复用 `{serial}.json` 做按盘分片

把容量数据从「一台机一个文件」改成「**一块盘一个文件**」，容器直接用已存在的 `ufs-nodes/{serial}.json`（它本来就是按盘 SN 命名的单盘文件）：在保留 SMART 字段的前提下追加 `volumes[]` 与在线状态。格式、四条硬约束（SN 可得性 / 老写端会抹掉新字段 / 写端署名 / 同盘换机）、迁移与验收见 [disk-serial-file-format.md](./disk-serial-file-format.md)。

> 分片只解决「采到的盘不丢」，不解决「采不到」。本机 `phys=1`（两块 USB 外置盘没被 cpp-daemon 采到，而系统 WMI 与 zip-browser `/api/hostinfo` 都能看到 3 盘 7 卷）是另一个独立问题，换 12-14 新版插件后依旧如此，真因尚未定位。

---

## 数据来源

- [host-disk-data-map.md](./host-disk-data-map.md)（主机与磁盘数据落点总表，唯一入口）
- [disk-serial-file-format.md](./disk-serial-file-format.md)（`{serial}.json`：SMART + 卷水位，复用方案）
- [host-disk-info-format.md](./host-disk-info-format.md)（home_cloud 遥测 + cpp-daemon `reporter.cpp` 的 `{uuid}_disks.json`）
- [dir-struct-manifest-format.md](./dir-struct-manifest-format.md)（dir-struct-gen v2：`.dir-struct-id`、卷分片、合并规则）
- [file-list-format.md](./file-list-format.md)（zip-browser 文件列表与身份命名空间）
- [ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md)（节点 uuid / `web-uuid`）
- [device-identity-registry.md](./device-identity-registry.md)（跨系统名字归并到规范设备的注册表格式）
- zip-browser `server/drive-cache.js`、`web/drive-cache-store.js`、`web/manifest-volume-import.js`

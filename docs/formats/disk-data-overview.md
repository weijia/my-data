# 磁盘 / 目录 / 文件数据总览

本文是 my-data 中与「磁盘、目录、文件」相关数据的**全局视图**：说明有几套体系、各自描述什么、靠什么身份标识关联、当前哪里还没打通。字段级细节见各格式文档，本文只讲「关系」。

> 结论先行：`volumeId` 已经是**文件语义层**（目录树 / 文件列表 / 标签 / 深挖标记 / 本机缓存）的统一主键，但还不是**全局主键**——home_cloud 的磁盘遥测使用另一套身份，尚未接入。
>
> 把各系统里的不同名字归并到同一真实设备的格式已定义：[device-identity-registry.md](./device-identity-registry.md)（`volumeId` > `device_uuid` > 后端 `id` 的规范 ID 选择、多 alias 映射、zen-fs-config 配置键存储）。**格式已定义，但生产者/消费者尚未实现**。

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
2. **主机身份两套**：清单侧 `source = os.hostname()`，遥测侧主机 = `device_uuid`，两者之间缺少可消费的映射数据；同一主机名重名即混淆。归并格式已定义于 [device-identity-registry.md](./device-identity-registry.md)，但尚无实现写入。
3. **回退链不稳定**：见第 2 节，回退到「卷序列号 / 主机::盘符」的条目不具备跨主机一致性。
4. **配置键是另一套索引**：zen-fs-config 的 `/drive-cache`、`/file-copy-refs`、`/file-list-selection`、`/manifest-selection` 按配置键或路径索引，不走 volumeId（虽然 `/drive-cache` 的每条 entry 带 `volumeId` 字段）。

---

## 5. 让各部分真正关联起来

要让「所有部分靠 volumeId 串成一体」，需要补齐两件事：

1. **给遥测磁盘记录补 `volumeId` 字段**（**未实现，待办**）：home_cloud 采集时读取盘根 `.dir-struct-id`（或用 SMART `serial` 与清单侧对齐），写入 `ufs-nodes/{serial}.json` 与 `O:\app_data\disks\*.json`，使 SMART / 容量数据可按 volumeId join。
2. **一张机器可读的身份映射表**（**格式已定义，实现待办**）：见 [device-identity-registry.md](./device-identity-registry.md)。它把 `volumeId` / `device_uuid` / 后端 `id` 作为规范 ID，把 hostname、serial、卷标、盘符、网盘名等登记为 alias，存于 zen-fs-config `/device-registry/identities`。第 3 节表格仍只是人工对照；注册表才是可消费的数据文件，但其写入方与自动归并策略尚未确定。

---

## 数据来源

- [host-disk-info-format.md](./host-disk-info-format.md)（home_cloud 遥测：`UfsConfig`、`disk_info.py`、`save_disk_info_to_json.py`）
- [dir-struct-manifest-format.md](./dir-struct-manifest-format.md)（dir-struct-gen v2：`.dir-struct-id`、卷分片、合并规则）
- [file-list-format.md](./file-list-format.md)（zip-browser 文件列表与身份命名空间）
- [ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md)（节点 uuid / `web-uuid`）
- [device-identity-registry.md](./device-identity-registry.md)（跨系统名字归并到规范设备的注册表格式）
- zip-browser `server/drive-cache.js`、`web/drive-cache-store.js`、`web/manifest-volume-import.js`

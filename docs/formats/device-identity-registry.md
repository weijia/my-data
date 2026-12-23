# 设备身份注册表（Device Identity Registry）

本文定义一份**跨系统的设备身份归并表**：把同一个真实设备在不同系统里出现的不同名字，统一指向一个规范设备实体，从而支持双向查询「这个名字是哪台设备」与「这台设备在所有系统里都叫什么」。

> 本文定义数据结构与查询语义。zip-browser 已实现三个**手工生产者/消费者**：`SN → volumeId` 映射（`volume` 实体的 `serial` alias）、`别名 device_uuid → 规范 device_uuid` 归并（`host` 实体的 `deviceUuid` alias）、磁盘标识归并（`disk` 实体，SN 或磁盘 UUID 均可作别名）；第 9 节说明实现。自动归并、遥测自动写入仍未实现，见第 8 节。

---

## 1. 要解决的问题

同一个真实设备，在不同系统里以不同名字出现：

- dir-struct-gen 清单里是 `source = os.hostname()` 和卷分片名 `<volumeId>.<time>.json`
- home_cloud 遥测里是 `device_uuid`、`host_name`、SMART `serial`
- zen-fs-config 后端描述符里是后端 `id` 和显示名 `name` / `label`
- drive-cache 条目里是目录名 `<backend>-<n>`、`label`、以及导入卷时带上的 `volumeId`
- Windows 逻辑盘里是盘符 `C:`、NTFS 卷标 `VolumeName`

这些名字各自绑定到不同身份、互不统一（见 [disk-data-overview.md](./disk-data-overview.md) 第 3 节）。注册表把它们作为 **alias** 挂到同一个规范设备实体上，各系统自身的格式与内部键不变——注册表是**旁路索引**，不改动任何现有数据文件。

---

## 2. 规范设备 ID 的选择（已确认原则）

**复用现有稳定标识，不新建独立 UUID。** 按设备粒度选择规范 ID，优先级如下：

| 设备类型 `type` | 规范 ID 取值 | 来源 | 为什么用它 |
|----------------|-------------|------|-----------|
| `volume`（磁盘卷） | `volumeId` | 盘根 `.dir-struct-id`（UUID v4） | 跨 OS / 跨协议稳定，已是文件语义层主键 |
| `host`（主机） | `device_uuid` | `UfsConfig.get_device_uuid()` | 主机级稳定标识，遥测体系已使用 |
| `disk`（物理磁盘） | 用户选定的一个标识（SN 或磁盘 UUID） | SMART `serial` / `uuid`，或遥测 `physical_disks[].SerialNumber` | 同一块盘在 SMART（UUID + SN）与主机明细（SN）里标识不同；不新建独立 UUID，复用其中一个原值 |
| `network`（网络网盘） | 后端 `id` | zen-fs-config 后端描述符 `backends/{id}.json` 的 `id`（组内唯一，如 `webdav-<时间戳>`） | 网盘没有 volumeId / device_uuid；后端 `id` 是唯一稳定标识，`name` / `label` 只是显示名 |

`volumeId` 优先于 `device_uuid`：当一条记录同时具备两者时，以卷身份入表，`device_uuid` 作为 alias / link 保留。

**粒度不可混用**：`volumeId` 是卷级、`device_uuid` 是主机级、后端 `id` 是网盘级；三者不能直接互相替代。跨粒度的对应关系（一台主机挂了哪些卷、一个网盘对应哪个本机条目）用 `links` 与共享 alias 表达，不靠改写规范 ID。

---

## 3. 存储位置（已确认原则）

**存于数据组的 `folders/device-registry/` 目录，按主机分片**，随数据组同步到各设备。

- 目录：`<数据组>/folders/device-registry/`
- 分片文件名：`<hostname>-<machineId 前 8 位>.json`，例如 `richard-194bafb1.json`
- 单分片结构：`{ v: 1, updatedAt: <ISO8601>, devices: [ … ] }`，与 4.1 完全一致
- **读取**：目录下所有分片合并成一张表；同一 `id` 出现在多片时按 `aliases` / `links` 并集合并
- **写入**：只写自己那一片，不重写别人的分片（分片里 `hostname` 别名不属于自己的实体会被判为他机所有而丢弃）

按主机分片的原因很直接：身份信息此前是写在同一张表里的，多台机同时上报必然互相覆盖，于是「登记过的盘过一阵就没了」。分片把写入面切成互不相交的几块，是这个问题的直接解，不是排版偏好。

> 早期设计曾计划放进 zen-fs-config 的 `device-registry` appId + `/identities` 键。该方案**未落地**，已由上述分片方案取代。旧单文件 `<数据组>/folders/device-registry.json` 只作迁移来源，不再写入。

---

## 4. 数据结构

### 4.1 设备实体 `devices[]`

```json
{
  "v": 1,
  "updatedAt": "2026-11-22T10:00:00.000Z",
  "devices": [
    {
      "id": "3f2504e0-4f89-41d3-9a0c-0305e82c3301",
      "type": "volume",
      "primaryName": "Backup-8TB",
      "aliases": [
        { "value": "3f2504e0-4f89-41d3-9a0c-0305e82c3301", "kind": "volumeId", "source": "dir-struct-gen" },
        { "value": "backup", "kind": "volumeLabel", "source": "home_cloud" },
        { "value": "WD-WX11A80E1234", "kind": "serial", "source": "home_cloud" },
        { "value": "E:", "kind": "driveLetter", "source": "home_cloud" }
      ],
      "links": {
        "deviceUuid": "7c9e6679-7425-40de-944b-e07fc1f90ae7",
        "hostnames": ["nas-host"],
        "backendIds": []
      },
      "updatedAt": "2026-11-22T10:00:00.000Z"
    }
  ]
}
```

### 4.2 字段定义

| 字段 | 类型 | 必需 | 说明 |
|------|------|------|------|
| `v` | number | 是 | 格式版本，当前 `1` |
| `updatedAt` | string | 是 | 整表最近更新时间，ISO 8601 |
| `devices[].id` | string | 是 | 规范设备 ID，按第 2 节规则取值；表内唯一 |
| `devices[].type` | enum | 是 | `volume` / `host` / `disk` / `network` |
| `devices[].primaryName` | string | 是 | 规范显示名，仅用于展示，不参与身份判定 |
| `devices[].aliases` | array | 是 | 该设备的所有已知名字，见 4.3 |
| `devices[].links` | object | 否 | 指向其他粒度实体的软关联，见 4.4 |
| `devices[].updatedAt` | string | 是 | 该实体最近更新时间，ISO 8601 |

### 4.3 alias 对象

| 字段 | 类型 | 说明 |
|------|------|------|
| `value` | string | 名字的原值，**不做 sanitize**；`volumeKey` 之类安全化形式也要保留原始值可回溯 |
| `kind` | enum | 名字种类，见下表 |
| `source` | string | 来自哪个系统 / 格式（`dir-struct-gen` / `home_cloud` / `zip-browser` / `zen-fs-config` / `user`） |
| `observedAt` | string | 可选，最近一次观察到该名字的时间，ISO 8601 |

`kind` 枚举与来源对应关系：

| `kind` | 名字来源 | 出处格式 |
|--------|---------|---------|
| `volumeId` | `.dir-struct-id` UUID | [dir-struct-manifest-format.md](./dir-struct-manifest-format.md)、[file-list-format.md](./file-list-format.md) |
| `volumeKey` | `sanitizeKey(volumeId)` | file-tags / folder-deepen 文件名前缀 |
| `serial` | 磁盘 SMART `SerialNumber` | [host-disk-info-format.md](./host-disk-info-format.md) |
| `diskUuid` | 磁盘 SMART 记录的随机 `uuid`（每次采集变化，仅作别名） | host-disk-info-format.md §2 |
| `deviceUuid` | `UfsConfig.get_device_uuid()` | host-disk-info 遥测 |
| `hostname` | `os.hostname()` / `host_name` / `device_name` / `source` / `part.id` | 清单、file-list、遥测 |
| `volumeLabel` | NTFS `VolumeName` | host-disk-info 逻辑盘 |
| `driveLetter` | `C:` 等盘符 | 遥测 `logical_disks[]`、file-list `letter` |
| `backendId` | 后端描述符 `id` | [config-sync-backend-format.md](./config-sync-backend-format.md) |
| `backendName` | 后端 `name` / `label` | config-sync-backend-format.md |
| `cacheDir` | drive-cache 目录名 `<backend>-<n>` | [drive-cache-format.md](./drive-cache-format.md) |
| `cacheLabel` | drive-cache `info.json` 的 `label` | drive-cache-format.md |
| `webUuid` | 浏览器节点 `uuid` / `web-uuid` | [ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md) |
| `other` | 其他自定义名字 | — |

> `webUuid` 属于远程控制体系，与主机/磁盘身份无关，仅在用户明确要求把节点与设备关联时才写入；默认不要写。

### 4.4 links 对象

`links` 表达跨粒度软关联，不参与身份判定，字段均为可选：

| 字段 | 类型 | 说明 |
|------|------|------|
| `deviceUuid` | string | 该卷所属主机的 `device_uuid`（`volume` 类型用） |
| `hostnames` | string[] | 观察到该卷时的主机名集合 |
| `volumeIds` | string[] | 该主机挂载的卷（`host` 类型用） |
| `backendIds` | string[] | 关联的 zen-fs-config 后端 id |
| `cacheDirs` | string[] | 关联的 drive-cache 目录名 |

---

### 4.5 同一设备的不同 ID 空间（最容易踩的坑）

同一台机、同一块盘在不同采集链路里有**不同的稳定 ID**，注册表把它们收成「一个实体的多个 alias」，读端只认注册表、不再自己按字段硬比：

| 实体 | ID 空间 A | ID 空间 B | 典型症状（未登记时） |
|------|-----------|-----------|---------------------|
| `host` | `device_uuid`（`{uuid}_disks.json` / `{uuid}.json` 的文件名，daemon 与 zip-browser 用） | SMART 报告里的 `host_uuid`（`{serial}.json` 字段，home_cloud 用） | 同一台机被读成两台：一台有明细无 SMART，另一台只有 SMART、连盘都挂不上 |
| `disk` | Windows/WMI `serial`（NVMe 常见 EUI64 形式，如 `3333_4A31_…_0001.`） | smartctl 的厂商 SN（如 `S33JNY1J589326`） | 同一块盘两条记录，一条有 SMART、一条有分区容量 |

规则：

- 两套 ID **必须互登记成同一实体的 alias**，`source` 分别记 `zip-browser` 与 `home_cloud`。
- 读端遇到没登记的 SMART，**不得**用 `host_uuid` 直接当主机 id 建实体（会造出幽灵主机），应按 6 节「不自动归并」处理：用 `host_name` 建一台标 `smartOnly` 的临时主机，等别名补齐后自然收拢。
- 磁盘维度的认领顺序：`serial` 精确匹配 → 磁盘 alias（`diskAliasIndex`）→ 仍不认识才独立成盘。

### 4.6 本机当前挂载（盘符 → volumeId）

`volume` 实体的 `driveLetter` + `hostname` 两个 alias 合起来就表达了「这台机现在哪个盘符挂着哪个卷」：给定 hostname，取带该 hostname 别名的卷，读它的 `driveLetter` 别名。

- 写入时机：zip-browser 每次成功写入磁盘视图或上报遥测后调用 `upsertMounts`，自动登记本机盘符。
- 位置性字段（`driveLetter`、`hostnames`）以最后一次观察为准，身份型字段（`serial`、`volumeId`）只补不改。
- 因此**不再需要单独的 `{uuid}_mounts.json`**：本机挂载已经落在身份注册表里，原计划的 mounts 文件取消。

---

## 5. 查询语义

1. **正向（名字 → 设备）**：给定 `value`（必要时带 `kind` / `source` 缩小范围），在所有 `aliases` 中查找，返回唯一 `devices[].id` 与实体。
2. **反向（设备 → 所有名字）**：给定 `id`，返回该实体全部 `aliases`，可按 `kind` / `source` 分组展示。
3. **跨粒度展开**：从 `host` 出发经 `links.volumeIds` 得到其下所有卷；从 `volume` 出发经 `links.deviceUuid` 得到主机。
4. **别名不参与各系统内部 join**：各系统仍用自己的键（清单用 volumeId、遥测用 serial + device_uuid、配置用路径）。注册表只提供查询与展示层的归并，不要求改写任何现有数据。

---

## 6. 唯一性与冲突（结论性规则）

- 同一 `value` + `kind` 组合在**整表内最多指向一个** `id`。
- 写入前若发现同一 `value` + `kind` 已指向另一个 `id`，**不得自动归并**：标记冲突并交由用户/上层工具裁决。冲突不是已定义需求的具体处理流程，见第 8 节。
- 同一设备的多个 alias 值可以相同但 `kind` 不同（例如盘符名恰好等于某主机 alias），因为 `kind` 参与判重。

---

## 7. 与现有格式的关系

| 现有格式 | 提供的名字 | 在注册表中的角色 |
|---------|-----------|----------------|
| dir-struct-manifest v2 | `volumeId`、`source`、`part.id`、目录节点 `tags` | 卷的规范 ID 与 hostname alias |
| file-list | `volumeId`、`letter`、`source` | 复用卷 ID，补充盘符 alias |
| host-disk-info（遥测） | `device_uuid`、`host_name`、SMART `serial`、`VolumeName`、盘符 | 主机规范 ID、serial / volumeLabel / driveLetter alias |
| config-sync-backend | 后端 `id`、`name` / `label` | 网盘规范 ID 与显示名 alias |
| drive-cache | `volumeId`、`backend`、`label` | 网络卷 / 网盘的 cacheDir / cacheLabel alias |

注册表是**旁路**：现有格式不需要新增字段即可接入，只需把各自已有的名字登记为 alias。它不改变任何采集格式的 join 键，但**不是只读的**——写端（当前是 zip-browser）会往里补别名，读端（zip-browser 的磁盘页、tier 面板）以它为准做归并。

---

## 8. 尚未得出结论的事项

以下事项**本次未形成结论**，不得视为已定义需求：

1. **写入端的接入面**：zip-browser 已落地（`web/device-store.js`，按 3 节分片写入，写入磁盘视图 / 上报遥测后自动登记本机挂载）。cpp-daemon（`reporter.dll`）与 dir-struct-gen 尚未接入，仍只认自己那套 ID。
2. **冲突处置流程**：第 6 节只规定「不自动归并」，具体如何裁决、由谁裁决未定义；当前实现遇到冲突是保留先到者、不抛错。
3. **分片的 machineId 取值**：文件名里的 `<machineId 前 8 位>` 用哪台机的哪个 ID 生成（与 `device_uuid` 的关系）尚未统一规定。
4. **遥测补 `volumeId`**：[disk-data-overview.md](./disk-data-overview.md) 第 5 节提到的采集侧改造仍是待办；在补齐之前，遥测只能通过 serial / deviceUuid alias 与注册表关联。

---

## 9. 已实现：zip-browser 的三个手工生产者

三个都只写**用户手工确认**的映射，不做自动归并（第 6 节）。实现集中在 `web/device-store.js`；`web/device-registry-store.js` 只是 re-export 兼容层，不含逻辑。

| 生产者 | 写入函数 | 实体与别名 | 冲突规则 |
|--------|----------|-----------|----------|
| SN → `volumeId` | `upsertVolumeMapping()` | `type:"volume"`，`id=volumeId`；`serial` alias（`source:"user"`），附 `hostname` / `driveLetter` / `deviceUuid` alias 与 `links` | 同一 SN 已挂其它卷 → 拒绝并提示先删旧映射；删除走 `removeVolumeMapping()`（移除 `serial` alias，实体无其它 alias / links 时整条删除） |
| 主机 UUID 归并 | `upsertHostAlias()` | `type:"host"`，规范 ID = 用户选定的 `device_uuid`（第 2 节：不新建 UUID）；规范与别名都以 `kind:"deviceUuid"` alias 挂上 | 同一别名 UUID 已指向别的规范 UUID → 拒绝；删除走 `removeHostAlias()` |
| 磁盘标识归并 | `upsertDiskAlias()` / `upsertDiskIdentity()` | `type:"disk"`，规范 ID = 用户选定的一个原值（SN 或 SMART `uuid`）；每个标识按值形态记 `kind:"serial"` 或 `kind:"diskUuid"` alias | 规则同上；删除走 `removeDiskAlias()` |

存储就是第 3 节的分片：数据同步组根下 `/device-registry/<hostname>-<machineId 前 8 位>.json`（`shardName()`、`partitionRegistry()`），只写自己那一片；旧单文件 `/device-registry.json` 只作迁移来源。

**消费路径**

- 索引：`web/device-indexes.js` 的 `hostAliasIndex()` 等提供 SN→卷、别名→规范 ID、卷↔盘归属的只读索引。
- 主机会并：`mergeHostsWithVolumes()`（`web/host-disk-merge.js`）先按 `hostAliasIndex()` 把多台遥测主机归一成一台（磁盘按 SN 去重、主机名与在线状态取各来源有效值），再用规范主机匹配清单卷；写回的 `hosts[]` 带 `aliasUuids[]` 记录被归并的旧 UUID。
- 磁盘合并：`applyDiskAliases()` 在主机别名归并之后运行，把同一主机内命中同一规范磁盘标识的盘视图合为一块（逻辑分区按盘符合并），磁盘带 `diskId`（规范标识）与 `aliasIds`（归并进来的全部标识）；因此用任一别名做 SN→volumeId 映射也能命中。
- 产出两种视图一并写回数据组 `/host-disks/host-disks.json`：卷视图（`volumes[]`，结构不变）与主机层级树（`hosts[] → disks[] → volumes[]` + `orphans[]`），`hosts[].disks[]` 带 `diskId` / `diskUuid` / `aliasIds`。这样「主机 → 磁盘 → 卷 → 文件列表 / 标签 / 缓存」在同一 `volumeId` 上贯通。

> 两种同名字段的语义不同，清洗时按实体 `type` 分域去重：`volume` 上的 `serial`（SN→卷的键）vs `disk` 上的 `serial`（同一块盘的多个 SN）；`volume` 上的 `deviceUuid`（该卷来自哪台主机）vs `host` 上的 `deviceUuid`（同一主机的旧 UUID）。同一 SN 可以同时是卷映射的键和磁盘合并的别名。

**面板流程（SN → volumeId）**：面板读 RS 遥测与 v2 卷清单 → 按「主机名 + 盘符」软关联产出含 `serial` 的候选（`confidence: medium`）→ 用户点「采纳为 SN 映射」或手工填 SN / volumeId → 写入注册表 → 归并时该实体 `matchBy` 升为 `manual-sn`、`confidence: high`，优先于软关联；SN 在遥测中查不到时标 `manual-sn-unverified`，不虚报匹配。

---

## 数据来源

- [disk-data-overview.md](./disk-data-overview.md)：身份标识对照与断点分析
- [host-disk-info-format.md](./host-disk-info-format.md)：`device_uuid`、SMART `serial`、`VolumeName`、盘符
- [dir-struct-manifest-format.md](./dir-struct-manifest-format.md)：`.dir-struct-id` / `volumeId`、合并规则
- [file-list-format.md](./file-list-format.md)：文件列表身份命名空间
- [config-sync-backend-format.md](./config-sync-backend-format.md)：后端 `id` 与显示名
- [drive-cache-format.md](./drive-cache-format.md)：网盘缓存条目字段
- [ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md)：节点 `uuid` / `web-uuid`

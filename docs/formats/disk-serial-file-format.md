# 按磁盘序列号的文件格式（`ufs-nodes/{serial}.json`）：SMART + 卷水位

> **现状。** 这个文件已存在（home_cloud `disk_info.py` 写的盘级 SMART，5 份，2026-06 后停更）。方案是**不新建目录**，在这个文件里追加卷级水位与在线状态，让它同时承担「盘级健康」和「按盘分片的容量」两件事。
>
> **扩展字段已于 2026-12-23 首次落地 2 份**（`WD-WCAZAK926835.json` 合并、`080305BB2200WBCVZR5C.json` 新建），是按 09:58 实测快照手工补写的，见第 2.1 节。写端（cpp-daemon / `disk_info.py`）尚未接这套字段，读端也还没读它。
>
> 落点全景（谁存在哪儿）见唯一入口 [host-disk-data-map.md](./host-disk-data-map.md)。

---

## 0. 一句话

`ufs-nodes/{serial}.json` 本来就是「**一块盘一个文件、文件名 = 磁盘 SN**」，天然具备分片属性——它缺的只是「卷还剩多少」。所以不必新开 `diskstats/` 目录，只要**在保留 SMART 字段的前提下追加卷级水位**，覆盖问题与健康数据就落在同一个容器里。

---

## 1. 为什么复用，而不是新开目录

| 维度 | 复用 `{serial}.json` | 新建 `diskstats/{serial}.json` |
|------|----------------------|-------------------------------|
| 文件名 | 已是盘 SN，天然不互相覆盖 | 需要另立同一套命名规则 |
| Scope / 授权 | 不变 | 不变，但多一套目录约定 |
| 读端 | 已有（`classifyUfsNodes` 按 `type:"disk"` 认） | 需要新增分类与扫描 |
| 盘级属性 | 型号 / 温度 / 健康已在同一文件，不用跨文件 join | 要与 SMART 再做一次 SN 对齐 |
| 存量数据 | 5 份，可原地扩展 | 从零开始，历史仍留在 SMART 里 |
| 风险 | 旧写端会整份覆盖（见第 5 节约束 2） | 多一个「两个目录谁是权威」的新问题 |

结论：**复用**。代价是必须先把「谁有资格写这个文件」定清楚，否则只是把覆盖问题搬了个家。

---

## 2. 现存 5 份文件的实测（2026-12-23）

| 文件名 | `model` | `capacity` | 最后修改 |
|--------|---------|-----------|----------|
| `WD-WCAZAK926835.json` | WDC WD20EARX-00PASB0 | `2.00 TB` | 2026-06-08 15:08:49 |
| `W620SWSM.json` | — | — | 2026-06-10 12:03:39 |
| `MP51B95306882.json` | — | — | 2026-06-10 12:03:40 |
| `S33JNY1J589326.json` | — | — | 2026-06-10 12:03:40 |
| `93R7SZ7KS.json` | — | — | 2026-06-10 12:03:40 |

`WD-WCAZAK926835` 正是本机 USB 硬盘盒里那块 WD20EARX 的真实 SN，其字段实测为：`type:"disk"`、`host_uuid:"17208145-…"`、`host_name:"desktop"`、`name:"desktop/sdc"`、`interface:"sat"`、`health:"PASS"`、`temperature:35`、`attributes[]` 17 条、`capacity:"2.00 TB"`。

四处局限（扩展时必须正视）：

1. `capacity` 是**盘级总容量的字符串**（`"2.00 TB"`），没有 `free` / `used`；
2. 粒度是**盘**，容量展示要的是**卷**；
3. `host_uuid` 属 home_cloud 的 uuid 空间，与明细的 `device_uuid` **不同源**，不能按 uuid 挂靠；
4. 文件内时间字段互相矛盾：`last_access` ≈ 2025-06、`timestamp`/`last_updated` ≈ 2026-05、`createdat`/`updatedat` = 2026-06-08 —— 是一次性转储，**不能拿来判断「这块盘上次在线是什么时候」**；能用的只有文件系统的 Last-Modified。

### 2.1 2026-12-23 首次落地（手工补写）

触发原因：本地 cpp-daemon 在 09:23 / 10:16 / 10:21 / 10:25 四次整份覆盖 `{uuid}_disks.json`，把两块不在线的 USB 盘抹掉了（只剩 1 盘 1 卷）。云端无目录列举（PROPFIND 404）、无版本历史、本机无 payload 副本，所以按 09:58 的实测快照重建，并顺带把扩展块落到分片文件上。

| 文件 | 动作 | 结果 |
|------|------|------|
| `WD-WCAZAK926835.json` | 读-合并-写（原有 SMART 字段一个不动） | 2138 → 3207 字节；`attributes[]` 仍 17 条、`temperature:35`、`health:"PASS"`、`capacity:"2.00 TB"`；追加 `statsV:1` / `serialSource:"smartctl"` / `sizeGB:1863.02` / `online:false` / `volumes[D:,E:,I:]` |
| `080305BB2200WBCVZR5C.json` | 新建（这块盘原来没有 SMART 文件） | 1163 字节；`type:"disk"` / `statsV:1` / `online:false` / `volumes[F:,G:,H:]` |
| `210744807870.json`（NVMe） | 写入后**主动删除**（现 404） | 该盘明细里的 `SerialNumber` 是 WMI 的 `001B_448B_48B6_F5C2.`（尾部带点），与 smartctl 口径的 `210744807870` 不同源；按 smartctl SN 建文件会让读端多出一块「无主盘」。命名口径见第 8 节第 6 条 |

写进去的数据边界（也适用于将来任何一次重建）：`SizeGB` 是推导值（WD 2TB→1863.02 GiB 与同 SN 的 `capacity:"2.00 TB"` 一致；Hitachi 120GB→111.79 GiB 与三卷之和吻合）；`lastSeenAt` 只精确到分（`2026-12-23T09:58:00`，秒不可考）；六个离线卷的 `freeSpaceGB` / `usedSpaceGB` / `usagePercent` / `fileSystem` / `label` / `partition` **一律没写**——没测到就不编。

**同一批重建漏掉的第二样东西：`disk_partition_mappings`。** 读端 `web/ufs-nodes-reader.js` 的 `buildLogical()` 是靠这张表（`PhysicalDiskSerial` / `PhysicalDisk` + `LogicalDisk`）把 `logical_disks` 挂到具体某块盘上的；表里只剩 NVMe 的 C: 一条，六个离线卷就挂不上盘，页面退化成「只在 /ufs/ 快照里记过」的行 → 容量未知。当天 12:0x 补了 6 条（`PhysicalDisk`=`\\.\PHYSICALDRIVE1/2`、盘符、型号、SN 都来自 09:58 快照；`Partition` 序号当时没记录，**字段省略不编**），并在卷记录上加了 `PhysicalDisk` / `PhysicalDiskSerial` 作为冗余。

两个连带结论：

1. **写端的映射 key 依赖 `Partition`**：`reporter.cpp` 的 `mapKeyOf()` 要求 `PhysicalDisk` + `Partition` + `LogicalDisk` 三者都非空才给 key，空的会在下一次合并里被丢掉（`markList()` 跳过空 key）。所以缺 `Partition` 的映射能“今天有效”，但 daemon 下次重启上传后可能被清掉——这也是把挂靠关系冗余写进卷记录的原因。要长期成立，`mapKeyOf` 应退化成 `PhysicalDisk + LogicalDisk`（盘符在单机内唯一，`Partition` 反而会随枚举顺序变），需要改 C++ 并重发插件。
2. **读端的「剩余」不能把缺失折成 0**：`host-disks-page.js` 原先 `Number(undefined)||0` 会把没测到的 `FreeSpaceGB` 渲染成「剩 0 B」，`usagePercent` 为 `null` 又被 `Number(null)===0` 算成「剩 100%」。已改成显式 `freeKnown`（见该文件 `hasNumber()`），容量照旧显示、剩余写「剩余未知」。
3. **同一个坑两个读端各有一份**（2026-12-23 复查）：OneNav 文件浏览器的 `diskTree.ts:freePercentOf()` 里 `size>0 && free<=0 → return 0`，缺 `freeSpaceGB` 的离线卷会显示「剩 0%」（读起来就是满了），与它自己的注释「绝不拿 0 冒充满了」相反。已同样加 `freeKnown` 判据并透传到 `DiskSegment` / `VolumeNode` / `DiskNode`（盘级只要有一段只剩容量就落 `unknown`），渲染层本来就按 `percent === null` 写「占比未知」。onenav commit `82af5c9b`。以后再加读端，先对照这两处口径：**容量缺失 → 「容量未知」；容量在、剩余缺失 → 只写容量，百分比 null**。用云端真实数据核对的结果：`C:` 475.23GB / free 73.97 → 16% `low`；`D` 195.31、`E` 1179.42、`I` 488.28、`F`/`G` 39.06、`H` 33.67 全部 `percent: null` + `offline: true`。

---

## 3. 扩展后的结构

原有字段一个不动，只在根级**追加**新字段（读端按「有就用、没有就忽略」处理）：

```json
{
  "uuid": "3d6cdff7-8b99-43a8-adb3-ff295a475312",
  "host_uuid": "17208145-1074-4696-a572-ec95026e1073",
  "host_name": "desktop",
  "type": "disk",
  "status": "active",
  "last_access": 1749909883176.68,
  "name": "desktop/sdc",
  "model": "WDC WD20EARX-00PASB0",
  "serial": "WD-WCAZAK926835",
  "capacity": "2.00 TB",
  "firmware": "51.0AB51",
  "interface": "sat",
  "temperature": 35,
  "health": "PASS",
  "attributes": [ ],

  "statsV": 1,
  "serialSource": "smartctl",
  "sizeGB": 1863.02,
  "online": true,
  "lastSeenAt": "2026-12-23T10:25:15+08:00",
  "offlineSince": null,
  "writer": "cpp-daemon/0.9.x",
  "statsUpdatedAt": "2026-12-23T10:25:15+08:00",
  "volumeHost": {
    "deviceUuid": "8694cae7-490c-4668-9fb8-929e7d82f80c",
    "deviceName": "vivi-new-laptop",
    "hostname": "LAPTOP-91PR81Q2"
  },
  "volumes": [
    {
      "deviceUuid": "8694cae7-490c-4668-9fb8-929e7d82f80c",
      "letter": "D:",
      "label": "",
      "fileSystem": "NTFS",
      "driveType": 3,
      "volumeId": null,
      "sizeGB": 195.31,
      "freeSpaceGB": 12.5,
      "usedSpaceGB": 182.81,
      "usagePercent": 93.6,
      "online": true,
      "lastSeenAt": "2026-12-23T10:25:15+08:00",
      "offlineSince": null
    }
  ]
}
```

### 新增字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `statsV` | `number` | 是 | 扩展块版本，当前 `1`。**没有这个字段 = 纯 SMART 老文件**，读端退回老行为 |
| `serialSource` | `enum` | 是 | `wmi` / `ioctl` / `smartctl` / `none`，说明 SN 从哪来 |
| `sizeGB` | `number` | 否 | 盘容量数值（字节 ÷ 1024³，GiB）。`capacity` 字符串保留给人看，数值给程序算 |
| `online` | `boolean` | 是 | 这块盘最近一次采集是否可见 |
| `lastSeenAt` | `string` | 是 | 最后一次**真实采到**它的时间，ISO 8601 带时区 |
| `offlineSince` | `string \| null` | 否 | 从何时起看不见；重新出现时删除 |
| `writer` | `string` | 是 | 最后写入者标识，用于追「谁改的」 |
| `statsUpdatedAt` | `string` | 是 | 本文件扩展块最后写入时间。**不要叫 `updatedAt`**：老 SMART 文件里已有 `updatedat`，JSON 键本身大小写敏感，但 PowerShell / .NET 的 `ConvertFrom-Json` 大小写不敏感，两个只差大小写的键会让整份文件解析失败（2026-12-23 实测踩到）。扩展块字段一律避开与老字段的大小写冲突 |
| `volumeHost` | `object` | 否 | 最近一次采到卷的主机（`deviceUuid` / `deviceName` / `hostname`） |
| `volumes[]` | `array` | 是（扩展后） | 该盘上的卷，见下；可为空数组（盘在但没分区） |

### `volumes[]`

| 字段 | 类型 | 说明 |
|------|------|------|
| `deviceUuid` | `string` | 这个卷由哪台机采到。**卷的 key 是 `deviceUuid + letter`**，因为盘符只在单机上唯一 |
| `letter` / `label` / `fileSystem` / `driveType` | — | 盘符、卷标、文件系统、驱动类型（`3` = 本地固定盘） |
| `volumeId` | `string \| null` | 盘根 `.dir-struct-id`（UUID v4），读到就填。**字段位先占住**，这是与目录树 / 文件列表打通的关键 |
| `sizeGB` / `freeSpaceGB` / `usedSpaceGB` / `usagePercent` | `number` | 与明细文件同口径（`used = size - free`，先减后取整） |
| `online` / `lastSeenAt` / `offlineSince` | — | 逐卷判定；**盘在、卷没挂 ≠ 盘离线** |

---

## 4. 四条硬约束

### 4.1 SN 可得性：没有 SN 就没有文件名

以 SN 命名的前提是写端**先拿到 SN**。而本机实测：两块 USB 外置盘 WMI `SerialNumber` **全 0**，只有靠 smartctl 才拿到 `WD-WCAZAK926835` / `080305BB2200WBCVZR5C`（现由 `zip-browser\server\data\disk-serial-override.json` 提供）。

- 兜底命名：`unknown-{deviceUuid 前 8 位}-{DeviceID 序号}.json`，文件内 `serial` 留空、`serialSource:"none"`。
- **补到真 SN 后要迁移文件名**：先写新文件（内容整份带过去），校验「同一块盘」（`deviceUuid` + 盘容量 + `volumes` 的盘符集合都吻合）后再删旧文件；校验不通过就**不迁**，留待人工确认。迁错文件名 = 两块盘的数据互换，比不迁更糟。

### 4.2 字段兼容：老写端会抹掉新字段

`disk_info.py` 现在是**整份写**这个文件。只要它还在跑一次，`volumes[]` / `statsV` 就会被无声抹掉。

- 落地前必须二选一：**改造它**（读-合并-写）或**停用它的磁盘写入**（保留 SMART 采集则改成同样读-合并-写）。
- 判定方法：写完看文件里 `statsV` 是否还在；不在就是被老写端覆盖了。

### 4.3 写端署名与合并语义

- 所有写端必须**读-合并-写**，且只写自己这次采到的盘 / 卷；本次没采到的卷保留并标 `online:false`。
- 必须写 `writer` + `statsUpdatedAt`，否则又回到「不知道谁改的」。
- `attributes[]`（SMART 原始表）只能由采到 SMART 的写端更新；没采到 SMART 的写端**必须原样保留**，不得置空。

### 4.4 同一块盘换机插

移动硬盘换机后 SN 不变 → 同一文件被两台机先后写。

- `volumes[]` 按 `deviceUuid + letter` 分条，旧主机的条目保留并标 `online:false`，不删；
- `volumeHost` 记录最近采集者；`online` 只反映最近一次采集。
- 同一时刻一块物理盘只可能挂在一台机上，所以冲突窗口很小，但语义必须写死。

---

## 5. 写入规则

1. 一个文件只归一块盘：采到几块写几个文件，采不到的盘一个字节都不碰。
2. 先 GET 再 PUT；失败不写空（不写空数组、不写空文件），否则一次失败会变成一次「全离线」声明。
3. SN 只补空、不改值：线上已有非空且非全 0 的 `serial`，写端不得覆盖；全 0 / 空串视为「读不到」，允许被真 SN 替换并更新 `serialSource`。
4. `type` 必须保留 `"disk"`（读端靠它把这个文件分类成盘，而不是主机）。
5. 时间统一 ISO 8601 带时区；不要沿用老文件里那套（`last_access` 是 epoch、`createdat` 是 `06/08/2026 15:08:50` 的混排）。

---

## 6. 读取规则

1. **盘级属性**：`model` / `temperature` / `health` / `attributes` / `capacity` 照旧从本文件读（现状已如此）。
2. **卷容量**：优先读 `volumes[]`；`statsV` 缺失或 `volumes` 为空时，回退读 `{device_uuid}_disks.json` 的 `logical_disks`。两者都没有 → 「容量未知」，hover 用 `VOLUME_SIZE_UNKNOWN_WHY` 的文案。
3. **容量口径不变**：卷容量只来自上报；盘卡容量 = 各卷之和，**不拿 `sizeGB` / `capacity` 兜底**。
4. **离线不等于缺数据**：`online:false` 的盘 / 卷照常展示并标注离线与 `lastSeenAt`，不进「容量未知」分支。
5. **不按 `uuid` 挂主机**：本文件 `uuid` 每次采集都变，`host_uuid` 又属另一套命名空间；主机归属只认 `volumes[].deviceUuid` / `volumeHost`。

---

## 7. 迁移（三步，每步可回滚）

| 阶段 | 动作 | 验收判据（可测） | 回滚 |
|------|------|------------------|------|
| 1. 原地加字段 | 写端在保留 SMART 字段的前提下追加 `statsV` / `volumes[]` / `online`；同时继续写旧 `{uuid}_disks.json` | 本机 3 块盘各生成 1 个 `{serial}.json`（含两块 USB 盘的 `WD-WCAZAK926835` / `080305BB2200WBCVZR5C`）；文件里 `attributes[]` 条数不变；`statsV` 在 30 分钟后仍在（证明没被老写端覆盖） | 删掉新增字段即可，SMART 字段未动 |
| 2. 读端切换 | 页面优先读 `{serial}.json` 的 `volumes[]`，缺则回退明细文件；UI 标注来源与 `writer` | 拔掉一块 USB 盘 → 该盘变「离线」且**其余两块盘与六个卷不受影响**；插回 → 恢复在线、`offlineSince` 清除 | 开关切回「只读明细文件」，数据未丢 |
| 3. 停写旧单文件 | 停写 `{uuid}_disks.json`，保留只读 | 旧文件不再变化；读端无回退告警 | 重新打开双写一个版本周期 |

> 阶段 2 的验收项就是 2026-12-23 那次事故的回归用例：**拔一块外置盘，不能影响别的盘**。

---

## 8. 未决问题

1. **`phys=1` 真因**：与格式正交但必须先定位。系统 WMI 与 zip-browser `/api/hostinfo` 都能看到 3 盘 7 卷，daemon（旧版与 12-14 新版）都只报 1 盘，两版 WQL 相同。分片只保证「采到的盘不丢」，不保证「采得到」。
2. **老写端处置**：`disk_info.py` 是改造还是停用，尚未定。
3. **GC / TTL**：`online:false` 超过多久算陈旧？建议 180 天，且 GC 需人工确认（移动硬盘可能一年不插）。
4. **`volumeId` 何时补**：字段位已占，补值时间未定。
5. **`type` 分叉风险**：若将来把卷级文件独立成 `type:"volumes"`，读端分类要一起改；当前方案坚持复用 `type:"disk"`。
6. **一块盘的 SN 有两个值怎么办**（2026-12-23 遇到）：NVMe 那块盘 WMI 报 `001B_448B_48B6_F5C2.`、smartctl（+`disk-serial-override.json`）报 `210744807870`。用 smartctl 值命名 → 与明细 `SerialNumber` 不同源、`buildDiskViews` 挂不上 SMART、还会多出一块无主盘；用 WMI 值命名 → 能挂上，但文件名形如 `001B_448B_48B6_F5C2..json`，且与覆盖表冲突。当前处置是**先不建这份文件**，等命名口径定了再补；倾向：文件名跟 `disk-serial-override.json`（同一套口径），同时在 `serial` 里只留一个权威值，别名关系另存，不要靠文件名猜。

---

## 9. 数据来源

- 实测：`GET https://storage.5apps.com/weijia/ufs-nodes/`、`ufs-nodes/WD-WCAZAK926835.json`、`ufs-nodes/8694cae7-490c-4668-9fb8-929e7d82f80c_disks.json`
- home_cloud：`scripts/disk_info.py`（`get_disk_info()` / `save_to_json()`）
- cpp-daemon：`src/plugins/reporter/reporter.cpp`（`buildDiskPayload` / `mergeKeepingOffline` / `markList` / `diskKeyOf` / `isZeroSerial` / `maybeUploadDisk`）
- zip-browser：`web/ufs-nodes-reader.js`（`classifyUfsNodes` / `buildDiskView`）、`web/telemetry-offline.js`、`web/host-disks-panel.js`、`web/host-disks-page.js`、`server/data/disk-serial-override.json`
- 2026-12-23 恢复/补写脚本（zip-browser Agent 工作区，可重跑、带幂等保护）：`restore-host-disks.mjs`（明细重建 + 两份分片）、`fix-case-collision.mjs`（`updatedAt` → `statsUpdatedAt` 改名修补）
- 相关：[host-disk-info-format.md](./host-disk-info-format.md)（字段定义）、[host-disk-data-map.md](./host-disk-data-map.md)（落点总表）

# 主机与磁盘信息格式（home_cloud）

本文档定义由 `home_cloud` 项目生成（采集）的**主机（节点）与磁盘信息**的数据格式。这些信息由 home_cloud 中的脚本采集，并通过 RemoteStorage（`ufs-nodes/`）或本地磁盘（如 `O:\app_data\disks`）存储，供其它应用（如 vue-element-admin 的节点页面、监控看板）读取展示。

§3 的「主机+磁盘明细」还有一个写端：`cpp-daemon` 的 reporter，以及 `zip-browser` 的「上报遥测」（`server/hostinfo.js` → `buildTelemetryPayload()`）。它写的是**同一形状**的文档，落在 RemoteStorage `ufs-nodes/{device_uuid}_disks.json`；三者在采集口径、离线标记、容量精度上的差异见 §3.3–§3.6，接这一份数据的读端必须按那几节处理。

## 数据来源

| 脚本 / 模块 | 函数 | 生成内容 | 存储位置 |
|---|---|---|---|
| `scripts/disk_info.py` | `get_disk_info()` / `save_to_json()` | 单块磁盘的 SMART 信息（含所属宿主信息） | RemoteStorage `ufs-nodes/{serial}.json` |
| `scripts/save_disk_info_to_json.py` | `save_disk_info_to_json()` | 单主机的主机信息 + 物理/逻辑磁盘 + 分区映射（含多主机合并） | 本地 `O:\app_data\disks\*.json`（同一形状的另一份由下一行写进 RS） |
| `cpp-daemon` reporter ／ `zip-browser`（`server/hostinfo.js` `buildTelemetryPayload()`） | `uploadDisk()` ／ 前端「上报遥测」 | 同形状的主机 + 物理/逻辑磁盘 + 分区映射 | RemoteStorage `ufs-nodes/{device_uuid}_disks.json`（整份写） |
| `remote_storage/client.py` | `update_my_status()` | 主机/节点在线状态心跳 | RemoteStorage `ufs-nodes/{uuid}.json` |
| `tray-app/cpp-daemon` `reporter.cpp` | `collectHostDisks()` / `uploadDisk()` | 主机 + 物理/逻辑磁盘 + 分区映射（**第 3 节格式的第二个生产者**，进程启动时一次 + 每 24 小时一次，见 [3.3](#33-cpp-daemon-生产细节reportercpp)） | RemoteStorage `ufs-nodes/{device_uuid}_disks.json` |
| `tray-app/cpp-daemon` `iot_report.cpp` | `buildPayload()` | 同一数据的 MQTT 遥测副本（属性外壳，身份字段脱敏） | MQTT `{PK}/{DEV}/property/post` |

> **第 3 节数据有两个生产者**：home_cloud 的 `save_disk_info_to_json.py`（写本地 `O:\app_data\disks\`）与 cpp-daemon 的 `reporter.cpp`（写 RS `ufs-nodes/{uuid}_disks.json`），两者产出结构一致（host_info / physical_disks / logical_disks / disk_partition_mappings）。cpp-daemon 版的差异：`host_info.device_name` 与 `hostname` 取系统值（未脱敏写入 RS 版本；MQTT 副本才做 `maskId` 脱敏），`physical_disks[].SerialNumber` 优先用 `IOCTL_STORAGE_QUERY_PROPERTY` / NVMe Identify 取真实 SN（避免 WMI 在 NVMe 上给合成 UUID）。消费方需兼容同一主机既有本地快照、又有 RS 明细。

> `ufs-nodes/` 在 RemoteStorage 账户根，**不属于同步组数据组**（`basePath`），写它不会产生 `struct/`、`file-tags/`、`host-disks/` 的同步 diff。

> 与 [ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md) 的关系：那份文档描述的是 `vue-element-admin` 的 `nodes.vue` 页面写入的**节点控制对象**（含 `capabilities` / `inbox` / `mqtt` 等控制字段，键名为节点 `uuid`）；本文档描述的是 **home_cloud 采集的主机/磁盘遥测数据**（主机状态键名为设备 `uuid`、磁盘文件键名为磁盘 `serial`）。两者可共存于 `ufs-nodes/` 目录，字段互不冲突。

---

## 1. 主机/节点状态（心跳）

由 `update_my_status()` 写入 RemoteStorage，路径 `ufs-nodes/{uuid}.json`，`uuid` 来自 `UfsConfig.get_device_uuid()`。

### 数据结构

```json
{
  "uuid": "550e8400-e29b-41d4-a716-446655440000",
  "name": "m10",
  "status": "active",
  "local_ip": "192.168.1.20",
  "last_access": 1719876543210,
  "last_access_str": "2024-07-02 12:09:03"
}
```

### 字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `uuid` | `string` | 是 | 设备唯一标识（UUID v4），来自 `UfsConfig.get_device_uuid()` |
| `name` | `string` | 是 | 设备名，来自 `UfsConfig.get_device_name()` |
| `status` | `string` | 否 | 节点状态，采集时固定为 `"active"` |
| `local_ip` | `string` | 否 | 本机局域网 IP，来自 `get_local_ip()` |
| `last_access` | `number` | 是 | 最后访问时间，毫秒时间戳（`time.time() * 1000`） |
| `last_access_str` | `string` | 否 | 可读的最后访问时间，格式 `"YYYY-MM-DD HH:MM:SS"` |

---

## 2. 磁盘信息（SMART）

由 `disk_info.py` 采集（依赖 `pySMART.DeviceList`），经 `save_to_json()` 写入 RemoteStorage `ufs-nodes/{serial}.json`，文件名取磁盘序列号。

> **实测现状（2026-12-23 盘点）**：`ufs-nodes/` 下这类文件共 5 个（`WD-WCAZAK926835` / `W620SWSM` / `MP51B95306882` / `S33JNY1J589326` / `93R7SZ7KS`），Last-Modified 全部停在 2026-06-08 / 06-10，之后再无更新。有四处限制，读端不要过度依赖：
>
> - `capacity` 只是**盘级总容量的字符串**（如 `"2.00 TB"`），没有 `free` / `used`，回答不了「这个卷还剩多少」；
> - 粒度是**盘**，而容量展示要的是**卷**；
> - `host_uuid` 属于 home_cloud 的 uuid 空间（如 `17208145-1074-4696-a572-ec95026e1073`），与明细文件的 `device_uuid` **不同源**，不能按 uuid 挂靠；zip-browser 读端因此改成「只按 SN 一字不差附加 SMART」；
> - 文件内时间字段互相矛盾：`last_access` 是 2025-06 的值、`timestamp` / `last_updated` 是 2026-05、`createdat` / `updatedat` 写 2026-06-08 —— 说明是一次性转储，**不能拿它判断这块盘上次在线是什么时候**。
>
> 结论：这份文件继续做盘级健康 / 温度 / 型号的来源，并在**扩展后**兼任卷级水位的容器（追加 `statsV` / `volumes[]`，原 SMART 字段一个不动），见 [disk-serial-file-format.md](./disk-serial-file-format.md)。落点全景见 [host-disk-data-map.md](./host-disk-data-map.md)。

### 数据结构

```json
{
  "uuid": "9e630b28-f52b-4b98-a9bc-e2e9ebe601bc",
  "host_uuid": "550e8400-e29b-41d4-a716-446655440000",
  "host_name": "m10",
  "type": "disk",
  "status": "active",
  "last_access": 1719876543210,
  "name": "m10/\\\\.\\PHYSICALDRIVE0",
  "model": "Samsung SSD 980 PRO 1TB",
  "serial": "S5GXNF0R123456",
  "capacity": "931.51 GB",
  "firmware": "1B2QGXA7",
  "interface": "csmi",
  "temperature": 38,
  "health": "PASSED",
  "attributes": [
    {
      "id": 5,
      "name": "Reallocated_Sector_Ct",
      "value": 100,
      "worst": 100,
      "threshold": 10,
      "raw_value": 0
    }
  ]
}
```

### 字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `uuid` | `string` | 是 | 本记录唯一标识，随机 `uuid4()`（**注意：每次采集都会变化**） |
| `host_uuid` | `string` | 是 | 所属主机 UUID（`UfsConfig.get_device_uuid()`） |
| `host_name` | `string` | 是 | 所属主机名（`UfsConfig.get_device_name()`） |
| `type` | `string` | 是 | 固定为 `"disk"` |
| `status` | `string` | 否 | 固定为 `"active"` |
| `last_access` | `number` | 是 | 毫秒时间戳 |
| `name` | `string` | 是 | 磁盘名，格式为 `"{host_name}/{device.name}"` |
| `model` | `string` | 否 | 磁盘型号 |
| `serial` | `string` | 是 | 磁盘序列号，**同时作为文件名** |
| `capacity` | `string` | 否 | 容量（含单位，如 `"931.51 GB"`） |
| `firmware` | `string` | 否 | 固件版本 |
| `interface` | `string` | 否 | 接口类型（如 `csmi` / `sata` / `nvme`） |
| `temperature` | `number` | 否 | 温度（摄氏度） |
| `health` | `string` | 否 | 健康评估（如 `PASSED` / `FAILED`），取自 `device.assessment` |
| `attributes` | `array` | 否 | SMART 属性数组，见下表 |

#### attributes[] 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | `number` | SMART 属性 ID（`attr.num`） |
| `name` | `string` | 属性名（如 `Reallocated_Sector_Ct`） |
| `value` | `number` | 当前值（`attr.value`） |
| `worst` | `number` | 最差值（`attr.worst`） |
| `threshold` | `number` | 阈值（`attr.thresh`） |
| `raw_value` | `number` | 原始值（`attr.raw`） |

---

## 3. 主机 + 磁盘明细（含分区映射）

由 `save_disk_info_to_json.py` 采集，写入本地 `O:\app_data\disks\`：

- `disk_info_{device_name}_{YYYYMMDD_HHMMSS}.json`：带时间戳的快照
- `disk_info_{device_name}_latest.json`：当前主机最新数据
- `all_hosts_disk_info.json`：所有主机合并数据

同一形状还会被写进 RemoteStorage：`ufs-nodes/{device_uuid}_disks.json`，**一台主机一份、整份 PUT 覆盖**。写端有两个（`cpp-daemon` reporter、`zip-browser` 的「上报遥测」），文件名用 `host_info.device_uuid`，所以设备的 uuid 一旦变了就会多出一台主机，而不是更新原来那条。两个写端**互不感知**、写的是同一个路径：`zip-browser` 会先读回上一份再合并（保留别人的字段与离线条目），`cpp-daemon` 直接覆盖（见 §3.3）。读端以 `host_info.device_uuid` 为主键。

### 3.1 单主机明细

```json
{
  "host_info": {
    "device_uuid": "550e8400-e29b-41d4-a716-446655440000",
    "device_name": "m10",
    "hostname": "DESKTOP-ABC",
    "platform": "Windows",
    "platform_version": "10.0.19045",
    "machine": "AMD64",
    "serial_number": "ABC123-XYZ"
  },
  "collection_time": "2024-07-02T12:09:03.123456",
  "last_updated": "2024-07-02T12:09:03.123456",
  "physical_disks": [
    {
      "DeviceID": "\\\\.\\PHYSICALDRIVE0",
      "Caption": "Samsung SSD 980 PRO 1TB",
      "Model": "Samsung SSD 980 PRO 1TB",
      "SerialNumber": "S5GXNF0R123456",
      "SizeGB": 931.51,
      "InterfaceType": "SCSI",
      "MediaType": "SSD",
      "Partitions": 4,
      "Status": "OK",
      "FirmwareRevision": "1B2QGXA7"
    }
  ],
  "logical_disks": [
    {
      "DeviceID": "C:",
      "VolumeName": "System",
      "FileSystem": "NTFS",
      "SizeGB": 930.5,
      "FreeSpaceGB": 420.3,
      "UsedSpaceGB": 510.2,
      "UsagePercent": 54.83,
      "DriveType": 3
    }
  ],
  "disk_partition_mappings": [
    {
      "PhysicalDisk": "\\\\.\\PHYSICALDRIVE0",
      "PhysicalDiskModel": "Samsung SSD 980 PRO 1TB",
      "PhysicalDiskSerial": "S5GXNF0R123456",
      "Partition": "Disk #0, Partition #1",
      "LogicalDisk": "C:",
      "VolumeName": "System"
    }
  ]
}
```

#### host_info 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `device_uuid` | `string` | 设备 UUID（`UfsConfig.get_device_uuid()`） |
| `device_name` | `string` | 设备名（`UfsConfig.get_device_name()`） |
| `hostname` | `string` | 系统主机名（`socket.gethostname()`） |
| `platform` | `string` | 平台（`platform.system()`，如 `Windows`） |
| `platform_version` | `string` | 平台版本（`platform.version()`） |
| `machine` | `string` | 机器架构（`platform.machine()`，如 `AMD64`） |
| `serial_number` | `string` | 主板序列号（`Win32_BIOS.SerialNumber`，已 strip） |

#### physical_disks[] 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeviceID` | `string` | 物理磁盘标识（如 `\\.\PHYSICALDRIVE0`） |
| `Caption` | `string` | 简短描述 |
| `Model` | `string` | 型号 |
| `SerialNumber` | `string` | 序列号（已 strip） |
| `SizeGB` | `number` | 容量（GB，四舍五入 2 位） |
| `InterfaceType` | `string` | 接口类型（`SCSI` / `IDE` / `USB` 等） |
| `MediaType` | `string` | 介质类型（`SSD` / `HDD` / `Fixed hard disk media`） |
| `Partitions` | `number` | 分区数 |
| `Status` | `string` | 状态（如 `OK`） |
| `FirmwareRevision` | `string` | 固件版本 |

#### logical_disks[] 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeviceID` | `string` | 逻辑盘符（如 `C:`） |
| `VolumeName` | `string` | 卷标 |
| `FileSystem` | `string` | 文件系统（`NTFS` / `FAT32` / `exFAT`） |
| `SizeGB` | `number` | 总大小（GB） |
| `FreeSpaceGB` | `number` | 空闲空间（GB） |
| `UsedSpaceGB` | `number` | 已用空间（GB） |
| `UsagePercent` | `number` | 使用率（%，四舍五入 2 位） |
| `DriveType` | `number` | 驱动器类型（`2` = 可移动盘 / `3` = 本地固定盘），采集同时包含 2 和 3，口径见本节末 |
| `Online` | `boolean` | 本次采集是否看见这条记录；`false` 表示「历史上存在、这次没采到」，见 §3.4 |
| `LastSeenAt` | `string` | 最后一次真实采到它的时间（ISO 8601） |
| `OfflineSince` | `string` | 从什么时候开始看不见（重新出现时清掉） |

#### disk_partition_mappings[] 字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `PhysicalDisk` | `string` | 物理磁盘 `DeviceID` |
| `PhysicalDiskModel` | `string` | 物理磁盘型号 |
| `PhysicalDiskSerial` | `string` | 物理磁盘序列号 |
| `Partition` | `string` | 分区标识 |
| `LogicalDisk` | `string` | 对应逻辑盘符 |
| `VolumeName` | `string` | 卷标 |

> 逻辑卷采 `DriveType` 为 **2（可移动盘）和 3（本地固定盘）** 的：分层归档盘常常是 USB 盒里的 2.5/3.5 吋盘，Windows 会把整块 USB 盘的卷报成 `2`，只认 `3` 会让这些盘一条卷都采不到（`SizeGB`、分区映射全缺），而它们恰恰是要被算进归档层的那些盘。网络盘（`4`）与光驱（`5`）的体积与占用没有意义，仍然排除。
>
> **写端现状不齐**：`zip-browser` 的 `DISK_QUERY` 已按 2+3 采（`logical_disks[].DriveType` 照实写采到的值）；`cpp-daemon` reporter 仍是 `WHERE DriveType=3`（见 §3.3），由它写出的 `_disks.json` 里 USB 盒盘的卷仍然是缺的，要改得重编 `reporter`。
>
> `physical_disks` 不做任何过滤：外接盘也要上报，这是本格式存在的意义之一。

### 3.2 多主机合并文件

`all_hosts_disk_info.json` 结构：

```json
{
  "hosts": [
    {
      "host_info": { "device_uuid": "...", "device_name": "...", "hostname": "...", "platform": "...", "platform_version": "...", "machine": "...", "serial_number": "..." },
      "collection_time": "2024-07-02T12:09:03.123456",
      "last_updated": "2024-07-02T12:09:03.123456",
      "physical_disks": [ ... ],
      "logical_disks": [ ... ],
      "disk_partition_mappings": [ ... ]
    }
  ],
  "last_updated": "2024-07-02T12:09:03.123456"
}
```

合并规则：以 `host_info.device_uuid` 为主键，已存在则整体更新，否则追加；`last_updated` 写入整体最后更新时间。

### 3.3 cpp-daemon 生产细节（reporter.cpp）

cpp-daemon 是第 3 节格式的第二个生产者，写入 RemoteStorage 的那一份。字段集合与 3.1 完全一致（`host_info` / `collection_time` / `last_updated` / `physical_disks` / `logical_disks` / `disk_partition_mappings`），但以下行为与 home_cloud 不同，消费方需要注意。

**存储位置与写入方式**

| 项目 | 说明 |
|------|------|
| 目标路径 | `{remotestorage.server}/ufs-nodes/{uuid}_disks.json`，`uuid` 取 daemon 自身 identity（配置里的 `uuid`） |
| 路径拼接 | **硬编码** `"/ufs-nodes/" + uuid + "_disks.json"`，不走 `remotestorage.path_template`（节点主文件 `{uuid}.json` 才走模板）。改模板不会改变磁盘文件名 |
| 写入语义 | 整份 PUT 覆盖，**不做读取-合并**。与节点主文件 `{uuid}.json` 的"读-合并-写回"不同，因此不要在该文件里手工追加字段，下一次上报会丢 |
| 认证/代理 | 复用 `remotestorage.token`（Bearer）与 `remotestorage.proxy`（留空则读系统代理环境变量） |

**触发节奏**

| 场景 | 行为 |
|------|------|
| 进程启动 | 上报心跳成功后立即尝试一次 |
| 运行期间 | 每 24 小时最多一次，挂在心跳循环里（`maybeUploadDisk()`，`steady_clock` 计满 24h） |
| 节流语义 | 距**上次成功**不足 24h 直接跳过；失败不计时，下个心跳周期会重试 |
| 重启影响 | 节流状态只在内存里，进程重启后计时清零 → 重启后会立刻再上报一次，所以一天内可能出现多次更新 |

> 即"启动时一次 + 每 24h 一次"，不是固定时刻的定时任务。

**开关与失败处理**

| 项目 | 说明 |
|------|------|
| 配置开关 | `plugins.reporter.report.disk_info`（布尔，默认 `true`）。关闭后完全不采集、不上报，远端已有文件保持不动 |
| 失败影响 | 采集或上传失败只写本地日志（`cpp-daemon.log` 的 `[reporter] 磁盘明细上报失败`），**不影响节点心跳**，也不会写入空内容清空远端旧文件 |
| 可观测性 | `GET /api/status` 返回 `disk: { last_upload, physical_count, logical_count, error }`，`last_upload` 为本地时间 ISO（微秒） |
| 平台限制 | 仅 Windows 采集；非 Windows 直接返回"磁盘明细采集仅支持 Windows"并跳过 |

**采集口径（与 home_cloud 的关键差异）**

| 项目 | cpp-daemon 行为 |
|------|-----------------|
| 物理盘范围 | `Win32_DiskDrive` **全量**，不筛选接口类型 → 插着的 USB 移动硬盘、虚拟盘也会出现在 `physical_disks[]` |
| 逻辑盘范围 | `Win32_LogicalDisk WHERE DriveType=3`，仅本地固定盘；U 盘、网络盘、光驱不采集 |
| 物理盘序列号 | 先取 WMI `SerialNumber`，再用 `DeviceIoControl`（`IOCTL_STORAGE_QUERY_PROPERTY` / NVMe Identify）尝试替换为真实 SN，避免 NVMe 上 WMI 给出合成 UUID。最终值可能与 home_cloud 的 pySMART 结果不同 |
| `SizeGB` 单位 | 字节 ÷ 1024³ 后四舍五入 2 位，**实为 GiB**（字段名沿用 `GB`，与 home_cloud 一致） |
| `UsedSpaceGB` | = `SizeGB - FreeSpaceGB`（先减后取整，与两项各自取整相加可能有 0.01 误差） |
| `UsagePercent` | `used / size × 100`，四舍五入 2 位；`size` 为 0 时记 `0`（不省略） |
| 空值 | 卷标为空时 `VolumeName` 为 `""`，不是 `null` |
| `host_info.device_name` | 取 daemon 配置里的 `name`（不是系统主机名），`hostname` 才是 `GetComputerNameA` 结果 |
| `host_info.platform` | 固定字符串 `"Windows"` |
| `host_info.machine` | `GetNativeSystemInfo` 映射为 `AMD64` / `ARM64` / `x86` / `Unknown` |
| `host_info.platform_version` | `Win32_OperatingSystem.Version`（如 `10.0.22631`），**不是** home_cloud 的 `platform.version()` 拼装串 |
| `host_info.serial_number` | `Win32_BIOS.SerialNumber` 去掉首尾空白 |
| 时间字段 | `collection_time` / `last_updated` 为**本地时间** `YYYY-MM-DDTHH:MM:SS.ffffff`，无时区偏移；同一份文件里两个字段取值相同 |
| 脱敏 | RS 版本**不脱敏**（`device_name` / `hostname` / `serial_number` 原样写入）；只有 iot_report 的 MQTT 副本才做 `maskId` |

> 由此带来的两个使用约定：同一主机的本地快照（`O:\app_data\disks\`）与 RS 明细可能字段值不一致（序列号来源、platform_version 构成不同），归一化时应以键名而非取值来源为准；`_disks.json` 的容量数字最长可能滞后 24 小时，实时性要求高的场景不要拿它做告警。
### 3.4 离线保留（`Online` / `LastSeenAt` / `OfflineSince`）

`ufs-nodes/{uuid}_disks.json` 是**整份覆盖**写的（见 §3.3「写入语义」）。某块盘当时不在线（外置盘没插、盘转不起来、分区没挂上、盘符没分配），采集结果里就没有它，整份覆盖之后这块盘的历史连同容量一起消失——页面上看起来像「这块盘从来没存在过」，这比显示「离线」糟得多。

所以 `physical_disks[]` / `logical_disks[]` / `disk_partition_mappings[]` 三个数组的每条记录带同一套标记：

| 字段 | 语义 |
| --- | --- |
| `Online` | `true` 本次采集看见了；`false` 历史记录，这次没出现 |
| `LastSeenAt` | 最后一次真实采到它的时间（ISO 8601） |
| `OfflineSince` | 从什么时候开始看不见（重新出现时清掉） |

写入规则（**现状**：`zip-browser` 已在 `web/telemetry-offline.js` `mergeTelemetryKeepingOffline()` 实现；`cpp-daemon` reporter 仍是整份 PUT、不读不合并，需要按同一套规则补）：

- 本次采到的条目一律 `Online: true` + `LastSeenAt = 本次采样时间`，并清掉 `OfflineSince`；
- 上一份有、本次没有的条目**原样保留**并标 `Online: false`，`LastSeenAt` 沿用上一份的采集时间；
- 映射跟卷同生共死：卷被保留，`disk_partition_mappings` 里对应那条也要保留，否则读端拼不出它挂在哪块盘；
- `host_info.device_uuid` 不一致的两份文档**绝不合并**（会把别人的盘搬过来），此时只写本次的；
- 自己不产出、但上一份里存在的**顶层字段与 `host_info` 字段一律原样保留**（同一路径还有别的写端，见 §3.4 的实测教训），只让本次采到的值覆盖同名键。

读端口径：

- 老文档没有 `Online` 字段 → 按在线处理（向后兼容）；
- 卷/分区处于离线状态时，容量保留「最后一次读到」的值，但**不能当当前可用空间用**，也不计入合计；
- ≥1 PiB 的虚拟占位卷（FUSE / rclone 常见）不进文档，对应映射一并丢掉，否则会污染总容量统计。

> 实测教训（2026-12-21）：同一台机的同一份 `_disks.json` 被两个写端轮流整份覆盖，先进的那一份（3 盘 7 卷、带 `Online`）被后进的（1 盘 1 卷、无 `Online` 字段）完全取代。文件里**没有** `Online` 字段基本可以判定这份是「不做读-合并」的写端产出的。

### 3.5 容量口径：盘级 vs 卷级

| 粒度 | 字段 | 说明 |
| --- | --- | --- |
| 盘级 | `physical_disks[].SizeGB` | 整块盘的容量（GB 数值，实为 GiB） |
| 盘级 | SMART `ufs-nodes/{serial}.json` 的 `capacity` | 整块盘的容量，**字符串**且是厂商标称（`"2.00 TB"` / `"256 GB"`） |
| 卷级 | `logical_disks[].SizeGB` / `FreeSpaceGB` / `UsedSpaceGB` / `UsagePercent` | 唯一能回答「这个卷多大 / 还剩多少」的地方 |

两条结论：

- **卷容量只能来自 `logical_disks`**。SMART 文件没有分区信息，补不出某个卷多大；`disk_partition_mappings` 也只有盘符与分区号，没有尺寸。所以「卷容量未知」的唯一可能原因是这份 `_disks.json` 里压根没有那条卷（采不到或被覆盖），换页面看也没用。
- 盘级数字不要混着用：同一块 NVMe 在 SMART 里是 `"256 GB"`（标称），在 `physical_disks[].SizeGB` 里是 `238.47`（GiB 换算后的实际值）。比较时要先统一到字节。

### 3.6 已知坑：几个写端的主机 id 与磁盘 SN 不是同一套

这一节是接这类数据时最容易踩的地方，全部是实测结论，不是推测。

**「同一台机」有多个 uuid。** `{uuid}_disks.json` 的 `host_info.device_uuid` 是**写端自己**的 uuid（`cpp-daemon` 首次运行随机生成、`zip-browser` 存在本机 `local-identity.json`），而 `{serial}.json` 的 `host_uuid` 是 home_cloud 的 `UfsConfig.get_device_uuid()`。同一台机器这两个值**不相等**。实测同一台 Surface：

| 来源 | 主机标识 |
| --- | --- |
| `{uuid}_disks.json`（daemon） | `device_uuid = ca83d565-…`，`hostname = RICHARD`，`device_name = surface` |
| `{serial}.json`（home_cloud） | `host_uuid = b9532d8a-…`，`host_name = surface pro5` |

**「同一块盘」也有多套 SN。** 同一块 `SAMSUNG KUS030202M-B000`（NVMe，实际 238.47 GiB）：

| 来源 | 序列号写法 |
| --- | --- |
| `physical_disks[].SerialNumber`（WMI） | `3333_4A31_4A58_9326_0025_3859_0000_0001.`（NVMe EUI64） |
| `{serial}.json` 的文件名与 `serial` 字段 | `S33JNY1J589326`（厂商 SN） |

WMI 的 SN 还有别的坑：老盘常见全 0（`00000000000000000000`）当「读不到」，NVMe 上则是 EUI64 而不是厂商串，同一块盘在两套写端可以有三个写法。

**因此读端必须：**

- 不要用 `host_uuid`（SMART）去和 `device_uuid`（明细）做相等判断——那样 SMART 文件会各自变成一台没有心跳、没有明细的「无名主机」，而真正的机器那侧永远没有 SMART（健康、温度、固件全空）；
- 不要把 SN 字符串相等当认盘依据——要经过「一块盘多条 alias」的别名表归一（`device-registry` 的 `aliases`、`disk-serial-override.json` 的人工映射），主机同理走 `aliasUuids`；
- 盘的身份键优先用 `physical_disks[].DeviceID`（`\\.\PHYSICALDRIVE n`），SN 只作展示与兼容：SN 在各写端写法不一致，按 SN 判重会出现「一块在线 + 一块离线」的幽灵盘。

**实际落地的认领口径（zip-browser 已实现，2026-12 起）。** 读端先只按 `{uuid}_disks.json` / `{uuid}.json` 建主机，把全部 `{serial}.json` 收成一个「未认领 SMART 池」，然后按身份注册表的别名逐条认领：

1. SMART 的厂商 SN 命中某块的 `diskAliasIndex` 别名 → 就地补到那块盘（固件、容量、接口、温度、健康），不新建盘、不新建主机；
2. SMART 的 `host_uuid` 命中某主机的 `hostAliasIndex` 别名 → 挂到那台机下；SMART 里没有的盘就按它自己的 SN 建盘；
3. 两者都不认识 → 用 `host_name` 建一台标 `smartOnly` 的临时主机，等别名补齐后自然收拢。

验收标准是「池子空」：未认领的 SMART 以 `smartLeftovers` 计数暴露，没登记的别名会显式报警，而不是静默变成幽灵主机。这套识别规则要求**两套 uuid 空间与两套 SN 写法都在注册表里互登记**，登记位置见 [device-identity-registry.md](./device-identity-registry.md) §4.5。

> 已知现状：本机（RICHARD/surface）与 `vivi-old-desktop` 的 uuid 别名、本机 NVMe 的 SN 双写法已登记；`vivi-old-desktop` 四块盘的 SN 与 WMI 路径在 `laptop-91pr81q2-f7c5b9f3.json` 分片里存在交叉错位（`WD-WCAZAK926835` 挂着 Generic External USB 的型号名与卷，`080305BB2200WBCVZR5C` 挂着 WD20 的路径），与 `device-registry.json` 旧单文件快照的正确配对不一致，尚未修正。

#### 离线保留字段（12-14 起的 `reporter.cpp`）

历史问题：整份 PUT 覆盖，某块盘这次没采到（没插、转不起来）就等于从云端被删掉。12-14 构建起改为「PUT 之前先 GET 上一份」，把本次缺的条目原样留下并标记。三张列表（`physical_disks` / `logical_disks` / `disk_partition_mappings`）各记一套：

| 字段 | 类型 | 语义 |
|------|------|------|
| `Online` | `boolean` | 这条记录当前是否可见：本次采到 → `true`；上次有、这次没采到 → `false`，其余字段原样保留 |
| `LastSeenAt` | `string` | 最后一次**真实采到**它的时间；离线条目沿用旧值 |
| `OfflineSince` | `string` | 从什么时候开始看不见；重新出现时删除该字段 |

配套两条自我保护：

- **盘身份取 `DeviceID`**（`dev:\\.\physicaldriveN`），没有才退回 `sn:{serial}`，且**全 0 的 SN 不作身份**（`isZeroSerial`）——否则所有读不到 SN 的盘会互相顶掉；
- **SN 只补空、不改值**：daemon 走 `DeviceIOControl` / WMI，取不到 zip-browser 用 smartctl 补来的真 SN，两边写法还可能不同（NVMe 上 `001B_448B_48B6_F5C2.` vs `210744807870`），若每次都改，读端按 SN 认盘就会来回跳、多出「幽灵盘」。

`host_info.device_uuid` 与上一份不一致时**绝不合并**（不同主机不互相污染），日志里以 `keptOffline=盘/卷/映射` 输出保留了各多少条。

> **版本与实测**：本机部署的 `C:\codes\apps\plugins\reporter.dll` 已是 2026-12-14 19:51 构建（二进制含 `keptOffline` 符号），`cpp-daemon.log` 在 2026-12-23 10:25:15 记录 `phys=1 log=1 keptOffline=0/0/0`。这条日志的含义要看清：**没有可保留的对象**——上一份是 10:21:39 旧版整份覆盖后的「1 盘 1 卷」，那两块 USB 盘已经不在里面。即离线保留只能保「上一份里已有」的条目，保不住已被覆盖抹掉的历史。
>
> zip-browser 的手工上报用的是同一套字段与语义（`web/telemetry-offline.js` 的 `mergeTelemetryKeepingOffline` / `markOnline` / `markOffline`），两端字段名一致（大写 `Online` / `LastSeenAt` / `OfflineSince`），读端用 `entry.Online !== false` 兼容没有该字段的老文档。

---

## 4. 存储位置汇总

> 完整落点台账（含数据组、本机配置与日志、历史快照）见 [host-disk-data-map.md](./host-disk-data-map.md)。这里只列本文定义的三类数据的路径。

| 数据 | 存储后端 | 路径 / 命名 |
|------|----------|-------------|
| 主机状态心跳 | RemoteStorage | `ufs-nodes/{device_uuid}.json` |
| 磁盘 SMART | RemoteStorage | `ufs-nodes/{disk_serial}.json`（5 份，2026-06 后停更；另有 1 份 2026-12-23 新建） |
| 主机+磁盘明细（cpp-daemon，启动时 + 每 24h） | RemoteStorage | `ufs-nodes/{device_uuid}_disks.json`（**一台机的全部盘挤在一个文件里，整份覆盖**） |
| 主机+磁盘明细（zip-browser 手动「上报遥测」） | RemoteStorage | `ufs-nodes/{device_uuid}_disks.json`（与上一行同一个文件，互不感知） |
| 盘级 + 卷级统计（`{serial}.json` 扩展块，2026-12-23 已首次落地 2 份） | RemoteStorage | `ufs-nodes/{serial}.json` 追加 `statsV` / `volumes[]`，见 [disk-serial-file-format.md](./disk-serial-file-format.md) |
| 主机+磁盘明细快照 | 本地磁盘 | `O:\app_data\disks\disk_info_{device_name}_{YYYYMMDD_HHMMSS}.json` |
| 主机最新明细 | 本地磁盘 | `O:\app_data\disks\disk_info_{device_name}_latest.json` |
| 多主机合并 | 本地磁盘 | `O:\app_data\disks\all_hosts_disk_info.json` |

---

## 5. 数据来源（源码）

- **主机状态心跳**：`home_cloud/remote_storage/client.py` → `update_my_status()`
- **磁盘 SMART**：`home_cloud/scripts/disk_info.py` → `get_disk_info()` / `save_to_json()`
- **主机+磁盘明细**（本地）：`home_cloud/scripts/save_disk_info_to_json.py` → `save_disk_info_to_json()` / `merge_host_data()`
- **主机+磁盘明细**（RS `ufs-nodes/{uuid}_disks.json`）：`cpp-daemon` reporter → `uploadDisk()`；`zip-browser` → `server/hostinfo.js` `buildTelemetryPayload()` + 前端「主机磁盘管理 → 本机遥测 → 上报遥测」
- **设备标识**：`home_cloud/config_utils/ufs_configs.py` → `UfsConfig.get_device_uuid()` / `get_device_name()`（注意它与 daemon 的 `device_uuid` 不是同一个 id，见 §3.6）

# 主机与磁盘数据落点总表

> **这是「主机 / 磁盘 / 卷」这条链的唯一入口文档。** 想知道「某个磁盘数字存在哪儿、谁写的、会不会被覆盖」，只看这一篇；字段级格式细节才去各格式文档（文末有索引）。以后增删存储位置，**只改这一篇**，其余文档只做反链，不重复列表。

---

## 1. 结论先行

| 问题 | 答案 |
|------|------|
| 卷容量（还剩多少）存在哪？ | 真身**只有一个**：`ufs-nodes/{device_uuid}_disks.json` 的 `logical_disks[].SizeGB / FreeSpaceGB / UsedSpaceGB / UsagePercent`。备用落点是 `{serial}.json` 的 `volumes[]`，【现状】只有 2 份、且离线卷的水位是空的 |
| 这份文件有没有副本？ | 磁盘明细**没有**（被覆盖即永久丢失）。分片 `{serial}.json` 天然按盘分文件，但它只覆盖「有 SN 且已建过文件」的盘 |
| 盘级健康 / 温度 / 型号？ | `ufs-nodes/{serial}.json`（SMART，按盘 SN 命名，5 份，2026-06 后停更；其中 2 份已于 2026-12-23 追加卷级扩展块） |
| 所有机器都能读、且写入互不覆盖的地方？ | **不存在。** 唯一被多端共享的是磁盘明细单文件（最易丢）；唯一「一块盘一个文件、互不覆盖」的是 `{serial}.json`，但它还没被写端接管 |
| 页面为什么只有 1 块盘？ | 云端那份文件里只有 1 条记录（2026-12-23 10:21:39 被 daemon 整份覆盖），不是前端丢数据 |
| 被覆盖过的还能救回来吗？ | 云端**不能**（无目录列举、无版本历史、本机无副本）；但可以按实测快照**重建**。2026-12-23 已重建回 3 盘 7 卷，重建的文件带 `restored_at` / `restored_by` / `restored_note` 三个溯源字段 |

---

## 2. 落点总表

### A. 云端 RemoteStorage 账户根 `storage.5apps.com/weijia/ufs-nodes/`（2026-12-23 实测 24 个文件）

| 路径 | 内容 | 写端 / 写入语义 | 角色 |
|------|------|----------------|------|
| `{device_uuid}_disks.json`（本机 `8694cae7-490c-4668-9fb8-929e7d82f80c_disks.json`） | 一台机的**全部盘 + 卷 + 分区映射 + 容量水位** | cpp-daemon（启动一次 + 每 24h）；zip-browser 面板「上报遥测」也会写；**整份 PUT 覆盖**，12-14 起写前先 GET 做离线保留 | **唯一真身** |
| `{serial}.json` ×5：`WD-WCAZAK926835`、`W620SWSM`、`MP51B95306882`、`S33JNY1J589326`、`93R7SZ7KS` | 盘级 SMART：型号、SN、总容量字符串、温度、健康、17 条原始属性 | home_cloud `disk_info.py` 一次性转储，2026-06-08/10 后停更；**原本没有卷级水位** | 补充源（健康/温度）；改造后兼任按盘分片的容量容器，见 [disk-serial-file-format.md](./disk-serial-file-format.md) |
| `{serial}.json` 已追加扩展块的 2 份：`WD-WCAZAK926835.json`、`080305BB2200WBCVZR5C.json` | SMART + `statsV:1` / `sizeGB` / `online` / `lastSeenAt` / `offlineSince` / `volumeHost` / `volumes[]`（卷容量、逐卷在线） | 2026-12-23 手工读-合并-写（`writer:"zip-browser/manual-restore"`）；**写端尚未接这套字段**，`disk_info.py` 一跑仍会抹掉 | 按盘分片的容量落点，方案见 [disk-serial-file-format.md](./disk-serial-file-format.md) |
| `{uuid}.json`（含本机 `8694cae7-….json`） | 节点心跳 / 控制对象：hostname、内外网 IP、`capabilities` / `inbox` / `mqtt` | 心跳约 15 分钟一次，读-合并-写回 | 主机身份来源，**不含任何容量字段** |

### B. 数据组（同步组分发；本机副本 `C:\codes\nodejs\folders`）

| 路径 | 内容 | 写端 / 写入语义 | 角色 |
|------|------|----------------|------|
| `host-disks/host-disks.v2.json` | 合成后的多主机视图：主机 → 盘 → 卷，含 `orphans[]`（实测 14 主机 / 38 卷 / 25 orphan，`generatedAt` 2026-11-23） | zip-browser 合成，整份覆盖 | **合成物**，页面主读它 |
| `host-disks/host-disks.mirror.json` | 同一份的镜像（27846 B，与上同尺寸） | 同步镜像 | 副本，不是第二真身 |
| `host-disks/storage-meta.json`、`host-disks/volume-disk-map.json` | 网盘配额元信息、卷→盘绑定 | 面板手工维护 | 绑定关系，无实时水位 |
| `device-registry/<host>.json`（`laptop-91pr81q2-f7c5b9f3.json`、`richard-194bafb1.json`） | 设备身份注册表分片：`SN → volumeId`、`device_uuid` 别名、磁盘实体 | zip-browser 手工确认后写 | 身份映射，见 [device-identity-registry.md](./device-identity-registry.md) |
| `struct/{volumeId}.{ts}.json` | 每个卷的目录树清单（目录 / 标签 / 体积） | dir-struct-gen 追加分片 | 卷身份来源（`.dir-struct-id`），**无容量** |
| `ufs/2026/ufs-*.jsonl` | 文件层清单包：volumeId + 相对路径 + 大小 + sha256 | 追加发布 | 文件索引，**无容量**（已验证不含 `physical_disks`） |
| `tier/config/tier-config.json` | 分层水位**策略**（阈值），不是实测水位 | 面板 / 工具写 | 策略配置 |

### C. 这台 PC 上（写端与读端）

| 路径 | 内容 | 角色 |
|------|------|------|
| `C:\codes\apps\config.json` | RS 地址 / 账号 / token、`report.disk_info`、上报间隔 | 写端配置（凭据也在这里） |
| `C:\codes\apps\cpp-daemon.log` | 每次上报结果：`phys=N log=N keptOffline=a/b/c` | **唯一能证明「谁覆盖了谁」的证据** |
| `127.0.0.1:9801/api/status` | 最近一次磁盘上报时间、盘/卷计数、错误 | 内存快照（实测 2026-12-23 10:25:15，1 盘 1 卷） |
| `C:\codes\apps\plugins\reporter.dll` | 采集与上报实现（2026-12-14 构建起含离线保留） | 写端二进制 |
| `zip-browser\server\data\disk-serial-override.json` | `{"0":"210744807870","1":"WD-WCAZAK926835","2":"080305BB2200WBCVZR5C"}`：盘序号 → 真实 SN（WMI 给全 0 时用 smartctl 补） | 只在本机生效的 SN 补丁，**按 SN 分片的前提依赖它** |
| 浏览器 `localStorage: zip-browser:hd-doc-cache`；内存 `ufs-nodes-reader` 缓存 | 上次读到的整份文档 | 缓存（文件 120s、目录 5min） |
| `onenav\src\components\apps\filebrowser\{telemetry,telemetryOverlay,diskTree}.ts` | 另一个读端：直读同一批 `ufs-nodes/*.json`，IndexedDB 只做首屏占位、无 TTL，连上组即覆盖 | 读端（口径同 zip-browser，`freeKnown` 见 `diskTree.ts`）；`%s` 是历史遗留未跟踪文件 |
| `zip-browser\.tmp-diag\8694cae7-…_disks.json` | 09:23 那次的 1 盘版本 | 诊断时留的手工副本，非权威 |

### D. 历史快照 `O:\app_data\disks\`

| 路径 | 内容 | 角色 |
|------|------|------|
| `disk_info_{device}_{ts}.json` / `_latest` / `all_hosts_disk_info.json` | home_cloud `save_disk_info_to_json.py` 写的单机 / 多机快照 | 最后更新 2026-04-28，只有 `desktop`、`surface-pro5-debug`，**这台 LAPTOP 从未出现** |

---

## 3. 写端与覆盖矩阵

| 写端 | 写哪个文件 | 合并语义 | 盘身份 key | SN 策略 | 触发 |
|------|-----------|----------|-----------|---------|------|
| cpp-daemon（12-03 版） | `{device_uuid}_disks.json` | **无合并**，直接 PUT | — | 覆盖 | 启动一次 + 每 24h |
| cpp-daemon（12-14 版，本机已部署） | 同上 | 先 GET 上一份，本次缺的条目原样保留并标 `Online:false`；`device_uuid` 不一致则不合并 | `dev:` DeviceID → 兜底 `sn:`（全 0 的 SN 不作身份） | 只补空、不改值 | 同上，日志多 `keptOffline=a/b/c` |
| zip-browser「上报遥测」（手工） | 同上 | `mergeTelemetryKeepingOffline()`：同一套字段与语义 | 优先 SN，兜底 DeviceID / 盘符 | 只补空 | 用户在顶部「主机磁盘」面板点按钮 |

**已实证的一次覆盖（2026-12-23）**

| 时间 | 写端 | 云端文件内容 |
|------|------|--------------|
| 09:58 | zip-browser 手工上报 | 3 盘 7 卷（含两块 USB 外置盘，`Online:true`） |
| 10:21:39 | cpp-daemon（旧插件） | **整份覆盖回 1 盘 1 卷**，无 `Online` 字段 |
| 10:25:15 | cpp-daemon（12-14 插件，重启后） | `phys=1 log=1 keptOffline=0/0/0` —— 上一份里已经没有被抹掉的那两块盘，**没有可保留的对象** |
| 11:17:05 | zip-browser 手工重建（方案 B：按 09:58 快照，不插盘重采） | **重建回 3 盘 7 卷**，两块 USB 盘 `Online:false` + `OfflineSince`，顶层加 `restored_at` / `restored_by` / `restored_note` |

> 离线保留保的是「上一份里有、这次没采到」的条目，不是「历史上曾出现过」的条目。所以第一次被整份覆盖之后，历史就没了。

**重建后还留得住吗（2026-12-23 验证）**

- 磁盘明细上报是 **24h 节流 + 启动即试**（`reporter.cpp` 的 `std::chrono::hours(24)`，`lastDiskSuccess_` 只在内存里），所以覆盖是「daemon 重启」触发的；不重启的话，重建的这份能稳到次日 10:25。
- 用 `web/telemetry-offline.js` 的 `mergeTelemetryKeepingOffline()` 拿云端真实数据跑了一遍「daemon 重启后只剩 1 盘 1 卷」的模拟：`kept={disks:2, volumes:6, mappings:1}`，3 盘 7 卷全在、两块 USB 盘 `Online:false`、`restored_at` 等顶层字段也保留。
- C++ 侧 `mergeKeepingOffline` 是同一套语义（12-14 版已部署），但**还没在真实重启中观测到 `keptOffline>0`**；下一次 daemon 重启或次日 10:25 那次上报是第一个真实检验点，核对日志 `keptOffline=` 应为 `2/6/6`。
- 已被覆盖掉的「当时还剩多少空间」这类数字**无法恢复**（没测到就不编，离线卷的 `FreeSpaceGB` / `UsedSpaceGB` 一律留空）。

---

## 4. 离线语义（两个写端共用同一套字段）

| 字段 | 语义 |
|------|------|
| `Online` | 这条记录当前是否可见：本次采到 → `true`；上次有、这次没采到 → `false`，其余字段原样保留 |
| `LastSeenAt` | 最后一次**真实采到**它的时间；离线条目沿用旧值 |
| `OfflineSince` | 从什么时候开始看不见；重新出现时删除 |

`physical_disks` / `logical_disks` / `disk_partition_mappings` 三张列表各记一套。读端用 `entry.Online !== false` 兼容没有该字段的老文档。

---

## 5. 容量口径（不得改）

1. 卷容量只有**上报**这一个来源，页面不自己算、不读 `struct`、不读 `copies`。
2. 盘卡容量 = 该盘各卷容量之和；**不拿 `physical_disks[].SizeGB` 兜底**。
3. 盘在、但盘上没卷 → 显示「这块盘上没有卷 / 分区记录」，不是「容量未知」。
4. 缺卷的记录 → 显示「容量未知」，hover 文案由 `VOLUME_SIZE_UNKNOWN_WHY` 解释原因。
5. 单位是 GiB，字段名沿用 `GB`。

---

## 6. 身份键分工

| 键 | 唯一性 | 用在哪 | 不能用来做什么 |
|----|--------|--------|----------------|
| `device_uuid` | 主机级稳定 | 遥测文件名、明细 `host_info.device_uuid`、合并守卫 | 不能跨主机合并 |
| `serial`（盘 SN） | 物理盘级稳定 | SMART 文件名、按盘分片的容器名 | 读不到时（全 0）不能当身份；NVMe 两种写法并存 |
| `volumeId`（`.dir-struct-id`） | 跨 OS / 协议稳定 | 清单分片、文件列表、标签、缓存 | 采集端尚未写入遥测（断点） |
| 盘符 `D:` / `DeviceID` 编号 | **会复用** | 单机内的键（`letter:` / `dev:`） | 不能当长期身份，插拔顺序一变就张冠李戴 |

---

## 7. 已知缺口

1. **采集漏盘**：本机 `phys=1`——两块 USB 外置盘没被 cpp-daemon 采到，而系统 WMI 与 zip-browser `/api/hostinfo` 都能看到 3 盘 7 卷；换 12-14 新版后依旧如此，真因未定位。
2. **单文件整份覆盖**：一台机的全部盘挤在一个文件里，写端一漏采就等于删盘（见第 3 节时间线）。
3. **离线条目无 TTL / 无 GC**：条目只增不减。
4. **盘身份用会复用的序号**：两个写端 key 策略还不一致，同一块盘可能被记成两条「幽灵盘」。
5. **遥测没有 `volumeId`**：容量数据无法与目录树 / 文件列表在同一主键上 join。

---

## 8. 改造方向

把「一台机一个文件」改成「**一块盘一个文件**」。容器不必新建——`ufs-nodes/{serial}.json` 本来就是按盘 SN 命名的单盘文件，在保留 SMART 字段的前提下追加卷级水位与在线状态即可。格式、四条硬约束（SN 可得性、字段兼容、写端署名、同盘换机）、迁移与验收见 [disk-serial-file-format.md](./disk-serial-file-format.md)。

---

## 9. 维护约定

- 新增 / 迁移 / 删除任何磁盘相关存储位置，**先改本表**，再改对应格式文档。
- 本表每行都要能回答三件事：**谁写、怎么写（覆盖还是合并）、丢了能不能找回来**。答不出来的行不许进表。
- 引用本文档的格式文档：[disk-serial-file-format.md](./disk-serial-file-format.md)、[host-disk-info-format.md](./host-disk-info-format.md)、[ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md)、[disk-data-overview.md](./disk-data-overview.md)、[device-identity-registry.md](./device-identity-registry.md)、[dir-struct-manifest-format.md](./dir-struct-manifest-format.md)。

---

## 数据来源（实测）

`GET https://storage.5apps.com/weijia/ufs-nodes/` 目录与 `WD-WCAZAK926835.json`、`8694cae7-490c-4668-9fb8-929e7d82f80c_disks.json`；`C:\codes\apps\cpp-daemon.log`；`http://127.0.0.1:9801/api/status`；`C:\codes\nodejs\folders\*`；`O:\app_data\disks\*`；`tray-app/cpp-daemon/src/plugins/reporter/reporter.cpp`；zip-browser `web/telemetry-offline.js`、`web/ufs-nodes-reader.js`、`web/host-disks-page.js`、`web/host-disks-panel.js`。

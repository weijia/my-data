# 数据同步组（数据组）现状盘点与分片策略

本文盘点 zen-fs-config 数据组根目录下的全部类别，回答三件事：

1. 每类数据是「只追加新片」还是「整文件覆盖」；
2. 哪些**不该**写进同步后端（凭据 / 本机状态 / 派生物 / UI 偏好）；
3. 哪些需要**按月**分片、哪些按年就够、哪些不该分片。

盘点时间：2026-12-13，样本为本机（Richard）连接的数据组；`struct/` 覆盖 36 块卷。

## 1. 全局原则（沿用 UFS_PUBLISH §0.5）

- 追加式数据统一 `<类别>/<身份>/<时间桶>/<片名>`；**每次变更新建一片**，不改旧片。
- 时间桶目前只有**年**（4 位），月份写在片名 `YYYYMMDD-HHMMSS-<6 位十六进制>` 里。
- 读取侧：枚举所有时间桶 → 按**片名字符串升序**重放；不依赖 mtime，也不用片内 `at`/`host` 排序。
- 覆盖式数据只应存「当前状态」，且必须能**从追加式数据或其他事实重建**。
- 删除走普通 `unlink`，墓碑由同步层（`.meta/tombstones`）生成，不手工补。

## 2. 现状总表

| 类别 | 路径形态 | 写入方式 | 时间桶 | 实测 |
|---|---|---|---|---|
| `copies/` | `<目标>/<年>/copies-<ts>-<rand>.json` | 追加；整片退役才 `unlink` | 年 | 6 目标 · 14 片 · 536 KB |
| `ufs-tags/` | `<bundleKey>/<年>/tags-<ts>-<rand>.json` | 追加 | 年 | 34 key · 66 片 · 65 KB |
| `net-drive-tags/` | `<netDriveKey>/<年>/…` | 追加 | 年 | 3 key · 8 片 · 1.1 KB |
| `volume-tags/` | `<volumeKey>/<年>/…` | 追加 | 年 | 1 key · 1 片 · 216 B |
| `ufs/` | `<年>/ufs-<ts>-<rand>.jsonl` | 追加（一次加入一片） | 年 | 40 个 bundle · 331 KB |
| `ufs-public-state/` | `<发布批次>/<年>/publish-<ts>-<rand>.json` | 追加 | 年 | 14 批次 · 1.6 MB |
| `struct/` | `<volumeKey>.<epoch>.json` 分片 + `<host>.json` 主机索引 | 分片追加；**索引覆盖**（内容签名去重） | 无（扁平） | 32 索引 + 17 分片 · 15.4 MB |
| `file-tags/` | `<key>.json` 旧整表 | 本应用不写；`setFileTags` 已实现分片但**无调用方** | 无 | 18 整表 · 1 KB |
| `file-list/` | `<volumeId>/<盘符>/<rel>/files.json` | **整文件覆盖**（引用变化时重写同一路径） | 无 | 31 文件 · 3 卷 · 313 KB |
| `host-disks/` | `host-disks.v2.json`、`host-disks.mirror.json`、`storage-meta.json`、`volume-disk-map.json` | **整文件覆盖** | 无 | 4 文件 · 57 KB |
| `device-registry/` | `<设备>.json`（每设备一份） | 覆盖，内容指纹不变则不写 | 无 | 2 文件 · 11 KB |
| `tier/config/` | `tier-config.json` | **整文件覆盖**（文件自称只是模板） | 无 | 7.5 KB |
| 根单文件 | `annotations.json`、`selection.json`、`drive-registry.json`、`drive-cache.json`、`hidden-dirs.json`、`probe.json`、`device-registry.json` | **整文件覆盖** | 无 | 91 B / 114 KB / 30 KB / 8.7 KB / 65 B / 7 B / 1.1 KB |

## 3. 只追加 vs 会改

只追加（安全，可并发）：`copies`、`ufs-tags`、`net-drive-tags`、`volume-tags`、`ufs`、`ufs-public-state`、`struct` 分片、`.meta/tombstones`。

会改现有数据（需串行 / 需去重 / 多端会互撞）：

| 路径 | 覆盖点（代码） | 保护措施 |
|---|---|---|
| `annotations.json` | `annotations-store.js:321` 整份重写 | 无（并发即互相覆盖） |
| `file-list/**/files.json` | 导出整文件；`manifest-sync.js:620` 补副本引用时重写同一路径 | 内容签名 |
| `struct/<host>.json` | `manifest-sync.js:502` | 签名剔除 `generatedAt` |
| `host-disks/host-disks.v2.json`、`.mirror.json` | `host-disks-panel.js:965/976` | `clearStaleTombstone` 后覆盖，**无并发保护** |
| `host-disks/storage-meta.json`、`volume-disk-map.json` | `storage-meta-store.js:87`、`volume-disk-map-store.js:91` | 无 |
| `device-registry/<设备>.json` | `device-store.js:555` | 内容指纹（剔除 `updatedAt`） |
| 根 `selection.json` / `drive-registry.json` / `hidden-dirs.json` / `drive-cache.json` | 各自 store | 无 |
| `tier/config/tier-config.json` | `tier-actions.js:108` | 无 |

## 4. 不该写入同步后端

### 4.1 凭据类（绝不能进）

| 数据 | 实际位置 | 依据 |
|---|---|---|
| 缺省解压密码 | 仅 localStorage + 旧独立组，不上云 | `web/vault.js:37`「明文，本地」，`DEF_KEY='/defaultPassword'` |
| 网盘账号密码 | 只存 KDBX 条目；数据组只留 `keepassId` 指针 | `drive-registry.json` entry 字段为 `url / username / keepassId` |
| KDBX 密码库本体 | **配置同步组**（`appId=dir-struct-gen`）的 `/vault`，加密；主密码不落盘 | `web/vault.js:5` |
| 本地 token | localStorage / 进程内（`zb-token`、`X-Local-Token`） | `host.js`、`vault.js` |

判据：任何**可逆还原成密钥**的内容都不进数据组；数据组只放指针（`keepassId`）。

### 4.2 本机状态 / 派生 / UI（应改为本地或按设备分区）

| 文件 | 实测 | 理由 |
|---|---|---|
| `probe.json` | `{"v":1}` | 探测残留，无业务含义 |
| `hidden-dirs.json` | 65 B | 本机 UI 偏好 |
| `selection.json` | 114 KB | `dirs/files/copies`；`copies.refs` 的键是**本机绝对路径**（`C:/codes/AllBackup/...`），跨机无意义，且整表覆盖 |
| `drive-cache.json` | 8.7 KB | 网盘挂载缓存，派生 |
| `drive-registry.json` | 30 KB | 网盘登记，属性接近配置；含 `username`、`url` |
| `host-disks/host-disks.v2.json` + `.mirror.json` | 57 KB | 派生遥测投影；镜像里 `localHost.host` 记为别的机器（`LAPTOP-91PR81Q2`），共享组存「本机镜像」必然互相覆盖 |
| `tier/config/tier-config.json` | 7.5 KB | 文件自称「只是模板」，模板应进仓库而非运行时写 |
| 旧 `/device-registry.json`、`/drive-cache.json` | 1.1 KB / 8.7 KB | 迁移淘汰件 |

`device-registry/<设备>.json` 属于**应共享**：它是「谁是谁」的映射，跨设备识别依赖它。

### 4.3 应共享但形态不对

- `annotations.json`：`{tags, paths, bookmarks}` 混在一起。`tags` 应走 `file-tags/<volumeId>/<时间桶>/` 分片；`paths`（本机绝对路径）与 `bookmarks`（UI）不该跟着出去。
- `selection.json`：若确需跨设备共享「选中了哪些目录」，应存 `{volumeId, rel}` 并按设备分片，不能存本机绝对路径。

## 5. 分片策略：什么时候需要「月」

判据（满足任一条即加月层，否则保持年）：

1. 单个年目录里同类片预计 **> 300 片**；
2. 单个年目录总字节 **> 2 MB**；
3. 读取多为「最近 N 天」的范围查询，而不是全量重放。

| 类别 | 建议 | 说明 |
|---|---|---|
| `file-tags/<volumeId>/` | **月**（`<YYYY-MM>/`） | 打标签是高频小写入；年目录很快上千片 |
| `ufs-tags/<bundleKey>/` | **月** | 与 file-tags 同源，编辑频繁；34 个 key 各建年目录已偏碎，月层按需再展开 |
| `volume-tags/`、`net-drive-tags/` | **年** | 极低频（实测 1 片 / 8 片） |
| `copies/<目标>/` | **年** | 一次发布一批；月层只解决目录文件数，读取是全量摊平，不加收益；单年超 300 片再拆 |
| `ufs/<年>/` | **年** | 一个 bundle 一片，低频 |
| `ufs-public-state/<批次>/` | **年** | 一次发布一片 |
| `struct/` | **不分桶**（扁平按 epoch） | 读取要全量合并，分目录只增加枚举成本；片名带 epoch 已够排序 |
| `file-list/`、`host-disks/`、`device-registry/`、`annotations`/`selection`/`drive-*`/`tier-config` | **不分片** | 覆盖式「当前状态」，正确做法是**移出数据组**（本地 / 配置组），不是加时间桶 |

补充：`copies`、`ufs-public-state` 现在的「批次目录」已经是天然的时间桶，比月层更贴业务；不要为了统一而改成 `年/月`。

这套策略只约束**新增写入**：已存在的片不迁移，历史片留在原年目录，新片才进月目录（§6）。

### 5.1 分片与合并是两件事，别混用

- **分片（split）**：解决「**一个目录里文件太多**」——`readdir` 枚举成本、同步元数据的条目数、部分后端单目录条目上限。它**不减少读取的总字节数**，只是把文件挪到更多目录里。
- **合并（compact）**：解决「**读取时要打开的片太多**」——把已封口的一批片收拢成一片。总字节基本不变（甚至略增），但少掉大量小文件读 + 解析。它**不改目录结构**。
- 所以两者互不替代：目录压力看「单片数」，读取压力看「打开片数」。`copies` 实测 6 目标 / 14 片 / 536 KB，两个维度都不急——年桶足够，合并也暂不需要；等单年过 300 片该分片，等单个 key 累计过 100 片该合并。

合并的安全前提：

1. **封口单位是整月桶**，一个合并片代表「`<年>/<月>/` 这一桶的最终状态」，不做跨月区间合并。这样标签类不必再操心「合并片落在原排序区间哪里」。
2. **只搬不改**：`copies` 的 `id`、`publishedAt`、`status`，标签的 `events` 原文与顺序，全部原样保留；`runId` 写 `merged`。
3. **合并片用新文件名**，不复用旧名——zen-fs 靠 `.mtime` 侧车判定「删除后重建」，同名重建会被当成没变。
4. **合并默认不删旧片**，读取侧自己跳过被 sealed 的桶（§5.2）。

落地状态：**已实现**（2026-12-13）。`listShards` 改成「年 + 年/月」两级枚举并按片名排序，历史平铺片与月片自然交错，读侧不会静默漏读。

### 5.2 合并 = 整月封口（sealed），默认不删文件

合并片不表达「覆盖哪些片」，只表达「这个月已经收口了」：

```json
{ "v": 1, "merged": true, "period": "2026-10", "at": 1700000000000,
  "sealed": ["tags-20261005-080000-aaaaaa.json", "..."],
  "records": [ ... ] }
```

标签类同构，`records` 换成 `events`。除这几个字段外，结构与普通片完全一致，所以**老读取方把合并片当普通片重放也是对的**——只是多读一遍，结果不变（`copies` 按 `id` 去重，标签事件重放幂等）。兼容风险是「变慢」，不是「算错」。

`sealed` 是**声明清单**：封口时把自己收编了哪些片逐名写进去。这是判定「封口之后又冒出普通片」的唯一可靠依据——片名里的时间不能用来比较，因为有端可能离线很久才补写一条更早的片名。

**封口边界**：只封 `YYYY-MM <= 当前月 - 2` 的整月桶。判定用**片名里的月份**，不用墙钟——两台机器时钟差会算出不同边界，各封一遍；按月份算是确定性的。

**读取算法**（桶级二选一）：

1. 枚举 `(年, 月)` 桶；
2. 桶里有 `merged` 片 → 只读它；
3. 没有 → 读桶内全部普通片；
4. 最近两个月的桶照常全读——一个月最多几十片，本来不痛。

不需要区间包含判断、不需要逻辑位置排序、不需要校验「区间连续无空洞」。

**幂等与兜底**：一个 period 只保留一个 sealed 片，已存在就跳过；若该桶里出现不在 `sealed` 清单里的普通片（说明有端离线很久才写旧数据），读取侧对该桶**降级全读**（并丢弃封口片，避免事件重复重放）、把这条记进 `anomalies`（`reason: 'late-shard'`），需要用 `force` 重封。宁可多读，不静默丢事件。

`force` 重封的语义：**以旧封口片内容为底**，只收编「不在它 `sealed` 清单里」的普通片，新封口片的 `sealed` 是两次清单的并集。这样即使旧普通片已被 `reclaim` 删掉，内容也不会丢；旧普通片还在时也不会重复计入。

**两个动作分离**：

| 动作 | 做什么 | 删文件 |
|---|---|---|
| `seal` | 写一个 merged 片，读侧从此跳过该桶 | 否 |
| `reclaim` | 删除该桶内已被覆盖的普通片 | 是，走 `unlink` + 墓碑 |

默认只做 `seal`；`reclaim` 是独立的、可选的后续动作，只在确认所有端都升级并同步完成后再执行。要降低目录条目数只有 `reclaim` 一条路，`seal` 省的是「打开与解析的片数」。

**历史平铺片也能封**：`sealPeriod` 按片名里的月份归桶，`<年>/` 下的平铺片同样会被收进该月。封口片落在哪里由被封片的实际位置决定——桶里只要有一片在 `<年>/<月>/`，封口片就写 `<年>/<月>/`；全是历史平铺片则写 `<年>/`。两条路径读侧都能读到，因为排序只认片名。

代码落点（已实现，2026-12-13）：
- `web/tags-sharded.js`：`listShards`（年 + 年/月 两级枚举）、`shardPeriod`（片属于哪月，优先取片内 `period`，再退片名、再退路径）、`planShards`（返回 `kept` / `skipped` / `sealedPeriods` / `anomalies`）、`isSealablePeriod`、`sealPeriod`（只写不删）。
- 读取侧四个函数 `readVolumeTagState` / `readUfsTagState` / `readFileTagState` / `readNetDriveTagState` 全部走 `planShards`；`readCopyRecords`（`copy-store.js`）也接了 `planShards`，副本批片将来封口时自动跳过旧片。`readCopyShardInventory` / `planSupersededShards` 仍直读 `listShards`，因为它们是「看物理片」的审计动作。
- 写入侧：`setFileTags`、`setUfsNodesTags` 传 `monthly: true`；`setVolumeTags`、`setNetDriveTag(s)`、`appendCopyRecords` 保持年层。
- 测试：`tests/shard-buckets.test.mjs`。

## 6. 历史不动，新增按新口径（2026-12-13 决定）

**已存在的片一律不迁移。** 迁移要「写新片 + 删旧片」，等于在同步组里做一次跨端一致的重写，而收益只是省下几百个文件条目——不值。分片新规本来就只约束「以后怎么写」。

写侧，新产生的内容：

- 标签类（`file-tags`、`ufs-tags`）新片进 `<身份>/<年>/<MM>/`；
- `copies`、`ufs-public-state`、`ufs` 保持 `<年>/`（批次本身已是时间桶，§5 补充）；
- `struct` 保持扁平按 epoch；
- 覆盖式那批（§4）不写进数据组，与分片无关。

读侧必须同时兼容三种形态：

1. `<身份>/<年>/*.json` —— 老平铺片；
2. `<身份>/<年>/<MM>/*.json` —— 新月份片；
3. `<身份>/<key>.json` —— 更老的整表单文件（`file-tags` 遗留）。

排序**不变**：仍按片名升序（片名里带完整 `YYYYMMDD-HHMMSS`），所以同一年的平铺片与月目录片能自然交错；**不要改成按路径排序**，否则 `2026/tags-a.json` 会排在 `2026/12/tags-b.json` 之后，语义就错了。`listShards` 已支持「年目录里遇到两位月份子目录也进去枚举」——不加这一层，新片写进去读不到，表现为标签静默丢失，比报错更糟。

显式接受的代价：

- 老片的目录压力不会因新规变小：`ufs-tags` 现有 66 片仍在 `<年>/` 下，只有新写入才进月层。
- 同一年里会长期存在「前半年平铺、后半年分月」的混合形态，正确性完全依赖片名排序。
- **跨端风险是这条决定的主要成本**：onenav 等读取方必须先支持两级枚举，否则它读不到新片，会把已有标签当成「没有」，并在写回时产生相反结论。发布顺序只能是「先让所有读方升级，再让写方切到月层」。

其余操作纪律不变：删除一律 `unlink`，墓碑交给同步层；不手工删 `.mtime` / `.meta`。

## 7. 未决

- `selection.json` 是否需要跨设备共享（决定它进本地还是按月分片）。
- `drive-registry.json` 归「配置组」还是「数据组」（它与 `net-drive-tags` 的 `public_target` 强耦合，迁移要一起动）。
- `ufs-public-state` 是否只作为本机审计保留（远端目标本身才是发布结果的真值）。
# 网盘信息缓存（Drive Cache）数据格式

本文档定义 zip-browser 的「网盘信息缓存」——用户手工登记的网盘元信息，以及从 dir-struct-gen v2 清单导入的磁盘卷——在本机磁盘与 zen-fs-config 配置仓中的存储格式。

> 定位：这里**只存信息**（类型 / 容量 / 剩余空间 / 月度上下行配额与剩余流量），不缓存任何网盘文件内容。真正的缓存内容放在条目目录下的 `data/`，由其他机制填充。它会把一份登记副本自动写入 zen-fs-config **配置键**；此外还能从配置同步组**数据组**根的 `drive-cache.json` 只读导入清单（两条路径互不相同，见第 4 节）。

---

## 1. 存储位置

### 本机磁盘（权威来源）

```
<codes>/cached/<backend>-<序号>/
  ├── info.json        条目元信息
  └── data/            真正的缓存内容目录（前端点进网盘看到的就是它）
```

`<codes>` 根目录的解析规则：

| 平台 | 规则 |
|------|------|
| Windows | 优先 `D:\codes`（**仅当它已存在**），否则 `C:\codes`；`codes` 不存在就创建 |
| 其他 | `$HOME/codes` |

- 缓存根目录固定为 `<codes>/cached/`。
- `data/` 在登记时即创建（兼容旧登记：进入时不存在也会补建）。
- 前端磁盘列表里网络存储卡片的 `path` 指向 `<codes>/cached/<dir>/data`，因此不会暴露 `info.json`。

### 目录命名

`<backend>-<序号>`，序号按**每个 backend 独立**从 1 开始分配：扫描现有 `<backend>-N` 目录取最大 N + 1。

- `backend` 有两种来源：OpenList 后端白名单中的名字（如 `WebDav`、`Aliyun`、`Local`），或清单卷经安全化后的 `volumeId`。
- 合法目录名正则：`^([A-Za-z0-9._-]+)-(\d+)$`，且 backend 部分须为白名单后端或满足安全 `volumeId` 规则。
- 安全 `volumeId` 正则：`^[A-Za-z0-9][A-Za-z0-9._-]{0,119}$`（含 UUID 与回退的盘符身份）。
- 目录名是条目的稳定身份：编辑时**目录名与序号不变**，删除只接受合法且位于缓存根直接子级的目录名（防路径穿越）。

---

## 2. `info.json` 结构

```json
{
  "v": 1,
  "backend": "WebDav",
  "label": "公司 NAS",
  "total": "2 TB",
  "free": "830 GB",
  "upQuota": "1 TB",
  "downQuota": "1 TB",
  "upRemaining": "620 GB",
  "downRemaining": "900 GB",
  "volumeId": null,
  "drive": null,
  "sourceHost": null,
  "fileCount": null,
  "totalSize": null,
  "hasChildren": null,
  "updatedAt": 1763760000000
}
```

### 字段说明

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `v` | number | 是 | schema 版本，固定 `1` |
| `backend` | string | 是 | OpenList 后端名，或安全化后的清单卷 `volumeId`；**与目录名前缀一致**，编辑时强制沿用 |
| `label` | string \| null | 否 | 显示名称，最长 200 字符 |
| `total` / `free` | string \| null | 否 | 总容量 / 剩余空间，人类可读文本（如 `"2 TB"`），非结构化数字 |
| `upQuota` / `downQuota` | string \| null | 否 | 月度上行 / 下行配额 |
| `upRemaining` / `downRemaining` | string \| null | 否 | 剩余上行 / 下行流量 |
| `volumeId` | string \| null | 否 | 清单导入的卷身份原值（UUID）；手工登记为 `null` |
| `drive` | string \| null | 否 | 卷的盘符（如 `C:`），仅清单导入附带 |
| `sourceHost` | string \| null | 否 | 清单来源主机名，仅清单导入附带 |
| `fileCount` / `totalSize` / `hasChildren` | string \| null | 否 | 清单里的文件数 / 体积 / 是否含子目录，仅清单导入附带；以字符串透传 |
| `updatedAt` | number | 是 | 毫秒级 Unix epoch；清单导入时沿用清单时间戳便于对账 |

- 选填的文本字段统一规则：`null` / 空串 → 存 `null`；非空转字符串并截断到 200 字符。
- 写入为**原子写**：临时文件 + `rename`，失败回退直接写，避免读到半截 JSON。
- 缺少或损坏的 `info.json` 仍作为占位条目返回（前端可提示重建），不静默丢弃目录。

> `fileCount` / `totalSize` 在这里以字符串承载是为了与 ZenFS 配置副本的字段口径一致；其数值语义见 [dir-struct-manifest-format.md](./dir-struct-manifest-format.md) 的「目录体积字段」。

---

## 3. 后端白名单

`backend` 的合法值来自 **OpenList 已支持驱动的单一事实源**：从本机 OpenList `drivers/*/meta.go` 提取的 89 个后端名，由 zip-browser 的 `web/drive-backends.js` 维护，前后端共用（避免两处各写一份）。白名单之外，仅接受安全 `volumeId`（见第 1 节）。

手工登记的表单只从这个白名单里选；`volumeId` 形式的 backend 由「导入清单卷」流程自动产生，不出现在手工表单里。

---

## 4. 从 zen-fs-config 同步的副本

本机磁盘是权威来源；同步副本写入 zen-fs-config 配置仓：

| 项 | 值 |
|----|----|
| appId | `dir-struct-gen`（与清单导出共用一次 connect） |
| 配置键 | `/drive-cache`（实际路径 `/dir-struct-gen/drive-cache.json`） |
| repo 来源 | 全应用只 connect 一次（`sync-group-configurator`），repo 经 `web/config-repo.js` 公告板发布；网盘信息 / 标注 / 清单选择集三个 store 共享它 |
| 本地镜像键 | `zip-browser:drive-cache:v1`（localStorage，仅 vendor 组件未加载或 connect 尚未完成时的兜底） |

> 未配置远端后端时，zen-fs-config 的 connect 仍会给出**纯本地 IndexedDB repo**（appId=`dir-struct-gen`），因此 store 无需自建 `createConfigRepo('zip-browser')` 孤岛；是否跨设备同步只取决于该 repo 是否挂了 replica。store 的 `init()` 早于 `connected` 事件，repo 通过 `onConfigRepo` 延迟注入并重新按 `updatedAt` 合并。

结构：

```json
{
  "v": 1,
  "updatedAt": 1763760000000,
  "entries": [
    {
      "dir": "WebDav-1",
      "seq": 1,
      "backend": "WebDav",
      "label": "公司 NAS",
      "total": "2 TB",
      "free": "830 GB",
      "upQuota": "1 TB",
      "downQuota": "1 TB",
      "upRemaining": "620 GB",
      "downRemaining": "900 GB",
      "volumeId": null,
      "drive": null,
      "sourceHost": null,
      "fileCount": null,
      "totalSize": null,
      "hasChildren": null,
      "updatedAt": 1763760000000,
      "hasInfo": true
    }
  ]
}
```

- `entries[]` 比 `info.json` 多三个字段：`dir`（目录名）、`seq`（序号）、`hasInfo`（`info.json` 是否完好）。
- 数据流：登记 / 编辑 / 删除 → 服务端写本机磁盘 → 前端拿到最新条目列表 → 写 zen-fs-config + localStorage。
- 初始化时以 `updatedAt` 较新的一侧作为初值：远端同步下来的登记优先于本地镜像。
- 与 [disk-data-overview.md](./disk-data-overview.md) 的关系：本配置键按「配置键 + 列表」索引，不走 volumeId；每条 entry 带 `volumeId` 字段，供按卷对账。
- 同步是**best-effort**：connect 尚未完成或 `setConfig` 抛错时静默降级到 localStorage 镜像，不保证一定写入配置仓；每次列表刷新都会以 `Date.now()` 重写 `updatedAt` 并写一次配置副本。
- 三个 store（网盘信息 `/drive-cache`、标注 `/annotations`、清单选择集 `/manifest-selection` 等）共用同一个 repo，配置键彼此独立、互不覆盖；vault（密码）例外，仍在独立的 `zip-browser` 本地库，不进同步组。

### 另一条路径：数据组同步清单（只读）

除上面的配置键外，还有一份**数据组根**下的同步清单：`<dataGroup>/drive-cache.json`，结构与上面完全相同（`{ v, updatedAt, entries[] }`）。

- zip-browser 对它**只读不写**：通过 `getDataGroupFs()` 从已同步到本机的 dataGroup 里读，用户点「从同步清单导入」后把本机尚未落地的条目交给 `/api/drive-cache/import`。
- 写入该文件的不是 zip-browser（由用户或其他工具维护），因此本机登记自动同步**不会**生成或更新这份清单。
- 与 [device-identity-registry.md](./device-identity-registry.md) 不冲突：注册表在独立 appId / 独立键 `/device-registry/identities`，结构为 `{ v, updatedAt, devices[] }`；本配置里的 `volumeId`、`label`、`dir`、`backend`、`sourceHost` 可作为注册表的 alias 来源（kind 分别为 `volumeId`、`cacheLabel`、`cacheDir`、`backendName`、`hostname`）。

> 远端同步副本落地到本机时（`importEntries`）：按条目自带 `dir` 原样建目录，**不重算序号**（否则本机 `Local-1` 会被改写成别的号，与远端漂移）；已有完好 `info.json` 的条目跳过且不覆盖本机编辑。

---

## 5. 清单卷 → 缓存条目

「导入清单卷」从 zen-fs-config 同步组里的 dir-struct-gen v2 清单读取磁盘/卷信息，用户勾选后创建缓存条目：

- 数据源：复用已连接同步组的 fs，读取 `<base>/struct/` 下全部 `.json`。
- 解析：含 `mounts` 数组 → 主机索引；含 `volumeId` + `children` → 卷分片；同一 `volumeId` 的多份分片合并统计（`fileCount` / `totalSize` 取各分片最大值，来源主机取并集）。
- 创建：`backend = sanitizeKey(volumeId)`，序号从 1 起分配，目录名 `<volumeId>-<n>`；`label` 默认为 `<盘符> <volumeId>`，`total` 取 `totalSize` 的可读形式。
- 已经创建过的卷（按 `volumeId` 或 `backend` 匹配）会被标记，不重复创建。

清单格式详见 [dir-struct-manifest-format.md](./dir-struct-manifest-format.md) 的 v2 章节。

---

## 数据来源

- zip-browser `server/drive-cache.js`（落盘、目录规则、字段清洗、清单导入落地）
- zip-browser `web/config-repo.js`（共享 repo 公告板：一次 connect 的结果分发给三个 store）
- zip-browser `web/drive-cache-store.js`（ZenFS 配置副本 + localStorage 镜像，repo 延迟注入）
- zip-browser `web/drive-cache.js`（增删改导入后的写入时序、dataGroup 清单只读导入）
- zip-browser `web/manifest-sync.js`（唯一的 configurator / connect，发布 repo）
- zip-browser `web/drive-backends.js`（OpenList 后端白名单，单一事实源）
- zip-browser `web/manifest-volume-import.js`（清单卷解析与创建）

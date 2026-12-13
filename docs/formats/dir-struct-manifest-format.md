# 目录结构清单（Directory-Structure Manifest）数据格式

本文档定义了由 [FluentOS-On-Web](https://github.com/weijia/FluentOS-On-Web) 项目中的 **`dir-struct-gen`（目录结构清单生成器）** 生成的「本地目录结构清单」JSON 格式，以及它被 FluentOS 文件管理器读取侧消费的方式。

> 定位：该清单是 RemoteStorage 方案中的「**形态 B**（目录结构清单）」——只描述本地真实目录树（**仅文件夹，不含文件内容**），无需在 RemoteStorage 中真正建立所有文件夹。对应设计文档：`FluentOS-On-Web/remotestorage-fs-plan.md`。

## 用途

把一台电脑上「勾选过的真实目录树」序列化为一份轻量 JSON，便于：

- 在 FluentOS 文件管理器里以**只读**方式挂载、浏览这台电脑的目录结构（无需暴露真实文件内容）；
- 作为元数据被**任何程序**读取（格式是纯 JSON，按 `root.children` 递归即可还原整棵目录树）；
- 多台电脑各自生成、互不混淆（靠 `source` / `root.name` = 主机名命名空间隔离）。

## 存储与传输

格式本身是**独立的纯 JSON**，可存储在任何地方。默认通过 RemoteStorage 协议传输：

| 项目 | 说明 |
|------|------|
| **存储后端** | 通过 zen-fs 的 **app-data 数据组**配置：`<sync-group-configurator>`（来自 zen-fs-config-ui）自动建立 RemoteStorage 后端，`basePath` 固定为 `app_data/folders/`，无需用户手填 RemoteStorage 地址 / Token。底层传输协议仍是 RemoteStorage |
| **默认存储基目录** | `app_data/folders/`（app-data 数据组 RemoteStorage 后端的 `basePath`） |
| **清单目录** | `<基>/struct/`：主机索引与卷分片（v2 拆分存储，见下文「v2」）均存放于此 |
| **深挖标记目录** | `<基>/folder-deepen/`：深挖标记文件存放于此 |
| **用户标签目录** | `<基>/file-tags/`：目录/磁盘自定义标签文件存放于此 |
| **默认文件名** | 主机索引 = 本机主机名（`os.hostname()`），如 `LAPTOP-91PR81Q2`；卷分片 = `<volumeId>.<createdTime>.json`（见 v2） |
| **完整上传目标** | `<服务器地址>/app_data/folders/struct/<主机名>.json`（主机索引） |
| **鉴权** | `Bearer` Token（与 RemoteStorage 连接 / app-data 数据组共用） |

> **文件名约定（重要）**：v2 下清单文件名分两类——主机索引为「`<主机名>.json`」（**带后缀**，如 `LAPTOP-91PR81Q2.json`），卷分片为 `<volumeId>.<createdTime>.json`。读取侧在 `struct/` 目录里按**形态**区分两类文件（含 `mounts` 数组 → 主机索引；含 `volumeId` + `children` → 卷分片），并不依赖具体命名；旧版单文件卷（`<volumeKey>.json`）与 v1 整树（含 `root`）同样被识别。若改用「单清单文件」模式，请在读取侧「清单文件」字段填与上传名严格一致的路径（如 `struct/LAPTOP-91PR81Q2.json`）。
>
> 生成器也支持**下载 / 复制**清单到本地任意位置（不依赖 RemoteStorage），此时建议同样保存为 `.json` 以便通用程序解析。

## 清单 JSON 结构

```json
{
  "version": 1,
  "generatedAt": "2026-10-24T12:00:00.000Z",
  "generator": "fluentos-dir-struct-gen",
  "source": "LAPTOP-91PR81Q2",
  "root": {
    "name": "LAPTOP-91PR81Q2",
    "type": "folder",
    "children": [
      {
        "name": "C:",
        "type": "folder",
        "updatedAt": 1793351520000,
        "children": [
          {
            "name": "Projects",
            "type": "folder",
            "tags": ["git", "node"],
            "updatedAt": 1793351520000,
            "children": []
          }
        ]
      }
    ]
  }
}
```

### 顶层字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `version` | `number` | 是 | 清单 schema 版本，当前固定为 `1` |
| `generatedAt` | `string` | 是 | 生成时间，ISO 8601（`YYYY-MM-DDTHH:mm:ss.sssZ`） |
| `generator` | `string` | 是 | 生成器标识，固定为 `"fluentos-dir-struct-gen"` |
| `source` | `string` | 是 | **计算机 ID**（主机名），用于命名空间隔离多台机器 |
| `root` | `object` | 是 | 根目录节点（见下） |

### 节点对象（Folder Node）

整棵树由嵌套的「文件夹节点」组成。每个文件夹节点：

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `name` | `string` | 是 | 文件夹名称（盘符如 `C:`，或目录名） |
| `type` | `string` | 是 | 固定为 `"folder"` |
| `children` | `array` | 否 | 子文件夹节点数组；叶子文件夹为空数组 `[]` 或省略 |
| `tags` | `array<string>` | 否 | 标签数组（自动探测 + 手动标签合并去重）；无标签时省略该字段 |
| `volumeId` | `string` | 否 | 仅在驱动层节点出现：该物理盘的稳定身份（`<盘根>/.dir-struct-id` 内容），供跨主机识别与合并 |
| `leaf` | `boolean` | 否 | 仅磁盘上确实无子目录时为 `true`（读取侧据此省略展开按钮） |
| `updatedAt` | `number` | 否 | 该节点**最后一次被扫描确认存在**的时间，毫秒级 Unix epoch（UTC），如 `1793351520000`；由生成器写入，用于多份清单合并时「按时间取新」（见下文 v2 合并规则） |
| `mtime` | `number` | 否 | 该文件/目录**自身的最后修改时间**（filesystem `mtime`），毫秒级 Unix epoch（UTC），如 `1793351520000`。与 `updatedAt`（扫描确认时间）语义不同：它是磁盘上该条目本身的修改时刻，不随扫描次数变化。每个写进清单的节点（目录与文件叶子）都带，且**不依赖「汇总文件数与大小」开关**——只要该节点进清单即写入；后端取不到（`fs.stat` 失败/权限不足）时不写该字段（不写假值） |
| `fileCount` | `number` | 否 | 该目录**整棵物理子树**里的文件总数；见下文「目录体积字段」 |
| `totalSize` | `number` | 否 | 该目录**整棵物理子树**里所有文件的**逻辑大小**之和（字节）；见下文「目录体积字段」 |
| `totalSizeOnDisk` | `number` | 否 | 同一范围内所有文件的**占用磁盘空间**之和（字节）；取不到占用的文件按其逻辑大小替代后累加；见下文「目录体积字段」 |
| `sizePartial` | `boolean` | 否 | 仅在「数值只是下界」时出现：子树里有读不到（权限/超时）或超出递归深度上限的部分，`fileCount` / `totalSize` / `totalSizeOnDisk` 不是精确值 |

> **仅含文件夹**：清单描述「目录结构」，**不含文件**（文件内容/列表不在范围内）。读取侧会过滤掉 `type:"file"` 的节点，因此即使源数据包含文件节点也不会被展示。
>
> **时间字段说明**：顶层 `generatedAt` 保持 ISO 8601 字符串（历史契约不变）；新增的节点级 `updatedAt` 用**毫秒级 Unix epoch 数字**。读取侧两种都要能解析：数字直接采信，字符串按 ISO 解析（兼容早先写入的 ISO 值）；两者都无法解析时按合并规则的兜底策略处理。文件占位节点（`type:"file"`）在开启「包含文件」时同样可携带 `updatedAt`，并可带两个数值：`size`（该文件的**逻辑大小**）与 `sizeOnDisk`（该文件的**占用磁盘空间**，取不到时按逻辑大小替代）。
>
> **`mtime` 与 `updatedAt` 的区别**：`updatedAt` 是「生成器本次扫描确认该节点存在的时间」（每次重新生成都会刷新）；`mtime` 是「该文件/目录在磁盘上最后一次被修改的真实时间」（与扫描无关，磁盘不改就不变化）。两者都是毫秒级 epoch 数字，但来源与含义不同——合并时**只有 `updatedAt` 参与「按时间取新」判定**，`mtime` 仅作展示/参考，不参与合并取舍。

### 目录体积字段（`fileCount` / `totalSize` / `totalSizeOnDisk` / `sizePartial`）

由生成器的「汇总文件数与大小」开关控制；关闭时这几个字段整体缺省。

- **两个数值、两套口径**：
  - `totalSize` = 子树里所有文件的**逻辑大小**（`stat` 的 `size`）之和；
  - `totalSizeOnDisk` = 子树里所有文件的**占用磁盘空间**（实际分配的字节）之和。
  两者通常不等：簇对齐（小文件会占满一个簇）、NTFS 压缩、稀疏文件、去重、云占位文件都会让「占用」≠「逻辑大小」。
- **占用值的取法 + 缺失替代规则**：POSIX 下由 `stat` 的 `st_blocks` × 512 得到（`st_blocks` 是 512 字节块的数量，与 `blksize` 无关）；
  **某个文件取不到「占用」值时就按它的逻辑大小替代**，保证两个数值始终可用——Windows 下 Node/libuv 不提供 `st_blocks`，
  那里就整体走替代规则（此时 `totalSizeOnDisk` 会等于 `totalSize`）。文件级替代后再按子树累加成目录的 `totalSizeOnDisk`。
- **范围是该目录的整棵物理子树**：两个数值分别等于该目录下**所有层级的文件**的对应值之和，**与某个子目录/文件是否被单独勾选、是否单独出现在清单里无关**。
  - 于是 **父目录的数值常常大于它在清单里的可见子项之和**——没被单独显示的目录与文件同样计入，这是口径如此，不是缺陷。
  - 读取侧**不能**用「可见子项之和」去反推或覆盖父目录的数值；需要「清单内体积」时请按 `children` 自行递归求和。
- **哪些目录带**：清单里出现的目录，只要它是「扫描根」（`checked` 节点，其所在盘的整棵子树已被 `/api/summary` 一次性递归取回）就会被写入体积。**半选目录**（`indeterminate`，自身未被勾选、但有已勾选后代）虽然在清单里作为通往选中子树的「容器」出现，但**不是扫描根、不会被取大小**，因此它们**不写** `fileCount` / `totalSize` / `totalSizeOnDisk`——这是为了避免「选一个深层目录就把整块盘扫一遍」。被 `checked` 的目录及其被抓取（`含子目录`）的所有后代都带体积（扫描根的体积是整棵物理子树，已一次性返回，所以每个后代节点也各自带整棵子树值）。
- **精确性承诺**：**绝不把「读不到」记成 0**。子树里若有读不到的部分（权限不足、目录读取超时）或超出递归深度上限，数值写成已统计到的部分，并置 `sizePartial: true` 表明它只是**下界**；读取侧应据此显示为「≥」或至少不把它当精确值。
- **多分片合并时的口径**：合并后每个数值**分别**取「各来源已有的整棵子树值」与「合并后可见子项之和」中的**较大者**——既不把多台机器对同一份内容的统计相加造成虚高，也不会出现「父目录小于可见子项之和」的自相矛盾；合并前会先把缺失的占用值按上面的替代规则补齐（因此早先没有占用字段的清单，合并后也会带上占用值），任一侧或子项是下界时结果同样带 `sizePartial: true`。见下文「分片合并规则」。

### 完整示例（含标签）

```json
{
  "version": 1,
  "generatedAt": "2026-10-24T12:00:00.000Z",
  "generator": "fluentos-dir-struct-gen",
  "source": "LAPTOP-91PR81Q2",
  "root": {
    "name": "LAPTOP-91PR81Q2",
    "type": "folder",
    "children": [
      {
        "name": "C:",
        "type": "folder",
        "children": [
          {
            "name": "Projects",
            "type": "folder",
            "tags": ["git", "node"],
            "children": [
              {
                "name": "FluentOS-On-Web",
                "type": "folder",
                "tags": ["git", "node"],
                "children": []
              }
            ]
          },
          {
            "name": "Tools",
            "type": "folder",
            "tags": ["rust", "docker"],
            "children": []
          }
        ]
      },
      {
        "name": "D:",
        "type": "folder",
        "children": []
      }
    ]
  }
}
```

> 为便于阅读，上面两个示例里的节点级 `updatedAt` 只在前面的示例中示范，未逐个列出；实际生成器会为**每个** folder / file 占位节点写入该字段（毫秒级 Unix epoch）。

## 目录标签（Tags）自动探测规则

生成器的本地 Node 服务（`serve.js` 的 `TAG_RULES`）按目录内是否含有特定文件/目录自动打标签，用户也可对任意目录手动加/删标签。当前自动规则如下（命中即打对应标签）：

| 命中特征（目录内存在） | 标签 |
|------------------------|------|
| `.git` / `.gitignore` / `.gitmodules` | `git` |
| `node_modules` | `node_modules` |
| `package.json` | `node` |
| `package-lock.json` | `npm` |
| `yarn.lock` | `yarn` |
| `pnpm-lock.yaml` / `pnpm-workspace.yaml` | `pnpm` |
| `Cargo.toml` / `Cargo.lock` | `rust` |
| `requirements.txt` / `pyproject.toml` / `setup.py` | `python` |
| `.venv` / `venv` | `venv` |
| `.svn` | `svn` |
| `.hg` | `hg` |
| `.idea` | `idea` |
| `.vscode` | `vscode` |
| `Dockerfile` / `docker-compose.yml` / `docker-compose.yaml` | `docker` |
| `go.mod` / `go.sum` | `go` |
| `Gemfile` / `Gemfile.lock` | `ruby` |
| `pom.xml` | `maven` |
| `build.gradle` / `build.gradle.kts` | `gradle` |
| `Makefile` | `make` |
| `CMakeLists.txt` | `cmake` |

> 自动标签与手动标签合并后去重写入 `tags`；一个目录可同时有多个标签（如同时含 `package.json` 与 `.git` ⇒ `["git","node"]`）。

## 被读取侧消费（FluentOS 文件管理器）

FluentOS 文件管理器（[`js/apps/files.js`](https://github.com/weijia/FluentOS-On-Web) + [`js/core/remotestorage-client.js`](https://github.com/weijia/FluentOS-On-Web)）的「远程存储」挂载流程：

1. 在「设置 → 远程存储」配置连接（`href` / `token` / `basePath` / `manifestFile` / `enabled`）。
2. 文件管理器根目录出现「远程存储」节点 → 展开连接 → 出现「目录清单」容器：
   - 若 `manifestFile` 留空：自动 `GET` 列出 `basePath` 下所有 `.json`（每个 json 生成一个清单节点）；
   - 若 `manifestFile` 指定：只 `GET` 该单个文件。
3. 清单被 `fetchManifest` 读取后**校验 `root.type === "folder"`**，通过则把整棵 `root.children` 渲染为只读目录树。
4. 远程节点全部**只读**：右键仅提供「打开 / 刷新 / 属性」，禁止新建 / 重命名 / 拖入。

> **onenav 文件浏览器（已实现 v2 读取）**：通过 `getFoldersBase()`（设置项，默认 `app_data/folders`，须与 dir-struct-gen 数据组后端 `basePath` 一致）定位基目录，自动读取 `<基>/struct/` 全部清单、按「分片合并规则」合成目录树；深挖标记从 `<基>/folder-deepen/` 读取，用户标签从 `<基>/file-tags/` 读取。该路径对接本文档 v2 的全部语义（主机索引、`volumeId` 去重、并集合并、`mtime` 不参与取舍等），见 `src/components/apps/filebrowser/` 的 `fetch.ts` / `merge.ts` / `types.ts` / `normalize.ts`。用户标签支持「点击芯片按标签筛选整棵树」。

## 其他程序如何加载

清单是**标准 JSON**，任何语言/框架均可消费：

- **走 RemoteStorage**：用 `GET <RS根>/app_data/folders/<文件名>`（带 `Authorization: Bearer <token>`）取回 JSON，递归遍历 `root.children` 即可还原目录树（按 `type==="folder"` 判定层级、按 `tags` 取标签）。
- **走本地文件**：直接读取保存好的 `.json` 文件，同样递归 `root.children`。
- 多台机器：每个清单 `source` 不同，可分别加载后按 `source` 分组，避免混淆。

## 数据来源

- **生成器**：`FluentOS-On-Web/dir-struct-gen/`（本地 Web App，`serve.js` 提供磁盘浏览与上传 API，`app.js` 负责勾选与生成 manifest）
- **读取侧**：`FluentOS-On-Web/js/apps/files.js`、`FluentOS-On-Web/js/core/remotestorage-client.js`；以及 onenav 文件浏览器 `src/components/apps/filebrowser/`
- **设计文档**：`FluentOS-On-Web/remotestorage-fs-plan.md`

## v2：卷级拆分、多分片合并与深挖标记

> 适用：当同一块物理盘可能被多台主机挂载（或同一块盘想按来源/用途分成多份清单）时启用。v1 单文件整树格式仍被读取侧兼容（见下方「读取侧拼装」）。

### 磁盘稳定身份 `.dir-struct-id`
- 生成器的 `serve.js` 在列盘时读取标记文件作为卷身份；**没有标记时不自动补写**，补写条件见下方「什么时候写：三查 + 显式确认」。
- 首次写入后，所有系统读到的都是同一串字节 → **跨 OS / 跨协议（含云盘）一致**，从根本上避免「同一块盘在不同主机被当成不同盘」导致的重复。
- 该标记文件被 `listDir` 过滤，不会进入目录树 / 清单（过滤按文件名，任何层级都跳过）；只读盘或写入失败时回退为 `null`（此时该盘按 `主机::盘符` 命名，不跨主机去重）。

#### 标记位置：盘根不可写时降级到 `codes` / `archive`
有些卷写不了盘根（只读挂载、根权限不足、根被系统占用、部分云盘协议不支持根级新建文件），此时允许把同一个标记文件放到**已存在的** `codes` 或 `archive` 子目录里。查找顺序固定，**命中第一个即用**：

| 顺序 | 路径 | 说明 |
|------|------|------|
| 1 | `<盘根>/.dir-struct-id` | 首选。正常情况全盘只有这一份 |
| 2 | `<盘根>/codes/.dir-struct-id` | 盘根写不进、且 `codes` 目录已存在时使用 |
| 3 | `<盘根>/archive/.dir-struct-id` | 同上，`archive` 已存在时使用 |

- **只在这些目录已经存在时查/写，不代为创建目录**：不允许为了放标记在用户盘上造 `codes`/`archive`。
- **写入侧**：只有显式动作才写——生成器的设置/生成动作，或 zip-browser 的「身份标记」抽屉。读取路径（`GET /api/hostinfo`、`/api/drives`、file-list 采集）一律只读，绝不顺手补写。写入顺序与查找顺序一致：根能写就写根，写不进去（`EPERM`/`EACCES`/`EROFS`）才降级写 `codes`，再退 `archive`；三个都写不进去就不写，按既有回退走卷序列号。
- **多处同时存在且内容不同时**：以顺序靠前的为准，并把实际命中位置（`marker:root` / `marker:codes` / `marker:archive`）随卷身份一起返回，页面显示「身份来源」。不静默择一，也不自动「修复」另一份——写错值比读错值更难发现。
- 目录名按小写匹配：Windows 不区分大小写，`Codes`/`Archive` 也能命中；POSIX 区分大小写，实际目录若叫 `Codes` 需在候选表里补一条。
- **已知限制**：`codes`/`archive` 是业务目录名，会被用户重命名或删除，标记随之消失，该盘退回卷序列号（或 `主机::盘符`）。需要长期稳定的盘，应把标记搬回盘根；接受降级的盘在 UI 上标注「身份来自子目录标记，删除该目录会导致跨主机去重失效」。

#### 什么时候写：三查 + 显式确认
「这盘是不是新盘」在记录层面判不出来：一块装满文件但从没被本工具集扫过的盘，和一块刚格式化的空盘，记录里长得一模一样。所以不按「新盘 / 旧盘」分类，改为写入前查三项**代价**，三项全空才允许写，且仍要用户点一下确认。

| # | 查什么 | 查哪里 | 命中意味着什么 | 处理 |
|---|--------|--------|----------------|------|
| 1 | 当前身份下还挂着数据吗 | `file-tags/<serial>/`、`struct/<serial>.<time>.json` 分片、`copies` 里 `vol:<serial>` 的 bundleId、`device-registry` 该卷的映射 | 写入后 `volumeId` 从卷序列号变 UUID，这些 key 全部失配 | 不写 |
| 2 | 有指向这块盘的孤儿 UUID 吗 | `file-tags/`、`struct/`、`copies/` 里出现的 UUID，反查 `hostinfo.volumes` + 设备登记，没有任何卷对应 | 这盘以前有标记、现在读不到（子目录被删、盘根变只读） | 不写；把旧 UUID 提示出来 |
| 3 | 盘上有别的机器的痕迹吗 | `<盘根>/.mtime` 侧车、`.meta/tombstones`、其它 `.dir-struct-*` | 这盘在另一台机器上处理过，那边的 UUID 可能还存在 | 不写 |

- 三项全空 → 允许写，但写入入口要把这三项结果摆给用户，再点确认。残余不确定性（第 3 条漏检的痕迹）由人兜，不由程序猜。
- 第 2 条命中时若用户手上有旧 UUID，允许**按原值回写**：写回已知旧值，不生成新值，因此不会给同一块盘造出第二个身份。
- 自动补写一律不做——包括读接口、扫描任务、批量采集。写入只发生在生成器与设置页的显式动作里。

#### 怎么让用户选：preflight 契约
三查只负责收集事实，判不判断交给人。zip-browser 把它落成两个接口（`server/volume-marker-api.js`）：

`GET /api/volume-marker/preflight?letter=E[&occupied=1][&deep=0]` 只读，返回

| 字段 | 内容 |
|------|------|
| `letter` / `root` | 盘符与卷根，盘符只接受单字母，不接受任意路径 |
| `current` | `{id, via, path}`：现在用的身份与来源（`marker:root\|marker:codes\|marker:archive\|serial`） |
| `positions` | 可写位置列表，`codes`/`archive` 只在目录已存在时出现 |
| `candidates[]` | 深扫到的标记：`{id, path, depth, where, standard}`；`occupied=1` 时每项多带 `occupied[]`（本机其它盘正在用同一 ID） |
| `blockers[]` | 为什么某处不可写：「盘上不存在 codes / archive 子目录：只能写盘根（不代建目录）」「目录数超上限，深层可能没扫到」 |

页面每行只摆四个事实：**位置**、**归属**（本盘当前身份 / 被某盘占用 / 本机没有别的盘在用）、**名下记录**（标签条数 / 清单分片数 / 副本账条数）、**操作**。按钮三态：

- 本盘当前身份 → 显示「已经在用，无需写入」；
- 本机无人使用 → 「用这个 ID」，点击后仍需一次确认；
- 已被别的盘占用 → 红字标冲突，按钮变「强制使用（会造成身份冲突）」，文案说明具体冲突对象。

另外两颗：**「新建身份标记（写盘根）」**（当前身份名下已有记录时要点两次确认）与**「沿用当前身份」**（永远可用，且是默认动作）。

`POST /api/volume-marker` 是唯一写入口，body `{letter, action: create|restore|delete, value?, confirm: true, note?}`：

- 缺 `confirm:true` 直接 409 `confirm-required`，不允许一次请求就落盘；
- `create` 生成 uuid v4；`restore` 必须带 `value`，按已知旧值回写（不生成新值，所以不会给同一块盘造第二个身份）；
- 写入前重算占用：`value` 已被本机另一块盘解析到时 409 `identity-conflict`，不做「先写再说」；
- 每次写入/删除都追加一行 `LOCALAPPDATA/zip-browser/volume-marker-log.jsonl`：`{at, host, letter, root, action, value, before, path, via, ok, attempts, note}`——写错能追，能撤（`action:'delete'`）。

**写完必须读回校验。** rclone / FUSE 这类网络盘上，`write` 常常只是在本地写缓存里成功、立刻返回，真正的上传在后台失败，文件根本没到远端；只看 `write()` 的返回值会把「没写进去」报成成功（实测：`R:` 是 rclone 挂的 WebDAV，盘根写入返回成功，紧接着读到 `ENOENT`）。所以写入后要读回比对内容，不一致就记 `ESILENT` 并降级下一个候选位置；删除同理，`unlink` 成功但文件仍可读到也算失败。读回允许几次重试（约 3 次 × 120ms），避免把「刚写完还没可见」误判成失败。

「名下记录」不进 preflight：它要读数据同步组的 `file-tags/<volumeId>`、`struct/<volumeId>.<epoch>.json`、`copies/*`（`bundleId` 以 `vol:<volumeId>/` 开头的那条），是几百条记录的枚举，会把握手级的本机 stat 拖成秒级。所以抽屉打开后由前端并行补一格（`web/volume-marker-usage.js`），三类各自 try：读不到的那类把原因写进单元格（「读副本账失败：…」），不返回 0 冒充「名下没有记录」。

### 清单拆分成「主机索引 + 卷文件（可分多份）」
`app_data/folders/struct/` 下不再是单一整树文件，而是（清单统一放在基目录的 `struct/` 子目录，与深挖标记所在的 `folder-deepen/` 分开）：

| 文件 | 内容 |
|------|------|
| `<host>.json` | 主机索引（位于 `struct/`）：`{ version:2, source, generatedAt, generator, mounts:[{ volumeId, files }] }` |
| `<volumeId>.<createdTime>.json` | 某块盘的**分片**（位于 `struct/`；每次生成一份，以毫秒时间戳 `createdTime` 命名）：`{ volumeId, name, type:'folder', part:{id,revision,generatedAt}, children:[...], sources:[<hostId>] }`。`createdTime` 取自 `part.generatedAt`，每次上传都不同 → 同一卷在 RS 上**累积多份历史分片、互不覆盖** |
| `<volumeKey>.json`（历史遗留） | 旧版单文件卷（无时间戳的早期生成物，位于 `struct/`）：结构同分片但没有 `part`；读取侧会一并纳入合并，不必手工迁移 |

- `volumeKey` = 安全化后的卷标识：有 `volumeId` 时即 `volumeId`（UUID），取不到时回退 `主机::盘符`。用作分片文件名前缀与同前缀聚合依据；`[^A-Za-z0-9._-]` → `_` 安全化。
- 分片文件名 = `<volumeKey>.<createdTime>.json`：`createdTime` 为**本次生成的毫秒级 epoch**（`part.generatedAt`）。每次生成都带全新时间戳，所以**再上传不会覆盖以前生成的文件**——同一块盘会在 RS 上累积多份历史快照。
- `part.id` = 分片身份，默认本机 ID（主机名，安全化后）；只用于分片内部标识与合并时的 tie-break，**不再出现在文件名**。`part.revision` 为该分片自增版本号（生成器本地维护，每次成功上传 +1），`part.generatedAt` 为毫秒级 epoch 的生成时间（即文件名里的 `createdTime`）。
- 主机索引 `mounts[].volumeId` = 该卷的稳定身份；`mounts[].files` = 该卷**全部分片基名数组**（不含 `.json`），由生成器上传前 `GET` 列出 `base` 目录、把同前缀（`<volumeKey>.`）的分片（含远端已存在的旧分片与本次新生成的分片）全部收进。读取侧据此把同一卷所有分片合并成一棵树，不依赖任何主机名/盘符信息。
- 上传只 `PUT` 自己的分片，**不再「读别人的文件 → 合并 → 写回同一文件」**：多台主机同时上传不会互相覆盖（旧实现在同一文件上读改写，并发即丢更新）。
- 分片文件名**不参与合并判定**——合并只看文件内容里的 `volumeId` 与 `part`，因此重命名分片不会打断合并，也便于按用途/来源自定义分片名。

### 读取侧拼装
读取侧读取 `app_data/folders/struct/` 全部 `.json`（深挖标记不在此目录，见下文 `folder-deepen`），按形态分类：
- 含 `mounts` 数组 → 主机索引：对每个 `mounts` 项取出 `files` 数组里的**全部分片**（向后兼容旧索引时若没有 `files` 则回退到 `file` 单文件基名），按 `volumeId` 归组后按下面的合并规则合成一棵完整树；
- 含 `volumeId` + `children`（且无 `root`/`mounts`） → 分片/卷文件，收入卷映射；也可不依赖主机索引，直接把该目录下所有卷文件按 `volumeId` 分组后合并（这样手工放进目录的文件也能被纳入）；
- 含 `root` → legacy v1 整树清单，原样透传（向后兼容）。

驱动层节点携带 `volumeId`，供深挖标记命名空间与「同盘多主机」识别。

> zip-browser 的读取侧（`web/volume-tree.js` `mergeStructTrees` / `structVolumeIndex`）按本节规则合并后，在「UFS 虚拟网盘 → 结构清单」（`/ufs/struct`）里按卷展示整棵树，与「磁盘管理 → 只读结构」（`/tree/<volumeId>/…`）共用同一份合并结果；`/ufs` 里的归档 bundle 是另一类不可变快照，两者不互相转换，详见 `zip-browser/web/UFS_PUBLIC_PUBLISH.md` §3.0b。

### 分片合并规则（同一卷合成一棵树）
把同一 `volumeId` 的全部分片（含旧版单文件）合并成一棵树时，按以下规则执行，**结果幂等且确定**：

1. `children`：**并集**（递归合并同名子节点）。某台机没扫到不代表目录不存在，绝不因「另一份更新」而删掉别人的目录。
2. 同名节点的属性：按**最后确认时间取较新**——节点 `updatedAt` 优先，缺失则回退所属文件的 `part.generatedAt` / 顶层 `generatedAt`。
3. `tags` / `sources`：**并集去重**（累积信息，不被时间覆盖）。
4. `leaf`：**重算**——合并后有子目录就不再是底部节点（否则读取侧不显示展开按钮，会把深挖出来的层藏住）；两侧都没见过子目录才算底部。
5. 同名类型冲突（`folder` vs `file`）：**folder 优先**，不看时间（`file` 只是占位、不读内容）。
6. 时间缺失、或两侧时间相差不超过 **5 分钟**（多机时钟未必同步）→ 按 `part.id` 字典序取大者兜底，保证同一组输入永远得到同一棵树。
7. `volumeId`：驱动层身份字段，两侧谁有取谁，不会凭空补 `null`。
8. `fileCount` / `totalSize` / `totalSizeOnDisk`：每个数值**分别**取「各来源已有的整棵子树值」与「**合并后可见子项之和**」中的**较大者**——既不把多台机器对同一份内容的统计相加造成虚高，也不会出现「父目录小于可见子项之和」的自相矛盾；合并前先把缺失的占用值按替代规则（用逻辑大小）补齐，因此早先没有占用字段的清单合并后也会带上它；任一侧或任一子项带 `sizePartial` 时，结果同样置 `sizePartial: true`。详见「目录体积字段」。
9. `mtime`：**展示属性，不参与合并取舍**。同名节点合并时直接保留任一侧已有的 `mtime`（通常随「按 `updatedAt` 取新」的那一侧一起保留），无值时另一侧兜底；合并逻辑不得用 `mtime` 覆盖 `updatedAt` 或反过来。

合并结果只用于读取/展示；不再写回成「一份合并文件」，需要归档时由调用方另行处理（写回时不要保留多分片归并出来的 `part`）。

### 节点级时间戳 `updatedAt`（毫秒级 Unix epoch）
- 生成器为每个节点（folder 与 file 占位）写入 `updatedAt`，语义是「该目录/文件最后一次被扫描确认存在的时间」。
- 类型为 `number`（毫秒级 Unix epoch，UTC），如 `1793351520000`；**不要写本地时间**，否则跨时区比较会出错。
- 兼容：早先写入的 ISO 字符串（如 `"2026-10-24T12:00:00.000Z"`）读取侧也要能解析——数字直接采信，字符串按 ISO 解析；两者都缺失时走合并规则第 6 条兜底。
- `epoch` 只统一了时间表示，**并不能让各机时钟变准**，所以仍需 5 分钟容差 + `part.id` 兜底来保证确定性。

> **现状提示**：FluentOS 文件管理器读取侧（`js/apps/files.js` + `js/core/remotestorage-client.js`）目前只实现了「实时目录」与「单个清单文件（校验 `root.type === "folder"`）」两条路径，**尚未实现 v2 的主机索引与分片合并**。v2 的 `mounts` / `files` / 合并语义以本文档为准，读取侧接入时按本节规则实现。

### 深挖标记 `folder-deepen`
- 浏览器里给某目录打「继续解析下一层」标记 → 写入 `app_data/folders/folder-deepen/<key>.json`：`{ marks:[ "E:/Photos/2024", ... ] }`（位于基目录的 `folder-deepen/` 子目录，与清单的 `struct/` 分开，见「存储与传输」）。
- `key` = 该目录所属驱动层的 `volumeId`（跨主机共享）；回退为 `主机::盘符`。
- `marks` 中的路径为 host-relative（盘符 + `/` 连接的嵌套目录名）。
- 生成器下次「上传」时读取这些标记，对标记目录**按需多读一层真实磁盘**并入卷文件，然后**清空（消耗）**标记文件。标记仅下次生成生效一次。

### 用户标签 `file-tags`
- 浏览器里给用户任意**目录（含磁盘根）**打的自定义标签，写在基目录的 `file-tags/` 下（与清单 `struct/`、深挖标记 `folder-deepen/` 三者并列，见「存储与传输」）。
- **写入形态（2026-12-13 起）**：按「只追加」落事件片——
  `file-tags/<key>/<年>/<月>/tags-<YYYYMMDD-HHMMSS>-<6位hex>.json`，片内容
  `{ "v": 2, "kind": "file-tags", "at": <ms>, "host": "...", "key": "<key>", "events": [{ "op": "set" | "remove", "rel": "C:/Photos/2024", "tags": ["旅行","2024"] }] }`。
  一次变更写一片，不改旧片；删除标签写成 `op:"remove"`，不删旧片。
- **读取形态**：枚举 `file-tags/<key>/` 下所有年（及年下的月）目录 → 按**片名**升序重放事件（片名带完整时间戳，所以「年目录平铺」与「月目录」能自然交错，不要按路径排序）；同时把旧的整表 `file-tags/<key>.json`（`{ tags: { "<rel>": [...] } }`）当**基线**先读，再用事件片覆盖。
- **历史不迁移**：已写入的整表文件与年目录平铺片原样保留，只有新写入进月目录。因此读取侧必须同时兼容「整表 `<key>.json`」「`<key>/<年>/*.json`」「`<key>/<年>/<月>/*.json`」三种形态。
- **合并（可选）**：某月归档后可以写一个封口片 `{ "merged": true, "period": "YYYY-MM", "events": [...] }`，读侧对该月**桶级二选一**（有 merged 就只读它）；默认不删旧片，删除是独立的回收动作。只封「当前月 - 2」及更早的整月。
- `<key>` 与上文 `folder-deepen` **同一命名空间**：驱动层 `volumeId`（跨主机共享），回退为 `主机::盘符`。
- 路径键同样为 host-relative（盘符 + `/` 连接的嵌套目录名，如 `C:/Photos/2024`）；标签为任意字符串数组，去重、去空白、过滤空串。
- 标签**只存于 `file-tags`**，绝不回写 `struct/` 清单——即用户标签与 dir-struct-gen 自动探测的清单标签（`node.tags`）互不污染。
- 读取侧（onenav 文件浏览器）按 `key` 读取并重放该盘的标签片（旧整表作基线），得到 `rel → tags` 表；渲染时按 host-relative 路径命中到具体节点，展示为琥珀色芯片；点击芯片可把目录树**按该标签筛选**。
- **保留标签 `private`（大小写不敏感）**：目录含该标签时，**缺省在文件浏览器中隐藏**（连同子树整体不显示）。在页面任意处依次键入约定 magic code（键盘序列，无需输入框，如 `wwssadadba`）即可**切换**显示/隐藏；在文本输入控件内（搜索框等）的按键不参与序列，避免误触。
- **缺省隐藏是静默的**：未解锁时界面**不显示任何与隐私目录相关的提示、徽标或计数**（否则等于宣告存在被隐藏的目录）。只有解锁、隐私目录确实可见之后，才显示一条状态提示（已显示 N 个及再次键入可隐藏）。这是读取侧行为约定，不影响存储；`private` 仍只是 `file-tags` 里的一个普通标签值。
- 写入通过 RemoteStorage `writeFile`（与 `folder-deepen` 同一套鉴权 / `app_data` 作用域）；清空某路径的全部标签时追加一条 `op:"remove"` 事件，不删旧片、也不重写整表。


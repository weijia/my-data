# My-Data 数据格式规范

本文档是 my-data 仓库数据格式的总索引。

## 目录结构

```
my-data/
├── README.md                          # 项目说明
├── docs/formats/                      # 数据格式文档
│   ├── data-formats.md                # 本文件：格式总索引
│   ├── stock-data.md                  # 股票基础信息 + 关注列表
│   ├── strategy-formats.md            # 策略数据（综合/条件单/网格/高级）
│   ├── strategy-order-create-format.md # 条件单/网格单创建时保存格式
│   ├── trade-record-format.md          # 成交记录格式
│   ├── trend-judgment-format.md       # 趋势判断数据
│   ├── holdings-format.md             # 持仓历史记录
│   ├── config-formats.md              # 应用配置（窗口/WebDAV）
│   ├── config-sync-backend-format.md  # 配置同步组后端配置字符串 + 同步组仓内数据结构
│   ├── webdav-data-formats.md         # WebDAV 同步架构
│   ├── utags-bookmark-format.md       # utags 书签格式索引
│   ├── kids-point-format.md           # kids-point 格式索引
│   ├── my-quant-strategy-format.md    # my-quant 策略格式索引
│   ├── host-disk-data-map.md         # 主机与磁盘数据落点总表（唯一入口：谁存在哪儿、谁覆盖谁）
│   ├── host-disk-info-format.md       # 主机与磁盘信息格式（home_cloud 采集）
│   ├── disk-data-overview.md          # 磁盘/目录/文件数据总览（四套体系 + volumeId 身份映射 + 当前断点）
│   ├── disk-serial-file-format.md     # 按磁盘序列号的文件（ufs-nodes/{serial}.json：SMART + 卷水位，复用方案）
│   ├── mqtt-config-string-format.md   # MQTT 连接配置字符串（mqtthub 风格 key=value&…，跨系统交换格式）
│   ├── dir-struct-manifest-format.md  # 目录结构清单（dir-struct-gen 生成 / FluentOS 文件管理器读取）
│   ├── file-list-format.md            # 文件列表（zip-browser 生成的扁平文件元数据）
│   ├── drive-cache-format.md          # 网盘信息缓存（zip-browser 登记的网盘元信息 + 清单卷）
│   ├── device-identity-registry.md    # 设备身份注册表（跨系统名字归并到规范设备，zen-fs-config 配置键）
│   ├── ufs-nodes-remotestorage-format.md # 节点控制对象（vue-element-admin nodes.vue，含 capabilities/inbox/mqtt）
│   ├── bookkeeping-format.md          # onenav 记账应用格式索引
│   ├── chat-record-format.md         # 聊天记录保存格式（home_cloud download_chat_media）
│   ├── account-profile-cache-format.md # 跨平台账号公开属性缓存（性别/地区）格式
│   └── data-group-inventory.md        # 数据同步组（数据组）全类别盘点、追加/覆盖、分片策略
├── app_data/                          # 应用数据（推荐）
│   └── {项目名}/                      # 每个应用一个子目录
├── stocks/                            # 股票基础数据
├── strategies/                        # 策略数据
├── holdings/                          # 持仓数据
├── config/                            # 全局配置
└── trends/                            # 趋势判断数据
```

## 目录约定

- **`app_data/{项目名}/`**（缺省）：所有应用的数据默认存放在此目录下，按项目名创建子目录。
- **`config/`**：全局共享配置（如 WebDAV 连接配置）。
- **`stocks/`、`strategies/`、`holdings/`、`trends/`**：my-quant 应用的数据目录（历史遗留）。

## 文件格式汇总

| 文件 | 用途 | 格式文档 |
|------|------|----------|
| `stocks/stock_data.json` | 股票基础信息 | [stock-data.md](./stock-data.md) |
| `stocks/watchlist.json` | 关注列表 | [stock-data.md](./stock-data.md#关注列表) |
| `strategies/all_strategies.json` | 综合策略（单文件模式） | [strategy-formats.md](./strategy-formats.md) |
| `strategies/conditional_strategies.json` | 条件单策略 | [strategy-formats.md](./strategy-formats.md#2-条件单策略) |
| `strategies/grid_strategies.json` | 网格策略 | [strategy-formats.md](./strategy-formats.md#3-网格策略) |
| `strategies/advanced_strategies.json` | 高级策略 | [strategy-formats.md](./strategy-formats.md#4-高级策略) |
| `app_data/stocks/orders/{YYYY-MM}.json` | 条件单/网格单创建时保存 | [strategy-order-create-format.md](./strategy-order-create-format.md) |
| `app_data/stocks/trade_records/{YYYY-MM}.json` | 成交记录 | [trade-record-format.md](./trade-record-format.md) |
| `trends/trend_judgment_{name}_{date}.json` | 趋势判断 | [trend-judgment-format.md](./trend-judgment-format.md) |
| `holdings/holdings.default.{timestamp}.json` | 持仓历史 | [holdings-format.md](./holdings-format.md) |
| `config/window_config.json` | 窗口配置 | [config-formats.md](./config-formats.md#1-窗口配置) |
| `config/webdav_config.json` | WebDAV 连接配置 | [config-formats.md](./config-formats.md#2-webdav-连接配置) |
| `ufs-nodes/{uuid}.json`（主机状态）/ `ufs-nodes/{uuid}_disks.json`（cpp-daemon 磁盘明细，启动时 + 每 24h）/ `O:\app_data\disks\*` | 主机与磁盘信息（home_cloud + cpp-daemon 两个生产者） | [host-disk-info-format.md](./host-disk-info-format.md) |
| —（**唯一入口**：所有主机 / 磁盘 / 卷相关存储位置的落点总表） | 谁存在哪儿、谁写、覆盖还是合并、丢了能不能找回来 | [host-disk-data-map.md](./host-disk-data-map.md) |
| —（跨格式总览，非单一文件） | 磁盘/目录/文件四套体系、volumeId 身份映射、当前断点 | [disk-data-overview.md](./disk-data-overview.md) |
| `ufs-nodes/{serial}.json` 追加 `statsV` / `volumes[]`（**提案，未实现**） | 复用按盘 SN 命名的单盘文件承载卷水位：一块盘一个文件，写端只写自己采到的盘 | [disk-serial-file-format.md](./disk-serial-file-format.md) |
| `/device-registry/identities`（zen-fs-config 配置键） | 设备身份注册表：多系统异名归并到规范设备 ID（待实现） | [device-identity-registry.md](./device-identity-registry.md) |
| `app_data/chat-exports/{YYYY-MM}/`（含 `images/`、`videos/`、`chat_{YYYY-MM}.html`；根目录另有 `download_state.json` / `media_index.json` 下载器台账） | 聊天记录离线存档（home_cloud download_chat_media） | [chat-record-format.md](./chat-record-format.md) |
| `app_data/{平台}/account-profiles.json`（外部盘 `O:\app_data\{平台}\account-profiles.json`） | 跨平台账号公开属性缓存（性别/地区） | [account-profile-cache-format.md](./account-profile-cache-format.md) |

## 第三方应用数据格式

| 应用 | 说明 | 格式文档 |
|------|------|----------|
| [utags](https://github.com/weijia/utags) | WebDAV 书签标签管理 | [utags-bookmark-format.md](./utags-bookmark-format.md) |
| [kids-point](https://github.com/weijia/kids-point) | 儿童积分奖励系统 | [kids-point-format.md](./kids-point-format.md) |
| [onenav](https://github.com/weijia/onenav) | 内置记账小应用（流水 + 价格 + 电商订单，统一 type 模型） | [bookkeeping-format.md](./bookkeeping-format.md) |
| my-quant | 策略管理与条件单 | [my-quant-strategy-format.md](./my-quant-strategy-format.md) |
| [FluentOS-On-Web](https://github.com/weijia/FluentOS-On-Web)（dir-struct-gen / 文件管理器） | 本地目录结构清单（RemoteStorage 形态 B manifest，文件夹树 + 标签，只读） | [dir-struct-manifest-format.md](./dir-struct-manifest-format.md) |
| [zip-browser](https://github.com/weijia/zip-browser)（文件列表 / 网盘缓存） | 扁平文件元数据清单 `file-list/`；网盘信息缓存 `cached/` + 配置仓 `/drive-cache` | [file-list-format.md](./file-list-format.md) · [drive-cache-format.md](./drive-cache-format.md) |
| [vue-element-admin](https://github.com/weijia/vue-element-admin)（nodes.vue） | 节点控制对象（`capabilities` / `inbox` / `mqtt`），与遥测共存 `ufs-nodes/` | [ufs-nodes-remotestorage-format.md](./ufs-nodes-remotestorage-format.md) |
| [zen-fs-config-admin](https://github.com/weijia/zen-fs-config-admin)（配置同步组 / 配置仓） | 配置同步组后端配置字符串（`type:id:key=value,…` 一行文本化的 BackendDescriptor）；**同步组仓内数据结构**（`.meta/` / `.config/` 布局、组描述符 / 后端描述符 / 数据组引导描述符 / 墓碑 / 版本 / 冲突 JSON、规范化序列化）；`/device-registry/identities` 设备身份注册表（待实现） | [config-sync-backend-format.md](./config-sync-backend-format.md#8-同步组仓内数据结构) · [device-identity-registry.md](./device-identity-registry.md) |
| [mqtthub](https://github.com/weijia/mqtthub) / [mqtt-crypto-client](https://github.com/weijia/mqtt-crypto-client) | MQTT 连接配置字符串（`key=value&…` 一行文本化，可粘贴/进 URL；密码字段 `password` 对应库内 `secret`，与 CryptoJS AES 互通） | [mqtt-config-string-format.md](./mqtt-config-string-format.md) |

## 数据同步组（zen-fs-config 数据组）

zip-browser / onenav / dir-struct-gen 共用的数据组，其根目录各类别的写入方式（只追加 vs 整表覆盖）、不该上云的类别（凭据 / 本机状态 / 派生物）、以及按年还是按月分片的判据，见 [data-group-inventory.md](./data-group-inventory.md)。分片路径与读取口径的规范来源仍是 zip-browser 仓库内的 `web/UFS_PUBLIC_PUBLISH.md` §0.5。

## WebDAV 同步

所有数据通过 WebDAV 同步，详见 [webdav-data-formats.md](./webdav-data-formats.md)。

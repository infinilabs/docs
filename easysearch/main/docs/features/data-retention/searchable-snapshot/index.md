---
title: "可搜索快照"
date: 0001-01-01
description: "直接查询快照仓库中的数据，支持文件系统与对象存储，无需完整恢复索引。"
summary: "可搜索快照（Searchable Snapshots） #  Easysearch 快照搜索允许系统直接挂载文件系统仓库（fs）或对象存储仓库（如 S3、MinIO、OSS）中的快照索引，让归档数据瞬间具备检索能力——无需将快照恢复为完整索引，即使是 PB 级快照数据也能在数分钟内完成挂载并开放搜索。
 核心优势 #  分钟级上线，零恢复等待 #  传统快照恢复需要将全量数据拷贝到本地磁盘，耗时可能达数小时。快照搜索消除了这一步骤，仅挂载元数据，数据按需从对象存储拉取。
极低的存储成本 #  核心数据保留在低成本的对象存储中，仅在查询时按需调用，大幅节省高性能磁盘（SSD）的占用空间。
统一的搜索体验 #  快照搜索与在线集群共享统一的 API 和查询语法，业务人员无需学习新接口即可调取历史记录。
 前置条件 #  配置 search 角色节点 #  只有角色为 search 的节点才能执行快照搜索。在 easysearch.yml 中配置：
node.name: search-node node.roles: [search] Docker 环境：
- node.roles: [search]  集群中至少需要一个 search 角色节点才能使用可搜索快照功能。
 注册快照仓库 #  手动挂载与 ILM 自动归档共用原有快照搜索的仓库能力。以下分别给出 S3 兼容仓库与文件系统仓库的配置。ILM 自动归档需要创建快照，必须使用可写仓库；只读仓库不能用于自动归档。
S3 兼容仓库 #  以 MinIO（S3 兼容）为例，先在参与快照和挂载的节点上配置命名客户端。以下地址、协议按实际服务修改："
---


# 可搜索快照（Searchable Snapshots）

Easysearch 快照搜索允许系统直接挂载文件系统仓库（`fs`）或对象存储仓库（如 S3、MinIO、OSS）中的快照索引，让归档数据瞬间具备检索能力——无需将快照恢复为完整索引，即使是 PB 级快照数据也能在数分钟内完成挂载并开放搜索。

---

## 核心优势

### 分钟级上线，零恢复等待

传统快照恢复需要将全量数据拷贝到本地磁盘，耗时可能达数小时。快照搜索消除了这一步骤，仅挂载元数据，数据按需从对象存储拉取。

### 极低的存储成本

核心数据保留在低成本的对象存储中，仅在查询时按需调用，大幅节省高性能磁盘（SSD）的占用空间。

### 统一的搜索体验

快照搜索与在线集群共享统一的 API 和查询语法，业务人员无需学习新接口即可调取历史记录。

---

## 前置条件

### 配置 search 角色节点

只有角色为 `search` 的节点才能执行快照搜索。在 `easysearch.yml` 中配置：

```yaml
node.name: search-node
node.roles: [search]
```

Docker 环境：

```yaml
- node.roles: [search]
```

> 集群中至少需要一个 `search` 角色节点才能使用可搜索快照功能。

### 注册快照仓库

手动挂载与 ILM 自动归档共用原有快照搜索的仓库能力。以下分别给出 S3 兼容仓库与文件系统仓库的配置。ILM 自动归档需要创建快照，必须使用可写仓库；只读仓库不能用于自动归档。

#### S3 兼容仓库

以 MinIO（S3 兼容）为例，先在参与快照和挂载的节点上配置命名客户端。以下地址、协议按实际服务修改：

```yaml
s3.client.archive.endpoint: minio.example.com:9000
s3.client.archive.protocol: http
s3.client.archive.path_style_access: true
```

在各节点的 keystore 中设置凭据，按命令提示输入，不在仓库请求体中传递密钥：

```bash
bin/easysearch-keystore add s3.client.archive.access_key
bin/easysearch-keystore add s3.client.archive.secret_key
```

完成节点配置并使其生效后，注册仓库。`es-bucket` 需要事先存在，所有相关节点须能访问：

```json
PUT _snapshot/my-repo
{
  "type": "s3",
  "settings": {
    "client": "archive",
    "bucket": "es-bucket",
    "base_path": "easysearch-archive",
    "compress": true
  }
}
```

```http
POST /_snapshot/my-repo/_verify
```

使用 HTTPS 的对象存储时，将客户端的 `protocol` 和 `endpoint` 改为对应协议和地址，并配置服务端证书信任。

#### 文件系统仓库（fs）

在所有需要访问仓库的 master、data 和 search 节点的 `easysearch.yml` 中配置允许的仓库路径。`path.repo` 是静态节点配置，修改后须重启相关节点使其生效：

```yaml
path.repo: ["/mnt/easysearch-snapshots"]
```

相关节点必须访问同一份仓库内容。多机部署应使用共享文件系统，不能把每台机器上同名但不共享的目录当作同一仓库；运行 Easysearch 的账号须具有相应目录权限。仓库目录应独立于源索引数据目录。

注册可写文件系统仓库并验证：

```json
PUT /_snapshot/my-fs-repo
{
  "type": "fs",
  "settings": {
    "location": "/mnt/easysearch-snapshots/archive",
    "compress": true
  }
}
```

```http
POST /_snapshot/my-fs-repo/_verify
```

下文手动挂载或 ILM 策略中的 `my-repo` 可替换为 `my-fs-repo`，其余使用流程相同。文件系统仓库中的快照仍占用仓库磁盘；删除源索引只清理源索引文件，不删除被冷索引引用的快照，也不代表零本地磁盘占用。

---

## 手动挂载

### 1. 创建快照（如果尚未创建）

```json
PUT _snapshot/my-repo/snapshot-2024
{
  "indices": "logs-2024-*",
  "include_global_state": false
}
```

### 2. 挂载为可搜索快照索引

使用 `_restore` API 并指定 `remote_snapshot` 存储类型：

```json
POST _snapshot/my-repo/snapshot-2024/_restore
{
  "indices": "logs-2024-01",
  "rename_pattern": "(.+)",
  "rename_replacement": "searchable-$1",
  "storage_type": "remote_snapshot"
}
```

#### 存储类型说明

| 类型 | 说明 |
|------|------|
| `local` | 所有快照数据下载到本地存储（传统恢复） |
| `remote_snapshot` | 仅下载元数据，数据按需从远程仓库拉取 |

#### 恢复参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `indices` | `string` | 要恢复的索引名称（支持通配符） |
| `rename_pattern` | `string` | 索引名称重命名的正则匹配模式 |
| `rename_replacement` | `string` | 索引名称重命名的替换字符串 |
| `storage_type` | `string` | 存储类型：`local` 或 `remote_snapshot` |
| `ignore_unavailable` | `boolean` | 是否忽略不存在的索引 |
| `include_global_state` | `boolean` | 是否包含集群全局状态 |
| `include_aliases` | `boolean` | 是否恢复别名 |
| `partial` | `boolean` | 是否允许部分恢复 |

### 3. 搜索快照数据

像查询普通索引一样搜索：

```json
POST /searchable-logs-2024-01/_search
{
  "query": {
    "range": {
      "@timestamp": {
        "gte": "2024-01-01",
        "lte": "2024-01-31"
      }
    }
  }
}
```

可使用常见 Query DSL 进行过滤、排序和聚合。特殊插件查询需按实际查询类型单独验证。

---

## 通过 ILM 自动归档 {#ilm-automatic-archive}

Easysearch 3.0 及以上支持在 ILM 的 `snapshot` 动作中设置 `searchable: true`，自动完成快照、挂载、校验和读别名切换。所有集群节点都需支持该功能；自动归档使用原快照搜索支持且可写的仓库，包括 `fs` 和 `s3`，源须为具有读别名且已停止承接别名写入的普通本地索引。

```json
{
  "snapshot": {
    "repository": "my-repo",
    "snapshot": "archive-{{ctx.index}}",
    "searchable": true
  }
}
```

这是策略中的动作片段。完整策略、索引模板和首个写索引配置见[ILM 自动挂载和删源]({{< relref "/docs/features/data-retention/ilm#automatic-searchable-snapshot" >}})。使用独立写别名和读别名，例如向 `logs-write` 写入、通过 `logs-read` 查询。rollover 后继续写入新热索引，旧索引按创建年龄进入归档；校验成功后，读别名的旧源成员原子替换为冷目标，其他热成员保留。

```json
POST /logs-read/_search?allow_partial_search_results=false
{
  "query": { "match_all": {} },
  "track_total_hits": true
}
```

该查询同时覆盖读别名下的热数据和已归档冷数据。指定 `allow_partial_search_results=false` 可要求冷分片不可用时明确失败，避免把部分结果当成完整结果。

自动挂载的存储和保留规则：

- 新冷目标默认 **0 副本**，关闭 `auto_expand_replicas`；源热索引的副本数不变。默认只需至少一个可承载冷分片的 `search` 节点。冷主分片不可用时，需要等待分片恢复，数据依赖远端快照保留。
- 这个默认值适用于 ILM 自动挂载；手动 `_restore` 未覆盖副本设置时，仍可能继承快照中的设置。已经登记的 ILM 冷目标重新执行挂载对账时，不覆盖用户后来调整的副本数。
- snapshot 后没有 `delete` 时，本地源保留只读并退出原读别名；配置后续 `delete` 时，验证通过并满足删除条件后才清理本地源。删除源不是删除冷目标或远端快照，也不定义冷数据的最终保留期。
- 冷目标不再自动套用源 ILM 策略。源文件释放可能等待已有搜索上下文结束，`search` 节点仍保留元数据及按需读取缓存。

权限配置和故障处理分别见[ILM 权限要求]({{< relref "/docs/features/data-retention/ilm#searchable-snapshot-permissions" >}})与[查看进度和恢复失败]({{< relref "/docs/features/data-retention/ilm#searchable-snapshot-recovery" >}})。普通归档账号需获得源、冷目标及别名的相应权限，无需证书管理员执行策略；归档授权不包含读取审计日志的权限。

---

## 与异步搜索结合

快照搜索通常面向大时间跨度与大数据量场景，I/O 延迟可能较高。推荐与 [异步搜索]({{< relref "/docs/features/async-search" >}}) 结合使用：

```json
POST /searchable-logs-2024-*/_async_search
{
  "size": 0,
  "query": {
    "match": { "message": "OutOfMemoryError" }
  },
  "aggs": {
    "monthly_errors": {
      "date_histogram": {
        "field": "@timestamp",
        "calendar_interval": "month"
      }
    }
  }
}
```

---

## 冷热数据分层架构

快照搜索是实现数据分层存储的关键组件：

```
┌─────────────┐     ┌─────────────┐     ┌──────────────────┐
│  热数据 Hot  │ ──→ │ 温数据 Warm  │ ──→ │  冷数据 Cold      │
│  SSD 高性能  │     │  HDD 大容量  │     │  对象存储（S3）    │
│  实时读写    │     │  只读/低频   │     │  快照搜索按需访问   │
└─────────────┘     └─────────────┘     └──────────────────┘
```

- **热数据**：高性能集群实时访问
- **温数据**：降低副本数、只读，仍在集群中
- **冷数据**：低成本对象存储 + 快照搜索按需查询

> 配合 [索引生命周期管理（ILM）]({{< relref "/docs/features/data-retention/ilm" >}})，可以自动化实现数据在各层之间的流转。

---

## 应用场景

| 场景 | 说明 |
|------|------|
| **历史日志与审计分析** | 安全审计、合规检查、问题回溯，无需恢复历史索引 |
| **长周期数据留存** | 满足监管或业务对数据长期保存的要求，同时控制成本 |
| **冷热数据分层** | 在线集群只保留热数据，历史数据迁移至快照存储 |
| **低频但高价值查询** | 大跨度、低频次、分析型查询，不影响在线系统性能 |

---

## 缓存机制

可搜索快照索引采用智能缓存策略：

- **频繁访问的段**会被缓存到 search 节点的本地磁盘
- **最近最少使用（LRU）** 策略自动淘汰不常访问的段
- 缓存数据与节点的通用索引共享磁盘空间

可通过 `node.search.cache.size` 控制 search 节点本地 file cache 的容量，例如：

```yaml
node.search.cache.size: 100mb
```

说明：

- 默认值为 `100mb`
- 该容量越大，本地缓存命中率通常越高，远程对象存储读取次数越少
- 即使配置为较小容量（例如 `1mb`），节点也允许启动；此时缓存仍可工作，但更容易频繁淘汰，查询性能会更依赖远程存储与网络条件

> **建议**：为 `search` 角色节点配置充足的本地磁盘空间，以提升缓存命中率和查询性能。

---

## 注意事项

- 快照搜索索引是**只读**的，任何写入操作都会报错
- 查询性能取决于对象存储的 I/O 性能和网络带宽
- 首次查询可能较慢（冷启动），后续查询随缓存预热会加速
- 集群中至少需要一个 `search` 角色节点
- 对象存储的访问成本（API 调用次数）需要纳入运营预算考量
- 已挂载索引或进行中的迁移引用的快照不能删除；系统会拒绝相关删除请求。对象存储的生命周期规则、外部清理工具也必须保留这些对象，不能将本地缓存作为远端快照的替代副本
- 手动挂载用于指定已有快照；ILM 自动归档会创建并记录自己的快照和目标，不会自动接管任意历史快照

---

## 相关文档

- [备份与恢复]({{< relref "/docs/features/data-retention/backup-restore" >}})
- [异步搜索]({{< relref "/docs/features/async-search" >}})
- [数据生命周期]({{< relref "/docs/features/data-retention/lifecycle" >}})


---
title: "可搜索快照"
date: 0001-01-01
description: "直接查询快照仓库中的数据，支持文件系统与对象存储，无需完整恢复索引。"
summary: "可搜索快照（Searchable Snapshots） #  可搜索快照可以将文件系统仓库（fs）或对象存储仓库（如 S3、MinIO、OSS）中的快照挂载为只读索引。挂载后即可通过搜索 API 查询历史数据，数据在查询时按需读取，省去先将整个索引恢复到本地的步骤。
 核心优势 #  按需读取快照数据 #  挂载时先读取元数据，查询时再从快照仓库获取所需数据。挂载耗时取决于索引规模和仓库访问速度。
减少本地存储占用 #  完整数据保存在快照仓库中，search 节点用本地磁盘保存元数据和查询缓存，可以减少历史数据对本地磁盘的占用。
使用现有查询接口 #  挂载后的索引可以使用现有搜索 API 和查询语法查询。
 前置条件 #  配置 search 角色节点 #  只有角色为 search 的节点才能执行快照搜索。在 easysearch.yml 中配置：
node.name: search-node node.roles: [search] Docker 环境：
- node.roles: [search]  集群中至少需要一个 search 角色节点才能使用可搜索快照功能。
 注册快照仓库 #  手动挂载和 ILM 自动归档都可以使用支持快照搜索的仓库。ILM 自动归档需要创建新快照，因此仓库必须可写。下面分别介绍 S3 兼容仓库和文件系统仓库的配置。
S3 兼容仓库 #  以 MinIO（S3 兼容）为例，先在参与快照和挂载的节点上配置命名客户端。以下地址、协议按实际服务修改："
---


# 可搜索快照（Searchable Snapshots）

可搜索快照可以将文件系统仓库（`fs`）或对象存储仓库（如 S3、MinIO、OSS）中的快照挂载为只读索引。挂载后即可通过搜索 API 查询历史数据，数据在查询时按需读取，省去先将整个索引恢复到本地的步骤。

---

## 核心优势

### 按需读取快照数据 {#分钟级上线零恢复等待}

挂载时先读取元数据，查询时再从快照仓库获取所需数据。挂载耗时取决于索引规模和仓库访问速度。

### 减少本地存储占用 {#极低的存储成本}

完整数据保存在快照仓库中，search 节点用本地磁盘保存元数据和查询缓存，可以减少历史数据对本地磁盘的占用。

### 使用现有查询接口 {#统一的搜索体验}

挂载后的索引可以使用现有搜索 API 和查询语法查询。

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

手动挂载和 ILM 自动归档都可以使用支持快照搜索的仓库。ILM 自动归档需要创建新快照，因此仓库必须可写。下面分别介绍 S3 兼容仓库和文件系统仓库的配置。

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

在需要访问仓库的所有 master、data 和 search 节点上，通过 `easysearch.yml` 配置允许使用的仓库路径。`path.repo` 修改后需要重启相关节点才能生效。

```yaml
path.repo: ["/mnt/easysearch-snapshots"]
```

所有相关节点必须访问同一份仓库内容。多机部署时需要使用共享文件系统，每台机器上各自创建的同名目录无法满足这一要求。运行 Easysearch 的账号需要有相应的目录权限，仓库目录也应独立于源索引数据目录。

注册可写的文件系统仓库，并验证节点能否访问。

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

下文的手动挂载请求或 ILM 策略中，可以将 `my-repo` 换成 `my-fs-repo`。使用文件系统仓库时，删除源索引后，仓库中的快照仍会占用磁盘。search 节点也需要保留元数据和查询缓存。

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

Easysearch 3.0.0 及以上版本支持在 ILM 的 `snapshot` 动作中设置 `searchable: true`，自动创建快照、挂载冷索引、校验数据并切换读别名。

使用前需要将所有节点升级到支持此功能的版本，并注册支持快照搜索的可写仓库，例如 `fs` 或 `s3`。源索引必须是普通本地索引，具有读别名，并且已不再是任何别名的写入索引。

```json
{
  "snapshot": {
    "repository": "my-repo",
    "snapshot": "archive-{{ctx.index}}",
    "searchable": true
  }
}
```

上面是策略中的动作配置，完整策略、索引模板和首个写索引的配置见[自动挂载和删除源索引]({{< relref "/docs/features/data-retention/ilm#automatic-searchable-snapshot" >}})。

配置时使用独立的写别名和读别名，例如通过 `logs-write` 写入、通过 `logs-read` 查询。rollover 后，新数据继续写入新的热索引，旧索引达到归档年龄后开始归档。校验通过后，系统在同一次别名更新中，将 `logs-read` 中的旧索引替换为冷索引，保留其他热索引。

可搜索快照阶段的 `min_age` 从源索引创建时间开始计算。即使归档是策略的首个阶段，也会先等待年龄条件满足。等待期间保留源索引的写入设置，也不会创建快照。该阶段每次执行前都会检查年龄，通过 PUT 提高 `min_age` 后可能继续等待。普通阶段的计龄方式和旧策略的升级说明见 [ILM 状态转换条件]({{< relref "/docs/features/data-retention/ilm#状态转换条件" >}})。

```json
POST /logs-read/_search?allow_partial_search_results=false
{
  "query": { "match_all": {} },
  "track_total_hits": true
}
```

该查询同时读取别名下的热数据和已归档的冷数据。设置 `allow_partial_search_results=false` 后，冷分片不可用时会返回错误，方便调用方识别结果不完整的情况。

自动挂载后的索引和数据按以下方式保留。

- 新建冷索引默认 **0 副本**，关闭 `auto_expand_replicas`。至少需要一个能承载冷分片的 `search` 节点。冷主分片不可用时，查询需要等待分片恢复，恢复数据需要仓库中的快照。源热索引保留原副本设置。
- 上述默认值适用于 ILM 自动挂载。手动 `_restore` 时，如果未指定副本设置，可能继承快照中的设置。用户后来修改了 ILM 冷索引的副本数时，重复执行挂载会保留该设置。
- snapshot 后没有配置 `delete` 时，本地源索引保持只读，并从原读别名中移除。配置了后续 `delete` 时，通过校验并满足删除条件后，才会删除本地源索引。冷索引和仓库快照会继续保留，其最终删除时间需要另行管理。
- 冷索引会关闭自动生命周期管理，避免再次执行源策略。源索引删除后，相关文件可能需要等正在使用它的查询结束才释放。`search` 节点也需要本地磁盘保存元数据和缓存。

具备源索引、冷索引和别名相关权限的业务账号即可执行归档。读取审计日志需要另行授权。具体配置和排查方法见 [ILM 权限要求]({{< relref "/docs/features/data-retention/ilm#searchable-snapshot-permissions" >}})和[查看进度和恢复失败]({{< relref "/docs/features/data-retention/ilm#searchable-snapshot-recovery" >}})。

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

可搜索快照索引会根据数据的使用情况维护本地缓存。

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
- 已挂载索引或进行中的迁移仍在引用某个快照时，系统会拒绝删除该快照。对象存储生命周期规则和外部清理工具也需要保留这些快照文件，数据恢复依赖仓库中的完整快照
- 手动挂载使用指定的已有快照。ILM 自动归档会创建自己的快照和冷索引，已有的其他快照需要手动挂载

---

## 相关文档

- [备份与恢复]({{< relref "/docs/features/data-retention/backup-restore" >}})
- [异步搜索]({{< relref "/docs/features/async-search" >}})
- [数据生命周期]({{< relref "/docs/features/data-retention/lifecycle" >}})


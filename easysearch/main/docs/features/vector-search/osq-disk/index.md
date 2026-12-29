---
title: "OSQ Disk 搜索"
date: 0001-01-01
description: "Easysearch 3.0 磁盘量化向量索引的映射、查询、重排和迁移说明。"
summary: "OSQ Disk 搜索 #  OSQ Disk 是 Easysearch 3.0 内置的磁盘向量索引。它使用 Lucene 的 Optimized Scalar Quantization（优化的标量量化，简称 OSQ）。搜索先用量化后的向量找出候选，再按配置用保留的原精度向量重新排序。无需安装 k-NN 插件。
对外使用兼容 API 名称 index_options.type: &quot;bbq_disk&quot;，不接受 osq_disk 别名。 OSQ Disk 与 OSQ HNSW 是不同的索引类型；Disk 不使用 HNSW 的 m 和 ef_construction 参数。 省略 index_options 时仍使用普通 HNSW，不会自动选择 Disk；普通 HNSW 检索字段仍需显式 dims 和 index: true。
创建索引与写入 #  集群所有节点应先升级到支持 OSQ Disk 的 Easysearch 3.0 版本，再创建 Disk 字段。
PUT /disk-vectors { &#34;mappings&#34;: { &#34;properties&#34;: { &#34;category&#34;: { &#34;type&#34;: &#34;keyword&#34; }, &#34;vector&#34;: { &#34;type&#34;: &#34;dense_vector&#34;, &#34;dims&#34;: 4, &#34;element_type&#34;: &#34;float&#34;, &#34;similarity&#34;: &#34;l2_norm&#34;, &#34;index_options&#34;: { &#34;type&#34;: &#34;bbq_disk&#34;, &#34;cluster_size&#34;: 384, &#34;rescore_vector&#34;: { &#34;oversample&#34;: 3 } } } } } } PUT /disk-vectors/_doc/1?"
---


# OSQ Disk 搜索

**OSQ Disk** 是 Easysearch 3.0 内置的磁盘向量索引。它使用 Lucene 的 Optimized Scalar Quantization（优化的标量量化，简称 OSQ）。搜索先用量化后的向量找出候选，再按配置用保留的原精度向量重新排序。无需安装 k-NN 插件。

对外使用兼容 API 名称 `index_options.type: "bbq_disk"`，不接受 `osq_disk` 别名。
OSQ Disk 与 [OSQ HNSW](./osq-hnsw.md) 是不同的索引类型；Disk 不使用 HNSW 的 `m` 和 `ef_construction` 参数。
省略 `index_options` 时仍使用普通 HNSW，不会自动选择 Disk；普通 HNSW 检索字段仍需显式 `dims` 和 `index: true`。

## 创建索引与写入

集群所有节点应先升级到支持 OSQ Disk 的 Easysearch 3.0 版本，再创建 Disk 字段。

```json
PUT /disk-vectors
{
  "mappings": {
    "properties": {
      "category": { "type": "keyword" },
      "vector": {
        "type": "dense_vector",
        "dims": 4,
        "element_type": "float",
        "similarity": "l2_norm",
        "index_options": {
          "type": "bbq_disk",
          "cluster_size": 384,
          "rescore_vector": { "oversample": 3 }
        }
      }
    }
  }
}
```

```json
PUT /disk-vectors/_doc/1?refresh=true
{
  "category": "guide",
  "vector": [1.0, 2.0, 3.0, 4.0]
}
```

向量必须为单值数组，分量为有限数，长度与字段维度一致。`bfloat16` 字段按所声明的精度保留原向量；需要保留输入数组的原始 JSON 精度时，应在建索引时显式关闭向量的自动 source 排除。

### 父中心评分

首次添加 OSQ Disk 字段时，`index.osq_disk.parent_scoring` 默认开启。使用 `l2_norm` 的分簇索引中，多个向量簇可以共享一个父中心。搜索访问这些簇时，可以复用查询向量的量化结果，减少重复计算。

仅为兼容早期实验版本，创建索引时才需要设置 `index.osq_disk.parent_scoring: false`。如需兼容，在上面的建索引请求中加入以下 `settings`，与 `mappings` 放在同一级。

```json
{
  "settings": {
    "index.osq_disk.parent_scoring": false
  }
}
```

索引创建后不能通过更新设置切换评分模式。后续版本将强制开启父中心评分，并移除这个配置项。

## 映射参数

| 参数 | 默认值 | 约束与含义 |
| --- | --- | --- |
| `dims` | 可由首个有效向量确定 | 1–4096；生产环境建议显式指定 |
| `element_type` | `float` | 支持 `float`、`bfloat16`；不支持 `byte`、`bit` |
| `index` | `true` | 显式 `bbq_disk` 不接受 `false` |
| `similarity` | `cosine` | 也支持 `dot_product`、`l2_norm`、`max_inner_product`，输入须满足对应相似度的约束 |
| `index_options.bits` | `1` | 当前仅支持 1-bit 索引量化 |
| `index_options.cluster_size` | `384` | 64–65536的整数，控制构建时的目标簇大小 |
| `index_options.flat_index_threshold` | `-1` | `-1` 使用 `3 × cluster_size`；`0` 禁用小段平面检索；正整数指定阈值 |
| `index_options.default_visit_percentage` | `0` | 有限数，范围0–100；`0` 为自动确定访问目标 |
| `index_options.rescore_vector.oversample` | `3` | `0` 关闭原精度重排；非零范围为[1,10] |
| `index_options.on_disk_rescore` | `false` | 原向量读取策略；两种取值均保留原向量，实际IO方式取决于平台与文件布局 |
| `index_options.precondition` | `false` | 当前不支持 `true` |
| `index_options.auto_calibrate` | `false` | 当前不支持 `true` |

维度、元素类型和相似度不能原地修改。Disk 与普通 HNSW、OSQ HNSW 之间不能通过更新同一字段的 mapping 转换；应创建目标索引并 Reindex。
更新允许调整的构建参数只影响后续生成的段，不会立即重写已有段。

## 查询与过滤

顶层 `knn` 用于协调全局 top-k：

```json
POST /disk-vectors/_search
{
  "size": 10,
  "_source": false,
  "knn": {
    "field": "vector",
    "query_vector": [1.0, 2.0, 3.0, 4.0],
    "k": 10,
    "num_candidates": 100,
    "filter": { "term": { "category": "guide" } },
    "rescore_vector": { "oversample": 3 }
  }
}
```

也可以使用 DSL `query.knn` 与其它查询组合：

```json
POST /disk-vectors/_search
{
  "size": 10,
  "query": {
    "knn": {
      "field": "vector",
      "query_vector": [1.0, 2.0, 3.0, 4.0],
      "k": 10,
      "num_candidates": 100,
      "filter": { "term": { "category": "guide" } }
    }
  }
}
```

`k` 必须为正整数，`num_candidates` 不小于 `k` 且不超过10000。建议显式设置两者，避免不同入口的默认值影响结果数量。
查询级 `rescore_vector.oversample` 覆盖 mapping 配置，接受 `0` 或不小于1的有限数；重排候选池受候选上限约束。
开启重排时会按需要扩大有效候选预算，以容纳重排池。

开启父中心评分后，`k=10` 的查询每个分片最多重排 50 个候选，`k=100` 最多重排 360 个。这个默认值适用于非 nested 的 `l2_norm` 字段，且查询使用字段的重排倍率 3、没有过滤条件或相似度阈值。实际重排数量还受候选预算和已找到的候选数限制。

可在 `knn` 内指定 `visit_percentage` 覆盖字段的 `default_visit_percentage`，范围为0–100。
`0` 表示自动确定访问目标；正值控制每段的访问目标比例。它是近似检索的访问目标，不保证只读取某个固定比例的文档；过滤、候选补足等条件可能增加访问工作。

将希望参与候选选择的条件放在 `knn.filter` 中。`post_filter` 在候选选择后执行，可能使最终结果少于 `k`。
访问目标、候选数量和重排倍率都可能影响召回率和查询成本，应按业务数据选择。

两种查询入口也可用lookup替代显式 `query_vector`，引用已refresh的向量。以下是knn对象内的参数片段：

```json
{
  "query_vector_builder": {
    "lookup": { "index": "disk-vectors", "id": "1", "path": "vector" }
  }
}
```

`query_vector` 与 `query_vector_builder` 必须且只能提供一个。lookup不是realtime GET；未刷新或不可搜索的文档不能当作有效查询向量。
`similarity` 阈值含义与字段相似度相关：cosine/dot_product为最小相似度，L2为最大距离，max_inner_product为最小内积。
完整度量与分数转换见 [原生HNSW得分计算](./native-hnsw.md#得分计算)，量化候选分数与raw重排分数需分别理解。

### 原生批量评分

原生批量评分用 C++ 处理符合条件的一批候选。它由节点的运行环境决定，父中心评分则由索引设置决定。

#### 当前版本

在 Linux x86_64、Linux ARM64 和 macOS ARM64 上，使用 JDK 25 及以上版本时，Easysearch 默认尝试加载发行包中的原生库。
加载成功后，符合条件的批次自动使用 C++ 评分。其他批次仍使用 Java 评分。
Linux x86_64 还要求 JVM 可用的指令集包含 AVX2。如果原生库缺失、加载失败或 Linux 硬件不满足要求，
节点在首次选择评分实现时记录一次原因，后续查询使用 Java 评分。

Linux 节点无需显式设置 `-Deasysearch.osq_disk.native.enabled=true`。如需改用 Java 评分，在节点的 JVM 启动参数中添加以下设置并重启节点。

```text
-Deasysearch.osq_disk.native.enabled=false
```

此开关只控制 Linux 上的 OSQ Disk 原生评分，不影响 Java Vector API。删除该参数并重启节点即可恢复默认行为。

#### Easysearch 3.0.0-3133

OSQ Disk 在 x86_64 和 ARM64 上都支持 SIMD 加速。Linux x86_64 默认通过
[Java Vector API]({{< relref "/docs/deployment/config/node-settings/jvm.md#simd-加速与启用检查" >}}) 利用 AVX2 等指令，无需开启原生评分。
ARM64（包括 Apple Silicon）的 C++ 原生库还针对 NEON 做了专门优化，利用按位与和置位计数（Popcount）
批量计算 4-bit 查询向量与 1-bit 索引向量的点积。

| 运行环境 | 如何启用 |
| --- | --- |
| macOS ARM64，JDK 25 | 发行包里的原生库加载成功后自动使用 |
| Linux x86_64 或 ARM64，JDK 25 | 默认使用 Java。要启用原生评分，添加下面的 JVM 启动参数并重启节点 |
| 其他运行环境 | 使用 Java |

```text
-Deasysearch.osq_disk.native.enabled=true
```

如果原生库不可用，或当前评分批次不符合条件，Easysearch 会继续用 Java 评分。

## Nested 与向量读取

Disk 支持 nested 向量检索和 `inner_hits`。外层结果按父文档去重；`inner_hits` 返回相应的子文档。
同时需要父、子响应恢复向量时，应在外层和 `inner_hits` 中都显式请求 `_source: {"exclude_vectors": false}`。

### Nested 完整示例

下面创建4维 L2 nested 字段，与本页普通字段示例使用相同维度：

```json
PUT /osq-disk-nested
{
  "mappings": {
    "properties": {
      "tenant": { "type": "keyword" },
      "children": {
        "type": "nested",
        "properties": {
          "tag": { "type": "keyword" },
          "vector": {
            "type": "dense_vector",
            "dims": 4,
            "similarity": "l2_norm",
            "index_options": { "type": "bbq_disk" }
          }
        }
      }
    }
  }
}
```

```json
PUT /osq-disk-nested/_doc/article-1?refresh=true
{
  "tenant": "allowed",
  "children": [
    { "tag": "keep", "vector": [0.25, 0.0, 0.0, 0.0] },
    { "tag": "keep", "vector": [2.0, 0.0, 0.0, 0.0] },
    { "tag": "drop", "vector": [0.0, 0.0, 0.0, 0.0] },
    { "tag": "keep" }
  ]
}
```

顶层入口使用 `knn.inner_hits`：

```json
POST /osq-disk-nested/_search
{
  "size": 2,
  "_source": { "exclude_vectors": false },
  "knn": {
    "field": "children.vector",
    "query_vector": [0.0, 0.0, 0.0, 0.0],
    "k": 2,
    "num_candidates": 10,
    "visit_percentage": 100,
    "rescore_vector": { "oversample": 3 },
    "filter": [
      { "term": { "tenant": "allowed" } },
      { "term": { "children.tag": "keep" } }
    ],
    "inner_hits": {
      "name": "selected",
      "size": 2,
      "sort": [{ "_score": "desc" }],
      "_source": { "exclude_vectors": false }
    }
  }
}
```

DSL 入口使用外层 `nested.inner_hits`，不放在 `query.knn` 中：

```json
POST /osq-disk-nested/_search
{
  "size": 2,
  "_source": { "exclude_vectors": false },
  "query": {
    "nested": {
      "path": "children",
      "score_mode": "max",
      "query": {
        "knn": {
          "field": "children.vector",
          "query_vector": [0.0, 0.0, 0.0, 0.0],
          "k": 2,
          "num_candidates": 10,
          "visit_percentage": 100,
          "rescore_vector": { "oversample": 3 },
          "filter": [
            { "term": { "tenant": "allowed" } },
            { "term": { "children.tag": "keep" } }
          ]
        }
      },
      "inner_hits": {
        "name": "selected",
        "size": 2,
        "sort": [{ "_score": "desc" }],
        "_source": { "exclude_vectors": false }
      }
    }
  }
}
```

两个请求都只返回父文档 `article-1`，父分数约为 `0.9411765`；子命中总数为2，`_nested.offset` 为0、1，分数约为 `0.9411765`、`0.2`。
父文档按符合根/子过滤条件的最佳子向量得分排序；没有向量的子文档不参与向量命中。
`inner_hits.from/size` 控制子分页，offset始终指原数组位置。例如 `from: 1, size: 1` 仅返回offset=1，总数仍为2。
本例使用全访问目标及raw重排方便说明分数，不代表生产场景固定使用100%访问；关闭重排后不能要求相同的raw分数。
inner_hits在匹配的子文档范围评分，不另起一次独立ANN召回。

### 取回向量

新建 OSQ 索引默认自动从物理 `_source` 排除向量，保留的原精度向量仍用于重排、字段读取及 source 恢复。
搜索需要返回向量时，可写为：

```json
POST /disk-vectors/_search
{
  "_source": { "exclude_vectors": false },
  "knn": {
    "field": "vector",
    "query_vector": [1.0, 2.0, 3.0, 4.0],
    "k": 10,
    "num_candidates": 100
  }
}
```

GET 可使用 `GET /disk-vectors/_doc/1?_source_exclude_vectors=false`。
也支持 `fields`、`docvalue_fields` 和向量脚本读取；恢复值遵循保留的 `float`／`bfloat16` 精度，不是从 1-bit 码反量化得到。
需要在物理 `_source` 中保留输入数组时，在建索引 settings 中设置 `index.mapping.exclude_source_vectors: false`；该设置不能动态修改。

cosine向量可能经历归一化及取回时的模长恢复，float恢复值也可能有舍入差异，不保证输入JSON或数值逐位不变。
自动排除关闭时，mapping中永久排除的向量不能依靠请求选项补回；显式禁用 `_source` 也不能靠该选项重建完整文档。
更多source过滤及字段读取说明见 [OSQ HNSW 的向量存储与取回](./osq-hnsw.md#向量存储与取回)。

### 持久化与恢复

Disk向量和nested关系使用正常索引持久化及同产品快照流程。flush后可close/open，快照恢复后仍需核对实际向量查询、inner_hits分数/offset和向量内容。

快照恢复会复用已有的段文件。源索引已开启父中心评分时，恢复请求可以省略 `index.osq_disk.parent_scoring`，或显式传入 `true`。传入 `false` 会报错，目标索引不会创建。
对只读索引执行forceMerge后，如需通过 `_segments` 检查搜索使用的段，应先refresh；commit段数与当前搜索reader的段数可能暂时不同。
不要仅凭健康状态或快照成功响应判定恢复内容正确。

## 迁移与适用边界

- 历史索引不会因升级程序自动变成 Disk。转换索引类型时，预先创建目标 mapping，再使用 [Reindex]({{< relref "/docs/operations/data-management/reindex.md" >}})。
- 只有支持相应能力的节点才能承载、查询 Disk 字段；不要将此类索引分配到旧版本节点。
- API 参数兼容不代表能够与 Elasticsearch 互读 segment 或跨产品恢复快照。迁移时复制文档并由目标索引重新构建。
- OSQ 为有损量化，不保证固定召回率，也不保证与其它引擎返回相同的 ANN 集合或逐位相同的近似分数。
- 索引还保存原向量、校正信息及其它必要数据，不能将1-bit码解释为整个索引缩小32倍。

原生 HNSW、OSQ HNSW 与 Disk 的接口选择见[向量搜索](./_index.md)。


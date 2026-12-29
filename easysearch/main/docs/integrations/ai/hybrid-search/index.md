---
title: "混合搜索"
date: 0001-01-01
summary: "混合搜索 #  文档中的 混合搜索（Hybrid） 只指本页的搜索管道方案：hybrid 查询加上 hybrid_ranker_processor（RRF）。 同一请求里用 bool 组合 query-level knn 和 match 是复合查询，不是 Hybrid。
混合搜索结合了关键词搜索和语义搜索，以提升搜索相关性。要实现混合搜索，您需要建立一个在搜索时运行的搜索管道。该管道会在中间阶段拦截搜索结果，并通过处理流程对文档分数进行归一化和组合处理。
要使用混合搜索，您需要配置搜索管道，添加混合排序处理器。
相关指南（先读这些） #   向量搜索 搜索管道  混合排序处理器 #  混合排序处理器 hybrid_ranker_processor 是一种重排序处理器，运行在搜索执行的查询阶段和获取阶段之间。它会拦截查询阶段的结果，然后使用 倒数排序融合算法（RRF，Reciprocal Rank Fusion） 来合并不同查询子句，最终生成排序后的搜索结果列表。
适用场景：
 需要融合不同搜索技术（如关键词和语义搜索）的结果 子查询的原始分数不可直接比较（如 BM25 和 KNN）  算法原理 #  RRF 是一种多查询融合方法，其核心计算逻辑为：
  对每个文档在不同子结果集给出的排名取倒数（如排名第 k 则得分为 1/(k+60)） 将各子结果集的倒数得分相加，生成统一排序分数 按最终分数降序输出结果集   RRF 的通用计算公式如下（其中 k 为平滑常数，默认 60，query_j_rank 表示混合查询中某文档在第 j 种查询方法返回结果中的排名）：
rankScore(document_i) = sum(1/(k + query_1_rank), 1/(k + query_2_rank), ."
---


# 混合搜索

文档中的 **混合搜索（Hybrid）** 只指本页的搜索管道方案：`hybrid` 查询加上 `hybrid_ranker_processor`（RRF）。
同一请求里用 `bool` 组合 query-level `knn` 和 `match` 是复合查询，不是 Hybrid。

混合搜索结合了关键词搜索和语义搜索，以提升搜索相关性。要实现混合搜索，您需要建立一个在搜索时运行的搜索管道。该管道会在中间阶段拦截搜索结果，并通过处理流程对文档分数进行归一化和组合处理。

要使用混合搜索，您需要配置搜索管道，添加混合排序处理器。

## 相关指南（先读这些）

- [向量搜索]({{< relref "/docs/features/vector-search/_index.md" >}})
- [搜索管道]({{< relref "/docs/features/query-dsl/search-pipelines/_index.md" >}})

## 混合排序处理器
混合排序处理器 `hybrid_ranker_processor` 是一种重排序处理器，运行在搜索执行的查询阶段和获取阶段之间。它会拦截查询阶段的结果，然后使用 **倒数排序融合算法（RRF，Reciprocal Rank Fusion）** 来合并不同查询子句，最终生成排序后的搜索结果列表。

适用场景：
- 需要融合不同搜索技术（如关键词和语义搜索）的结果
- 子查询的原始分数不可直接比较（如 BM25 和 KNN）

### 算法原理

RRF 是一种多查询融合方法，其核心计算逻辑为：
> 1. 对每个文档在不同子结果集给出的排名取倒数（如排名第 k 则得分为 1/(k+60)）
> 2. 将各子结果集的倒数得分相加，生成统一排序分数
> 3. 按最终分数降序输出结果集

RRF 的通用计算公式如下（其中 k 为平滑常数，默认 60，query_j_rank 表示混合查询中某文档在第 j 种查询方法返回结果中的排名）：
```math
rankScore(document_i) = sum(1/(k + query_1_rank), 1/(k + query_2_rank), ..., 1/(k + query_j_rank))
```

### **请求体字段**
下表列出了所有可用的请求字段。

| 字段 | 数据类型 | 说明 |
|------|----------|------|
| `combination` | Object | 可选。得分融合配置。 |
| `combination.technique` | String | 可选。指定分数组合方式，目前仅支持 `rrf`（倒数排序融合）。默认 `rrf`。 |
| `combination.parameters` | Object | 可选。融合算法的参数。 |
| `combination.parameters.rank_constant` | Integer | 可选。计算倒数得分前，加到文档排名的常量值，范围 1–10000，默认值 60；放在 `combination` 其他层级或拼错参数名会报错。<br> - **较大值**（如 100）会使分数更均匀，降低高排名结果的影响。<br> - **较小值**（如 10）会增大排名间的分数差异，使高排名结果更具优势。 |

`hybrid` 查询必须选择包含恰好一个有效 `hybrid_ranker_processor` 的搜索管道；未选择管道、选择 `_none`、空管道或重复配置排序处理器会被拒绝。`hybrid` 不支持字段排序、`search_after`、`collapse`、scroll 和 rescore，这些组合会明确报错；不能依赖 `ignore_failure` 返回未融合结果。

（注：RRF 算法适用于混合搜索场景，能够平衡关键词搜索和语义搜索的排序结果，提升整体相关性。）


### 创建混合排序处理器
以下请求创建一个搜索管道，其中包含混合排序处理器：
```auto
PUT /_search/pipeline/rrf-pipeline
{
  "rerank_processors": [
    {
      "hybrid_ranker_processor": {
        "combination": {
          "technique": "rrf",
          "parameters": {
            "rank_constant": 60
          }
        }
      }
    }
  ]
}
```
rrf-pipeline 仅用于演示，实际使用时建议配置混合搜索管道

## 配置混合搜索管道
为充分发挥混合搜索的优势，建议配置语义查询增强处理器 `semantic_query_enricher`，通过结合关键词搜索的精确匹配能力和语义搜索的上下文理解能力，提升整体搜索效果。

创建 `search_model_aliyun` 前，请先确认以下两点。

- **写入和查询使用兼容的向量模型。** 本例假设 `my-index` 的 `text_vector` 是已索引的 `float` 类型 `dense_vector` 字段，文档向量由 `text-embedding-v4` 生成。查询模型的输出维度须与字段的 `dims` 一致。即使维度相同，不同模型的向量也未必能直接比较。如果写入时用的是 `text-embedding-3-small`，请将下方的服务地址、密钥和两处模型 ID 改为对应配置。
- **先配置密钥。** 本例使用 `vendor: openai`。请在所有安装 AI 插件的节点上按[密钥配置说明](./search-text-embedding.md#pipeline-encryption-key)设置相同的 `search.pipeline.encryption_key`，再将 `<api_key>` 替换为服务的有效密钥。

```auto
PUT /_search/pipeline/search_model_aliyun
{
  "rewrite_processors": [
    {
      "semantic_query_enricher" : {
        "tag": "tag1",
        "description": "aliyun search embedding model",
        "url": "https://dashscope.aliyuncs.com/compatible-mode/v1/embeddings",
        "vendor": "openai",
        "api_key": "<api_key>",
        "default_model_id": "text-embedding-v4",
        "vector_field_model_id": {
           "text_vector": "text-embedding-v4"
        }
      }
    }
  ],
     "rerank_processors": [
    {
      "hybrid_ranker_processor": {
        "combination": {
          "technique": "rrf",
          "parameters": {
            "rank_constant": 60
          }
        }
      }
    }
  ],
    "enrich_processors": [
    {
        "hybrid_score_explanation": {}
    }
  ]
}
```
### 搜索管道结构：

#### 查询重写处理器 (rewrite_processors)
```auto
{
   "semantic_query_enricher": {}
}
```
这部分配置了一个语义查询增强器，将查询文本转换为向量表示，用于后续的向量搜索。
#### 重排序处理器 (rerank_processors)
```auto
{
   "hybrid_ranker_processor": {}
}
```
这部分配置了一个混合排序处理器。
#### 结果增强处理器 (enrich_processors)，可选
```auto
{
   "hybrid_score_explanation": {}
}
```
要查看各路查询对最终得分的贡献，请配置 `hybrid_score_explanation`，并在搜索请求体的顶层设置 `"explain": true`。仅配置处理器不会自动返回评分解释。

## 使用混合查询 API 进行搜索
将 search_model_aliyun 设置为默认搜索管道
 ```auto
 PUT /my-index/_settings
 {
   "index.search.default_pipeline" : "search_model_aliyun"
 }
 ```

执行混合搜索
以下示例请求组合了两个查询子句：[语义查询]({{< relref "/docs/integrations/ai/search-text-embedding.md" >}})和匹配查询。它使用上一步设置的默认搜索管道进行查询
 ```auto
 GET /my-index/_search
 {
   "explain": true,
   "_source": {
     "exclude": [
       "text_vector"
     ]
   },
   "query": {
     "hybrid": {
       "queries": [
         {
           "match": {
             "input_text": "夏季旅游首选"
           }
         },
         {
           "semantic": {
             "text_vector": {
               "query_text": "夏季旅游首选",
               "candidates": 10,
               "query_strategy": "HNSW"
             }
           }
         }
       ]
     }
   }
 }
 ```


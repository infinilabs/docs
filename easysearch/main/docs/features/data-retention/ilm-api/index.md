---
title: "ILM API（3.0.0）"
date: 0001-01-01
description: "Easysearch 3.0.0 索引生命周期 API 的请求示例、响应、权限与滚动升级限制。"
summary: "ILM API（3.0.0） #  本页介绍 Easysearch 3.0.0 的 ILM 请求、响应和使用限制，适用于所有节点都已升级到 3.0.0 的集群。滚动升级过程中，集群内同时存在 2.x 和 3.0.0 节点时，请先查看滚动升级期间的接口用法。阶段、动作和索引模板的配置见索引生命周期管理。
   操作 请求     创建、更新和查询策略 PUT /_ilm/policy/{policyID}、GET /_ilm/policy/{policyID}、GET /_ilm/policy、HEAD /_ilm/policy/{policyID}   绑定或切换索引策略 POST /_ilm/add/{index}、POST /_ilm/change_policy/{index}   查询索引进度 GET /{index}/_ilm/explain   重试失败动作 POST /{index}/_ilm/retry   解绑索引和删除策略 POST /{index}/_ilm/remove、DELETE /_ilm/policy/{policyID}   手动移动执行位置 POST /_ilm/move/{index}   查询、暂停和恢复 ILM GET /_ilm/status、POST /_ilm/stop、POST /_ilm/start    创建、更新和查询策略 #  创建和更新策略都使用 PUT /_ilm/policy/{policyID}，请求体需要包含完整策略。用 policy."
---


# ILM API（3.0.0）

本页介绍 Easysearch 3.0.0 的 ILM 请求、响应和使用限制，适用于所有节点都已升级到 3.0.0 的集群。滚动升级过程中，集群内同时存在 2.x 和 3.0.0 节点时，请先查看[滚动升级期间的接口用法](#rolling-upgrade)。阶段、动作和索引模板的配置见[索引生命周期管理](./ilm.md)。

| 操作 | 请求 |
| --- | --- |
| [创建、更新和查询策略](#policy) | `PUT /_ilm/policy/{policyID}`、`GET /_ilm/policy/{policyID}`、`GET /_ilm/policy`、`HEAD /_ilm/policy/{policyID}` |
| [绑定或切换索引策略](#bind) | `POST /_ilm/add/{index}`、`POST /_ilm/change_policy/{index}` |
| [查询索引进度](#explain) | `GET /{index}/_ilm/explain` |
| [重试失败动作](#retry) | `POST /{index}/_ilm/retry` |
| [解绑索引和删除策略](#remove-delete) | `POST /{index}/_ilm/remove`、`DELETE /_ilm/policy/{policyID}` |
| [手动移动执行位置](#move) | `POST /_ilm/move/{index}` |
| [查询、暂停和恢复 ILM](#operation-mode) | `GET /_ilm/status`、`POST /_ilm/stop`、`POST /_ilm/start` |

## 创建、更新和查询策略 {#policy}

创建和更新策略都使用 `PUT /_ilm/policy/{policyID}`，请求体需要包含完整策略。用 `policy.phases` 定义阶段和动作。下面的策略先设置索引优先级，进入 warm 阶段后再调整优先级并将索引设为只读。各配置字段见[策略配置说明](./ilm.md#create-policy)。

```http
PUT /_ilm/policy/logs-lifecycle
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "set_priority": { "priority": 3 }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "set_priority": { "priority": 17 },
          "readonly": {}
        }
      }
    }
  }
}
```

### 策略名称与更新参数 {#put-policy}

策略名称不能为空，不能包含普通空格（ASCII 空格）或逗号，不能以下划线开头。名称的 UTF-8 编码长度最多为 255 字节。名称可以包含星号和其他 Unicode 空白字符。PUT、HEAD 和 DELETE 会把星号当作名称的一部分。

标准 GET 会将名称中的星号解释为通配符，可能返回多个策略。可以根据响应中的完整策略名选择目标结果。

上述命名规则也适用于更新已有策略。使用标准 PUT 前，集群所有节点都须升级到 Easysearch 3.0.0。

更新旧策略时，如果名称和阶段配置都未改变，系统会沿用原来的动作顺序、阶段转换条件和年龄计算方式。只修改 `_meta`、`deprecated`、错误通知或执行用户时，仍会更新策略版本和修改时间。修改阶段、动作或年龄，或另存为新名称时，采用当前的 `phases` 规则。旧版本保存时已经丢失的年龄配置，需要根据原始策略重新设置。

#### 查询参数

| 参数              | 描述                     | 类型     | 默认值 |
| ----------------- | ------------------------ | -------- | ------ |
| `if_seq_no`       | 仅当匹配此序列号时更新。   | `long`   | —      |
| `if_primary_term` | 仅当匹配此主分片任期时更新。| `long`   | —      |

不传版本参数即可创建或覆盖更新。启用后端角色过滤时，系统会先检查当前用户对已有策略的访问权限。更新成功后，策略使用本次请求的用户身份执行。未传版本参数，且策略内容和执行用户都相同时，系统直接返回成功，保留原文档版本和修改时间。

要防止覆盖其他人刚提交的修改，需同时传入 `if_seq_no` 和 `if_primary_term`。版本匹配时才会写入，版本过期返回 `409`，需要重新读取后再决定是否更新。带版本参数的 PUT 即使内容相同，也会使旧序列号失效。如果内容和执行用户相同，修改时间仍保留原值。

如果策略在更新过程中被删除并以同名重建，针对原策略发出的更新请求无法覆盖新策略。系统为旧策略补充内部标识或迁移模板时，也会保留策略内容的修改时间。

使用条件更新时，先通过[分页查询](#list-policies)读取最新的 `_seq_no` 和 `_primary_term`。根据响应中的 `_id` 确认目标策略，再将这两个版本参数一起传入 PUT。

```http
PUT /_ilm/policy/logs-lifecycle?if_seq_no=27&if_primary_term=2
```

请求体与创建时相同。`refresh` 支持 `true`、`false` 和 `wait_for`，默认 `true`。

创建和更新成功时，响应均为 `{"acknowledged": true}`，表示策略已保存或已有相同内容。如果用于保存策略的配置索引在初始化时未收到确认，接口会返回 HTTP 200 和 `{"acknowledged":false}`，随后停止写入策略。遇到这种情况，请先查询策略，再决定是否重试。执行过程中发生异常时，接口返回相应错误。

#### 超时参数

PUT 支持以下参数，默认均为 `30s`。

| 参数 | 等待范围 |
| --- | --- |
| `master_timeout` | 初始化配置索引时，等待主节点处理请求 |
| `timeout` | 初始化配置索引时，等待集群状态发布确认，以及写入策略文档时等待所需分片就绪 |

未传版本参数的 PUT 遇到版本冲突时，会重新读取策略并重试，最多重试 10 次。各次写入共用 `timeout` 指定的分片等待时间。

这两个参数只控制表中的等待环节。使用 `0` 或 `-1` 时，各环节的处理方式不同。主节点任务排队时，`-1` 表示不设置队列超时。等待发布确认时，非正值可能导致返回未确认。整个 HTTP 请求的耗时仍取决于实际执行过程。

#### 更新何时生效

PUT 成功后，使用该策略的索引会在后续调度中尝试应用新配置。更新同一个策略时，无需再次调用 `change_policy`。各索引的实际执行进度可通过 Explain 查询。

如果变更会影响正在执行的步骤，例如修改当前快照操作或调整动作顺序，索引会继续使用已保存的当前阶段配置。已经开始的可搜索快照迁移会继续使用原仓库、快照名和目标索引。通过 `/_ilm/explain/{index}` 的 `phase_execution`、`step` 和 `info` 可以查看实际使用的配置和执行状态。需要更换策略 ID 时，使用[变更索引策略](./ilm.md#change-policy)。

3.0.0 支持按主分片文档数触发 rollover、通过 `allocate.number_of_replicas` 设置副本数、将 `set_priority` 的 `priority` 设为 `null` 清除优先级，以及通过 `shrink.number_of_shards` 指定缩小后的主分片数。具体配置见 [rollover](./ilm.md#rollover)、[allocate](./ilm.md#allocate--allocation)、[set_priority](./ilm.md#set_priority--index_priority) 和 [shrink](./ilm.md#shrink)。

### 查询策略 {#get-policy}

标准接口返回一个 JSON 对象，以策略名为键，策略内容使用 `phases` 格式。

#### 请求

```http
GET /_ilm/policy/my_lifecycle
GET /_ilm/policy/first_policy,second_policy
GET /_ilm/policy/logs-*
```

可以指定一个完整名称、用逗号分隔的多个完整名称，或一个通配表达式。多个名称中不能混用通配符。按完整名称查询时，任一策略不存在，整个请求返回 404。没有读取权限时返回 403。使用通配符且没有匹配策略时，返回 `{}`。

#### 响应示例

```json
{
  "my_lifecycle": {
    "version": 3,
    "modified_date": "2026-12-01T08:09:10.123Z",
    "policy": {
      "phases": {
        "hot": {
          "min_age": "0ms",
          "actions": {
            "set_priority": { "priority": 100 },
            "rollover": { "max_age": "7d", "max_size": "50gb", "max_docs": 100000000 }
          }
        },
        "warm": {
          "min_age": "30d",
          "actions": {
            "set_priority": { "priority": 50 },
            "allocate": { "require": { "box_type": "warm" } },
            "forcemerge": { "max_num_segments": 1 }
          }
        },
        "delete": {
          "min_age": "90d",
          "actions": {
            "wait_for_snapshot": { "policy": "daily-backup" },
            "delete": {}
          }
        }
      }
    },
    "in_use_by": {
      "indices": ["logs-000001"],
      "data_streams": [],
      "composable_templates": ["logs-template"]
    }
  }
}
```

`version` 是策略版本号，新建策略从 1 开始，修改策略内容或执行用户后递增。未传版本参数且内容和执行用户相同的 PUT 会保留原版本和修改时间。旧记录如果没有单独保存策略版本号，会使用读取到的文档版本号。

`modified_date` 是策略已保存的修改时间。GET 只读取记录。如果有权限读取的策略缺少 `last_updated_time`，请求会返回 HTTP 500。其他损坏或无法解析的记录也会返回相应错误，错误信息会隐藏敏感内容。

`in_use_by` 列出引用该策略的索引、数据流和组合模板。索引列表包括关闭索引、隐藏索引和数据流后备索引。数据流根据当前匹配的组合模板判断，组合模板根据合并后的配置判断。如果查询期间其他请求正在修改引用关系，这些列表可能与策略内容的读取时刻不同。

标准 GET 支持 `master_timeout`，默认 `30s`。本地元数据暂时无法读取、需要等待重试时，使用该等待时间。请求总耗时还包括其他读取操作。标准 GET 不支持 `timeout`。

查询单个完整名称时，可以用兼容参数 `version` 检查存储文档的版本号。查询多个名称或使用通配符时无法使用该参数。标准 GET 要求集群所有节点都已升级到 3.0.0。

需要查看内部 `states` 格式，或读取 `_seq_no` 和 `_primary_term` 时，可以使用[分页查询](#list-policies)。

```http
GET /_ilm/policy?size=20&from=0
```

分页响应中的 `_id` 是完整策略名。`HEAD /_ilm/policy/{policyID}` 用于检查策略是否存在，仍需通过权限检查，响应没有正文。内部动作重试字段由系统维护，不能在标准 PUT 中自定义。

### 列出策略 {#list-policies}

省略策略名称时，返回当前用户有权读取的全部策略，按策略名排序，使用与单个策略查询相同的响应格式。没有可读取的策略时，返回 `{}`。

```http
GET /_ilm/policy
```

需要分页查询时，为 `GET /_ilm/policy` 指定下表中的任一参数，响应会使用原有的分页格式。指定策略名称的标准 GET 不接受这些参数。

| 参数 | 描述 | 类型 | 默认值 |
| --- | --- | --- | --- |
| `size` | 每页返回数量 | `int` | `20` |
| `from` | 分页起始偏移量 | `int` | `0` |
| `sortField` | 排序字段 | `string` | `policy.policy_id.keyword` |
| `sortOrder` | 排序方向 | `string` | `asc` |
| `queryString` | 搜索过滤条件 | `string` | `*` |

`sortOrder` 支持 `asc`（升序，默认）和 `desc`（降序）。例如，按策略名称降序查询前 20 条策略。

```http
GET /_ilm/policy?size=20&from=0&sortOrder=desc
```

旧分页响应示例

```json
{
  "policies": [
    {
      "_id": "my_lifecycle",
      "_seq_no": 27,
      "_primary_term": 2,
      "policy": { "...": "..." }
    }
  ],
  "total_policies": 1
}
```

## 绑定或切换索引策略 {#bind}

以下请求将已有索引 `logs-000001` 交给 `logs-lifecycle` 策略管理。

```http
POST /_ilm/add/logs-000001
{
  "policy_id": "logs-lifecycle"
}
```

要切换到另一个已创建的策略，调用 `POST /_ilm/change_policy/logs-000001`，在请求体中指定新的 `policy_id`。

绑定和切换使用相同的响应格式。`updated_indices` 是成功处理的索引数量，`failures` 表示是否有索引处理失败。失败时，`failed_indices` 中的每个对象包含 `index_name`、`index_uuid` 和 `reason`，分别表示索引名、索引 UUID 和失败原因。

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

新索引可以在[索引模板](./ilm.md#应用策略到索引模板)中配置 `index.lifecycle.name`，创建时自动绑定策略。

## 查询索引进度 {#explain}

```http
GET /logs-000001/_ilm/explain
GET /logs-*/_ilm/explain?only_managed=true
GET /logs-*/_ilm/explain?only_errors=true
```

响应中的 `indices` 以索引名为键。未受 ILM 管理的索引会返回 `index` 和 `managed: false`。下面是由 ILM 管理的索引的响应节选，`phase`、`action` 和 `step` 表示当前阶段、动作和步骤。

```json
{
  "indices": {
    "logs-000001": {
      "index": "logs-000001",
      "managed": true,
      "policy": "logs-lifecycle",
      "phase": "hot",
      "action": "set_priority",
      "step": "attempt_set_index_priority"
    }
  }
}
```

| 参数 | 用途 |
| --- | --- |
| `only_managed` | 为 `true` 时只返回绑定了策略的索引。默认 `false`。 |
| `only_errors` | 为 `true` 时只返回执行失败或引用了不存在策略的索引。默认 `false`。 |
| `ignore_unavailable`、`allow_no_indices`、`expand_wildcards` | 控制索引不存在、通配符没有匹配和匹配范围的处理方式。默认情况下，指定名称的索引不存在时返回 `404`，通配符没有匹配时返回 `{"indices":{}}`。通配符默认只匹配非隐藏的已打开索引。 |
| `master_timeout` | 等待可用主节点的时间，默认 `30s`。 |

执行失败或引用的策略不存在时，会显示 `step: ERROR`。如果记录了失败步骤，可以查看 `failed_step`。标准接口需要 Explain 集群权限，结果还会按用户对各索引的管理权限过滤。

如果索引保存的阶段执行配置与当前策略版本一致，且策略版本和修改时间都有记录，响应中还会包含 `phase_execution`。

旧接口 `GET /_ilm/explain` 和 `GET /_ilm/explain/{index}` 已标记为 Deprecated，仍可用于分页查询、`show_policy` 和查看动作重试详情。脚本改用标准接口后，需要从 `indices` 对象读取结果。旧接口的参数和响应见[原 Explain 接口说明](./ilm.md#explain)。

## 重试失败动作 {#retry}

修复失败原因后，重试并查询最新执行位置。

```http
POST /logs-000001/_ilm/retry
GET /logs-000001/_ilm/explain
```

重试会重置失败的动作，使其重新执行。成功响应为 `{"acknowledged":true}`。批量请求中有索引处理失败时，响应会包含 `acknowledged:false` 和 `failed_indexes`。其余处理成功的索引已经重置。

支持逗号分隔的索引名、通配符，以及下方 Remove 接口列出的索引选项。`master_timeout` 用于读取主节点上的索引状态，`timeout` 用于等待配置写入。

旧接口 `POST /_ilm/retry` 和 `POST /_ilm/retry/{index}` 已标记为 Deprecated。需要通过 `state` 指定重试状态时，可以继续使用旧接口。请求和响应见[原 Retry 接口说明](./ilm.md#retry)。

## 解绑索引和删除策略 {#remove-delete}

```http
POST /logs-000001/_ilm/remove
```

Remove 清除索引的 `index.lifecycle.name` 设置和已有 ILM 任务记录，索引数据和策略定义会保留。已设置策略名、但还没有生成 ILM 任务的索引也可以解绑。成功响应为 `{"has_failures":false,"failed_indexes":[]}`。

支持逗号分隔的索引名、通配符，以及 `expand_wildcards`、`allow_no_indices`、`ignore_unavailable`。`master_timeout` 用于等待主节点，`timeout` 用于等待索引设置确认和配置写入。

旧接口 `POST /_ilm/remove` 和 `POST /_ilm/remove/{index}` 已标记为 Deprecated，仍返回原有格式。脚本改用标准接口时，需要将读取的 `failures` 和 `failed_indices` 字段改为 `has_failures` 和 `failed_indexes`。旧格式见[原 Remove 接口说明](./ilm.md#remove-policy)。

### 删除策略 {#delete-policy}

删除策略前，先解除索引和 ILM 任务对它的引用。

```http
DELETE /_ilm/policy/logs-lifecycle
```

成功响应为 `{"acknowledged":true}`。通过策略 GET 的 `in_use_by` 可以查找引用，再用 Explain 查看相关索引的执行状态。

从 2.5.2 升级到 3.0.0 时，`DELETE /_ilm/policy/{policyID}` 的成功响应由包含 `"result": "deleted"` 改为返回 `{"acknowledged":true}`。仅支持 3.0.0 的客户端应检查 `acknowledged` 是否为 `true`。同时支持两个版本的客户端，在收到 HTTP 2xx 后，可将 `acknowledged === true` 或 `result === "deleted"` 判定为删除成功。

如果索引设置或 ILM 任务仍引用该策略，请求返回 `400`。任务的当前策略和待切换策略都算引用，已禁用、失败或完成的任务也需要解绑。模板中的策略名称允许保留。

删除过程中，保存同名策略的请求可能返回 `409`。删除完成后可以重新创建同名策略。删除生效后，查询会返回策略不存在。客户端超时或连接断开时，已生效的删除仍然有效。

`master_timeout` 和 `timeout` 默认均为 `30s`，分别用于等待主节点协调，以及等待发布确认和所需分片就绪。`0` 和 `-1` 的处理方式取决于具体等待环节，整个请求仍可能超时。删除前的检查如果超时或取消，原策略会保留。使用此接口前，集群所有节点都须升级到 3.0.0。

`refresh` 支持 `true`、`false` 和 `wait_for`，默认 `true`。

## 手动移动执行位置 {#move}

先通过[标准 Explain](#explain) 获取当前 `phase`、`action` 和 `step`，分别填入 `current_step` 的 `phase`、`action` 和 `name`。下面的请求将执行位置从 hot 阶段移到 warm 阶段的第一步。

```http
POST /_ilm/move/logs-000001
{
  "current_step": {
    "phase": "hot",
    "action": "set_priority",
    "name": "attempt_set_index_priority"
  },
  "next_step": { "phase": "warm" }
}
```

| `next_step` | 移动位置 |
| --- | --- |
| `{"phase":"warm"}` | warm 阶段的第一步 |
| `{"phase":"warm","action":"readonly"}` | warm 阶段中 `readonly` 动作的第一步 |
| `{"phase":"warm","action":"readonly","name":"set_read_only"}` | warm 阶段中的 `set_read_only` 步骤 |

目标阶段、动作或步骤必须属于当前策略，并满足执行前提。例如，移到 Shrink 等待步骤前，需要已有本次 Shrink 的执行记录。移到普通快照等待步骤时，策略必须仍使用本次快照所在的仓库，否则返回 `400`。

如果当前步骤、绑定的策略在请求处理期间发生变化，或索引被删除后重新创建，接口返回 `409`，请重新查询 Explain。响应中的 `acknowledged` 表示配置写入是否收到确认。ILM 会在后续调度中执行目标动作。如果 ILM 已处于 `STOPPED` 状态，需要恢复调度后才会执行。

`master_timeout` 用于等待主节点，`timeout` 用于等待配置分片写入条件，两者默认均为 `30s`。请求超时或连接中断后，先用 Explain 确认当前步骤，再决定是否重试。

## 查询、暂停和恢复 ILM {#operation-mode}

```http
POST /_ilm/stop?master_timeout=30s&timeout=30s
GET /_ilm/status
```

Stop 响应中的 `acknowledged` 表示暂停请求是否收到确认。随后查询 `status`，直到返回 `{"operation_mode":"STOPPED"}`，再进行需要暂停 ILM 的操作。

`STOPPING` 表示 ILM 正在完成已发出动作的收尾工作。例如，已经临时限制源索引写入的 Shrink 和可搜索快照迁移，需要完成必要的收尾步骤。SLM 快照策略仍按自己的计划运行。

恢复调度时，在同一个集群执行以下请求。`status` 返回 `RUNNING` 后，ILM 按原位置继续调度。

```http
POST /_ilm/start
GET /_ilm/status
```

Start 和 Stop 均支持 `master_timeout`（等待主节点）和 `timeout`（等待集群状态确认），默认均为 `30s`。

## 权限 {#permissions}

| 操作 | 权限 |
| --- | --- |
| Move | `cluster:admin/ilm/_move/post`，目标索引还需 `indices:admin/ilm/managedindex` |
| Status | `cluster:admin/ilm/operation_mode/get` |
| Start | `cluster:admin/ilm/start` |
| Stop | `cluster:admin/ilm/stop` |

其他策略和索引接口的权限见[安全权限参考](/docs/operations/security/access-control/permissions.md)。

## 滚动升级期间的接口用法 {#rolling-upgrade}

集群中同时存在 2.x 和 3.0.0 节点时，从 3.0.0 节点调用标准策略 GET、PUT、DELETE，或 Move、Start、Stop，即使请求格式正确且权限足够，也会返回 `503`。所有节点升级到 3.0.0 后，即可使用这些接口。

升级期间如需读取或更新策略，可以从尚未升级的 2.x 节点调用该版本的 `/_ilm/policy/{policyID}` 接口，参数和响应以对应版本为准。所有节点升级完成后，内容完整的已有策略可以直接通过 3.0.0 标准 GET 读取。缺少修改时间等异常记录的处理见[查询策略](#get-policy)。


---
title: "索引生命周期"
date: 0001-01-01
summary: "索引生命周期管理 #  索引生命周期管理（Index Lifecycle Management, ILM）为您提供了一种集成化、自动化的方式来高效管理时序数据。 通过配置 ILM 策略，您可以根据性能、可用性与数据保留需求，自动执行索引的滚动、归档和清理等操作。
 从 1.15.2 版本开始，index-management 已经成为 modules 的一部分，不需要单独安装插件。
 接口的请求、响应、权限和滚动升级期间的使用限制，见 ILM API（3.0.0）。
典型应用场景 #   自动滚动生成新索引：当现有索引达到指定大小或文档数量时，自动创建新索引。 周期性轮换索引：按天、周或月创建新索引，并将历史索引归档。 强制数据保留策略：自动删除过期索引，确保合规与存储成本可控。 分层存储：将热数据分配到高性能节点，冷数据迁移到廉价存储节点。   策略管理 API #  创建或更新策略 #  策略接口的请求、响应、命名规则和版本参数见创建、更新和查询策略。本节介绍策略中的阶段和动作如何配置。
请求体 #  策略使用 ES 兼容的 phases 格式，系统会将阶段和动作转换为内部任务执行。
编写策略时需要遵守以下规则。
 通过 _ilm/policy 写入策略，请求体外层只能包含一个 policy 对象，对象后面不能再带其他内容。 policy 支持 phases，以及可选的 _meta、deprecated 和 error_notification。也可以用 states 代替 phases，但两者不能同时出现。default_state、user、policy_id 等内部存储字段不能提交到该接口。 每个阶段支持 min_age 和必填的 actions 对象，actions 可以为空。字段不能重复，同一动作或参数的两种名称也不能同时使用。例如，allocate 和 allocation 不能并存，rollover 中的 max_age 和 min_index_age 也不能并存。 _meta 必须是对象，可以包含嵌套对象、数组和 null。deprecated 必须是布尔值，用于标记策略已弃用，策略仍会继续执行。更新时省略这两个字段会移除原值。使用前须将所有节点升级到正式的 Easysearch 3."
---


# 索引生命周期管理

索引生命周期管理（Index Lifecycle Management, ILM）为您提供了一种集成化、自动化的方式来高效管理时序数据。
通过配置 ILM 策略，您可以根据性能、可用性与数据保留需求，自动执行索引的滚动、归档和清理等操作。

> 从 1.15.2 版本开始，index-management 已经成为 modules 的一部分，不需要单独安装插件。

接口的请求、响应、权限和滚动升级期间的使用限制，见 [ILM API（3.0.0）](./ilm-api.md)。

## 典型应用场景

- **自动滚动生成新索引**：当现有索引达到指定大小或文档数量时，自动创建新索引。
- **周期性轮换索引**：按天、周或月创建新索引，并将历史索引归档。
- **强制数据保留策略**：自动删除过期索引，确保合规与存储成本可控。
- **分层存储**：将热数据分配到高性能节点，冷数据迁移到廉价存储节点。

---

## 策略管理 API

### 创建或更新策略 {#create-policy}

策略接口的请求、响应、命名规则和版本参数见[创建、更新和查询策略](./ilm-api.md#policy)。本节介绍策略中的阶段和动作如何配置。

#### 请求体

策略使用 ES 兼容的 **phases 格式**，系统会将阶段和动作转换为内部任务执行。

编写策略时需要遵守以下规则。

- 通过 `_ilm/policy` 写入策略，请求体外层只能包含一个 `policy` 对象，对象后面不能再带其他内容。
- `policy` 支持 `phases`，以及可选的 `_meta`、`deprecated` 和 `error_notification`。也可以用 `states` 代替 `phases`，但两者不能同时出现。`default_state`、`user`、`policy_id` 等内部存储字段不能提交到该接口。
- 每个阶段支持 `min_age` 和必填的 `actions` 对象，`actions` 可以为空。字段不能重复，同一动作或参数的两种名称也不能同时使用。例如，`allocate` 和 `allocation` 不能并存，rollover 中的 `max_age` 和 `min_index_age` 也不能并存。
- `_meta` 必须是对象，可以包含嵌套对象、数组和 `null`。`deprecated` 必须是布尔值，用于标记策略已弃用，策略仍会继续执行。更新时省略这两个字段会移除原值。使用前须将所有节点升级到正式的 Easysearch 3.0.0 或更新版本，早期未包含该功能的 3.0 开发包无法使用。
- 支持 `hot`、`warm`、`cold`、`delete` 四个阶段，按此顺序执行。配置 `frozen` 或未知阶段时，请求返回 HTTP 400。每个阶段开始执行动作前都会检查 `min_age`，包括策略的首个阶段。省略 `min_age` 或设置为 `0ms` 时，无需等待年龄条件。可以只配置一个带 `min_age` 的 `delete` 阶段，见[删除操作](#delete)。
- 动作不支持自定义 `retry.count`、`retry.backoff`、`retry.delay`。部分失败会由系统自动重试，也可以通过手动重试接口恢复。
- `/_ilm/explain` 返回的 `state`、`action`、`step`、`retry_info`、`info` 等字段用于查看执行状态，不能写入策略配置。

```json
PUT _ilm/policy/my_lifecycle
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_age": "7d",
            "max_size": "50gb",
            "max_docs": 100000000
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "30d",
        "actions": {
          "forcemerge": {
            "max_num_segments": 1
          },
          "allocate": {
            "require": {
              "box_type": "warm"
            }
          },
          "set_priority": {
            "priority": 50
          }
        }
      },
      "delete": {
        "min_age": "90d",
        "actions": {
          "wait_for_snapshot": {
            "policy": "daily-backup"
          },
          "delete": {}
        }
      }
    }
  }
}
```

> **操作名称映射**：策略中使用的 ES 兼容名称会自动映射到内部操作名：
> - `set_priority` → `index_priority`
> - `allocate` → `allocation`
> - `forcemerge` → `force_merge`
> - `readonly` → `read_only`

普通策略中的标准动作按下表顺序执行。调整 JSON 中的字段顺序不会改变执行顺序。系统只执行已配置的动作，也允许阶段使用空的 `actions`。

| 阶段 | 允许的标准动作及执行顺序 |
| --- | --- |
| `hot` | `set_priority` → `rollover` → `readonly` → `shrink` → `forcemerge` |
| `warm` | `set_priority` → `readonly` → `allocate` → `shrink` → `forcemerge` |
| `cold` | `set_priority` → `readonly` → `allocate` |
| `delete` | `wait_for_snapshot` → `delete` |

在 `hot` 阶段使用标准动作 `readonly`、`shrink` 或 `forcemerge` 时，必须同时配置 `rollover`。标准动作必须放在表中允许的阶段，参数要求见本页对应动作的说明。

使用 Easysearch 内部动作名的旧策略仍可使用原来的组合。例如，`read_only` 可以单独放在 `hot` 阶段。普通策略混用标准动作、内部动作名和扩展动作时，适用于该阶段的标准动作及其内部名称按上表的相对顺序执行，扩展动作保留原有位置。

含 `snapshot.searchable: true` 的策略按配置中的书写顺序执行，后续动作还需遵守[可搜索快照的限制](#automatic-searchable-snapshot)。

升级后，已保存策略的动作顺序会保留。使用同名 PUT 更新时，如果阶段配置没有改变，仍沿用原来的执行顺序和阶段转换条件。新建策略或修改阶段、动作、年龄时，才采用上述规则。如果修改了当前阶段的动作结构，正在执行的索引会继续按原配置完成当前阶段，后续阶段再使用新配置。

---

### 应用策略到索引模板

要让策略自动生效，需要在索引模板中指定策略名称和滚动索引的别名。

```json
PUT /_index_template/my_template
{
  "index_patterns": ["log-test-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "my_lifecycle",
      "index.lifecycle.rollover_alias": "log-test"
    }
  }
}
```

#### 创建初始写入索引

设置策略后，需要手动创建第一个托管索引并将其指定为写入索引。索引名称必须匹配模板模式且以数字结尾（后续 rollover 会自动递增）。

```json
PUT /log-test-000001
{
  "aliases": {
    "log-test": {
      "is_write_index": true
    }
  }
}
```

---

### 获取策略 {#get-policy}

单个策略、多个策略的查询方式，以及旧响应格式的用法，见[查询策略](./ilm-api.md#get-policy)。

### 获取所有策略 {#list-policies}

完整列表及旧分页参数见[列出策略](./ilm-api.md#list-policies)。

### 更新策略 {#update-policy}

更新参数和响应，以及更新对正在执行的索引有何影响，见[策略名称与更新参数](./ilm-api.md#put-policy)。需要更换策略 ID 时，使用[变更索引策略](#change-policy)。

### 删除策略 {#delete-policy}

删除请求的用法，以及策略仍被索引或任务引用时的处理方式，见[删除策略](./ilm-api.md#delete-policy)。

---

## 索引策略管理 API

### 将策略应用到索引 {#add-policy}

将指定策略应用到一个或多个索引。

#### 请求

```
POST /_ilm/add/{index}
```

| 参数    | 描述                               | 类型     | 是否必需 |
| ------- | ---------------------------------- | -------- | -------- |
| `index` | 索引名称，支持逗号分隔的多个索引。   | `string` | 是       |

#### 请求体

```json
{
  "policy_id": "my_lifecycle"
}
```

#### 响应示例

```json
{
  "updated_indices": 3,
  "failures": false,
  "failed_indices": []
}
```

---

### 移除索引策略 {#remove-policy}

从指定索引上移除生命周期策略。3.0.0 的标准请求、索引选项和响应见[解绑索引和删除策略](./ilm-api.md#remove-delete)。

旧接口 `POST /_ilm/remove/{index}` 已标记为 Deprecated，仍可使用，响应包含 `updated_indices`、`failures` 和 `failed_indices`。脚本改用 `POST /{index}/_ilm/remove` 后，需要按 `has_failures` 和 `failed_indexes` 读取结果。标准接口还会清除索引的 `index.lifecycle.name` 设置。

#### 旧版 Remove 请求与响应示例（Deprecated）

以下示例供维护旧脚本时对照。新脚本请使用[标准 Remove 接口](./ilm-api.md#remove-delete)。

```http
POST /_ilm/remove/log-test-000001
```

成功解绑一个索引时，旧接口返回以下结果。

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

---

### 变更索引策略 {#change-policy}

将索引当前的策略替换为新策略。

#### 请求

```
POST /_ilm/change_policy/{index}
```

#### 请求体

```json
{
  "policy_id": "new_lifecycle_policy",
  "state": "warm",
  "include": [
    { "state": "hot" }
  ],
  "is_safe": false
}
```

| 参数        | 描述                                      | 类型     | 是否必需 |
| ----------- | ----------------------------------------- | -------- | -------- |
| `policy_id` | 要切换到的新策略 ID。                       | `string` | 是       |
| `state`     | 切换后索引在新策略中的目标状态。             | `string` | 否       |
| `include`   | 按当前状态过滤要变更的索引。                 | `array`  | 否       |
| `is_safe`   | 是否为安全切换。                            | `boolean`| 否       |

#### 响应示例

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

---

### 查看索引策略状态 {#explain}

获取索引的当前生命周期管理状态。支持使用索引模式匹配多个索引。

3.0.0 的标准请求、过滤选项和响应见[查询索引进度](./ilm-api.md#explain)。

#### 扩展 Explain 接口（Deprecated）

查询索引进度请优先使用 `GET /{index}/_ilm/explain`，结果放在 `indices` 对象中。依赖 `show_policy`、原有分页或内部执行详情的脚本可以继续使用下面的旧入口。

#### 请求

```
GET /_ilm/explain/{index}
```

#### 查询参数

| 参数               | 描述                    | 类型      | 默认值                 |
| ------------------ | ----------------------- | --------- | ---------------------- |
| `show_policy`      | 是否在响应中包含完整策略。 | `boolean` | `false`                |
| `validate_action`  | 是否包含操作验证结果。     | `boolean` | `false`                |
| `local`            | 是否使用本地集群状态。     | `boolean` | `false`                |
| `size`             | 每页返回数量。            | `int`     | `20`                   |
| `from`             | 分页起始偏移量。          | `int`     | `0`                    |
| `sortField`        | 排序字段。               | `string`  | `managed_index.index`  |
| `sortOrder`        | 排序方向。               | `string`  | `asc`                  |
| `queryString`      | 搜索过滤条件。            | `string`  | `*`                    |

#### 请求示例

```
GET /_ilm/explain/log-test*
```

#### 响应示例

```json
{
  "log-test-000003": {
    "index.lifecycle.name": "my_lifecycle",
    "index": "log-test-000003",
    "index_uuid": "58YtMBxaRcGBvOhHcJwQ5w",
    "policy_id": "my_lifecycle",
    "policy_seq_no": -2,
    "policy_primary_term": 0,
    "rolled_over": false,
    "index_creation_date": 1682060631245,
    "state": {
      "name": "hot",
      "start_time": 1682060706227
    },
    "action": {
      "name": "rollover",
      "start_time": 1682060764614,
      "index": 0,
      "failed": false,
      "consumed_retries": 0,
      "last_retry_time": 0
    },
    "step": {
      "name": "attempt_rollover",
      "start_time": 1682060764614,
      "step_status": "condition_not_met"
    },
    "retry_info": {
      "failed": false,
      "consumed_retries": 0
    },
    "info": {
      "message": "Pending rollover of index [index=log-test-000003]",
      "conditions": {
        "min_index_age": {
          "condition": "7d",
          "current": "2.2m",
          "creationDate": 1682060631245
        },
        "min_size": {
          "condition": "50gb",
          "current": "0b"
        },
        "min_doc_count": {
          "condition": 100000000,
          "current": 0
        }
      }
    },
    "enabled": true
  },
  "total_managed_indices": 1
}
```

---

### 重试失败操作 {#retry}

当托管索引上的生命周期管理操作执行失败时，使用此 API 手动触发重试。

该接口面向运行时 managed-index 状态，而不是策略定义本身。通常可结合 `/_ilm/explain/{index}` 中的 `state`、`action`、`step`、`retry_info` 和 `info` 字段来判断失败位置。

动作失败后的处理方式如下。

- 系统会对部分失败场景执行默认自动重试。
- 当索引已经停留在失败状态，或需要在修复外部依赖后重新推进时，可以手动重试。
- 该接口不表示 `_ilm/policy` 支持为某个 action 自定义 `retry.count`、`retry.backoff` 或 `retry.delay`。

3.0.0 的标准请求、批量选项和响应见[重试失败动作](./ilm-api.md#retry)。

#### 旧入口（Deprecated）

重试失败动作请使用 `POST /{index}/_ilm/retry`，并检查响应中的 `acknowledged` 和 `failed_indexes`。需要通过请求体的 `state` 指定重试状态时，可以继续使用下面的旧接口。

```
POST /_ilm/retry/{index}
```

#### 旧入口请求体（可选）

```json
{
  "state": "hot"
}
```

指定 `state` 可以让索引从特定状态重新开始执行。

#### 旧入口响应示例

```json
{
  "updated_indices": 1,
  "failures": false,
  "failed_indices": []
}
```

---

## 状态转换条件

在 Easysearch 内部 `states` 视图中，每个状态可以定义转换条件。当条件满足时，索引自动进入下一个状态。对于 `_ilm/policy` 的 `phases` 写法，这些条件通常由后续 phase 的 `min_age` 推导而来。

普通 `phases` 策略通过 `min_age` 控制进入阶段前的等待时间。年龄的起算时间按以下顺序确定。

1. 设置了 `index.lifecycle.origination_date` 时，使用该时间。
2. 未设置该参数，且索引已完成 rollover 时，使用对应 rollover 操作记录的时间。
3. 索引尚未 rollover 时，使用索引创建时间。

例如，一个已创建 30 天的索引刚完成 rollover，要进入 `min_age: "7d"` 的后续阶段，仍需从这次 rollover 起再等 7 天。

设置 `rollover_skip` 跳过动作时，如果尚未发生 rollover，仍从创建时间计龄。如果 rollover 已完成，只是 ILM 还未保存结果，系统会使用该次 rollover 已记录的实际时间，手动重试也遵守这一规则。保存后的 rollover 时间会保留，重复调度、PUT 策略或修改 rollover 别名设置都不会将它重置。

后续阶段通常在前一阶段结束时等待年龄条件满足。进入某个阶段后，在开始执行动作前还会再次检查年龄，包括策略的首个阶段。等待期间不会创建动作，也不会消耗重试次数。

旧 Explain 的 `state` 可能已经显示 `delete`，但索引仍在等待年龄条件。如果此时没有 `action` 和 `step`，且 `info.required_age` 提示所需年龄，说明删除动作尚未开始。

rollover 动作自身的 `max_age` 始终从索引创建时间计算。[可搜索快照阶段](#automatic-searchable-snapshot)也使用源索引创建时间计算年龄。

`index.lifecycle.origination_date` 使用 UTC epoch 毫秒时间戳，允许为 `0`，默认值 `-1` 表示未指定。该设置支持动态更新或移除。

也可以设置 `index.lifecycle.parse_origination_date: true`，让系统在首次初始化生命周期时，从 `前缀-yyyy.MM.dd` 或 `前缀-yyyy.MM.dd-数字序号` 格式的索引名中提取日期，并将当天 UTC 零点写入 `origination_date`。例如，下面的设置会使用索引名中的 `2024.02.29`。

```json
PUT /events-2024.02.29-000001/_settings
{
  "index.lifecycle.parse_origination_date": true
}
```

如果已经设置了 `origination_date`，系统优先使用该时间，索引名无需满足上述格式。日期只在首次初始化时解析。索引名或日期不合法时，初始化会等待并提示原因，修正设置后即可继续。

各阶段的非零 `min_age` 必须按 `hot` → `warm` → `cold` → `delete` 依次增大或保持相等。省略或设置为 `0ms` 的阶段不参与比较。例如，`hot: 10d`、`warm: 0ms`、`cold: 5d` 会被拒绝，因为 cold 的 5 天小于 hot 的 10 天。包含 rollover 的策略也遵守此规则。

通过 PUT 更新年龄后，尚未开始动作的阶段会在能安全应用新配置时使用新年龄。普通阶段的动作已经开始时，会继续执行。可搜索快照阶段每次执行前都会检查年龄，因此提高 `min_age` 后可能重新等待。

#### 旧策略升级注意事项

上述年龄检查要求集群所有节点都使用正式的 Easysearch 3.0.0 或更新版本，早期未包含计龄修复的 3.0 开发包无法提供完整检查。

旧版本保存普通策略时，可能没有保存首阶段的年龄配置。遇到这种情况，需要用原始 `phases` 重新 PUT 策略。尚未开始动作的索引会在后续调度中尝试应用年龄条件，已经开始的普通动作会继续执行。已删除的数据需要通过备份恢复。未配置年龄的原生 `states` 策略沿用原来的阶段转换条件。

如果旧记录只有 `rolled_over: true`，却缺少可靠的 rollover 时间，系统会尝试从对应 rollover 操作的记录中补齐。无法确认时间时，尚未开始、且配置了非零年龄的普通阶段会继续等待，已经开始的普通动作会继续执行。

| 条件                | 描述                       | 类型     | 示例        |
| ------------------- | -------------------------- | -------- | ----------- |
| `min_index_age`     | 原生自定义状态中的最小索引年龄，从索引创建时间计算。 | `string` | `"30d"`     |
| `min_doc_count`     | 索引的最小文档数量（须 >0）。 | `long`   | `1000000`   |
| `min_size`          | 索引的最小大小（须 >0）。    | `string` | `"50gb"`    |
| `min_rollover_age`  | 自上次 rollover 以来的最小时间。| `string` | `"7d"`    |
| `cron`              | 基于 cron 表达式的时间条件。  | `object` | 见下方       |

---

## 操作参考

当前文档中的 action 示例主要说明可写入 `_ilm/policy` 的策略字段。通用运行时重试通过系统内部机制处理，也可使用 `POST /{index}/_ilm/retry` 手动触发，不作为策略 DSL 的通用可配置项公开。

对于 `_ilm/policy` 的 `phases` 兼容写法，当前文档仅列出各 action 自身支持的字段。返回结构或内部 `states` 视图中出现的附加字段，不应直接视为可写回策略的通用参数。

> **操作名称兼容性**：在 phases 格式中，可以使用 ES 兼容名称（左列）；在 states 格式中，使用内部名称（右列）：
>
> | ES 兼容名称      | 内部名称         |
> | ---------------- | ---------------- |
> | `set_priority`   | `index_priority` |
> | `allocate`       | `allocation`     |
> | `forcemerge`     | `force_merge`    |
> | `readonly`       | `read_only`      |

---

### rollover

当现有索引满足指定的滚动条件时，将写入目标切换到新索引。

滚动目标可以是数据流或索引别名。当目标为数据流时，新索引将变为数据流的写索引，并且其代数将递增。

如果要滚动索引别名，别名及其写索引必须满足以下条件：

- 索引名称必须符合模式 `^.*-\d+$`，例如 `my-index-000001`。
- 必须将 `index.lifecycle.rollover_alias` 配置为要滚动的别名。
- 索引必须是别名的写索引。

| 参数                     | 描述                                            | 类型     | 是否必需 |
| ------------------------ | ----------------------------------------------- | -------- | -------- |
| `min_size` / `max_size`  | 当索引主分片总大小达到此值时触发滚动（不含副本）。  | `string` | 否       |
| `min_doc_count` / `max_docs` | 当索引文档数达到此值时触发滚动（不含副本和未刷新文档）。| `long` | 否   |
| `min_index_age` / `max_age`  | 当索引年龄达到此值时触发滚动。                    | `string` | 否       |
| `min_primary_shard_size` / `max_primary_shard_size` | 当最大主分片大小达到此值时触发滚动。| `string` | 否 |
| `max_primary_shard_docs` | 任意主分片的文档数达到此值时满足触发条件。| `long` | 否 |
| `min_docs` | 主分片文档总数至少达到此值才允许滚动。| `long` | 否 |
| `min_age` | 从索引创建开始计时，到达此值才允许滚动。| `string` | 否 |
| `min_primary_shard_docs` | 最大主分片的文档数至少达到此值才允许滚动。| `long` | 否 |

> 每对参数中，左侧是内部名称，右侧是 ES 兼容别名。两种写法均可使用。

至少一个触发条件满足，且所有已配置的最低门槛都满足时，ILM 才会执行 rollover。配置最低门槛时，还必须配置至少一个触发条件。例如，`max_primary_shard_docs: 1000` 和 `min_docs: 2000` 表示至少一个主分片有 1000 条文档，且所有主分片合计至少有 2000 条文档，才允许滚动。

旧参数 `min_size`、`min_primary_shard_size` 仍作为触发条件使用。使用新增的四个条件前，需要将所有节点升级到支持这些条件的 Easysearch 3.0.0 或更新版本。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "50gb",
            "max_age": "7d",
            "max_docs": 100000000
          }
        }
      }
    }
  }
}
```

---

### set_priority / index_priority

设置索引的优先级，用于节点恢复后的索引恢复顺序。优先级高的索引先恢复。

| 参数       | 描述                       | 类型  | 是否必需 | 验证        |
| ---------- | -------------------------- | ----- | -------- | ----------- |
| `priority` | 索引优先级，值越大越优先。显式传入 `null` 清除 `index.priority`，恢复默认优先级。 | `int` 或 `null` | 是 | 整数须 ≥ 0 |

清除优先级要求所有节点使用支持该参数的 Easysearch 3.0 或更新版本。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "actions": {
          "set_priority": {
            "priority": 50
          }
        }
      }
    }
  }
}
```

---

### forcemerge / force_merge

通过合并 Lucene 段（segment）来减少段的数量，优化查询性能。此操作在合并前会自动将索引设置为 `read_only` 状态。

**执行步骤**：设置只读 → 执行 force merge → 等待合并完成（共 3 步）。

| 参数               | 描述                       | 类型  | 是否必需 | 验证       |
| ------------------ | -------------------------- | ----- | -------- | ---------- |
| `max_num_segments` | 每个分片合并后的目标段数量。 | `int` | 是       | 必须 > 0   |

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "forcemerge": {
            "max_num_segments": 1
          }
        }
      }
    }
  }
}
```

---

### readonly / read_only

将托管索引设置为只读，即 `index.blocks.write` 设为 `true`。

> **注意**：此设置不会阻止索引刷新（refresh）操作。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "readonly": {}
        }
      }
    }
  }
}
```

---

### read_write

将托管索引设置为可读写状态，撤消 `read_only` 操作的效果。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "read_write": {}
        }
      }
    }
  }
}
```

---

### replica_count

设置索引的副本分片数量。

| 参数                 | 描述                   | 类型  | 是否必需 | 验证       |
| -------------------- | ---------------------- | ----- | -------- | ---------- |
| `number_of_replicas` | 要设置的副本分片数量。   | `int` | 是       | 必须 ≥ 0   |

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "replica_count": {
            "number_of_replicas": 1
          }
        }
      }
    }
  }
}
```

---

### allocate / allocation

将索引分配到具有特定属性集的节点上。例如，将 `require` 设置为 `{ "box_type": "warm" }`，可以将索引数据迁移到 warm 类型节点。

| 参数       | 描述                                       | 类型     | 是否必需   | 默认值  |
| ---------- | ------------------------------------------ | -------- | ---------- | ------- |
| `require`  | 索引**必须**分配到具有所有指定属性的节点。    | `object` | 条件必需 ¹ | `{}`    |
| `include`  | 索引可以分配到具有**任一**指定属性的节点。    | `object` | 条件必需 ¹ | `{}`    |
| `exclude`  | 索引**不会**分配到具有**任一**指定属性的节点。 | `object` | 条件必需 ¹ | `{}`    |
| `number_of_replicas` | 每个主分片的副本数，必须 ≥ 0。 | `int` | 条件必需 ¹ | 保留当前值 |
| `wait_for` | 历史参数。动作在索引设置更新收到确认后完成。 | `boolean`| 否 | `false` |

> ¹ 至少指定一个非空过滤条件或 `number_of_replicas`。两者同时配置时，系统会在同一次更新中写入过滤条件和副本数。使用该副本参数前，须将所有节点升级到支持它的 Easysearch 3.0.0 或更新版本。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "allocate": {
            "require": {
              "box_type": "warm"
            }
          }
        }
      },
      "cold": {
        "actions": {
          "allocate": {
            "include": {
              "box_type": "cold,frozen"
            },
            "number_of_replicas": 1
          }
        }
      }
    }
  }
}
```

---

### close

关闭托管索引。关闭的索引仍然存在于磁盘上，但不消耗 CPU 或内存资源，也不能被读取、写入或搜索。

如果需要长期保留数据但短期内无需搜索，且磁盘空间充足，关闭索引是一个好选择。需要时可以重新打开，比从快照恢复更简便。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "cold": {
        "actions": {
          "close": {}
        }
      }
    }
  }
}
```

---

### open

打开一个已关闭的托管索引，恢复其读写和搜索能力。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "open": {}
        }
      }
    }
  }
}
```

---

### delete

删除托管索引，将其从集群中完全移除。

| 参数              | 描述                                                   | 类型     | 是否必需 | 验证               |
| ----------------- | ------------------------------------------------------ | -------- | -------- | ------------------ |
| `timestamp_field` | 用于判断索引数据年龄的时间戳字段。须与 `min_data_age` 配对使用。| `string` | 否 ¹     | —                  |
| `min_data_age`    | 索引中最新数据的最小年龄要求。须与 `timestamp_field` 配对使用。 | `string` | 否 ¹     | 必须以天为单位（`d`），最小 `1d` |

> ¹ `timestamp_field` 和 `min_data_age` 必须同时指定或同时省略。

当两个参数都指定时，系统会：
1. 查询索引中按指定时间戳字段排序的最新文档。
2. 计算最新文档时间与当前时间的差值。
3. 仅当差值 ≥ `min_data_age` 时才执行删除。

这种机制可以防止意外删除仍在活跃使用的数据。

**基本用法**：

仅定义 `delete` 阶段，等待索引自创建起满 `30d` 后开始删除。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

**带条件检查的删除**：

```json
PUT _ilm/policy/conditional_delete_policy
{
  "policy": {
    "phases": {
      "delete": {
        "min_age": "30d",
        "actions": {
          "delete": {
            "timestamp_field": "@timestamp",
            "min_data_age": "90d"
          }
        }
      }
    }
  }
}
```

上面的示例中，即使索引满足了 30 天的 `min_age` 条件进入删除阶段，也只有当索引中最新的文档（基于 `@timestamp` 字段）已经至少 90 天未更新时，才会执行实际的删除操作。

---

### snapshot {#snapshot}

将索引创建为快照备份，或在备份后自动挂载为[可搜索快照]({{< relref "/docs/features/data-retention/searchable-snapshot" >}})。

省略 `searchable` 或设为 `false` 时，系统创建快照并等待完成。

设置 `searchable: true` 后，系统依次检查归档条件、禁止源索引写入、创建完整快照、挂载冷索引、校验数据，最后将读别名从源索引切换到冷索引。需要在归档后删除本地源索引时，还需配置后续的 `delete` 动作。

| 参数         | 描述                               | 类型     | 是否必需 |
| ------------ | ---------------------------------- | -------- | -------- |
| `repository` | 已注册的快照仓库名称。               | `string` | 是       |
| `snapshot`   | 快照名称。支持 Mustache 模板变量。    | `string` | 是       |
| `searchable` | 是否将快照自动挂载为冷索引并切换读别名，默认 `false`。 | `boolean` | 否 |

普通备份示例：

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "cold": {
        "actions": {
          "snapshot": {
            "repository": "my_repository",
            "snapshot": "{{ctx.index}}"
          }
        }
      }
    }
  }
}
```

#### 自动归档的前提 {#searchable-snapshot-prerequisites}

启用自动挂载前，需要满足以下条件。

- 集群所有节点都已升级到支持此功能的 Easysearch 3.0.0 或更新版本。
- 已注册支持快照搜索的可写仓库，可以使用文件系统仓库 `fs` 或对象存储仓库 `s3`，包括兼容 S3 的 MinIO。
- 至少有一个具备 `search` 角色的节点。

仓库和凭据的配置见[可搜索快照前置条件]({{< relref "/docs/features/data-retention/searchable-snapshot#前置条件" >}})。

自动归档需要创建新快照，因此仓库必须可写。使用 `fs` 时，相关 master、data 和 search 节点需要配置 `path.repo`，并能访问同一共享目录。仓库目录应独立于源索引数据目录。删除源索引后，仓库中的快照和搜索缓存仍会占用磁盘空间。

待归档的源索引必须是已打开的普通本地索引，至少有一个读别名，并且已不再是任何别名的写入索引。

系统索引、隐藏索引、数据流后备索引、已挂载的快照索引、CCR 跟随索引，以及仍被 Rollup 作业引用的源索引无法自动归档。使用 CCR 时，还需确认远端没有跟随索引依赖待归档的源索引。

每个策略只允许配置一个 `searchable: true` 的 snapshot 动作。修改源数据的动作需要安排在它之前。该动作之后只能再配置一个 `delete`，也可以直接结束策略。

#### 配置自动挂载和删源 {#automatic-searchable-snapshot}

以下示例使用已注册的 `my-repo` 仓库。索引先执行 rollover，创建满 7 天后进入 cold 阶段。归档校验和别名切换成功后，系统删除本地源索引。`7d` 可以按需要调整。

```json
PUT /_ilm/policy/logs-to-s3
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "1d",
            "max_size": "50gb"
          }
        }
      },
      "cold": {
        "min_age": "7d",
        "actions": {
          "snapshot": {
            "repository": "my-repo",
            "snapshot": "archive-{{ctx.index}}",
            "searchable": true
          },
          "delete": {}
        }
      }
    }
  }
}
```

这里的 `min_age` 从**源索引创建时间**开始计算。满 7 天后，还需等待调度和归档步骤完成，读别名才会切换。由于索引中的文档可能是在不同时间写入的，归档时较晚写入的文档可能还不足 7 天。如果业务要求每条文档都保留足够的热存储时间，需要按文档时间划分索引，并安排迟到数据的写入位置。

即使策略只配置了 `cold` 阶段，也会先等待 `min_age` 条件满足，再开始动作。等待年龄时，源索引的写入设置会保留，也不会创建快照。可搜索快照阶段每次执行前都会检查年龄，通过 PUT 提高 `min_age` 后可能继续等待。

在索引模板中绑定策略，并为每一代热索引添加读别名。

```json
PUT /_index_template/logs-hot
{
  "index_patterns": ["logs-hot-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 1,
      "index.lifecycle.name": "logs-to-s3",
      "index.lifecycle.rollover_alias": "logs-write"
    },
    "aliases": {
      "logs-read": { "is_write_index": false }
    }
  }
}
```

创建第一代写索引，并将其设置为 `logs-write` 的写入目标。后续由 rollover 更新写入目标。

```json
PUT /logs-hot-000001
{
  "aliases": {
    "logs-write": { "is_write_index": true }
  }
}
```

通过 `logs-write` 写入，通过 `logs-read` 查询。rollover 后，新数据写入新一代热索引，旧索引才具备归档条件。

归档成功时，系统会在同一次别名更新中，将 `logs-read` 中的旧索引替换为冷索引，保留其他热索引。业务继续通过 `logs-read` 查询，既能读到热数据，也能读到归档数据，还能避免同时查询源索引和冷索引造成重复结果。

```json
POST /logs-read/_search?allow_partial_search_results=false
{
  "query": { "match_all": {} },
  "track_total_hits": true
}
```

设置 `allow_partial_search_results=false` 后，冷分片不可用时查询会返回错误，方便调用方识别结果不完整的情况。

#### 源索引和冷索引的保留方式

- 如需保留本地源索引，从上例中移除 `delete`。归档完成后，源索引保持只读，并从原读别名中移除。通过读别名查询会读到冷索引和其他热索引。
- 如需删除本地源索引，保留 `delete: {}`。系统会在快照完整、冷索引校验成功、别名已切换且删除检查通过后，才删除源索引。`timestamp_field`、`min_data_age` 等[删除条件](#delete)也会影响实际删除时间。
- 新建冷索引默认设置 `index.number_of_replicas=0`、`index.auto_expand_replicas=false`，至少需要一个能承载冷分片的 `search` 节点。热索引保留原副本设置。用户后来调整了冷索引的副本数时，重复执行挂载会保留该设置。
- 冷索引和仓库快照会继续保留，其最终删除时间需要另行管理。只要快照仍被挂载的冷索引引用，系统就会拒绝删除该快照。配置对象存储生命周期规则时，也需要保留被引用的快照文件。

系统会将冷索引命名为 `cold-<源索引名>-<源UUID摘要>`，并在快照名称模板展开后附加本次迁移的标识。可以通过 Explain 或快照仓库查询实际名称。请让系统创建冷索引，手工预建同名索引会影响归档。

冷索引会关闭自动生命周期管理，避免再次执行源策略。源索引删除后，如果仍有查询正在使用它，相关文件可能稍后才释放。`search` 节点也需要本地磁盘保存元数据和查询缓存。

#### 权限要求 {#searchable-snapshot-permissions}

可以使用具备相应[角色权限]({{< relref "/docs/operations/security/access-control/users-roles" >}})的业务账号执行归档。S3 仓库的访问凭据需要在节点的 S3 客户端中配置，策略执行用户还需要下表中的权限。

| 范围 | 需要的权限 |
| --- | --- |
| 策略管理 | 创建或更新策略、绑定索引、查看 Explain，以及按需使用 retry、remove、change_policy 的权限 |
| 快照操作 | 查询仓库、创建和查询快照、restore，可通过 `manage_snapshots` 权限组配置 |
| 源索引 | 统计、完整读取、设置写入保护、refresh、flush、别名管理，配置删源时还需删除权限 |
| 冷索引及别名 | 创建、写入和完整读取冷索引，以及切换涉及的别名和其他成员索引的相应权限 |

例如，源索引为 `logs-hot-*` 时，还需要授权访问 `cold-logs-hot-*`、`logs-read`、`logs-write` 和别名涉及的索引。

执行归档的用户必须能完整读取源索引和冷索引。如果对这两个索引的读取受到文档级安全（DLS）、字段级安全（FLS）或字段掩码限制，系统无法完成数据一致性校验，会拒绝迁移。业务查询用户可以单独配置读取权限。

归档过程中，系统会重新检查策略角色的当前权限，撤回权限可能导致后续步骤失败。外部身份认证和用户组成员更新仍按原有机制处理。读取 `audit_log` 及其后备索引需要另行授权。

#### 查看进度和恢复失败 {#searchable-snapshot-recovery}

```http
GET /_ilm/explain/logs-hot-000001
```

查看 `step.step_status`、`info`、`migration` 和 `phase_execution` 可以了解当前进度。`condition_not_met` 表示仍在等待，例如索引尚未达到指定年龄、没有可用的并发名额或分片尚未就绪。某个步骤显示 `completed` 后，还需查看后续步骤和迁移状态。

| 观察结果 | 处理方式 |
| --- | --- |
| 别名尚未切换，归档等待或失败 | 源数据和已设置的写入保护会保留。根据 `info` 检查仓库、权限、分片分配或并发名额 |
| 别名已切换，源索引尚未删除 | 读别名已经指向冷索引。检查删除年龄条件、权限，以及冷分片是否就绪 |
| 操作已失败 | 先修复失败原因，再对源索引调用下方 retry。只 PUT 更新策略无法恢复失败动作 |
| 源索引已删除 | 对源索引调用 Explain 会返回 404。可通过读别名查询数据，或检查冷索引设置和对应快照 |

```http
POST /logs-hot-000001/_ilm/retry
```

重试时，系统会先检查本次迁移已有的快照和冷索引，再继续执行。状态为 `FAILED` 或 `PARTIAL` 的快照无法通过校验。请保留仍被迁移引用的快照，并由系统处理目标索引，手工覆盖、删除快照或创建同名目标可能使迁移无法继续。

移除或更换策略后，已经切换的别名、源索引的写入保护和快照引用仍会保留。操作前应先查看迁移状态，确认需要怎样处理这些资源。

同一策略的更新按[更新策略](#update-policy)的规则在后续调度中生效。确认归档完成时，需要检查迁移状态、读别名的实际查询结果，以及源索引是否按配置保留或删除。

---

### shrink

将索引缩小到更少的主分片数量。

**执行步骤**：迁移分片 → 等待迁移完成 → 执行缩小 → 等待缩小完成（共 4 步）。

必须指定以下三个参数中的**恰好一个**来确定目标分片数：

| 参数                            | 描述                                      | 类型     | 验证                    |
| ------------------------------- | ----------------------------------------- | -------- | ----------------------- |
| `number_of_shards` / `num_new_shards` | 目标主分片数。PUT 时任选一种名称，查询时显示 `num_new_shards`。 | `int` | 必须 > 0 |
| `max_shard_size`                | 按源索引主分片和副本的总存储大小推算目标分片数。 | `string` | 必须 > 0                |
| `percentage_of_source_shards`   | 目标分片数为原分片数的百分比。               | `double` | 必须 > 0.0 且 < 1.0     |

| 可选参数                     | 描述                                                  | 类型     | 默认值 |
| ---------------------------- | ----------------------------------------------------- | -------- | ------ |
| `target_index_name_template` | 目标索引名称模板（Mustache 格式，语言须为 `mustache`）。 | `object` | 无     |
| `aliases`                    | 新索引的别名列表。                                      | `array`  | 无     |
| `force_unsafe`               | 是否允许不安全缩小。                                    | `boolean`| 无     |

目标主分片数建议选择源主分片数的因数，并小于源主分片数。例如，8 个主分片可缩小为 2 个或 4 个。如果指定为 3，Easysearch 会选择 2 个。缩小完成后，源索引会保留，并恢复动作前的写入设置。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "shrink": {
            "number_of_shards": 1
          }
        }
      }
    }
  }
}
```

**按最大分片大小缩小**：

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "shrink": {
            "max_shard_size": "50gb"
          }
        }
      }
    }
  }
}
```

---

### alias

管理索引别名。可以在生命周期操作中添加或移除别名。

| 参数      | 描述                                    | 类型    | 是否必需 |
| --------- | --------------------------------------- | ------- | -------- |
| `actions` | 别名操作列表，每个操作为 ADD 或 REMOVE。  | `array` | 是       |

> **注意**：别名操作中不能指定 `index`/`indices` 参数，操作自动应用于当前托管索引。

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "warm": {
        "actions": {
          "alias": {
            "actions": [
              {
                "add": {
                  "alias": "my-data-archive"
                }
              },
              {
                "remove": {
                  "alias": "my-data-active"
                }
              }
            ]
          }
        }
      }
    }
  }
}
```

---

### rollup

在生命周期中创建 Rollup 作业，将细粒度时序数据汇总为粗粒度数据。该动作先创建作业，再等待汇总完成。

`rollup` 动作必须包含 `ism_rollup` 对象。将下表中的作业参数放在 `ism_rollup` 内，直接写在 `rollup` 下会导致策略校验失败。

#### ILM Rollup 配置

作业配置包含以下字段。

| 参数 | 描述 | 类型 | 是否必需 | 验证 |
| --- | --- | --- | --- | --- |
| `description` | Rollup 作业描述。 | `string` | 是 | — |
| `target_index` | 保存汇总结果的目标索引名称。 | `string` | 是 | 不能为空，名称无需以 `rollup` 开头 |
| `page_size` | 每批处理的文档数。 | `int` | 是 | 1 ~ 10000 |
| `dimensions` | 维度定义列表。 | `array` | 是 | 第一个必须是 `date_histogram` |
| `metrics` | 指标聚合定义列表。 | `array` | 是 | — |

#### 按小时汇总主机指标

索引进入 `cold` 阶段后，以下策略按 `@timestamp` 划分小时区间，按 `host.name` 分组汇总各主机的 `cpu.usage` 指标。汇总数据写入 `hourly-metrics-rollup`，支持查询平均值、最大值和最小值。对于 `avg`，Rollup 保存总和与数值个数，查询时再计算平均值。

本例假设源索引中的字段映射如下。

- `@timestamp` 为 `date` 类型。
- `host.name` 为可聚合的 `keyword` 类型。
- `cpu.usage` 为数值类型。

```http
PUT /_ilm/policy/hourly-metrics-policy
{
  "policy": {
    "phases": {
      "cold": {
        "actions": {
          "rollup": {
            "ism_rollup": {
              "description": "Hourly rollup",
              "target_index": "hourly-metrics-rollup",
              "page_size": 1000,
              "dimensions": [
                {
                  "date_histogram": {
                    "source_field": "@timestamp",
                    "fixed_interval": "1h",
                    "timezone": "UTC"
                  }
                },
                {
                  "terms": {
                    "source_field": "host.name"
                  }
                }
              ],
              "metrics": [
                {
                  "source_field": "cpu.usage",
                  "metrics": [
                    { "avg": {} },
                    { "max": {} },
                    { "min": {} }
                  ]
                }
              ]
            }
          }
        }
      }
    }
  }
}
```

独立汇总作业的配置、管理和查询用法见[数据汇总]({{< relref "/docs/features/data-retention/rollup" >}})。

---

### wait_for_snapshot

删除索引前，等待指定的快照生命周期策略（SLM）成功创建一份包含当前索引的快照。这份快照的实际开始时间必须等于或晚于本次 `wait_for_snapshot` 动作的开始时间。早于该时间的快照无法满足删除条件。

该动作会等待 SLM 按自己的计划创建快照，因此需要开启 SLM 调度，并确保快照范围包含待删除的索引。如果用于检查的快照已被删除、无法读取或未包含当前索引，动作会失败并保留源索引。修正快照策略或仓库问题后，可通过 ILM 重试继续。

使用此检查前，需要将所有节点升级到 Easysearch 3.0.0。集群仍有 2.x 节点时，SLM 会继续按旧格式保存执行结果和清理状态。所有节点升级完成后，下一次成功创建快照时，才会保存新的快照核验信息。如果旧成功记录缺少这些信息，需要等待该 SLM 策略再次成功创建快照。

| 参数     | 描述                          | 类型     | 是否必需 |
| -------- | ----------------------------- | -------- | -------- |
| `policy` | 要等待的快照管理策略（SLM）名称。| `string` | 是       |

```json
PUT _ilm/policy/my_policy
{
  "policy": {
    "phases": {
      "delete": {
        "actions": {
          "wait_for_snapshot": {
            "policy": "daily-backup"
          },
          "delete": {}
        }
      }
    }
  }
}
```

---

## 手动移动 ILM 执行位置

要调整索引接下来执行的阶段、动作或步骤，参见[手动移动执行位置](./ilm-api.md#move)。

## 暂停和恢复 ILM

要查询集群调度状态、暂停或恢复 ILM，参见[查询、暂停和恢复 ILM](./ilm-api.md#operation-mode)。

## 完整示例

以下示例展示一个典型的多阶段生命周期策略，涵盖从数据摄入到归档删除的完整流程：

```json
PUT _ilm/policy/production_lifecycle
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": {
            "max_size": "50gb",
            "max_age": "7d",
            "max_docs": 100000000
          },
          "set_priority": {
            "priority": 100
          }
        }
      },
      "warm": {
        "min_age": "30d",
        "actions": {
          "forcemerge": {
            "max_num_segments": 1
          },
          "shrink": {
            "number_of_shards": 1
          },
          "allocate": {
            "require": {
              "box_type": "warm"
            }
          },
          "set_priority": {
            "priority": 50
          },
          "replica_count": {
            "number_of_replicas": 1
          }
        }
      },
      "cold": {
        "min_age": "90d",
        "actions": {
          "readonly": {},
          "allocate": {
            "require": {
              "box_type": "cold"
            }
          },
          "set_priority": {
            "priority": 0
          }
        }
      },
      "delete": {
        "min_age": "365d",
        "actions": {
          "wait_for_snapshot": {
            "policy": "nightly-backup"
          },
          "delete": {}
        }
      }
    }
  }
}
```

### 应用策略

```json
PUT /_index_template/production_logs
{
  "index_patterns": ["logs-prod-*"],
  "template": {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1,
      "index.lifecycle.name": "production_lifecycle",
      "index.lifecycle.rollover_alias": "logs-prod"
    }
  }
}
```

```json
PUT /logs-prod-000001
{
  "aliases": {
    "logs-prod": {
      "is_write_index": true
    }
  }
}
```

### 检查生命周期状态

```http
GET /_ilm/explain/logs-prod*?show_policy=true
```

3.0.0 的标准 Explain 用法见[查询索引进度](./ilm-api.md#explain)。

### 手动为已有索引添加策略

```json
POST /_ilm/add/old-logs-2024
{
  "policy_id": "production_lifecycle"
}
```


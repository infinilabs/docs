---
title: "Easysearch"
date: 0001-01-01
summary: "版本发布日志 #  这里是 INFINI Easysearch 历史版本发布的相关说明。
3.0.0 (2026-12-23) #  Breaking changes #   基于 Lucene 8 创建且符合兼容条件的历史索引在 3.0.0 中以只读方式打开，包括普通及 ZSTD 索引； 不支持继续写入、强制合并或 clone/split/shrink。进入 3.0.0 前，须完成停写、写保护、 flush 和分片副本一致性检查，并保留备份。需要继续写入时，应通过 Reindex 迁移到新建索引。 若需迁移历史系统索引，须在所有节点统一运行 2.5.1 或 2.5.2 时完成迁移，再进入 3.0.0。 该兼容能力不代表支持 1.15.x 集群直接滚动升级到 3.0.0，也不包含旧 k-NN 插件的 Lucene 7.x／Easysearch 1.x 历史向量格式。 1.15.x 集群的操作顺序见从 1.15.x 迁移到 3.0.0。 升级后本地集群状态会使用新格式。 3.0.0 能读取受支持的 2.x 版本保存的本地集群状态。新格式只用于节点本地的集群状态文件，现有索引无需为此重建。 一旦 3.0.0 写入新格式，就不能换回旧版本直接启动同一数据目录。升级前请保留可用备份，回退时使用升级前的备份。 升级准备见升级手册。 新建 OSQ HNSW 或 OSQ Disk 索引默认开启 index.mapping.exclude_source_vectors：物理 _source 不再重复保存向量， 搜索和 GET 等读取默认省略向量。Lucene 仍保留原精度向量供重排和恢复，需返回时显式设置 _source."
---


# 版本发布日志

这里是 INFINI Easysearch 历史版本发布的相关说明。

## 3.0.0 (2026-12-23)

### Breaking changes

- 基于 Lucene 8 创建且符合兼容条件的历史索引在 3.0.0 中以只读方式打开，包括普通及 ZSTD 索引；
  不支持继续写入、强制合并或 clone/split/shrink。进入 3.0.0 前，须完成停写、写保护、
  flush 和分片副本一致性检查，并保留备份。需要继续写入时，应通过 Reindex 迁移到新建索引。
  若需迁移历史系统索引，须在所有节点统一运行 2.5.1 或 2.5.2 时完成迁移，再进入 3.0.0。
  该兼容能力不代表支持 1.15.x 集群直接滚动升级到 3.0.0，也不包含旧 k-NN 插件的 Lucene 7.x／Easysearch 1.x 历史向量格式。
  1.15.x 集群的操作顺序见[从 1.15.x 迁移到 3.0.0]({{< relref "/docs/upgrade/migrate-1.15-to-3.0.md" >}})。
- **升级后本地集群状态会使用新格式。** 3.0.0 能读取受支持的 2.x 版本保存的本地集群状态。新格式只用于节点本地的集群状态文件，现有索引无需为此重建。
  一旦 3.0.0 写入新格式，就不能换回旧版本直接启动同一数据目录。升级前请保留可用备份，回退时使用升级前的备份。
  升级准备见[升级手册]({{< relref "/docs/upgrade/_index.md" >}})。
- 新建 OSQ HNSW 或 OSQ Disk 索引默认开启 `index.mapping.exclude_source_vectors`：物理 `_source` 不再重复保存向量，
  搜索和 GET 等读取默认省略向量。Lucene 仍保留原精度向量供重排和恢复，需返回时显式设置
  `_source.exclude_vectors: false` 或 URL 参数 `_source_exclude_vectors=false`。
  历史索引不会因升级自动切换这一存储语义，详见[OSQ HNSW 向量存储与取回]({{< relref "/docs/features/vector-search/osq-hnsw.md#向量存储与取回" >}})
  和[OSQ Disk 向量读取]({{< relref "/docs/features/vector-search/osq-disk.md#nested-与向量读取" >}})。
- 移除 Java High Level REST Client，不再发布原 `com.infinilabs:easysearch-client`；低层 REST client 和 sniffer 继续保留。
  使用 `RestHighLevelClient` 的应用需要迁移，详见[升级手册]({{< relref "/docs/upgrade/_index.md" >}})。
- 分词组件及 ICU 升级可能改变词项、位置和排序键；移除 `Kp`、`Lovins`、`German2` 等旧词干算法名称，
  修正 Jieba 重叠词的位置语义。使用相关分析器或 ICU 排序键的索引，应按业务数据评估重新索引，
  详见[分词与 ICU 排序键升级说明]({{< relref "/docs/upgrade/_index.md" >}})。
- `hybrid` 查询必须选择包含有效 `hybrid_ranker_processor` 的搜索管道；不支持的字段排序、`search_after`、
  `collapse`、scroll 和 rescore 组合会明确报错，详见[混合搜索排序处理器]({{< relref "/docs/features/query-dsl/search-pipelines/hybrid-ranker-processor.md" >}})。
- **ILM 滚动升级。** 升级期间，集群沿用 2.x 的策略格式，可继续通过 2.x 节点读取和更新策略。
  所有节点升到 3.0.0 后，即可切换到新版策略管理接口，并使用手动调整执行位置、暂停和恢复调度等功能。
  详见[滚动升级期间的 ILM 接口用法](../features/data-retention/ilm-api.md#rolling-upgrade)。
- **ILM 策略列表的响应格式。** 集群全部升级到 3.0.0 后，直接调用 `GET /_ilm/policy` 会返回一个对象，每个键都是一个策略名。2.5.2 在 `policies` 数组中返回列表。
  如果现有脚本从 `policies` 读取策略，可以改用 `GET /_ilm/policy?size=20&from=0`，继续按旧格式读取第一页。详见[列出策略](../features/data-retention/ilm-api.md#list-policies)。
- **ILM 删除策略的成功响应。** `DELETE /_ilm/policy/{policyID}` 的路径保持不变。2.5.2 的成功响应包含 `"result": "deleted"`，3.0.0 的标准接口改为返回 `{"acknowledged":true}`。
  依赖 `result` 字段的客户端和脚本需要更新成功判断，详见[删除策略](../features/data-retention/ilm-api.md#delete-policy)。
- **ILM 策略配置。** 保存策略时会检查阶段名称、动作是否放在允许的阶段，以及动作和参数是否重复配置。
  各阶段按固定顺序执行已配置的标准动作。例如，`hot` 阶段同时配置了 `rollover` 和设为只读时，会先切换到新写入索引，再将旧索引设为只读。
  详见[策略配置](../features/data-retention/ilm.md#create-policy)。
- **ILM 阶段年龄校验。** 2.5.2 可以保存 `warm.min_age: 30d`、`cold.min_age: 7d` 这样的策略。
  假设索引先走 `hot`，旧版会等 `hot` 完成且索引从创建起满 30 天，才进入 `warm`。等 `warm` 做完时，索引早已满 7 天，后续调度就可以进入 `cold`。
  3.0.0 会拒绝这组配置，因为 `cold` 的年龄门槛早于 `warm`。保存策略时，只比较各阶段明确设置的非零 `min_age`。
  按 rollover 时间计龄时，如果希望 `warm` 最早第 30 天开始、`cold` 最早第 37 天开始，分别设为 `30d` 和 `37d`。进入 `cold` 前仍要等 `warm` 的动作完成。

### Features

- 搜索内核升级至 **Lucene 10.5.2**，同步适配查询、聚合、索引读写、分片恢复及相关插件；ICU 升级至 **77.1**。
- 支持从 **2.4.0、2.5.0 或 2.5.1 升级到 3.0.0**，覆盖滚动升级、全量停机升级及快照恢复到新集群。
  已运行 **2.5.2** 的集群，完成所需的升级准备后也可逐节点升级到 3.0.0。
  符合条件的历史 Lucene 8 索引保持只读查询，Lucene 9 索引继续支持读写。升级完成后不支持旧版本节点重新加入集群。
- 3.0.0 滚动升级期间，**2.0.0、2.1.0、2.2.0、2.3.0、2.4.0 和 2.5.x 正式版本（含 2.5.2）**的节点符合混部的版本准入要求。
  仍须满足升级前的索引兼容和系统索引迁移要求。
- **1.15.x 的推荐升级路径为 1.15.x → 2.5.1 → 3.0.0**。2.5.1 是升级适配版本：修复旧 ZSTD 索引在
  1.15.x／2.x 混部期间的写入问题，并提供系统索引迁移 API，将旧安全配置、ILM 配置及调度锁迁到可写的新实体。
  全部节点到 2.5.1 后，完成所需系统迁移、历史业务索引准备与备份，再进入 3.0.0；无需先安装 2.5.0。
  仅升级程序不会自动完成系统索引迁移，也不会让旧 Lucene 8 索引在 3.0 中继续原地写入，详见上述迁移指南。
- 新增 `GET /_migration/system_features` 和 `POST /_migration/system_features` 系统索引迁移 API，
  替代旧迁移开关和调度器状态入口；支持读取 2.5.1 迁移持久状态，保留后台任务排空、受限内部权限及原子 alias 切换。
- **ILM 管理接口。** `/_ilm/policy` 支持以 `phases` 格式创建、更新和读取策略，也可按名称或通配符查询。
  新接口可以查看索引执行到哪一步、重试失败的动作、解除策略绑定，或手动把索引移到指定的阶段、动作或步骤。
  还可以查询、暂停和恢复整个集群的 ILM 调度。删除策略前，可以先查到哪些索引仍在使用它。
  详见 [ILM API](../features/data-retention/ilm-api.md)。
- **可搜索快照自动归档。** 在 ILM 策略中开启 `searchable: true` 后，系统为不再承担写入的索引创建快照、挂载冷索引并校验数据。
  校验通过后，查询可继续使用原读别名。配置了删除动作时，系统会在别名切换完成且删除条件满足后清理本地源索引。
  仓库可使用共享文件系统或兼容 S3 的对象存储。新挂载的冷索引默认无副本，一个 `search` 节点即可承载。
  详见[自动归档配置](../features/data-retention/ilm.md#automatic-searchable-snapshot)。
- [语义搜索]({{< relref "/docs/integrations/ai/search-text-embedding.md" >}})接入原生 `dense_vector` HNSW，
  支持自动选择匹配字段的查询后端，`candidates` 参数参与候选搜索，查询过滤条件在原生向量检索阶段生效。
- 新增 [Easysearch OSQ HNSW]({{< relref "/docs/features/vector-search/osq-hnsw.md" >}})，基于 Lucene 的
  Optimized Scalar Quantization（优化的标量量化），使用 1-bit 索引向量与 4-bit 查询向量生成候选，
  并支持以保留的原精度向量重排。对外沿用 ES 兼容的 `index_options.type: "bbq_hnsw"`，须显式配置；
  省略 `index_options` 时仍使用未量化的普通 HNSW。
  - 支持 64–4096 维 `float`／`bfloat16`、`m`、`ef_construction`、`on_disk_rescore`、`flat_index_threshold`
    及 mapping／查询级 `rescore_vector.oversample`；新 OSQ HNSW 字段默认重排倍率为 3，0 表示关闭重排。
  - 顶层 `knn` 与 DSL `query.knn` 支持预过滤、nested／inner_hits 和 `query_vector_builder.lookup`；
    支持向量字段读取、脚本访问，以及 Update、Reindex 所需的向量恢复。
  - 上述 `bbq_hnsw` 映射参数和查询行为对齐 Elasticsearch 9.5.6 普通索引的对应接口，底层 segment 和快照不能跨产品直接互读。
    量化码用于候选检索，原精度向量仍保留用于重排与恢复；召回率取决于数据和查询配置。
- 新增 [Easysearch OSQ Disk]({{< relref "/docs/features/vector-search/osq-disk.md" >}})，使用显式
  `index_options.type: "bbq_disk"` 创建磁盘量化向量索引，支持 1–4096 维 `float`／`bfloat16`、
  簇大小、查询访问目标及原精度重排配置。支持顶层 `knn` 和 DSL `query.knn`、过滤、nested／inner_hits、向量读取与 `_source` 恢复；
  Disk 与 HNSW 两族之间转换需要创建目标索引并 Reindex。
  - `index.osq_disk.parent_scoring` 默认开启。搜索符合条件的 L2 段时，同一父中心下的多个向量簇可以复用查询量化结果。
    仅为兼容早期实验版本，创建索引时才需要设为 `false`。恢复已开启父中心评分的索引时，显式设为 `false` 会被拒绝。
    后续版本将强制开启父中心评分，并移除这个配置项。

### Bug fix

- 修复 macOS 首次初始化生成的默认 TLS 证书在部分环境下无法通过证书链校验的问题。
- 修复 Remote Reindex 读取 Elasticsearch 9 等远端不含 `_type` 的搜索命中时失败的问题；
  保留旧远端显式类型，并支持迁移自动省略 `_source` 向量的 Elasticsearch 9 量化向量索引数据。
- 修复原生 HNSW 在合法配置 `ef_construction=1` 下构图时可能出现队列容量异常的问题。
- 修复原生 kNN 在选出 topK 后才执行文档级权限过滤、导致合法次近文档无法进入结果的问题；现在先应用权限过滤再选择候选。
- 修复 Lucene 10 下字段级权限过滤对 stored fields、term vectors 及延迟词项定位接口的覆盖问题，避免受限字段通过这些读取路径暴露。
- 修复语义查询通过别名、通配符或多个索引解析向量字段时的后端与维度检查问题；
  对模型未配置、Embedding 响应为空、向量维度不符或包含非有限值的情况明确返回错误。
- 修复混合搜索的候选并集计数、零分匹配、单分片分页和跨分片 RRF 排名问题，保持融合结果与评分解释一致；
  分批结果归并时保留排序处理器需要的各路候选。
- 修复搜索管道未校验各节点 rerank 处理器能力，以及新配置加载失败后可能继续使用旧配置的问题；失败配置可在恢复条件后重试加载。
- 修复 IK 词典尚未就绪时查询错误状态被改写的问题；需要分词的查询返回 HTTP 503，词典加载完成后可重试，
  历史索引的物理恢复及无需分词的 term 查询不受该就绪门禁影响。
- 修复 Jieba 自定义词典刷新任务的跨节点共享及关闭清理问题；节点独立维护词典，新增文件加载失败时保留已有词典并重试。
- 修复 SQL 请求在网络线程上执行规划及异常结束时上下文、内存资源清理不完整的问题，保留认证与字段权限约束。
- 修复插件加载时向量格式 SPI 与 codec 的注册顺序问题，避免已安装插件的向量格式无法被识别。
- **分片恢复。** 修复恢复即将完成时，因释放资源而卡住的问题。同一次恢复产生的重复通知会合并，主节点处理完状态更新后再应答。
  如果期间切换主节点，通知可以重发给新主节点。
- **快照仓库。** 修复多个请求同时读取仓库时可能收到重复应答的问题。节点关闭或仓库被标记为损坏时，仍在排队的读取请求会收到错误并结束等待。
- **请求取消。** 取消集群统计等支持取消的请求后，服务端会释放已收集的结果。查询索引信息时，客户端断开连接也会触发取消，减少后台资源占用。
- 修复 UI 拼接资源 URL 时遗漏编码，导致名称含 `%`、`[`、`]` 等字符的索引及其他资源无法正常访问、操作或跳转的问题。
- 修复 Dev Tools 直接使用含特殊字符的资源名称时请求失败，以及复制的 cURL 命令无法执行的问题。
- 修复 Easysearch UI 中没有详情权限的用户仍能点击名称的问题。分片任务、跟随索引和规则列表现在会为这些用户显示普通文本。
- **ILM 保留时间。** 2.5.2 在切换阶段时检查年龄，首阶段的 `min_age` 不会让动作等待。3.0.0 从首个阶段开始检查年龄。
  策略即使只有一个删除阶段，设为三天也会等到索引满三天再删，模板自动绑定的索引同样适用。
  普通策略优先使用显式指定的起算日期，其次用实际 rollover 时间，最后用索引创建时间。重试后会继续使用已记录的 rollover 时间。
  如果旧版本没有保存首阶段的年龄条件，升级后需要用原始策略重新提交。详见[阶段计龄](../features/data-retention/ilm.md#状态转换条件)。
- **ILM 删除前的备份检查。** 配置 `wait_for_snapshot` 后，ILM 只接受本次等待开始时或之后启动的快照。确认快照成功且包含待删索引后，才会继续删除。
  快照缺失、不可读或没有包含该索引时，会保留源数据。2.x 的旧成功记录若缺少核验信息，所有节点升级后需等快照策略再成功执行一次。
  详见[等待快照](../features/data-retention/ilm.md#wait_for_snapshot)。
- **ILM 策略绑定与删除。** 修复索引自动绑定策略后，任务因缺少策略版本而无法运行的问题。解绑时会清除索引设置里的策略名，即使任务还未生成。
  索引设置或生命周期任务仍引用策略时，删除策略会被拒绝。
- **ILM 分片操作。** Rollover 判断最大分片的大小或文档数时只看主分片，避免较大的副本提前触发滚动。
  修复缩分片完成后节点仍被锁住、后续缩分片任务一直等待的问题。确认各分片的合并结果已写盘后，ILM 可以结束任务，旧查询仍可读完原来的段。
  冷分片迁移时会保留主分片和副本的角色。
- **ILM 进度和通知。** 查询明确指定但不存在的索引时，Explain 返回 404。成功删除索引后，系统会正确记录结果并清理任务。
  已配置的策略失败通知在保存和重新加载后仍然有效。
- **定时快照。** 修复找不到已创建的快照却被记为成功的问题。系统会记录本次失败，后续仍按原计划执行。

### Improvements

- **OSQ Disk 查询。** 减少评分时的重复校验开销，并且只在启用查询分析时统计重排耗时。JDK 25 下，macOS ARM64 在原生库可用时自动使用 C++ 批量评分；
  Linux x86_64 和 ARM64 默认使用 Java，可通过 JVM 启动参数启用 C++ 批量评分。详见
  [OSQ Disk 原生批量评分]({{< relref "/docs/features/vector-search/osq-disk.md#原生批量评分" >}})。
- Lucene core 改用统一的 Java 21 字节码产物，可在 JDK 21、25、26 上使用同一 JAR；保留原生 HNSW 批量评分、访问预算及小段省图策略。
- 修正时间范围合并策略的跨度溢出、评分精度及候选段大小计算，完善合并失败后的异常与统计清理；
  合并调度器默认线程数正确采用节点 CPU 配置，并支持动态配置更新与重置。
- 完成 ZSTD、自定义分词器、表达式、Percolator、Fast Terms、SQL、规则引擎等相关模块和插件的 Lucene 10 API 适配。
- **ZSTD 原生压缩库升级。** 将随包提供的 libzstd 从 1.5.6 升级至 1.6.0，降低了 Linux x86_64 和 ARM64 平台的 glibc 符号版本依赖。
  现有 ZSTD 索引格式和配置保持兼容，无需因原生库升级重建索引。详见[索引压缩]({{< relref "/docs/operations/data-management/index-compression.md" >}})。
- **集中重启或扩容。** 多个节点同时加入集群时，主节点可以把同一份校验数据压缩一次，再发给支持该格式的节点，减少重复准备数据的工作和传输量。
- **历史索引副本恢复。** 滚动升级或重启期间，节点恢复本地 Lucene 8 只读索引的副本时，会减少向主节点重复发送的分片启动通知。
  如果无需传输分片文件，节点也不会重复写入本地已有且未变化的保留租约（retention leases）。
- **索引管理。** 修改索引设置、别名和读写限制，或关闭、删除索引时，主节点可以批量处理同时到达的同类操作，减少集群状态发布次数。
  任务积压时，新任务入队也会少做重复检查。更新集群状态时，会复用未变化的索引信息和分片分配信息。
- **ILM 策略更新与动作参数。** 更新同名策略后，无需重新绑定索引。后续调度会在能安全切换时采用新配置。
  已经开始的快照迁移会沿用原仓库和目标索引。
  Rollover 可按主分片文档数触发，也可设置最低文档数和最短等待时间。分配动作可设置副本数，索引优先级可清除，缩分片时可直接指定目标主分片数。
  详见[生命周期动作配置](../features/data-retention/ilm.md#操作参考)。
- **健康检查和统计。** 集群健康检查和部分索引统计处理移到后台，减少对网络收发的影响。每个节点只汇总一次查询缓存统计，
  手动刷新（`_refresh`）和刷盘（`_flush`）收集分片结果时也少做重复工作。
- **快照。** 大量分片同时做快照时，排队任务占用更少内存。查看快照状态时减少重复扫描，同一轮仓库读取可以服务多个请求。
  向其他节点同步快照进度时，可以只发送发生变化的部分。
- **跨索引搜索。** 查询多个索引的字段能力（`_field_caps`），或在搜索前筛掉不可能匹配的分片时，可以把发往同一节点的请求合在一起，减少节点间的消息往返。
  `_field_caps` 先按各索引的访问权限过滤字段，再复用完全相同的结果。
- **读取大量字段定义。** 使用 Netty 的 HTTP/1.1 连接时，`GET /{index}/_mapping` 可以边生成边返回。
  客户端读取较慢时，服务端按发送进度生成下一段，减少大响应占用的内存。
- **集群状态写盘。** 多个索引使用相同的字段定义时，节点在本地集群状态中只保存一份。保存集群状态时也减少了重复写盘和文件合并。
  此外，`text` 和 `match_only_text` 字段的定义在运行期间占用更少内存。
- 包含第三方依赖的安全更新。

## 2.5.2 (2026-11-23)

### Features

- Easysearch UI 密码登录新增 24 小时有效期，到期自动退出，并提前 5 分钟提醒保存未提交内容。
  刷新页面不会延长有效期，Easysearch UI 登录过期不影响 Agent 登录。
- 新增内置索引角色：`data_readonly` 按名称读取非 dot 开头的索引或别名；
  `user_prefix_readonly`、`user_prefix_manager` 分别提供 `${user.name}-*` 范围的数据读取和索引管理权限。
  索引管理包含删除索引，文档写入权限需另行分配。
- 新增运维与配置角色：`monitoring_collector`、`ingest_readonly`、`ingest_admin`、`snapshot_readonly`、`snapshot_user`，
  分别用于监控采集、模板与 ingest pipeline 查询或管理、仓库与快照查询，以及创建快照。
  `snapshot_user` 属于集群级备份信任角色，可以备份自身无权搜索的索引。
- 新增功能只读角色：`ilm_readonly`、`rollup_readonly`、`snapshot_management_readonly`、`replication_readonly`，
  用于查询生命周期策略、Rollup 任务、自动快照策略及复制状态和统计。
  复制统计通过 REST API 使用；各角色的权限范围、别名语义及使用限制见
  [用户与角色]({{< relref "/docs/operations/security/access-control/users-roles.md" >}})。

### Bug fix

- 修复客户端执行请求时，同步异常未通过监听器返回、可能导致调用方一直等待的问题，
  覆盖父任务已取消、未知 action、无效任务头和未知远程集群别名等场景。
  同时修复索引缩容、拆分或克隆在异步获取统计后发生校验异常时未正确返回失败的问题。
- 修复 Dev Tools 执行 `_analyze`、`_count`、`_mget` 等带请求体的 GET 请求时请求体丢失的问题，对支持等价 POST 的接口自动转换请求方法。
- 修复打开 Chrome 开发者工具时，浏览器探测请求触发 Basic 认证弹窗的问题。
- 修复创建快照时，没有仓库创建权限的用户仍能看到“新增仓库”快捷入口的问题。
- 修复创建快照时，仓库或索引候选项获取失败可能导致页面崩溃的问题。
- 修复增量打包时 Git 提交号可能未更新，导致 `build_hash` 显示旧值的问题。
- 修复索引级写入限速在 `retry` 模式下占用共享写入线程、拖慢同节点其他索引写入的问题。
  受限的批量写入在获取主分片写入许可前异步等待令牌，等待队列达到上限时返回 429。

### Improvements

- Dev Tools 输入框中的请求文本按账号与连接目标分别保存，重新登录可恢复自己的已保存文本，切换账号不会显示他人的输入。
- 第三方 Gradle 插件使用 `easysearch.esplugin` 时，测试任务自动加载同版本安全 agent。
  已手工配置 `-javaagent` 的项目可按[插件测试与验证]({{< relref "/docs/integrations/plugins/testing-and-validation.md" >}})迁移。
- 重构 UI 权限控制，统一菜单、页面、标签页、卡片和操作按钮的权限判断，按账号权限展示可访问内容。
- 拆分页面必需权限与可选数据权限，缺少部分统计权限时，仍可查看已获授权的内容。
- 完善 ILM 使用说明，明确首个已定义阶段的 `min_age` 不形成执行前等待条件；
  删除策略示例改为先进入无动作的 `hot` 阶段，再按年龄条件迁移到 `delete` 阶段。
  详见[索引生命周期管理]({{< relref "/docs/features/data-retention/ilm.md" >}})。
- 补充内置安全角色的分配与权限验证示例。
- 修正 `pattern_tagger` 摄取管道示例中 `if` 条件的位置。

### Breaking changes

- Dev Tools 旧版保存的请求文本未记录所属账号，升级后不再自动恢复。新文本仍保存在浏览器本地。
- 升级后，Easysearch UI 中已保存的旧版密码登录需重新登录。
- 三个安全 agent JAR 去掉文件名前缀 `easysearch-`：`security-agent.jar`、
  `security-agent-bootstrap-2.5.2.jar`、`security-agent-policy-2.5.2.jar`。
  保留旧 JVM 配置时，将原 agent 行替换为 `21-:-javaagent:lib/security-agent.jar`，避免重复加载，
  并使用新包配套文件；详见[2.5.2 升级说明]({{< relref "/docs/upgrade/_index.md#升级到-252安全-agent-文件名" >}})。
- 新增角色由安全模块静态加载，需要管理员显式分配；默认开启静态资源加载时，无需重新导入 `role.yml`。
  升级前请检查同名自定义角色冲突：已存角色与新增静态角色重名会导致动态配置加载报错。
  完成相关节点升级并处理冲突后，再分配新增角色。

## 2.5.1 (2026-10-27)

2.5.1 是从 1.15.x 升级到 3.0.0 的升级适配版本，可从 1.15.x 直接升级，兼顾第一跳的旧索引持续读写和第二跳前的系统索引迁移。
尚不计划升级 3.0.0 的集群，无需仅因安装 2.5.1 就执行系统迁移；完整路径见[迁移指南]({{< relref "/docs/upgrade/migrate-1.15-to-3.0.md" >}})。

### Features

- 新增系统索引迁移 API：`GET /_migration/system_features` 检查状态，`POST /_migration/system_features` 启动迁移。
  全部节点升级到 2.5.1 后，可在进入 3.0.0 前迁移 1.15.x 创建的安全配置、ILM 配置和调度锁索引。
  后台由持久任务协调，支持普通集群管理身份调用，无需额外迁移开关或外部工具。
  详见[从 1.15.x 迁移到 3.0.0]({{< relref "/docs/upgrade/migrate-1.15-to-3.0.md" >}})。

### Bug fix

- 修复通过链接目录启动时，核心 JAR 路径匹配不一致导致安全策略授权失效的问题；该问题可能导致 Windows 节点启动时报 accessUnixDomainSocket 权限错误。
- 修复从 1.15.x 滚动升级到 2.x 时，新版本节点在混部阶段误用只读的旧 ZSTD codec 写入历史索引而报错的问题。
  2.5.1 保留旧段读取能力，新段使用 ZSTD V2 格式写入，支持从 1.15.x 直接滚动升级到 2.5.1，无需先安装 2.5.0。
- 修复系统索引迁移为新实体并通过 alias 保留逻辑名称后，安全配置加载、访问保护及 ILM/调度器仍依赖旧物理名称的问题。
- 修复调度索引物理身份变化时，旧索引清理可能取消新实体已调度任务的问题。
- 修复内存压力下，仅有删除操作时索引缓冲未及时回收的问题。

### Improvements

- 发行包中的安全 agent 改用固定文件名 `easysearch-security-agent.jar`，后续升级无需再因 agent 版本号修改 JVM 配置。
- 迁移前自动暂停并排空已支持模块的后台任务，校验文档内容、版本、routing 和副本后原子切换 alias，并恢复调度。
- 持久化迁移进度和结果；可安全清理的失败通过相同 POST 重试，快照恢复不会自动重演运行中的迁移任务。

### Breaking changes

- 迁移任务创建后，低于 2.5.1 的节点不能再加入集群，任务结束后该限制仍保留。
  POST 会在迁移成功切换时删除旧物理源索引，请先完成并验证备份；升级程序本身不会自动启动迁移。
- 保留旧 JVM 配置时，须将带版本号的 agent 引用替换为 `21-:-javaagent:lib/easysearch-security-agent.jar`；仅需替换一次。
  其余配置要求见[2.5.1 升级说明]({{< relref "/docs/upgrade/_index.md#升级到-251系统索引迁移" >}})。

## 2.5.0 (2026-10-16)
### Breaking changes
- JVM 安全检查改用随发行包提供的安全 agent，停止使用 JDK 自身的 SecurityManager。启动时必须保留
  `-Djava.security.manager=disallow` 和 `21-:-javaagent` 参数；缺少必要配置或已安装 JDK SecurityManager 时拒绝启动。
  升级时保留旧 `jvm.options` 或自定义配置目录的用户，需同步新包的必要参数和 agent 文件名，详见
  [2.5.0 升级说明]({{< relref "/docs/upgrade/_index.md" >}})。
- 安全 agent 的检查范围与旧 SecurityManager 不完全相同，第三方插件需按新的运行时检查范围验证；
  `security.enabled: false` 不会关闭安全 agent 或取消 SecurityManager 禁用校验，详见
  [JVM 安全检查]({{< relref "/docs/deployment/config/node-settings/jvm.md" >}})。
### Features
- 默认运行时升级至 **JDK 25**，Bundle 包默认内置 JDK 25，新部署与 no-JDK 包推荐使用 JDK 25。
  为已部署 JDK 21 且暂不方便升级 JDK 的客户环境保留兼容能力；JDK 21 同样使用安全 agent，并禁用 JDK SecurityManager。
- 新增 [`ingest-pattern-tagger` 插件]({{< relref "/docs/features/ingest-pipelines/index-processors/pattern-tagger.md" >}})：写入时为日志文档识别 LogPilot Pattern 并打标（`pattern_tagger` 摄取处理器，写入 `@pattern_id` / `@pattern_hash` / `@pattern_severity` / `@pattern_status` 等字段），可选变量抽取与高置信度丢弃原始消息以节省存储，并配套 [`pattern_restore` 搜索管道处理器]({{< relref "/docs/features/query-dsl/search-pipelines/pattern-restore-processor.md" >}})在查询时从模板 + 变量还原原始消息。
### Bug fix
- 修复 Easysearch UI 插件概览页错误显示“获取集群准入凭据”入口的问题，该入口仅在 Agent 托管的 external 模式下显示。
- 修复 UI 插件登录时，用户名或密码包含中文等非 Latin-1 字符导致 `btoa` 编码异常、无法登录的问题。
- 修复 JDK 27 不再识别 `UseJVMCICompiler` 导致 JVM 启动失败的问题，将相关 JVM 参数限定为 JDK 21～26。
- 修复 Windows 下安全 agent 拒绝 NIO Selector 内部临时 socket 清理、导致 AI HTTP 客户端等组件初始化失败的问题；
  仅对该 JDK 内部清理路径校验 Unix Domain Socket 权限，普通文件删除仍执行文件权限检查。
- 修复审计日志列表为空时，点击导出显示翻译 key 的问题，现在按界面语言显示无数据提示。
- 修复关闭 HTTP TLS 且仅配置 transport PEM 材料时，`POST /_cluster/enroll/node` 因要求 HTTP 证书而返回 `500` 的问题。
  关闭 HTTP TLS 时，成功响应省略 HTTP CA、证书和私钥三个材料字段；开启时仍严格校验，详见
  [节点 enrollment 响应说明]({{< relref "/docs/operations/security/access-control/access-token.md" >}})。
- 修复启动失败后，残留的非守护线程可能导致进程持续运行的问题；现在启动失败会以非零状态退出，并执行正常的 JVM shutdown hooks。

### Improvements
- 启动器根据实际运行 JDK 自动设置 Lucene 向量化版本上限，使 JDK 26、27 也可尝试启用 Vector API，
  保留用户 JVM 参数覆盖能力；向量化实现已通过 JDK 26、27 的计算及 HNSW 持久化重开验证。
- 安全 agent 改为通过 `21-:` 在 JDK 21 及以上统一加载，修复 JDK 26 等版本未加载 agent 而无法启动的问题；
  Byte Buddy 升级至 1.18.15，增加 JDK 27 字节码解析与重定义支持。JDK 26、27 已通过发行包实际启动验证，
  可正常运行；默认和推荐运行时仍为 JDK 25，
  其他 JDK 的验证范围见[安装指南]({{< relref "/docs/deployment/install-guide/_index.md" >}})。
- `POST /_cluster/enroll/node` 响应新增布尔字段 `security.ssl.transport.enabled` 和 `security.ssl_only`，
  返回响应节点配置值，未配置时分别使用默认值 `true` 和 `false`。
- `initialize.sh` 与 `initialize-cluster.sh` 在 Linux/macOS 的 x86_64、ARM64 及 Linux LoongArch 平台需要下载 JDK 时，默认从官网下载 JDK 25；
  继续保留已有 JDK 21 环境的兼容能力。
- Linux/macOS 启动脚本预先提取并复用 TLS 所需的 Conscrypt 原生库；首次提取时，启动用户需能写入
  `modules/security/native/` 目录，详见[JVM 配置]({{< relref "/docs/deployment/config/node-settings/jvm.md" >}})。

## 2.4.0 (2026-09-18)
### Breaking changes
### Features
- 新增 [Easysearch 2.4.0 原生 HNSW 向量搜索]({{< relref "/docs/features/vector-search/native-hnsw.md" >}})：内置 `dense_vector`、Lucene HNSW、query-level `knn` 和顶层 `knn`，新建原生 HNSW 索引无需安装 k-NN 插件。
  - 支持 1–4096 维 `float` 向量、`cosine`、`dot_product`、`l2_norm`、`max_inner_product`，以及 `m`、`ef_construction` 和查询 `num_candidates` 参数。
  - mapping 必须显式设置 `dims` 和 `index: true`。
  - 省略 `index_options` 时，Easysearch 2.4.0 默认使用并在 mapping 中回显 `hnsw(m=16, ef_construction=100)`。
    该默认值使用未量化的 `float` 向量，与 Elasticsearch 8.19 默认的 `int8_hnsw` 存储不等价；Easysearch 2.4.0 仍不支持
    显式 `int8_hnsw` 和其他量化向量类型。
  - **Elasticsearch 8.19 兼容范围：** 已验证 Elasticsearch 8.19.17 显式 float HNSW mapping、省略 `index_options` 的
    `dense_vector` mapping、Bulk、kNN 查询和 wire 行为，以及 Elasticsearch Java 8.19.17 与 Python 8.19.3 官方客户端。
    该兼容范围不包含 `int8_hnsw` 等量化格式，也不表示 Elasticsearch segment、索引目录或快照可以与 Easysearch
    直接互换。使用这些客户端执行 HNSW 工作负载时，需要在所有节点上开启
    `elasticsearch.api_compatibility: true`、设置 `elasticsearch.api_compatibility_version: "8.19.17"` 并重启节点。
  - 已索引 `dense_vector` 只能添加到由 2.4.0 或更高版本创建的索引，且所有数据节点必须为 2.4.0 或更高版本；旧索引需要新建目标索引并 Reindex。
  - 旧 k-NN 插件的 `knn_dense_float_vector`、`knn_sparse_bool_vector` 和 `knn_nearest_neighbors` 接口继续保留，用于已有旧插件索引和兼容场景；新旧字段与查询语法不能混用。
  - 支持一个顶层 lexical `query` 与一个顶层 `knn` 同时使用：两个分支取 OR 并集，重叠文档的 boost 后分数相加。
    2.4.0 仍不支持多个顶层 kNN、nested kNN、量化向量和 retriever 接口。
- 服务管理 UI 支持重置受管 Easysearch 集群的管理员密码：服务列表新增「重置密码」入口，凭创建集群时设置的管理员证书口令即可重置，无需知道旧密码。
- 服务创建流程新增管理员证书口令字段（必填、可随机生成并复制），用于保护管理员证书私钥，并作为后续重置管理员密码的凭证。
- 手动证书模式下创建集群需一并上传管理员客户端证书与私钥，Agent 无法自行签发该证书。
- 服务设置页支持管理管理员证书：展示证书路径与过期时间、下载证书文件（不含私钥）；更换 HTTP CA 或重新生成证书时引导重新上传管理员证书并重新输入口令。
- 数据探索导出文档改用PIT导出，导出数量不受限于max_result_window
- UI: 节点页面新增密钥库管理功能
- 生命周期策略编辑器（新建/编辑）全面增强：支持完整 action 配置
- UI 恢复快照支持恢复成为可搜索快照
- 给可搜索快照索引在索引列表中添加图标标记
- 创建API token/角色，分配索引权限时，索引列表提供下拉选择和搜索功能
- UI: 插件列表页支持手动上传插件：可从文件夹或 zip 压缩包上传，上传前由 Agent 侧完成插件包校验（含内置模块重名检测），确认后安装插件并重启服务；插件描述按界面语言展示本地化文案
- UI 设置页新增集群设置：完整展示集群全部动态配置项，支持临时/持久/默认三层查看与编辑、清空临时层、按来源筛选和搜索，配置 key 一键复制，当前生效的配置层高亮显示
- `rate` 聚合新增 `sum`、`value_count` 计算模式，并支持在包含单一日期源的 `composite` 聚合中计算速率。
- DevTools 控制台支持 SQL 一等体验：SQL 关键词高亮与补全、多行语句正确解析，查询结果默认以 CSV 格式返回
### Bug fix
- 修复 `_disk_usage` 在大索引、compound segment、已删除文档及 doc values 更新场景下可能遗漏部分 stored fields、倒排索引、
  doc values、points、norms 和 term vectors 文件的问题；接口与响应格式保持兼容。
- 修复安全模块过滤 `.model_provider`、`.match_rules` 和 `audit_log` 等受保护资源时，全量请求可能被展开为大量索引与别名、
  造成 transport 请求异常膨胀的问题；现在使用紧凑排除表达式，并在 cluster-state 响应侧过滤受保护资源，同时保留普通索引和
  全局 metadata。
- 修复安全模式下 Rollup 任务在 `FAILED && force` 后重新启动时，无索引的内部请求被误判为全索引并触发
  `NullPointerException` 的问题。
- 修复 Windows Git Bash、MSYS 和 Cygwin 环境下密码生成及管理员密码重置脚本因路径格式、classpath 分隔符或 curl TLS
  后端不兼容而失败的问题。
- 修复 macOS 用户跳过初始化、直接运行 `bin/easysearch` 时，浏览器下载包携带的 `com.apple.quarantine` 属性可能导致
  bundled Java 被 Gatekeeper 拦截的问题。
- 修复 Remote Reindex 错误使用 Easysearch 全局版本顺序判断远端 Elasticsearch REST 协议版本的问题。此前从 Elasticsearch
  6.8.x、7.x 或 8.x 拉取数据时，scroll 或 clear-scroll 请求可能被误判为 2.0 之前的格式，并以 `text/plain` 发送裸
  scroll ID，导致远端返回 400 或 406；现在会按远端协议版本发送结构正确的 JSON 请求，同时保留 Elasticsearch 0.90.x
  和 1.x 所需的旧格式。
- 修复 transport 可变头长度的版本阈值与最低兼容 wire 版本不一致的问题。此前节点以 Elasticsearch 7.10.0 兼容版本通信时，
  握手请求可能写入错误的可变头长度，导致多节点组集群、节点重连或分片恢复失败；现在该阈值与最低支持的 wire 版本保持一致，
  Elasticsearch 7.10.2 及更高版本的现有协议分支不变。
- 修复授权弹窗打开后“授权提示”页签可能自动消失的问题，页签列表现在只随授权状态变化。
- 修复授权信息中未授权状态的类型显示为不规范英文的问题，现在按界面语言显示“未授权 / Unlicensed”。
- 修复删除关联了多个索引的别名时请求失败的问题，现在可正常删除多索引别名。
- 修复安全管理中创建用户/角色时重名不报错的问题：重名创建此前会直接覆盖已有用户/角色的配置，现在创建时会提示名称已存在。
- 修复管道管理中创建管道时重名不报错的问题：创建接口为 PUT 覆盖语义，重名创建此前会直接覆盖已有管道，现在创建时会提示名称已存在；同时编辑管道时名称改为不可修改，避免改名保存后旧管道残留。
- 修复管道管理删除确认弹窗文案误写为“模板”的问题，现在正确显示“管道”。
- 修复多张页面创建实例时重名不报错的问题：新式/旧式索引模板、远程集群、快照仓库、自动跟随模式、规则库的创建接口均为覆盖语义，重名创建此前会直接覆盖已有实例，现在创建时会提示名称已存在。
- 修复列表页左侧聚合过滤侧边栏的搜索框输入关键字后无法筛选选项的问题，现在可正常按关键字过滤聚合值列表。
- 修复分片列表页点击刷新按钮不重新加载数据的问题，现在刷新后列表中的分片与索引健康状态都会更新。
- 修复热点线程页面选择不支持的热点类型（gpu/mem）后列表为空且无任何提示的问题，现在下拉仅提供受支持的热点类型。
- 修复 UI 插件创建角色无法选择粗粒度权限 action group 的问题
- 修复 UI 插件创建角色时集群权限与索引权限被强制必填的问题，两者放开为可选，与 API 行为保持一致。
- 修复数据探索导出文档数量不能超过10000的限制
- 修复获取集群准入凭据失败时无任何提示的问题：Agent 外置模式下 `/home` 页错误被全局静默，直接模式下全局 toast 与弹窗提示重复报错；现改为失败原因统一在弹窗内展示（登出、token 过期等全局行为不受影响）。
- (向导): 修复security.enabled: false 的集群巡检报错 invalid index name [_security]
- 移除了生命周期策略编辑器中错误的节点标签缺失实时提醒
- 允许 Agent 拉起来的节点在连接 Agent 时配置 API Token
- 修复节点详情插件 tab 显示集群级安装状态的问题：插件只安装在部分节点时，未安装该插件的节点详情页也会显示“已安装”且无法安装；现在按当前节点过滤，仅展示当前节点实际安装的插件，未安装的插件可正常安装。
- 修复生命周期管理中删除策略确认弹窗不显示策略名的问题，现在正确显示策略名称。
- 修复备份管理中删除快照确认弹窗误用“策略”词条且不显示快照名的问题，现在正确显示“快照”与快照名称。
- 修复生命周期管理中创建策略时重名校验不生效的问题：前端校验此前读取了错误的接口响应结构而永远不会命中，重名提交会直接收到后端 409 冲突报错，现在创建时会提示名称已存在。
### Improvements
- 生命周期策略「索引优先级」改为可选开关：编辑原本未配置 index_priority 的策略时不再被强制注入默认值。
- 重构 `_disk_usage` 同步分析链路，增加有界请求调度和独立 `disk_usage` 线程池，降低并发磁盘用量分析对普通分析请求的影响，并保持现有 API 兼容。
- 重构 `_field_usage_stats` 的 shard 级字段访问采集链路，按每次 shard search session 对相同字段和访问类型去重，并完善 Lucene 9
  reader、stored fields、term vectors、can-match、refresh/reopen 及主副分片场景的统计覆盖。现有 REST/wire 格式、13 项计数器、
  字段过滤、tracking identity 和 `index.field_usage_stats.enabled` 动态开关保持兼容。
- 优化 `_field_usage_stats` 在高并发查询和大字段 registry 场景下的 session 提交与 snapshot 实现，减少密集 session close 的处理开销
  以及统计快照的临时对象分配。

## 2.3.1 (2026-07-29)
### Breaking changes
### Features
- 巡检 UI 新增集群状态、模板、索引元数据、快照、集群运行时信息、节点信息、插件、节点诊断信息及分片/段信息等采集项，提升问题诊断覆盖范围。
- 服务管理 UI 的创建和加入集群流程新增节点角色约束，协调节点不能与 master、data、ingest 角色同时选择。
- 服务管理登录时增加 root 账户限制检测，避免以 root 账户访问受管服务。
### Bug fix
- 修复开启安全认证且根路径不允许匿名访问时，Easysearch UI 因登录前探测根路径而无法登录的问题。
- 修复 Agent 服务管理中可通过服务列表或巡检入口绕过服务登录状态的问题。
- 修复编辑集群配置时可能意外重置管理员密码的问题。
- 修复巡检页面无法正确解析服务版本的问题。
- 修复开发工具中缓存的集群名称、标识与实际集群信息不同步的问题。
- 修复 Java 21 环境下 CCR 初始恢复并发读取文件时可能触发 `IllegalStateException: confined` 并导致恢复失败的问题。
### Improvements
- 新增 S3 `disable_bulk_delete` 配置（客户端名称空间为 `s3.client.<name>.disable_bulk_delete`，默认 `false`）；启用后批量删除路径会逐个调用 `DeleteObject`，用于兼容不支持 `DeleteObjects` 的 S3 兼容存储。
- 持续完善 `source_reuse` 的写入和读取重建，提升复杂 mapping 场景下的兼容性和性能；包含 `nested` mapping 的索引改用完整 `_source`，已有索引动态加入 `nested` mapping 后需 reindex。
- 优化文档写入与 mapping 解析热路径，减少 JSON/XContent、日期和点号字段解析中的对象创建与重复处理，提升批量索引吞吐。
- 巡检任务默认不再勾选“数据样本”采集；需要时仍可手动启用，降低默认采集真实索引数据的风险。

## 2.3.0 (2026-06-18)
### Breaking changes
### Features
- 新增管道管理 UI
- 为 Agent UI 新增 API Token 管理
- 新增数据流 bootstrap 创建 API `PUT /_data_stream/{name}/_bootstrap`，支持在缺少匹配数据流模板时按需自动创建默认模板后继续创建数据流，简化前端联调、测试验证和快速初始化流程。
- 在数据流页面新增“添加数据流”入口
- 新增修改当前用户密码 UI
### Bug fix
- 修复 `source_reuse` 在处理 tombstone 和非 JSON/二进制 `_source` 时解析失败并可能导致写入请求卡住的问题。
- 修复 Rollup mixed search 在 live 分支没有匹配字段或目标索引为空时可能产生 `UnmappedTerms`，导致聚合结果合并失败的问题；现在会将 unmapped terms 作为空贡献参与 reduce，避免混合查询异常。
- 修复安全权限过滤改写 `ClusterStateRequest.indices()` 后，`/_cat/templates` 与 `/_cluster/state/metadata` 这类全局 cluster-state 请求可能丢失 legacy templates、component templates、composable index templates 和 data streams 的问题。
- 修复安全模式下 `/_cluster/state` 在全局 metadata 请求中应用索引权限过滤时的语义问题：现在会保留全局 metadata，同时只裁剪不可见的 index metadata、routing table 和 data stream backing indices，显式 `/{index}` cluster-state 请求仍保持只返回目标索引。
- 修复多节点场景下非 master 节点转发 `/_cluster/state` 请求到 master 时，安全过滤后的有效索引范围可能丢失的问题，并增强跨版本转发时的安全回退，避免转发链路中出现权限过滤绕过。
- 修复过滤后的 cluster-state 响应经 transport 反序列化回到 REST 节点时，默认空 `index-graveyard` 被重新补回，导致 `metadata.index-graveyard` 或 `replication_metadata` 等 index-scoped custom metadata 可能泄漏的问题。
- 修复 `/_cluster/state` 携带 `wait_for_metadata_version` 且等待超时时 REST 层可能因空 cluster state 返回 500/NPE 的问题；现在超时响应会正常返回 `wait_for_timed_out` 与 `cluster_name`。
- 修复 Rollup job 在检测到源索引新增指标字段后无法以追加方式同步指标配置的问题，支持在保持兼容性的前提下增量扩展 `metrics` 字段。
- 修复 Rollup wildcard metrics 自动扩展后配置更新与落库时序不一致的问题，提升运行中新增指标字段场景下的元数据一致性。
- 修复节点启动早期 Rollup 与 ILM 组件可能在配置索引尚未可搜索时提前发起查询的问题，提升冷启动阶段的稳定性。
- 修复索引管理后台任务中的安全上下文恢复问题，减少安全模式下的上下文告警并提升任务执行稳定性。
- 修复 `GET /_security/user/{name}` 在查询 hidden 或不存在的内部用户时可能返回宽松结果的问题，恢复为 `404`，与既有 Security API 契约保持一致。
- 修复 `PUT /_security/account` 可绕过 `static` 内部用户只读限制的问题；现在 `static` 用户会返回 `403`，同时保留 `reserved` / `hidden` 内置用户自助改密能力。
- 修复 Rollup Search 将普通索引名误判为 rollup 索引并错误分流的场景；现在基于索引元数据中的 `index.rollup_index` 设置识别 rollup 索引，而不是依赖固定的 `rollup` 名称前缀。
- 修复 Rollup mixed search 在 rollup/live 边界处使用裸时间点分流，导致 `date_histogram` 边界 bucket 重复统计或部分丢失的问题；现在按 Rollup `date_histogram` 的 bucket 起点对齐分流边界，确保混合查询聚合结果与源索引 baseline 保持一致。
- 修复 Rollup Search 内部请求在滚动升级场景下的跨版本传输兼容性问题，保持 `RollupSearchRequest` 的 wire 布局兼容旧节点，避免新老版本节点混部时出现反序列化失败。
- 修复 Snapshot Management 在策略删除、元数据更新与序列化处理中的稳定性问题，提升 SLM 策略操作与状态推进过程中的一致性。
- 修复 Index Management 后台任务在节点启动早期可能过早访问内部索引的问题，避免在 Security 尚未就绪时触发异常并影响自动任务的稳定执行。
- 修复可搜索快照（searchable snapshot）在 `node.search.cache.size` 配置较小时的启动失败问题；现在允许使用小容量本地 file cache 启动节点，并由运行时缓存淘汰机制按需工作。
- 修复 CCR follower index 在节点重启后删除保护可能丢失的问题；现在会自动补回复制保护 block，并继续拦截直接删除 follower index 的操作。
- 修复 CCR 在 SecurityManager 环境下协程调度到 Kotlin DefaultDispatcher 可能触发线程组权限异常的问题，并修复停止复制时未先清理 index/shard persistent task 导致 `GetChanges` 长轮询、恢复中 follower index 或后续 CCR 测试残留的问题。
- 修复 `bin/hash_password.sh` 在未设置 `ES_JAVA_HOME` 或 `JAVA_HOME` 时无法回退使用发行包内置 JDK 的问题，提升默认安装场景下的可用性。
- 修复 ZSTD 在 stored-fields DOC merge 高压力场景下可能触发 direct-memory OOM，并进一步导致 merge tragic event 或节点退出的问题，提升持续写入场景的后台合并稳定性。
- 修复 ZSTD native 压缩失败时异常传播过于激进的问题，避免底层 direct-memory 分配失败被包装为致命 `Error`。
- 修复安全模式下 `GET /_cluster/settings` 可能因内部索引权限过滤返回空 `persistent` / `transient` 设置的问题，并确保 `include_defaults=true` 基于完整集群 settings 计算默认值差异。
- 修复跨集群搜索请求在内部索引权限过滤过程中丢失 remote indices，导致 CCS 查询被错误裁剪或失败的问题。
- 修复信创或低 glibc 环境下节点启动时，Lucene SPI 实例化 `Lucene912ZSTDV3` codec 因 native ZSTD 后端不可用而失败退出的问题；实际读写 V3 stored fields 时仍会明确要求 native backend。
- 修复通过 `cluster.remote.<alias>.seeds: null` 删除远程集群连接后，`_cluster/settings` 中仍可能残留空 `seeds: []` 的问题。
- 修复 CCR 在远程集群 proxy 模式下启动复制失败的问题；现在使用 `cluster.remote.<alias>.mode=proxy` 和 `cluster.remote.<alias>.proxy_address` 配置远程连接时，会正确注册内部复制仓库并支持初始恢复与增量同步。
- 修复 `GET /_security/user/{name}` 查询内部用户时重复加载配置并可能产生重复审计读日志的问题，保持响应过滤逻辑不再触发额外配置读取。
- 修复远程集群管理 UI 无法删除代理模式的远程集群
- 修复数据探索侧边栏对象字段丢失的问题
### Improvements
- Security enrollment token 新增 `endpoints` 字段，返回节点发布的 HTTP publish address 列表；原有 `endpoint` 字段继续保留为兼容单值，建议新的调用方优先使用 `endpoints`。
- 默认安全角色映射为 `admin` 增加 `replication_leader` 与 `replication_follower`，使其可直接在 CCR `use_roles` 中使用复制专用角色。
- 增强 Rollup / ILM / SLM 启动期保护逻辑，在集群状态、配置索引、安全模块或主分片尚未就绪时跳过周期性查询，减少单节点和冷启动场景中的误报日志。
- 增强 Rollup Search 的索引拆分逻辑，支持 alias 或 wildcard 同时解析出 live index 与 rollup index 时按 concrete index 分别路由，避免遗漏原始数据。
- 优化 CCR 数据同步效率，区分无新变更与 checkpoint 未同步场景，减少空轮询和无效重试。
- 增强 CCR 跨版本滚动升级保护；升级窗口内会自动暂停运行中的 index CCR 与 auto-follow 任务，待双端完成升级后再手工恢复。
- 为 `/_replication/all_status` 增加 `status` 过滤参数，支持按 `BOOTSTRAPPING`、`PAUSED`、`FAILED` 等状态筛选 follower 索引。
- 统一安全初始化脚本与中文文档中的默认账户和配置说明：默认生成的 `admin`、`infini`、`infini_agent` 内置账户现在按 `reserved: true`、`hidden: false` 初始化，并同步明确 `security.restapi.roles_enabled`、`security.authcz.admin_dn` 与账号自助改密的实际行为。
- 优化 `bin/initialize.sh` 重复初始化行为：已初始化目录中只允许清理并重新生成证书文件，保留 `data/` 和 `config/security/user.yml`，避免误删数据或重置已有 admin 密码。
- 优化 macOS 安装体验：初始化脚本会自动清理 Easysearch 启动脚本和 bundled JDK 可执行文件上的 `com.apple.quarantine` 隔离标签，减少浏览器下载解压后触发 Gatekeeper 拦截 bundled Java 的问题。
- 增强 ZSTD native 后端可用性探测与兼容回退覆盖；当运行环境不满足 native 条件时，索引创建阶段会更稳妥地选择兼容写入路径，并补齐相关回归与冒烟测试覆盖。
- 继续优化 ZSTD merge / flush 路径下的 native 内存生命周期，降低 stored-fields 后台合并过程中的内存滞留与峰值压力。
- 补强 Security REST 权限测试资源与角色映射，统一 `admin_superuser`、`security_superuser` 等测试账号配置，提升 REST 权限回归覆盖稳定性。


## 2.2.0 (2026-05-06)
### Breaking changes
- `repository-s3` 插件底层 AWS SDK 升级至 2.x，相关依赖栈已同步更新。
### Features
- 新增 Agent UI，支持统一管理主机上的节点
- 新增模型提供商管理 UI
- 新增 API Token 管理 UI，支持在控制台中管理 Access Token
- 安全模块新增 Access Token 认证与授权能力
  - 支持通过 `X-API-TOKEN` 进行程序化认证，减少脚本和服务调用中直接使用用户名密码的需求
  - 支持 Access Token 的创建、更新、删除与检索
  - 支持按 `cluster` / `indices` 粒度配置权限，且权限模型与角色权限保持一致
- 新增大模型供应商管理 API，支持通过 `/_model_provider/*` 统一管理模型供应商配置
  - 支持模型供应商配置与模型参数的增删改查
  - `api_key` 支持加密存储，列表不返回，详情掩码返回，并支持独立更新
  - 使用该 API 需配置相应权限
  - 内置供应商配置支持写保护，避免被误修改或删除
- 规则引擎新增规则库管理与调试 API
  - 支持通过 `GET /_match_rules` 查询规则库列表
  - 支持通过 `GET /_match_rules/{repo_id}/_references` 查询规则库引用关系
  - 支持通过 `POST /_match_rules/{repo_id}/_simulate` 对已编译规则库进行模拟匹配
- 新增规则引擎 UI
- 新增 Agent UI 巡检模块

### Bug fix
- 修复 cron 表达式表单正则校验
- 修复开发工具集群信息异常
- 修复点击服务管理页面的链接进入服务 UI 时出现 404 的中间页
- 修复自动生成管理员密码在有可能缺少随机特殊字条
- 修复节点设置中 easysearch.yml 配置更新异常的问题

### Improvements
- 升级 `repository-s3`、`custom-codecs` 等模块涉及的第三方依赖版本
- 增强安全模式下 ILM / Rollup 流程的稳定性与权限校验覆盖
- 统一 Agent 的登录配置，支持单点登录
- 优化 Agent 管理中的访问服务设置与节点日志
- 优化节点日志全屏按钮的位置
- 存储库访问密钥表单密文显示
- 优化 Agent 管理的主题语言存储机制
- 优化 loading 中间页样式
- Agent 管理的服务停止时支持访问服务设置与节点日志
- 优化 IK 分词插件多词典场景下的分词性能，降低词典视图构建和热路径诊断开销，在保持分词结果一致的前提下提升长文本分词吞吐。


## 2.1.2 (2026-3-26)

### Breaking changes

### Features

### Bug fix

### Improvements

- 添加插件开发文档章节，为开发者提供完整的插件开发、测试和发布指南。
- 增强 Easysearch 服务稳定性。

## 2.1.1 (2026-3-20)

### Breaking changes

### Features

- 新增索引级动态配置项 `index.field_usage_stats.enabled`，用于动态控制 `_field_usage_stats` 字段访问统计的采集，默认值为 `true`。在高并发搜索场景下，禁用该配置可降低统计带来的额外开销，从而优化搜索并发吞吐。
- 新增安全配置 `security.settings.expose`，支持按白名单暴露指定 `security.*` 配置项；同时增强底层 `SettingsFilter`，支持 `!pattern` 例外规则。

### Bug fix

### Improvements

- 优化了 ZSTD 编解码场景下的 merge 执行效率，改善了持续写入场景中的后台合并性能与稳定性。

## 2.1.0 (2026-3-16)

### Breaking changes

### Features

- 新增 Rules 规则引擎插件，提供高性能的规则匹配能力
  - 支持 linux-x64 和 linux-aarch64 架构
  - 支持 Ingest Pipeline 集成，数据写入时自动匹配规则并添加标签
  - 支持复杂的规则表达式（AND/OR/NOT、near、正则、数值范围等）
  - 支持百万级规则库，匹配性能是传统方案的上百倍。
  - 支持多节点集群自动同步和广播编译规则
  - 节点启动时自动同步缺失的规则库
  - 规则库同步期间自动保护写入，确保规则完整性
  - 本地元数据文件持久化记录编译历史，支持规则库文件丢失后的自动恢复
- 新增形态学分析插件（analysis-morphology），支持俄语和英语的形态分析
  - 精准还原：基于词典将动词时态、名词格位等还原为标准原型（如 went → go）
  - 词元扩展：同时索引原词与关联词根（如runner → runner, run），实现智能搜索匹配
  - 高召回率：解决俄语复杂的变格与变位搜索难题，确保不同语法形式下均能精准检索
- ZSTD 压缩增强与兼容策略优化
  - 继续使用 index.codec=ZSTD 作为统一入口
  - 新增 index.compression.zstd.jni 与 index.compression.zstd.level 配置项，支持更高压缩率与性能提升
- 新增国密能力集成
  - TLS/SSL 链路集成国密算法套件（SM2/SM3/SM4）
  - 支持国密双证书部署与双向认证配置
  - 新增 TLCP 协议集成，支持国密双证书与双向认证链路
- 审计日志新增动态指定用户进行审计的功能
- UI 插件新增如下能力
  - 支持审计日志在线查看
  - 支持审计日志模块动态配置
  - 新增数据探索页面
  - 支持配置角色权限控制菜单和页面操作

### Bug fix

### Improvements
- 将“结巴”分词插件日志迁移至 Log4J，并降低周期性任务的日志级别以减少冗余

## 2.0.2 (2025-12-17)

### Breaking changes

### Features
- 语义搜索新增支持 NestedQueryBuilder
- KNN mapping 的 L 和 k 参数支持大小写不敏感，提升易用性

### Bug fix
- 修复了开发者工具的主题颜色显示问题

### Improvements
- UI 插件静态文件支持 gzip 压缩，加快页面加载
- 优化了图标资源大小
- 调整了内部构建流程和 CSP 策略


## 2.0.1 (2025-12-03)

### Breaking changes

### Features

### Bug fix
- 修复 UI 模块一些显示问题

### Improvements


## 2.0.0 (2025-11-21)

### Breaking changes
- Easysearch 2.0.0 版本底层 Lucene 更新到 9.12.2
- 新增 ui 插件，为 Easysearch 提供了轻量级界面化管理功能，不再依赖第三方对集群进行管理，真正做到开箱即用

### Features
- 兼容 1.15.x 版本的索引，可无缝升级
- 新增 UI 插件，涵盖从集群，节点，索引，到分片等不同维度的监控和管理功能
- 支持关闭 security 进入 UI

### Bug fix

### Improvements
- range 查询，按数字类型字段排序，相比旧版本效率大幅提升

## 1.15.6 (2025-10-31)
### Breaking changes
### Features
### Bug fix
- 修复 bug
### Improvements


## 1.15.5 (2025-10-20)
### Breaking changes
### Features
### Bug fix
- 修复索引不存在时没有正确返回客户端 index_not_found_exception 的错误
### Improvements


## 1.15.4 (2025-10-11)
### Breaking changes
### Features
### Bug fix
- 修复 客户端请求的路径为 `/ui` 时不能正常显示欢迎页的问题
### Improvements
- 改进 rollup 索引的模版
- 增强对 cloud 的集成

## 1.15.3 (2025-09-28)
### Breaking changes
### Features
- 为索引操作添加新的菜单项
- 节点详情新增树状统计字段存储
- 添加热点线程页面
### Bug fix
### Improvements


## 1.15.2 (2025-09-21)

### Breaking changes

### Features
- 集群页面新增「临时配置」、「限流限速」以及「其他配置」页面
- 索引详情页面新增「限流」页面

### Bug fix

### Improvements
- 重构索引详情页面的「设置」页面
- 去掉 ILM 配置索引的前缀，并兼容旧索引
- index-management 从plugin 移动到 modules
- 精简证书错误时的日志输出


## 1.15.1 (2025-09-14)

### Breaking changes
-  更新创建搜索管道的 API 的 json 结构和说明文档

### Features
- ui 插件新增
  - 备份快照管理功能
  - 跨集群复制管理功能
  - 数据流管理功能

### Bug fix

### Improvements
- 改进 search_pipeline 的统计指标

## 1.15.0 (2025-09-08)

### Breaking changes
- 新增 ui 插件，为 Easysearch 提供了轻量级界面化管理功能，不再依赖第三方对集群进行管理，真正做到开箱即用
- 正式发布混合搜索模块，结合了关键词搜索和语义搜索，以提升搜索相关性
- 针对安全模块的角色名称进行规范，废弃不符合规范的角色，

### Features

- 新增 ui 插件，涵盖从集群，节点，索引，到分片等不同维度的监控和管理功能。
- ai 插件正式提供`混合搜索`能力
- 引入 license
- 允许动态的跨模板重用设置

### Bug fix

### Improvements
- 改进角色名称和描述
- 增加 数据流（Data streams）说明文档
- 更新搜索管道相关文档


## 1.14.0 (2025-07-25)

### Breaking changes
- AI 模块 从 modules 迁移至 plugins 目录下，方便调用 knn 插件
- 旧的文本向量化接口 `_ai/embed` 已不再支持，将在后续版本删除

### Features

- 插件模块新增完整的文本嵌入模型集成功能，涵盖从数据导入到向量检索的全流程
- 新增语义检索 API，简化向量搜索使用流程
- 新增语义检索处理器配置大模型信息
- 新增搜索管道（Search pipelines），轻松地在 Easysearch 内部处理查询请求和查询结果
- 多模型集成支持
  - OpenAI 向量模型：直接调用 OpenAI 的嵌入接口（如 text-embedding-3-small）
  - Ollama 本地模型：支持离线环境或私有化部署的向量生成
- ik 分词器提供 reload API，能够对存量自定义词典进行完整更新
- ik 分词器能够通过词库索引对默认词库进行自定义添加

### Bug fix

### Improvements
- 增强数据摄取管道（ingest pipeline）
  - 在数据索引阶段支持文本向量化，文档可自动生成向量表示
  - 导入数据时通过 ingest 管道进行向量化时支持单条和批量模式，适配大模型的请求限制场景
- 更新 Easysearch Docker 初始化文档
- ik 分词器优化自定义词库加载逻辑，减少内存占用


## 1.13.1 (2025-06-29)

### Breaking changes

### Features

- 插件模块新增 dependencyModule 配置项，用于声明共享的 common 模块依赖

### Bug fix

- 修复了前缀查询请求在只包含一个字符时的空指针错误

### Improvements

- 精简了部署后的 modules和 plugins 大小


## 1.13.0 (2025-06-16)

### Breaking changes

### Features

- Rollup 新增对已创建 job 的 interval 和 page_size 参数更新的 api
- Rollup 索引数据增加 unique 字段标识当前 job 的数据
- Rollup 配置增加 window_start_time 字段，当重建 Rollup 时 会把历史 metadata 的最新时间戳写到 window_start_time 里

### Bug fix

### Improvements

- Rollup 会自动检测源数据索引是否有新增字段，并更新到 metrics
- ILM 删除索引时 增加对 Rollup 的运行状态判断，未处理完的索引不会删除


## 1.12.3 (2025-05-31)

### Breaking changes

### Features

- Rollup Job 支持断点续跑： 当检测到历史 Rollup 索引及元数据时，新创建的 Rollup Job 会自动从中断的状态点继续处理，避免重复计算，显著节省计算资源

### Bug fix

- 修复前端 Rollup 查询时如果只有历史数据，不能正确返回 pipeline 聚合结果的错误

### Improvements

- 优化 Rollup job 的 top_hits 聚合效率
- 提升启用 source_reuse 时的文档获取性能


## 1.12.2 (2025-05-18)

### Breaking changes

### Features

-  NodeStats 新增 rollup 的 运行状态，方便监控
-  更新 ik-analyzer 文档

### Bug fix

### Improvements

- 当设置了 JAVA_HOME 时，优先使用本地 JDK
- 新增安装为 linux 服务的文档


## 1.12.1 (2025-04-28)

### Breaking changes

### Features

- 索引合并新增按照日期范围合并的策略：通过 index.merge.policy.time_range_field 配置项指定合并依据的字段

### Bug fix

- 修复 ollama_url 不能动态更新的错误
- 修复 ollama api 未正确兼容单个文本请求
- 索引生命周期管理 delete action 按文档最新时间删除时修正为按降序排序

### Improvements


## 1.12.0 (2025-03-28)

### Breaking changes

### Features

- Rollup 新增 write_optimization 配置项，启用后采用自动生成文档 ID 的策略，大幅提升写入速度
- Rollup 现在支持针对 job 级别配置 rollover 的 max docs


### Bug fix

- Rollup 修复带有内嵌的 pipeline 聚合时不能和原始索引聚合正常合并的问题


### Improvements

- 优化了 rollup 索引字段名长度，减小 rollup job 运行时的内存占用


## 1.11.1 (2025-03-14)

### Breaking changes

### Features

- 新增 AI 模块，集成 Ollama embedding API，支持文本向量化


### Bug fix

- 修复 DateRange 聚合在 Rollup 查询中无法正确合并的问题


### Improvements

针对用户使用体验进行了多项改进，包括：
- 弃用 KNN 模块中的 `index.knn` 配置项，（此配置项和其他功能经常发生冲突） 简化配置逻辑，该配置项将在后续版本中移除
- 将 KNN 搜索功能从插件形式集成为内置功能，无需额外安装即可使用
- 将跨集群复制（CCR）功能从插件形式集成为内置功能，开箱即用
- 优化索引配置更新验证：增加非动态配置项的值比对，避免误报

## 1.11.0 (2025-02-28)


### Features

- 新增 wildcard 数据类型
- 新增 Point in time 搜索 API
- 新增异步搜索 API
- 数值字段添加 doc-values 搜索支持
- 日期字段添加 doc-values 搜索支持
- 新增 IK 分词器自定义词典使用文档

### Bug fix

### Improvements

- 优化 Lucene flush 的 segment 大小，减少 I/O 开销

## 1.10.2 (2025-02-17)

### Features

- lucene 版本更新
    - lucene 版本更新到 8.11.4，是 lucene8.x 系列的最后一个版本
    - jna 更新到 5.12.1

- IK 分词器: 增强词典配置的灵活性和可扩展性
    - 支持字段级别的词典配置，用户可通过自定义 tokenizer 为不同索引、不同字段配置专用词典
    - 优化词典管理机制
    - 支持自定义词典与 IK 默认词典合并使用
    - 词库数据存储在可配置的索引中，支持实时更新
    - 可使用内置词库索引或自定义词库索引(需保持相同结构)

- 索引生命周期管理
    - delete action 支持同时基于索引创建时间和文档最新时间戳来执行删除操作

### Bug fix

- Rollup
    - 修复了平均值(avg)聚合计算错误

### Improvements

- 优化 rollup 索引的创建流程

## 1.10.1 (2025-01-24)

### Features

- Rollup 增加支持聚合的种类
    - 增加支持 Filter aggregation，某些场景可以用来替代 query
    - 增加针对个别字段自定义 special_metrics 指标的配置项
    - 增加支持 Bucket sort aggregation
- Rollup 查询 API 提供了 debug 参数，有助于调试

### Bug fix

- 修复数据节点和 master 节点角色分离时，Security 索引创建失败问题

### Improvements

- Rollup 查询 增加 response 标识是否有 rollup 数据
- Rollup response total hits 不再为 0
- Rollup job 支持 更新操作，通过更新索引文档实现
- rollup.hours_before 配置项只影响查询时间范围，不影响写入


## 1.10.0 (2025-01-11)

### Features

- Rollup 功能增强：新增并发限制、任务失败自动重启功能，支持批量启动、停止 Job， 并支持 date_range 聚合。
- 字段类型功能优化：新增 flattened_text 和 match_only_text 字段类型，支持更多查询场景；

## 1.9.0 (2024-10-17)

### Breaking changes

### Features

- 发布 rollup 功能
- 支持自动对 rollup 索引进行滚动，无需外部触发
- 支持 avg sum max min value_count percentiles 指标类型的聚合
- 支持 terms 聚合
- 支持对指标聚合进行 Pipeline 聚合
- 支持聚合前先对数据进行过滤
- 进行聚合查询时支持直接搜索原始索引，不用更改搜索代码

- 增加适配 logstash8.x 的请求 header
- \_cat/templates 增加 lifecycle 和 rollover 列的展示

### Bug fix

- 修复 rest-api template 测试错误

## 1.8.3 (2024-08-13)

### Bug fix

- 修复特定场景下 lucene 栈溢出问题
- 修复特定场景下字节处理空指针问题

### Improvements

- 更新依赖库至安全版本
- 优化开启 source_reuse 后内存使用性能
- 增加初始化密码环境变量,可手工设置 [EASYSEARCH_INITIAL_ADMIN_PASSWORD]({{< relref "/docs/deployment/install-guide/docker.md" >}}) 环境变量。

## 1.8.2 (2024-06-06)

### Breaking changes

### Features

### Bug fix

- 修复 source_reuse 与 索引 mapping 的 enable: false 冲突

### Improvements

- 升级部分依赖包版本，commons-collections to 3.2.2, snakeyaml to 2.0
- 优化 CCR 同步性能及调整 CCR 全局配置参数
- 优化插件配置命名，去除"plugins."
- 优化配置文件目录获取命名

## 1.8.0 (2024-04-30)

### Breaking changes

### Features

- 增加写入限流功能，可针对节点级（数据节点和协调节点）、分片级

### Bug fix

- 修复查询数据结果为空时，聚合出错问题
- 修复 Bundle 包在 MacOS 环境下 JDK 路径出错问题

### Improvements

## 1.7.1 (2024-03-01)

### Breaking changes

### Features

### Bug fix

- 修复 \_meta 不为空且 启用 source_reuse 时的映射解析错误
- 修复 source_reuse 下对多值还原不正确的问题
- 修复 source_reuse 和 alias 类型字段的冲突

### Improvements

- 改进跨集群复制的数据加载，增加对 source_reuse 索引的支持
- 内存断路器在触发 GC 时增加 full GC 回退
- 针对 String 类型的 TermsAgg 增加分片级别的内存断路检测

## 1.7.0 (2023-12-15)

### Breaking changes

### Features

- 发布快照搜索功能 Beta 版本，此功能旨在提高对已备份数据的使用效率。让用户利用对象存储（如 AWS S3、MinIO、Microsoft Azure Storage、Google Cloud Storage 等）技术来大幅降低存储成本。

### Bug fix

- 修复单个节点场景下，从快照恢复多个 shard 的索引时，恢复不完整的问题
- 修复无法删除索引已关联的 ILM 策略问题

### Improvements

- 初始化脚本优化，新增重复执行判断

## 1.6.2 (2023-12-01)

### Breaking changes

### Features

### Bug fix

- 修复跨集群复制（CCR）不能对自动滚动生成的索引进行同步的问题

### Improvements

- 优化初始化脚本，增加-s/-slient 自动安装参数。
- 新增含 jdk/plugins 的 [bundle 安装包](https://release.infinilabs.com/easysearch/stable/bundle/)

## 1.6.1 (2023-10-19)

### Breaking changes

### Features

- 增加 analysis-icu 插件

### Bug fix

- 修复 JDK 17 及更高版本运行告警及异常

### Improvements

- 安装脚本优化，避免脚本使用不当出现错误
- source_reuse 增加对 float，double，geo_point，half_float，ip 类型字段的压缩
- 优化启用 source_reuse 时的写入速度，压缩的字段越多，写入速度越快

## 1.6.0 (2023-09-22)

### Breaking changes

### Features

- 增加 \_field_usage_stats api，统计索引每个字段的访问次数
- 新增 \_disk_usage api，可以分析指定索引每个字段的磁盘占用大小
- 增加 flattened 类型，将 json 对象作为字符串处理，可以减少嵌套 json 型的文档的大小

### Bug fix

### Improvements

- source_reuse 增加对 \_source 中数字类型的值进行复用压缩，可进一步降低 \_source 磁盘占用
- 改进 source_reuse 筛选字段的逻辑

## 1.5.0 (2023-09-08)

### Breaking changes

### Features

- 增加 sql 插件，支持使用 REST 接口和 JDBC 进行 SQL 查询
- 支持 sql 常用函数、包括数学函数、三角函数、日期函数、字符串函数、聚合函数等
- sql 语句可以嵌入全文检索
- 增加 jdbc 驱动，可以通过用户密码或证书连接到集群

### Bug fix

- 修复 knn 插件的配置项导致非 knn 索引的 setting 不能正常解析的 bug

### Improvements

## 1.4.0 (2023-07-21)

### Breaking changes

### Features

- 索引生命周期管理增加 wait_for_snapshot 操作，在删除索引之前，等待执行指定的快照管理策略，这样可以确保已删除索引的快照可用
- 增加 analysis-hanlp 分词插件
- 增加 jieba 分词插件

### Bug fix

- 修复启用 index.source_reuse 时，对复杂多层 json 的 source 字段 解析不正确的 bug

### Improvements

- 更新索引生命周期管理 api 文档，增加策略应用和更新说明，增加 wait_for_snapshot 说明
- 执行 initialize.sh 命令时增加初始化确认提示，是否将 admin 密码记录日志。

## 1.3.0 (2023-06-30)

### Breaking changes

### Features

- 增加 kNN 检索插件：
  - 新增 knn_nearest_neighbors query api
  - Mapping 新增 knn_dense_float_vector 和 knn_sparse_bool_vector 数据类型
  - 支持近似 kNN 搜索和精确 kNN 搜索

### Bug fix

### Improvements

- admin 用户默认由 initialize.sh 脚本生成随机密码,增强了安全性
- 增加适配 Windows 平台
- 增加 Docker 镜像

## 1.2.0 (2023-06-08)

### Breaking changes

### Features

- 正式发布快照生命周期管理 (SLM) API, 支持定时备份和删除快照，以及保留快照的个数
- 增加 跨集群复制 (Cross-cluster replication) 功能：
  - 支持手动或自动复制索引
  - 支持暂停和恢复复制索引
  - 支持取消指定索引的跨集群复制

### Bug fix

- security 模块修复缺少某些角色验证属性的问题

### Improvements

- 兼容 ES6.0 版本的索引

## 1.1.1 (2023-05-25)

### Breaking changes

### Features

### Bug fix

- 修复模板别名在某些场景不生效的 bug
- 防止 BigArray 在某些场景发生内存泄漏
- 修复 SourceValueFetcher 可能遗漏字段的 bug

### Improvements

- easysearch.yml 增加 elasticsearch.api_compatibility 配置项,
  兼容 logstash-oss, filebeat-oss, apm-server-oss 等 Elasticsearch 的客户端

## 1.1.0 (2023-05-12)

### Breaking changes

- Lucene 版本升级到 8.11.2

### Features

- 增加 ZSTD codec，引入 ZSTD 压缩算法，对存储字段，doc_values，词典进行压缩。
- 增加 index.source_reuse 索引级别配置，对 \_source 进一步压缩。
- 提供索引生命周期管理 ILM 模块的功能，绝大部分 API 兼容 Elasticsearch

### Bug fix

### Improvements

- 减少冗余日志输出。
- 减少 modules 模块整体大小

## 1.0.0 (2023-04-06)

### Features

- 兼容 Elasticsearch7.x
- 支持加密传输，权限控制等 security 相关功能
- 相比 Elasticsearch 更加轻量级

### Bug fix

### Improvements


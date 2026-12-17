---
title: "升级手册"
date: 0001-01-01
description: "版本升级说明与迁移指南。"
summary: "升级手册 #  Easysearch 版本升级与迁移指南。
升级文档 #   从 1.15.x 迁移到 3.0.0：先升级到 2.5.1/2.5.2，完成系统索引迁移与业务准备，再升级到 3.0.0 K8s Operator 升级：使用 Operator 管理的集群升级 版本历史：各版本变更与不兼容调整  升级前建议 #   查阅目标版本的 发布日志，了解变更与破坏性更新 在测试环境验证升级流程 做好数据备份  从 1.15.x 升级时，2.5.1/2.5.2 任选一个作为中间版本。所有节点都运行所选版本后，再执行系统索引迁移和升级准备。 已运行 2.5.1 的集群无需先升到 2.5.2，已运行 2.5.2 的集群也无需退回 2.5.1。
升级到 3.0.0 前必须完成的 rollover #  如果 Console 等应用的写入别名仍指向 Lucene 8 历史索引，必须在集群全部节点运行 2.5.1 或全部运行 2.5.2 时执行 rollover。 确认新数据已写入新索引，并完成旧索引的写保护、flush 和主副本检查后，才能启动第一台 3.0.0 节点。 具体操作见迁移指南第四节。
升级到 3.0.0 时如何处理 Console 和插件的内部索引 #  Easysearch 3."
---


# 升级手册

Easysearch 版本升级与迁移指南。

## 升级文档

- **[从 1.15.x 迁移到 3.0.0]({{< relref "./migrate-1.15-to-3.0.md" >}})**：先升级到 2.5.1/2.5.2，完成系统索引迁移与业务准备，再升级到 3.0.0
- **[K8s Operator 升级]({{< relref "../deployment/install-guide/operator/upgrade.md" >}})**：使用 Operator 管理的集群升级
- **[版本历史]({{< relref "../release-notes/" >}})**：各版本变更与不兼容调整

## 升级前建议

1. 查阅目标版本的 [发布日志]({{< relref "../release-notes/" >}})，了解变更与破坏性更新
2. 在测试环境验证升级流程
3. 做好数据备份

从 1.15.x 升级时，**2.5.1/2.5.2 任选一个作为中间版本**。所有节点都运行所选版本后，再执行系统索引迁移和升级准备。
已运行 2.5.1 的集群无需先升到 2.5.2，已运行 2.5.2 的集群也无需退回 2.5.1。

## 升级到 3.0.0 前必须完成的 rollover

如果 Console 等应用的写入别名仍指向 Lucene 8 历史索引，**必须在集群全部节点运行 2.5.1 或全部运行 2.5.2 时执行 rollover**。
确认新数据已写入新索引，并完成旧索引的写保护、flush 和主副本检查后，才能启动第一台 3.0.0 节点。
具体操作见[迁移指南第四节]({{< relref "./migrate-1.15-to-3.0.md#四准备历史业务索引" >}})。

## 升级到 3.0.0 时如何处理 Console 和插件的内部索引

Easysearch 3.0.0 可以读取 1.15.x 创建的 Lucene 8 索引，但不能继续写入。升级前先检查索引的创建版本和写入方式。
即使索引名都以 `.infini_` 开头，监控数据和配置数据的处理方式也不同。

| 用途 | 常见名称 | 升级前（全部节点为 2.5.1 或全部为 2.5.2） | 全部节点升级到 3.0.0 后 |
| --- | --- | --- | --- |
| Console 监控、日志等持续追加的数据 | `.infini_metrics`、`.infini_logs` 等写入别名 | 如果仍写入 Lucene 8 索引，按上节执行 rollover。只对旧索引加写保护 | 确认通过别名能查到旧数据，新数据写入新索引。已配置 ILM 的索引还要检查后台任务 |
| Console 配置、IK 词典、Rules 规则等需要修改已有文档的数据 | `.infini_configs`、`.analysis_ik`、`.match_rules` | 对需要迁移的非滚动 Lucene 8 索引停写、备份、加写保护、执行 flush 并核对主副本 | 通过历史内部索引迁移接口重建，完成后继续使用原名读写 |

**迁移配置、词典和规则时**，先用 `GET /_migration/historical_internal_indices` 核对候选，再向同一路径提交 POST 请求。
只填写确认需要迁移且允许提交的原索引名。迁移期间仍可按原有权限读取，新增、更新和删除文档会被拒绝。
待每项状态为 `NO_MIGRATION_NEEDED` 且 `concrete_index` 与 `target` 一致后，通过原名验证配置更新、词典分词和规则读写。

**检查索引生命周期管理（ILM）时**，以监控索引为例，执行 `GET /.infini_metrics/_ilm/explain`，查看新旧索引各自的执行进度。
如果刚升级完只看到策略已初始化，等待后台调度后再查。旧索引应能识别已完成的滚动，新索引未达到滚动条件时继续等待属于正常情况。
集群为 `green` 只能说明分片分配正常，仍需确认后台任务在执行。

安全配置、ILM 配置和调度锁等已注册系统索引仍须在升级前通过 `/_migration/system_features` 迁移。
受保护索引的操作权限、写保护检查及迁移请求示例见[迁移指南第四节]({{< relref "./migrate-1.15-to-3.0.md#四准备历史业务索引" >}})和[第五节]({{< relref "./migrate-1.15-to-3.0.md#五从-251-升级到-300" >}})。

## 升级到 2.5.2：安全 agent 文件名

2.5.2 去掉三个安全 agent JAR 文件名的 `easysearch-` 前缀。使用完整发行包；保留旧 JVM 配置时，
将原 agent 行替换为以下内容，不要保留旧行或重复加载：

```text
21-:-javaagent:lib/security-agent.jar
```

同时检查 `jvm.options.d/`、`ES_JAVA_OPTS` 及自定义启动脚本中的 agent 路径。
保留 `-Djava.security.manager=disallow` 和其它必要 JVM 参数。配套文件为
`security-agent-bootstrap-2.5.2.jar`、`security-agent-policy-2.5.2.jar`，不能混用旧文件或仅手工改名 bootstrap；
agent manifest 的 `Boot-Class-Path` 必须指向同目录下的实际 bootstrap JAR。

3.0.0 的滚动升级入群范围包括 2.0.0、2.1.0、2.2.0、2.3.0、2.4.0 和所有 2.5.x 正式版本。已运行 2.5.2 的集群，可在
所有节点运行 2.5.2 时完成升级所需的系统索引迁移，再逐节点升级到 3.0.0。进入 3.0.0 前仍需满足
[历史索引与升级前检查要求]({{< relref "./migrate-1.15-to-3.0.md" >}})。

## 升级到 2.5.1：系统索引迁移

2.5.1 增加升级到 3.0.0 前的系统索引迁移能力。先将全部节点升级到 2.5.1，保留原数据、安全配置与节点身份，
再通过 `GET /_migration/system_features` 检查、`POST /_migration/system_features` 启动、GET 轮询结果。
1.15.x 集群可直接升级到 2.5.1，无需先安装 2.5.0；已经运行 2.5.0 的集群更新到 2.5.1 即可。
2.5.1 同时修复旧 ZSTD 索引混部写入误选只读格式的问题，支持保留旧段并在滚动升级期间继续读写。
无需额外迁移配置项；完整操作与备份要求见[迁移指南]({{< relref "./migrate-1.15-to-3.0.md#三在-251-中迁移系统索引" >}})。

沿用下文的 JDK 与安全 agent 配置要求，使用完整 2.5.1 包。2.5.1 发行包中的 agent 使用以下不带版本号的固定文件名；
保留旧 JVM 配置时，将原来带版本号的 agent 引用替换一次：

```text
21-:-javaagent:lib/easysearch-security-agent.jar
```

升级到 2.5.2 时改用上一节的新路径；仍须使用新发行包配套的 agent 和 bootstrap JAR，并同步其它必要 JVM 参数。

只有迁移任务创建后才启用持久版本门槛，此后低于 2.5.1 的节点不能再加入，迁移结束也不会取消该限制。
不准备升级 3.0.0 的集群，无需仅因更新到 2.5.1 就立即执行迁移；符合原版本兼容条件的旧业务索引仍按 2.5 系列行为读写。

## 升级到 2.5.0：JDK 与 JVM 安全配置

Easysearch 2.5.0 默认使用并推荐 **JDK 25**，Bundle 包默认内置 JDK 25。
对于已部署 JDK 21 且暂不方便升级 JDK 的客户环境，保留 JDK 21 兼容运行能力。
安全 agent 在 JDK 21 及以上统一加载，并要求禁用 JDK 自身的 SecurityManager。
JDK 26、27 已通过发行包实际启动验证，可正常运行；切换 JDK 时仍需同步下述必要启动参数。
详见[安装指南]({{< relref "../deployment/install-guide/_index.md" >}})。

如果升级时保留了旧的 `config/jvm.options`、`config/jvm.options.d/*.options` 或自定义 `ES_PATH_CONF`，
需对照新发行包逐项同步必要参数，不能只替换程序文件：

1. 保留 `-Djava.security.manager=disallow`，移除旧的 `allow`、启用 SecurityManager 的参数及其他冲突覆盖。
   也检查 `ES_JAVA_OPTS` 等额外参数。启动时会检查该属性严格为 `disallow` 且没有安装 JDK SecurityManager，否则拒绝启动。
2. 将旧的 `21:`、`25:` 两条 agent 配置替换为新包的单条 `21-:` 配置，并同步 jar 文件名：

   ```text
   21-:-javaagent:lib/easysearch-security-agent-2.5.0.jar
   ```

   上例用于 2.5.0；2.5.1 使用 `easysearch-security-agent.jar`，2.5.2 起使用 `security-agent.jar`。
   `21-:` 在 JDK 21 及以上生效。移除旧的重复引用，并检查 `jvm.options.d/` 和 `ES_JAVA_OPTS`，
   确保每次启动只加载一个安全 agent。保留随包提供的 bootstrap jar，避免混用旧版本文件。
   Windows NIO Selector 临时 socket 清理权限修复还涉及核心程序和相关模块策略，需使用配套的完整发行包，
   不能仅替换 agent jar 或修改 `jvm.options`。
3. 保留新包的 `21-:--enable-preview`、`19-:--enable-native-access=ALL-UNNAMED` 等必要 JVM 参数，
   再迁移自定义堆大小、GC 日志路径等配置。不要直接用旧配置覆盖新包配置。
   JVMCI 编译器相关的解锁、禁用及重新锁定三行使用 `21-26:` 条件；JDK 27 不再识别 `UseJVMCICompiler`，
   旧的 `21-:-XX:-UseJVMCICompiler` 会导致 JVM 启动失败。
4. 确认实际选中的 JDK。Linux/macOS 启动器使用 `jdk/` > `ES_JAVA_HOME` > `JAVA_HOME`；
   Windows `bin\easysearch.bat` 使用 `jdk/` > `JAVA_HOME`。已有 `jdk/` 时，仅设置环境变量不会切换运行时。

启动后可核对各节点实际运行时：

```bash
# 使用现有管理员密码
curl -ku 'admin:YOUR_PASSWORD' 'https://localhost:9200/_cat/nodes?h=name,jdk&v'
```

升级时保留原有数据目录、认证与 TLS 配置；上述 JVM 安全配置不要求重新生成证书或管理员密码。
`security.enabled: false` 也不会关闭安全 agent 或取消 SecurityManager 禁用校验。
详细参数与安全检查范围见[JVM 配置]({{< relref "../deployment/config/node-settings/jvm.md" >}})。

## 升级到 3.0.0：Java 客户端

3.0.0 源码和发布构建移除了 `client/rest-high-level`，不再从该模块生成
`com.infinilabs:easysearch-client`。使用 `org.easysearch.client.RestHighLevelClient` 的应用需要迁移。
低层 REST client 和 sniffer 继续保留，分别为 `com.infinilabs.easysearch.client:easysearch-rest-client`
和 `com.infinilabs.easysearch.client:easysearch-rest-client-sniffer`；低层客户端由调用方构造 HTTP 请求并解析响应。
SQL 插件继续使用节点内部客户端；原来依赖 High Level REST Client、没有产品调用入口的 SQL standalone 适配器随之移除。
这项移除不改变服务端 REST API；已有独立客户端与 3.0.0 的兼容性仍需按其实际请求验证。

## 升级到 3.0.0：分词与 ICU 排序键

3.0.0 使用 Lucene 10.5.2 和 ICU 77.1。升级前应使用业务样本核对分词结果、短语位置和排序结果。

IK 在后台预加载词典。词典尚未就绪时，需要分词的查询返回 HTTP 503，应在词典加载完成后重试。
历史只读索引的物理恢复和无需分词的 term 查询可以正常进行；这不表示其查询分析器已经就绪。
配置 `custom_dict_enable: true`、`dict_key: default` 时，需要在配置的词典索引中准备对应的 `default` 词条。
1.15.3 的这一配置曾走本地默认词典分支，升级前须检查实际词典来源，不能继续依赖该回退行为。
仅需本地词典的新分析链应显式关闭 `custom_dict_enable`；使用索引词典时应备份并准备所需词典数据，
核对加载后的实际词项与历史索引中的词项一致，再恢复业务查询。

Jieba 保留原有切分词项，并修正前后空白、CharFilter 和分析器复用时的偏移。
`jieba_index` 的重叠词项改用一致的位置图：例如“中华”和“中华人民共和国”从同一位置开始，
但跨越的位置长度不同。依赖旧 Jieba 短语或邻近查询结果的索引，应从原始文本重建到新索引，
用实际查询核验后再切换；不要将旧索引可读取等同于新旧位置语义一致。

Jieba 的自定义词典按节点独立加载，放在各节点的 `plugins/jieba/dic` 目录。
后台仍只追加尚未加载过的新 `.dict` 文件；修改或删除已加载文件不会热更新或删除词项。
新增词典时应先写完临时文件，再重命名为新的 `.dict` 文件名，避免扫描到尚未写完的内容。
新增文件读取或解析失败时保留此前词典并在后续扫描重试；节点关闭时会停止本节点的刷新任务。

`stemmer`、`snowball` 过滤器以及 `snowball` 分析器不再接受 `Kp`（包括 `kp`、`dutch_kp`、`dutchKp`）、
`Lovins` 和 `German2`。这些名称会在配置分析链时明确报错，不会自动换成另一种算法。
Lucene 已将 German2 合并到更新的 German 实现；Easysearch 要求显式选择迁移，避免旧索引的查询分词悄然变化。
若索引或模板使用了这些名称，应在升级前选择经过业务验证的受支持算法，创建新索引并重新索引，再切换读写入口。
只修改查询分词器或模板不会重写旧文档中的词元。

ICU 升级可能改变 `icu_collation` 过滤器和 `icu_collation_keyword` 字段生成的排序键。
即使 locale 和 strength 不变，新旧排序键也不能假定兼容；例如德语 primary 的 `a` 在 ICU 68.2 中为 `2a00`，
在 77.1 中为 `2b00`。旧键与新查询键混用可能影响精确匹配、范围查询、聚合和排序。
应保留原索引和备份，从原始文本在使用目标 ICU 版本的新索引中重新生成排序键，核验结果后切换；
没有原始文本时，应先准备可重新导入的数据来源。不要只替换节点插件后继续混写新旧键。
历史索引的物理可读性不代表其分词或排序键具有跨版本语义兼容性。

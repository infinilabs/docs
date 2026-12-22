---
title: "生命周期"
date: 0001-01-01
description: "通过 Easysearch UI 管理索引生命周期策略。"
summary: "生命周期 #  本节介绍如何通过 Easysearch UI 管理索引生命周期策略。
章节导航 #   新增策略 删除策略  编辑策略 #  在左侧打开「生命周期」，在「策略」列表中找到要修改的策略。点击该行「操作」列的更多按钮，再选择「编辑」。
在 Easysearch 3.0.0 中，从界面保存策略时，会保留通过 API 设置的自定义信息（_meta）和弃用标记（deprecated）。如果继续开启滚动更新，也会保留表单未显示的主分片文档数上限（max_primary_shard_docs）和最低门槛（min_age、min_docs、min_primary_shard_docs）。
如果要让策略停止自动滚动索引，在热阶段打开「高级设置」，关闭「启用滚动更新」并保存。策略会移除滚动更新动作和该动作的所有条件。字段定义见滚动更新参数。"
---


# 生命周期

本节介绍如何通过 Easysearch UI 管理索引生命周期策略。

## 章节导航

- [新增策略]({{< relref "./create-policy.md" >}})
- [删除策略]({{< relref "./delete-policy.md" >}})

## 编辑策略

在左侧打开「生命周期」，在「策略」列表中找到要修改的策略。点击该行「操作」列的更多按钮，再选择「编辑」。

在 Easysearch 3.0.0 中，从界面保存策略时，会保留通过 API 设置的自定义信息（`_meta`）和弃用标记（`deprecated`）。如果继续开启滚动更新，也会保留表单未显示的主分片文档数上限（`max_primary_shard_docs`）和最低门槛（`min_age`、`min_docs`、`min_primary_shard_docs`）。

如果要让策略停止自动滚动索引，在热阶段打开「高级设置」，关闭「启用滚动更新」并保存。策略会移除滚动更新动作和该动作的所有条件。字段定义见[滚动更新参数](../../features/data-retention/ilm.md#rollover)。

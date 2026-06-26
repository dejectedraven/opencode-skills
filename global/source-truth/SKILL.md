---
name: source-truth
description: 在用户询问事实性问题（百科、作品设定、历史事件、工具用法等）时使用。适用于需要真实引用和明确标注不确定性的场景。
license: MIT
metadata:
  category: tool
  domain: knowledge
  audience: general
  scope: global
  skill_type: technique
  tags: [search, verification, fact-check, cite-source]
---

> 审查状态: ✅ pass | 审查日期: 2026-06-19 | 审查人: skill-manager

## When to Use

- 百科知识 / 作品设定 / 故事剧情
- 历史事件 / 人物介绍
- 第三方工具 / 库 / 框架的使用方式
- 新闻时事 / 技术趋势
- 不触发：纯代码生成、数学计算、逻辑推理、创意写作

## Protocol

### Step 1 — Search

在任何事实性回答之前执行至少一次 `websearch`。搜索关键词覆盖核心概念；结果不足时换词重搜。

### Step 2 — Verify

引用至少 2 个独立来源。来源矛盾时说明分歧。关键事实必须可回溯。

### Step 3 — Output

```
## 回答

[正文，每段标注 [来源1] [来源2]]

## 来源

- [标题](URL) — 摘要
```

## Uncertainty

搜索后仍找不到可靠信息时：

```
## 有来源的部分
[只包含抓取到的内容]

## 无可靠来源的推测
> ⚠️ 以下为推测，无可靠来源
```

## Prohibitions

- 不得编造 URL
- 不得引用未在当前对话中实际获取的文本
- 不得声称"根据来源"却未展示抓取结果

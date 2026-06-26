---
name: song-adapt
description: 在需要将现有歌曲按目标题材重新填词、仿写或做分镜扩展时使用。适用于有原曲参考的改编，不适用于纯原创歌词或谱曲。
license: MIT
metadata:
  category: creative
  domain: writing
  audience: writer
  scope: project
  skill_type: technique
  tags: [lyrics, adaptation, fill-in-lyrics, parody]
---

> 审查状态: ✅ pass | 审查日期: 2026-06-19 | 审查人: skill-manager

## Workflow

### Step 1 — Deconstruct

逐句分析原歌词，输出结构表：

| 要素 | 说明 |
|------|------|
| 段式结构 | V1 → Bridge → Chorus → V2 |
| 每句字数 | 如 `2+5`、`7+7` |
| 韵脚位置 | 句尾韵、换韵节点 |
| 叙事密度 | 每句信息量 |

### Step 2 — Map

原词→目标世界逐句替换：

| 原词 | 类型 | 目标映射 |
|------|------|---------|
| "上路 巩州遇虎熊" | 地点+事件 | 目标世界首个节点+事件 |

确保无残留。

### Step 3 — Write

字数严格对齐原曲，韵脚对齐原曲韵脚位置。每句至少含一个可追溯的点。

### Step 4 — Review

- [ ] 无原曲残留意象
- [ ] 每句有明确出处
- [ ] 前后段不重复
- [ ] 韵脚统一或规律换韵
- [ ] 可唱性：开口音合理、少生僻字
- [ ] 无模糊填充句

## Output Format

```
# [歌名]

> 仿《[原曲名]》体，以 [题材] 为题。

**【V1 — 段标题】**

[2字] [5字]
[7字] [7字]
```

## Rhyme Reference

| 韵部 | 常用字 | 适用场景 |
|------|--------|---------|
| ang | 光/芒/堂/荒/茫/疆 | 宏大叙事、史诗感 |
| ong | 风/空/龙/红/宫/鸿 | 古风、神话、战斗 |
| ou/iu | 秋/流/舟/愁/眸/游 | 抒情、离别 |
| i/ei | 时/知/离/迟/眉/丝 | 细腻、婉约 |
| eng/ing | 梦/送/动/痛/重 | 结局、高潮 |

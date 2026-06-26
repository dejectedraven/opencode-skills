---
name: session-memory
description: >-
  在需要保存当前工作进度、恢复先前会话上下文或跨会话查询历史决策时使用。适用于长时间多会话项目维护。
metadata:
  audience: all
  scope: project
  category: tool
  domain: system
  skill_type: technique
  tags: [session, memory, history, checkpoint]
---

> 审查状态: ✅ pass | 审查日期: 2026-06-25 | 审查人: skill-manager

## Structure

```
{project_root}/
├── history/
│   ├── README.md
│   ├── _index.md            ← ~3 KB，覆盖式更新
│   └── OpenCode-xxx-xxx.md  ← 日志文件
└── .opencode/skills/session-memory/
    └── SKILL.md             ← 本文件
```

## Session Start

不主动读 history。先听用户需求，判断需要时才读 `history/_index.md`。

## Tracking (in-memory)

- 文件创建/修改/删除后
- 命令有实质输出后
- 做架构级决策后
- 用户说"接下来"等转折词后

## Checkpoint Trigger

1. Agent 自主判断
2. 用户说"保存进度"、"记录一下"

## Checkpoint Flow

1. 首次保存 → 向用户确认/修改标题
2. 覆盖式更新 `_index.md`（不追加，~3 KB）
3. 写入 `history/{workspace}-{type}-{event}.md`
4. 后续保存：替换 `_index.md`，追加日志
5. 标题变更：重命名日志文件

## Cross-session

- 用户问"之前那个 X" → grep `history/*.md`
- 搜索范围：`history/` + `%APPDATA%\ai.opencode.desktop\opencode.global.dat`
- 不够细时通过 `session_id` 读原始对话

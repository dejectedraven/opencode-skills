---
name: session-memory
description: >-
  管理项目会话记忆持久化。On-demand project context
  recovery via layered rolling-summary architecture.
  Tracks changes during session, triggers checkpoints, writes to
  history/ with constant-size rolling _index.md + per-date log files.
metadata:
  audience: all
  workflow: session-management
  scope: project
  category: tool
  domain: system
  tags: [session, memory, history, checkpoint]
---

## 目录结构
```
{project_root}/
├── history/
│   ├── README.md            ← 用户说明文档（你随时可以看）
│   ├── _index.md            ← 条件加载，~3 KB，覆盖式更新
│   └── OpenCode-xxx-xxx.md  ← 按需搜索加载
└── .opencode/skills/session-memory/
    └── SKILL.md             ← 本文件（项目级）
```

## 会话启动（条件触发，不浪费 token）

不要主动读取任何 history 文件。

1. 先听用户的第一个需求
2. 判断是否需要历史上下文：
   - 需要 → 读取 `history/_index.md` 恢复项目状态
   - 不需要或不确定 → 不读，直接工作
3. 工作中如果需要历史信息 → 再按需 grep/读取

## 运行中追踪

在以下时刻，在内存中暂存要点（不落盘）：
- 刚完成文件创建/修改/删除
- 刚运行有实质输出的命令
- 做出了架构级决策
- 用户说了"接下来"等转折词

## 检查点触发

1. Agent 自主判断符合上述条件
2. 用户自然语言："保存进度"、"记录一下"

## 检查点流程

1. **首次保存**：汇总运行期变更 → 向用户确认/修改标题
2. **更新 `_index.md`**（覆盖式替换，不追加，大小恒定 ~3 KB）
3. **写入日志文件**：`history/{workspace}-{类型}-{事件}.md`
4. **后续保存**：用最新信息替换 `_index.md` 对应字段，追加新 History 记录到日志文件
5. **标题变更**：自动重命名日志文件，更新 `_index.md` 索引

## `_index.md` 写入规则

- **必须覆盖式写入**，不追加
- 大小控制在 ~3 KB
- `session_count` 字段递增
- `Active Decisions` 保留跨会话仍然有效的决策
- `Next Steps` 仅保留最新待办
- 每份日志文件的 frontmatter 必须包含 `session_id`（对应 AppData 中的会话 ID）

## 跨会话查询

- 用户问"之前那个 X" → grep `history/*.md`
- 搜索范围：`history/` 目录 + `%APPDATA%\ai.opencode.desktop\opencode.global.dat`
- 若 summary 不够细 → 通过 `session_id` 从 AppData 读取原始对话

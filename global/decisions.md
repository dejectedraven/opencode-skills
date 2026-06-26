# 决策审计日志

### 2026-06-25 21:35 — move — skill-manager
- **操作**: move
- **目标位置**: global（`~/.config/opencode/skills/skill-manager/`）
- **来源**: project（`.opencode/skills/skill-manager/`）
- **触发原因**: skill-manager 作为 meta-skill 应全局管理所有项目与全局 skill
- **替代方案**: 保留在项目级
- **决策**: ✅ 移至全局
- **执行人**: agent（OpenCode）

### 2026-06-25 21:35 — move — session-memory
- **操作**: move
- **目标位置**: global（`~/.config/opencode/skills/session-memory/`）
- **来源**: project（`.opencode/skills/session-memory/`）
- **触发原因**: session-memory 不绑定特定项目，使用 `{workspaceRoot}/history/` 路径，全局更合理
- **替代方案**: 保留在项目级
- **决策**: ✅ 移至全局
- **执行人**: agent（OpenCode）

### 2026-06-25 21:40 — install — oh-story-claudecode
- **操作**: install（⏸️ 已暂停）
- **目标位置**: project（`.opencode/skills/oh-story-claudecode/`）
- **来源**: github.com/worldwonderer/oh-story-claudecode
- **触发原因**: 扩展网文写作能力
- **审查结论**: ⚠️ 有条件通过
- **替代方案**: 无（独特能力 — 13 个技能覆盖网文全流程）
- **决策**: ⏸️ 暂停（网络不可达）。恢复后执行安装。
- **执行人**: agent（OpenCode）

### 2026-06-25 21:45 — update — skill-manager
- **操作**: update
- **目标位置**: global（`~/.config/opencode/skills/skill-manager/SKILL.md`）
- **触发原因**: 吸收 OpenMontage 架构思想
- **新增内容**: 质量门禁（Error 级）、决策审计日志、知识分层、Skill 选择评分
- **决策**: ✅ 已更新
- **执行人**: agent（OpenCode）

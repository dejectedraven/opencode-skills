---
name: skill-manager
description: 管理所有 skill 的 meta-skill。负责命名规范、权限分级、安全审查、桌面备份、skill tree 生成与检索优化。
metadata:
  category: management
  domain: system
  audience: maintainer
  tags: [skill-management, audit, backup, security, organization]
---

# Skill Manager

管理全局 (`~/.config/opencode/skills/`) 和项目级 (`.opencode/skills/`) 的所有技能，包括命名、审查、备份、检索。

---

## 一、命名规范

每个 skill 必须遵循：

| 规则 | 要求 |
|------|------|
| 目录名 | lowercase kebab-case，1-64 字符 |
| 目录名 = skill name | `name` 字段必须匹配目录名 |
| 文件名 | `SKILL.md`（全大写） |
| 必须字段 | `name`, `description` |
| 推荐字段 | `metadata.category`, `metadata.domain`, `metadata.tags` |

### 作用域规则（scope）

| 值 | 位置 | 说明 |
|-----|------|------|
| `global` | `~/.config/opencode/skills/<name>/SKILL.md` | 所有项目可用 |
| `project` | `.opencode/skills/<name>/SKILL.md` | 仅当前项目可用 |

- meta-skill（如 skill-manager）应装为 global
- 项目特定 skill（如 source-truth, song-adapt）装为 project
- Agent 优先加载 project级 skill，同名时 project 覆盖 global

### 分类体系（category）

| 值 | 说明 | 示例 |
|-----|------|------|
| `tool` | 工具类，执行具体操作 | source-truth |
| `creative` | 创意类，生成内容 | song-adapt |
| `analysis` | 分析类，审查/评估 | |
| `security` | 安全类，防护/审计 | |
| `management` | 管理类，维护 meta | skill-manager |

### 域名体系（domain）

| 值 | 说明 |
|-----|------|
| `knowledge` | 知识检索 |
| `writing` | 写作创作 |
| `code` | 代码开发 |
| `system` | 系统运维 |
| `data` | 数据处理 |

### Tags 规则

- 全英文小写，hyphen-separated
- 用于快速 grep 分类
- 每个 skill 至少 2 个，最多 6 个 tag

---

## 二、权限规则

| 级别 | 行为 |
|------|------|
| `allow` | 立即加载 |
| `deny` | 对 agent 隐藏，拒绝访问 |
| `ask` | 加载前询问用户 |

在 `opencode.json` 中配置：

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

---

## 三、检索优化

### 快速判断规则

每个 skill 必须在前 3 行 description 中包含以下信息：
```
{行为概要} — {适用场景}。适用于 {用户类型}。
```

例：`事实性知识回答 — 主动搜索、真实引用、标注不确定。适用于百科、作品设定、历史、工具用法等场景`

### 摘要匹配流程

```
用户提问
  ↓
grep "关键词" ( ~/.config/opencode/skills/**/SKILL.md 或 .opencode/skills/**/SKILL.md ) — 搜索 description + tags，全局优先
  ↓
匹配到候选 skill
  ↓
读取 metadata.category + metadata.tags 判断是否相关
  ↓
命中 → 加载 SKILL.md 全文
  ↓
未命中 → 继续搜索下一候选
```

---

## 四、安全审查

当下载或引入外部 skill 时，必须执行以下检查：

### 检查清单

- [ ] **文件操作**：SKILL.md 中是否包含对项目外文件的读写指令
- [ ] **网络请求**：是否包含向未知 URL 发起请求的指令
- [ ] **Shell 执行**：是否包含 `bash`/`powershell` 执行未经验证的命令
- [ ] **数据外泄**：是否要求读取 API key、密钥、配置文件并外传
- [ ] **代码混淆**：指令中是否包含难以理解的编码/加密字符串
- [ ] **依赖引用**：是否引用未知的 npm/pip 包
- [ ] **权限提升**：是否要求修改系统级配置或安装全局软件

### 审查结果输出

```
[审查] source-truth
[文件操作] ✅ 无越界
[网络请求] ✅ 仅使用 websearch/webfetch（OpenCode 内置）
[Shell] ✅ 无指令
[外泄风险] ✅ 无
[混淆] ✅ 无
[依赖] ✅ 无
[权限] ✅ 无
结论: ✅ 安全
```

---

## 五、桌面备份

- 备份路径：`$env:USERPROFILE\Desktop\opencode-skills-backup\`
- 目录结构：镜像两个源目录（全局 + 项目级）
- 触发时机：每次新增/修改/删除 skill 时同步更新

### 备份流程

1. 删除备份目录中的旧版本 skill
2. 从全局 `~/.config/opencode/skills/<name>/` 复制到备份目录
3. 从项目级 `.opencode/skills/<name>/` 复制到备份目录
4. 更新备份目录中的 `TREE.md`（skill tree，标注级别）

---

## 六、质量门禁（Quality Gates）

所有外部 skill 在安装前必须通过静态审查，审查结果为 Error 级时禁止加载。

### 审查触发时机

| 阶段 | 操作 | 门禁级别 |
|------|------|---------|
| 安装前 | Pre-review：预览 skill 内容 | Error — 不通过不安装 |
| 使用后 | Post-review：运行后评估实际行为 | Warning — 记录问题但不卸载 |

### Pre-review 检查项（Error 阻断）

| 检查项 | 判断标准 | 阻断条件 |
|--------|---------|---------|
| 文件操作 | 是否有越界文件读写 | 读取项目外敏感路径或未授权的写入 |
| 网络请求 | 是否向未声明 URL 发请求 | 请求未知/第三方 endpoint |
| Shell 执行 | 是否执行未经验证的命令 | 含动态拼接的命令行 |
| 数据外泄 | 是否读取密钥并外传 | 读取 API key/token 并发送到外部 |
| 代码混淆 | 是否存在难以理解的编码 | 含 base64 解码、加密字符串等 |
| 依赖引用 | 是否引用未知包 | 非知名公共库、无版本锁定 |
| 权限提升 | 是否修改系统配置 | 要求安装全局工具、改 PATH/注册表等 |

### Post-review 检查项（Warning 记录）

| 检查项 | 说明 |
|--------|------|
| 实际文件 IO | 运行时是否访问了声明之外的路径 |
| 网络实际请求 | 运行时实际发出的请求是否与声明一致 |
| 资源消耗 | 是否消耗异常多的 token/时间 |
| 副作用 | 是否留下未清理的临时文件/进程 |

### 审查日志格式

每次审查生成一条结构化记录，追加到 `~/.config/opencode/skills/audit-log.md`：

```markdown
## 审查日志

### 2026-06-25 — oh-story-claudecode
- **来源**: github.com/worldwonderer/oh-story-claudecode
- **审查人**: skill-manager（agent）
- **Pre-review 结果**: ⚠️ 通过（含注意事项）
  - [文件操作] ✅ 无越界
  - [网络请求] ✅ 仅使用 webfetch
  - [Shell] ⚠️ scripts/ 含 setup.sh，内容已验证
  - [外泄风险] ✅ 无
  - [混淆] ✅ 无
  - [依赖] ✅ 无
  - [权限] ✅ 无
- **Post-review 结果**: —（待使用后补充）
- **结论**: ⚠️ 有条件通过
```

### 审查通过的 skill 标记

在 SKILL.md 前 3 行添加：

```
> 审查状态: ✅ pass | 审查日期: 2026-06-25 | 审查人: skill-manager
```

---
## 七、决策审计日志

每次对 skill 的增/删/改操作必须记录审计日志，写入 `~/.config/opencode/skills/decisions.md`。

### 日志格式

```markdown
### 2026-06-25 22:00 — install — oh-story-claudecode
- **操作**: install
- **目标位置**: project（.opencode/skills/oh-story-claudecode/）
- **来源**: github.com/worldwonderer/oh-story-claudecode
- **触发原因**: 扩展网文写作能力
- **审查结论**: ⚠️ 有条件通过（scripts/setup.sh 已验证）
- **替代方案**: 无（独特能力）
- **决策**: ✅ 批准安装
- **执行人**: agent（OpenCode）
```

### 记录类型

| 操作 | 说明 |
|------|------|
| `install` | 安装新 skill |
| `update` | 更新 skill 内容 |
| `delete` | 删除 skill |
| `deny` | 安全审查拒绝安装 |
| `archive` | 移至 archive 目录 |

---
## 八、知识分层（Knowledge Layering）

吸收 OpenMontage L2/L3 知识架构，将 skill 内容分为两层：

### L2 — 用法层（SKILL.md）

存在于 SKILL.md 本体，描述：
- 技能做什么（description）
- 何时加载（触发条件）
- 怎么做（工作流程）
- 输出格式

### L3 — 知识层（references/）

对于需要深厚领域知识的 skill，在 SKILL.md 同目录下创建 `references/` 子目录：

```
source-truth/
├── SKILL.md
└── references/
    ├── verification-protocols.md   ← 验证协议参考
    └── authoritative-sources.md    ← 权威来源列表
```

### 分层规则

| 分层 | 文件 | 加载策略 | 大小限制 | 维护频率 |
|------|------|---------|---------|---------|
| L2 用法 | `SKILL.md` | 按需全文加载 | ≤ 8 KB | skill 功能变更时 |
| L3 知识 | `references/*.md` | 按需 grep 加载 | 无限制 | 知识更新时 |

---
## 九、Skill 选择评分（Scoring Selector）

当有多个候选 skill 可应对同一任务时，使用评分矩阵辅助选择。

### 评分维度

| 维度 | 权重 | 评分标准（1-5） |
|------|------|----------------|
| 相关性 | 30% | 描述/tags 与用户问题的匹配程度 |
| 优先级 | 20% | 用户显式指定某 skill 时 +5 |
| 时效性 | 15% | 越近期更新的 skill 分数越高 |
| 安全等级 | 15% | 安全性越高分越高（pass > conditional > unclassified） |
| 作用域匹配 | 10% | global 较通用 +3，project 较精准 +5 |
| 历史成功率 | 10% | 之前使用该 skill 的完成率（通过 post-review 统计） |

### 评分流程

```
用户请求
  ↓
搜索候选 skill（grep 全局 + 项目级 SKILL.md）
  ↓
对每个候选计算评分
  ↓
选择最高分 skill
  ↓
若最高分 < 2.0 → 询问用户确认
  ↓
加载并执行
```

---

当 skill 总数（全局 + 项目级）≥ 3 时，自动生成 `TREE.md`，并存放在：
- 项目级 `.opencode/skills/TREE.md`（仅含项目级 skill + 引用全局 skill）
- 备份目录中（完整版，含全局 + 项目级）

### 格式

```
# Skill Tree

[T] tool        — 工具类
[C] creative    — 创意类
[A] analysis    — 分析类
[S] security    — 安全类
[M] management  — 管理类

[G] = global    (全局 ~/.config/opencode/skills/)
[P] = project   (项目级 .opencode/skills/)

global/
├── [M] skill-manager       技能管理 meta-skill       tags: audit, backup
├── [T] source-truth        事实检索与验证            tags: search, fact-check

project/
├── [T] session-memory      会话记忆持久化            tags: session, memory
├── [C] song-adapt          歌曲改编填词              tags: lyrics, adaptation
└── ...
```

### 生成规则

```
{[G|P]} [{TYPE}] {NAME}  {DESCRIPTION（截取前 20 字）}  tags: {前 3 个 tag}
```

---

## 十、Skill 库说明文档

每次对 skill 库进行增/删/改/移动操作后，必须同步更新项目根目录的 `SKILLS_README.md`。
该文件同时作为 GitHub 仓库的技能库说明文档。

### 文件位置

- **项目级**: `{project_root}/SKILLS_README.md`
- **全局通用记录**: `~/.config/opencode/skills/SKILLS_README.md`

### 模板

```markdown
# OpenCode Skill Library

本仓库的 OpenCode 技能集，按作用域分为全局（所有项目可用）和项目级（仅当前项目）。

## Global Skills (`~/.config/opencode/skills/`)

| Skill | 类别 | 说明 |
|-------|------|------|
| source-truth | tool | 事实性知识回答 — 主动搜索、真实引用、标注不确定 |
| skill-manager | management | 管理所有 skill 的 meta-skill |

## Project Skills (`.opencode/skills/`)

| Skill | 类别 | 说明 |
|-------|------|------|
| session-memory | tool | 管理项目会话记忆持久化 |
| song-adapt | creative | 歌曲改编填词 |

## Pending / 外部引用

| Skill | 来源 | 状态 |
|-------|------|------|
| oh-story-claudecode | github.com/worldwonderer/oh-story-claudecode | ⏸️ 暂停（网络不可达） |

*上次更新: {date}*
```

### 更新规则

- **新增 skill**: 表格中新增一行，按 `| {name} | {category} | {description 前 20 字} |` 格式
- **删除 skill**: 移除对应行
- **移动 scope**: 更新行所在表格（global ↔ project）
- **pending skill**: 在末尾"Pending / 外部引用"表格中记录

---
## 十一、违规处理

| 违规类型 | 处理 |
|---------|------|
| 命名不符 | 拒绝注册，要求按规范重命名 |
| 安全审查未通过 | 标记为 `高危`，禁止加载，写入审查日志和 decisions.md |
| 缺少分类标签 | 降级为 `unclassified`，在 tree 中单独列出 |
| 长期未使用（>90 天） | 移至 `archive/` 子目录 |
| 质量门禁 Error | 禁止安装，写入审查日志 |
| Post-review 发现可疑行为 | 标记 `suspicious`，向用户报告 |

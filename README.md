# OpenCode Skills

我的 [OpenCode](https://opencode.ai) 技能库，按作用域分为全局和项目级，由 `skill-manager` 统一管理。

## 目录结构

```
opencode-skills/
├── global/          ← 全局 skill（所有项目可用）
│   ├── skill-manager/    技能管理 meta-skill
│   ├── source-truth/     事实检索与验证
│   └── github-push/      Git 推送
├── project/         ← 项目级 skill（仅指定项目）
│   ├── session-memory/   会话记忆持久化
│   └── song-adapt/       歌曲改编填词
├── audit-log.md     安全审查日志
├── decisions.md     决策审计日志
└── SKILLS_README.md 详细说明
```

## 设计原则

- **description = 触发条件** — 每个 skill 描述"何时使用"而非"做什么"，遵循 Superpowers writing-skills 实践
- **质量门禁** — 外部 skill 安装前通过 7 项安全检查（文件操作/网络请求/Shell/外泄/混淆/依赖/提权）
- **TDD for Skills** — 新建或修改 skill 必须 RED→GREEN→REFACTOR 循环验证
- **桌面备份 → GitHub 同步** — 每次 skill 变更自动备份到桌面并推送到此仓库

## 使用方式

全局 skill 对所有 OpenCode 项目生效；项目级 skill 仅对当前项目生效。同名 skill 时项目级覆盖全局级。

详见 [`SKILLS_README.md`](SKILLS_README.md)。

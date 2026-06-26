---
name: github-push
description: >-
  在用户要求推送到 GitHub、初始化仓库或恢复推送失败时使用。适用于从零搭建或认证超时恢复场景。
metadata:
  category: tool
  domain: code
  audience: all
  scope: global
  skill_type: technique
  tags: [git, github, push, deployment, auth]
---

> 审查状态: ✅ pass | 审查日期: 2026-06-19 | 审查人: skill-manager

## Triggers

用户说： "推送到 GitHub" / "上传到远程仓库" / "git push" / "需要 GitHub 备份"

## Workflow

### Stage 1 — Pre-check

```bash
git status                    # fatal → git init
git branch --show-current     # not main → git branch -M main
git remote -v                 # 无输出 → git remote add origin <url>
```

### Stage 2 — Push

```
git init → git add -A → git commit -m "..." → git branch -M main → git remote add origin <url> → git push -u origin main
```

### Stage 3 — Auth

**方式 A：HTTPS（弹窗登录）**

首次 `git push` 会弹出浏览器 GitHub 登录页，超时窗口约 3-5 分钟。

- 超时: `Authentication failed` → 重试即可
- 凭证缓存到 Windows 凭据管理器

**方式 B：SSH Key（推荐，更稳定）**

当 HTTPS 被网络阻断（`Connection was reset`）时使用。

```bash
# 1. 生成 key
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519_github" -N '""'

# 2. 配置 ~/.ssh/config
# Host github.com
#   HostName github.com
#   IdentityFile ~/.ssh/id_ed25519_github
#   IdentitiesOnly yes

# 3. 打印公钥 → 手动加到 GitHub Settings → SSH Keys
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_github.pub"

# 4. 切到 SSH remote 并推送
git remote set-url origin git@github.com:user/repo.git
git push -u origin main
```

## Quick Reference

| 场景 | 命令 |
|------|------|
| 全新仓库 | 全流程 |
| 改远程 | `git remote set-url origin <url>` |
| 远程有分歧 | `git pull --rebase origin main` → `git push` |
| 推送被拒 | `git pull --rebase` → `git push` |

## Error Quick Reference

| 错误 | 解决 |
|------|------|
| `not a git repository` | `git init` |
| `remote origin already exists` | `git remote set-url origin <url>` |
| `Authentication failed` | 重试 `git push` |
| `Recv failure: Connection was reset` | HTTPS 被阻断 → 切到 SSH 方式 |
| `failed to push some refs` | `git pull --rebase` |
| `src refspec main does not match any` | 先 add + commit |

---
name: github-push
description: >-
  Git 仓库初始化到 GitHub 推送全流程。覆盖首次认证超时、远程已存在、分支管理、重试处理。适用于从零搭建或恢复推送场景。
metadata:
  category: tool
  domain: code
  audience: all
  tags: [git, github, push, deployment, auth]
---

# GitHub Push — 自动上传 Skill

## 触发条件

用户说以下任意一句：
- "推送到 GitHub"
- "上传到远程仓库"
- "git push"
- "需要 GitHub 备份"

## 工作流程

### 阶段 1：前置检查

```bash
# 检查是否 git 仓库
git status                    # fatal: not a git repository → 需要 git init

# 检查当前分支名
git branch --show-current     # 不是 main → git branch -M main

# 检查远程仓库
git remote -v                 # 无输出 → 需要 git remote add origin <url>
```

### 阶段 2：执行推送

顺序执行，验证上一步再走下一步：

```
Step 1: git init                    # 仅首次
Step 2: git add -A                  # 暂存所有文件
Step 3: git commit -m "..."         # 自定义或自动生成消息
Step 4: git branch -M main          # 统一主分支名
Step 5: git remote add origin <url> # 仅首次
Step 6: git push -u origin main     # 推送
```

### 阶段 3：首次认证处理（⚠️ 关键陷阱）

`git push -u origin main` 首次执行时：

```
1. 终端输出提示 → 弹出浏览器 GitHub 登录页
2. 用户必须在浏览器中完成登录授权
3. 登录成功后终端自动继续
4. 超时窗口约 3-5 分钟 —— 用户可能没注意到弹窗
```

**超时表现**：
```
remote: Invalid username or password.
fatal: Authentication failed for 'https://github.com/...'
```

**超时处理**：
```bash
# 重试即可，再次触发登录弹窗
git push -u origin main
```

GitHub 登录凭证会自动缓存到 Windows 凭据管理器，后续推送不再弹窗。

## 常见场景清单

| 场景 | 命令 | 说明 |
|------|------|------|
| 全新仓库 | 全流程 step 1-6 | 首次推送 |
| 已有仓库、改远程 | `git remote set-url origin <url>` | 远程地址变更 |
| 远程已有不同历史 | `git pull --rebase origin main` → `git push` | 合并远程变更 |
| 推送被拒（non-fast-forward） | `git pull origin main --rebase` → `git push` | 远程有提交未拉取 |
| 只想更新 README | `git add README.md` → `git commit -m "..."` → `git push` | 单文件推送 |

## 错误速查

| 错误信息 | 原因 | 解决 |
|---------|------|------|
| `fatal: not a git repository` | 未 git init | `git init` |
| `fatal: remote origin already exists` | 已添加过远程 | `git remote set-url origin <url>` |
| `Authentication failed` | 登录超时/凭据无效 | 重试 `git push` 触发重新登录 |
| `failed to push some refs` | 远程有本地没有的提交 | `git pull --rebase` 后重试 |
| `src refspec main does not match any` | 无提交 | 先 `git add + git commit` |
| `OpenSSL SSL_read: Connection was reset` | 网络问题 | 重试 |

## 项目经验

### MiMo Code Desktop 推送实录

```bash
# 前期准备（在 D:\aiapp\mimo 目录下）
git init                                    # 初始化仓库
git add -A                                  # 暂存所有文件
git commit -m "Initial release"             # 首次提交
git branch -M main                          # 重命名分支

# 添加远程
git remote add origin https://github.com/dejectedraven/mimo-code-desktop.git

# 推送（此处弹出浏览器登录页面）
git push -u origin main
# 问题：第一次登录 GitHub，浏览器弹窗没注意到
# 超时后显示 Authentication failed
# 解决：重试 git push，浏览器再次弹窗，完成登录
# 推送成功
```

**教训**：首次推送必须主动告诉用户"浏览器会弹窗，去登录 GitHub"。不说的话用户可能以为卡住了。

## 扩展

- **SSH 方式**：`git remote set-url origin git@github.com:user/repo.git`（需配 SSH key）
- **GitHub CLI**：`gh repo create` 可一步建库 + 推送
- **token 认证**：`git remote set-url origin https://token@github.com/user/repo.git`

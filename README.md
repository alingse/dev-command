# dev-command

个人开发工作流 Skills 集合，适用于 Codex 及兼容 `SKILL.md` 的 Agent。

## Skills

| Skill | 用途 |
|------|------|
| `apply-rfc` | 从 RFC/需求到经过双重审查、测试、PR 与 CI 守护的完整交付 |
| `commit-pr` | 安全提交目标改动、推送分支并创建聚焦的 PR |
| `commit-code` | 只提交并推送目标改动，不创建 PR |
| `human-review` | 启动浏览器人工审查并闭环处理行级反馈 |
| `babysit` | 持续处理 PR 评论、冲突和 CI，直到可合并 |
| `code-simplifier` | 在保持行为不变的前提下简化本次改动 |
| `dump` | 把长会话压缩为可继续执行的 `current.task.md` |
| `apply-mr-comment-review` | 获取并应用 GitHub/GitLab 审查评论 |
| `fix-ci` | 诊断并修复 CI/CD 构建错误 |
| `weekly-work-summary` | 基于最近 7 天的 PR/MR 生成工作总结 |

每个 Skill 独立位于 `skills/<name>/SKILL.md`，可以复制或链接到个人
Agent skills 目录使用。

## 依赖

部分 Skills 需要额外 CLI：

```bash
# GitHub
brew install gh && gh auth login

# GitLab
brew install glab && glab auth login

# human-review
cargo install human-review
```

MIT License

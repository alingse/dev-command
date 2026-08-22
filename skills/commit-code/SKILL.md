---
name: commit-code
description: 安全提交并推送本任务改动，但不创建 PR。当用户要求 commit、commit and push，或提供 commit message 时使用。
---

# 安全提交代码

检查分支、upstream、staged/unstaged diff 和 untracked 文件，把任务改动与预先存在的
用户改动、生成文件区分开。

- 只用 `git add -- <paths>` 暂存目标文件，禁止 `git add .`。
- 不得提交预先 staged 的无关改动。如果隔离任务必须扰动用户 index，改用独立
  worktree，或停止并说明问题。
- 执行仓库要求的 format 和检查，以及与改动行为相称的测试；记录未运行项及原因。
- 用户提供的 message 符合项目规范时直接使用，否则根据真实 staged delta 生成简洁的
  conventional commit。
- 对已有 upstream 的分支正常 push；新功能分支设置 upstream。除非用户明确要求，
  不得 force push、合并、部署或创建 PR。
- 不得提交 secrets、环境转储、构建垃圾或无关文件。

最终报告 commit hash 和 subject、推送分支、运行的检查，以及刻意保留未提交的文件。

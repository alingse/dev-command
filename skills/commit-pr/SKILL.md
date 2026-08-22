---
name: commit-pr
description: 安全提交本任务改动、推送功能分支并创建聚焦的 PR。当用户要求提交 PR、push and create PR，或把本地改动提交为 pull request 时使用。
---

# 提交并创建 PR

创建只包含本任务改动、便于审查的单一 PR。本工作流不授权合并、部署、force push
或无关清理。

## 确认仓库约定

1. 读取适用的仓库指令以及 Git/PR 贡献文档。
2. 检测代码托管平台和已认证 CLI。base 优先采用用户指定或仓库 workflow 的值，
   其次才是远端默认分支；不得硬编码 `main` 或 `dev`。
3. 检查 `git status --short --branch`、staged/unstaged diff、untracked 文件、
   upstream、分支独有 commit 和 merge-base delta。
4. 检查当前分支是否已经关联 open PR/MR。已有请求时默认更新该请求，不得重复创建；
   只有用户明确要求独立 PR，且改动已隔离到新分支时才另建请求。

以 `merge-base..HEAD` 加当前 overlay 为事实来源。不得用 `HEAD~N` 推断 PR 范围，
因为其中可能包含 rebase 后或已经合并的历史。

## 保护用户改动

- 把文件区分为任务改动、预先存在的用户改动和生成文件。
- 只用显式路径暂存任务文件，禁止 `git add .`。
- 不得提交 index 中预先存在的无关文件。无法在不修改用户 index 的前提下安全隔离
  时，改用独立 worktree/分支，或停止并说明准确冲突。
- 当前分支包含无关 commit 时，从刷新后的 base 直接创建任务分支/worktree，不能从
  当前 `HEAD` 派生。
- 当前位于项目 base 分支时，提交前创建符合仓库规范的 topic branch；不得把任务
  commit 直接留在 base 分支上。
- 不得把 autostash、破坏性 Git 命令或 force push 当作便利手段。

## 验证并提交

执行仓库要求的 formatter 和检查，以及与改动风险相称的测试。记录未运行检查及原因。

根据真实 delta 选择分支名和 commit subject，并遵守仓库命名规范。如果 delta 包含
多个无关主题，在 push 前停止并询问是否拆分。

commit 后重新计算 merge-base log 和 diff。分支名、commit subject、PR 标题和正文
必须描述同一个逻辑改动。

## 推送并创建 PR

正常推送当前功能分支，不得重写已发布历史。PR 正文基于完整 base delta 编写，并包含：

- 改了什么以及原因；
- 实际运行的测试/检查及结果；
- 相关风险、migration、rollout/rollback 或后续事项。

遵守用户或仓库对语言以及 Draft/Ready 的约定。使用对应平台 CLI，例如
`gh pr create` 或 `glab mr create`。桌面浏览器可用时，打开新 PR 和 PR/MR 列表。

创建后重新读取 PR/MR 的 base、head、commit 和文件列表，确认远端请求与本地最终
delta 一致。如果平台返回已有请求，应更新并报告已有 URL，不能再创建重复请求。

最终报告 commit、推送分支、检查结果、刻意排除的文件以及可点击的 PR URL。

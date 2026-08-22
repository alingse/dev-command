---
name: babysit
description: 持续监控已有 PR 的最新 head，处理未解决评论、安全解决冲突并修复范围内 CI 失败，直到 PR 可合并。当用户要求 watch、babysit 或把 PR 守护到可合并时使用。
---

# 守护 PR

定位用户指定的 PR，或当前分支关联的 PR。遵守仓库 workflow，循环检查最新 head，
直到它达到可合并状态。

## 守护循环

1. 刷新 PR 元数据、base/head SHA、mergeability、required checks、reviews、
   unresolved threads 和相关 issue comments。
2. 忽略已被新 head 取代的 CI run 和已解决 thread。只读取验证 finding 所需的最少
   评论上下文。
3. 用当前代码验证人工和 bot finding。修复有效的范围内问题，增加回归测试，运行
   相关检查，用显式路径提交并正常 push。
4. 只修复由本 PR 导致的 CI 问题。不得削弱测试、修改 CI 政策或进行无关改动来制造
   绿色结果。
5. 对看似无关的合并 blocker，检查分支是否落后 base，以及 base 是否已有修复。
   只有 worktree 干净且仓库 workflow 允许时才同步，然后重跑受影响检查。
6. 只有两侧意图都清楚时才解决冲突。意图存在实质冲突时，在发布推测性解决方案前
   停止并请求确认。

每次 push 后继续检查，因为新 head 的评论、checks 和 mergeability 都可能变化。
长时间等待期间发送简短进度更新。

## 完成条件

只有当前 head 无冲突、required checks 无失败或 pending、且没有未解决的有效 change
request 时才算成功。仓库政策要求的人工审批如果无法由 Agent 满足，可以保持待处理，
但必须准确报告。

除非用户另行明确授权，否则不得合并、部署、force push 或修复无关失败。

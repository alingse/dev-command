---
name: fix-ci
description: 诊断并修复当前分支或指定 PR/run 的 CI 失败，然后验证最新 head。用户要求调查或修复 CI 时使用；如果还要持续处理评论、冲突和整体可合并状态，应使用 babysit。
---

# 修复 CI

找到有证据支持的根因，实施最小范围修复并在本地验证。不得根据过期日志猜测，也不得
削弱检查来获得绿色结果。

## 确认目标与授权

按以下优先级定位：用户指定的 run URL/ID、指定的 PR/MR、当前分支关联的请求、当前
分支最新 run。检测实际 CI 平台和仓库 workflow，不假设 provider 或 base。

修改前确认：

- PR/MR 的 base 和 head SHA；
- 失败 run 的 head SHA，以及它是否仍代表最新 head；
- 用户授权的是本地修复，还是也包括 commit/push；
- 当前 worktree 是否存在无关用户改动。

本地 head 与失败 SHA 不一致时，先 fetch 并厘清上下文，不能直接应用过期 finding。

## 诊断

先读取 failed job log，再按需查看完整日志；定位第一个因果失败，而不是后续噪声。多个
job 同时失败时，先判断是否存在共同根因。

把问题归类为代码/测试、依赖、配置、基础设施、flaky，或 synthetic merge ref 导致；
可行时用最窄的等价命令在本地复现。

怀疑分支过期时，同步前必须确认：

- 失败行为来自 base 而非 PR head，或 merge ref 能解释差异；
- 分支确实落后配置的 base；
- 仓库 workflow 允许所选 merge/rebase 策略；
- worktree 足够干净，不会危及用户改动。

不得把无关的 base 文件复制进 PR 来满足 merge-ref 检查。缺少相应授权时不得 rebase、
autostash 或 force push。

## 修复与验证

- 在 PR 范围内修复根因。
- 只有旧测试预期可证明错误时才能修改测试；不得仅为 CI 通过而删除、skip、放宽测试
  或增加 retry。
- 除非任务本身针对这些配置，否则不得修改 CI workflow、lint 政策或 required-check
  配置。
- 行为发生变化时增加回归测试。
- 运行失败命令或最接近的本地等价命令，再执行相称的 format、lint、typecheck、build
  或 integration 检查。

如果已授权 commit/push，只用显式路径创建聚焦 commit，正常 push，并监控当前 head
的新 run。再次失败时继续诊断。如果 CI 在合理监控窗口后仍 queued/running，应报告
pending 状态和 run URL，不能宣称成功。

## 报告

说明目标 run 和 SHA、根因证据、修改文件、本地检查、commit/push 状态，以及最新 CI
结果和 URL。明确区分：已修复且绿色、已修复但仍 pending、无关基础设施失败、flaky
失败，以及缺少用户授权而 blocked。

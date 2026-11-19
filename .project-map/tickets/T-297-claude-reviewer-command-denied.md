---
id: T-297
title: Claude Code 审查员的变异检查命令被权限拒绝，交不出结论
type: build
status: open
blocked_by: []
claimed_by:
supersedes:
ready: no
---

## What to build

审查员的角色卡要求它在一次性候选副本里构造 2～5 个错误实现，跑完成条件，逐个写明命令和结果（`workbench/roles/reviewer.md`）。实跑第一段里，Claude Code 审查员用一条 Bash 命令同时跑完成条件和 5 个变异，命令被会话的权限模式拒绝。角色卡又写着“命令被拒是工作台设的边界，不要换路径、换命令绕过”，它于是停下，没有提交结论，审查暂停，任务进入 paused（隔离库问题记录 `208783d8`，`review_result_missing`；`evidence/2026-11-13-real-use-audit/RESULTS.md` 的 S1 第三轮）。

审查员的启动参数是 `--permission-mode dontAsk`，允许 `Bash`、`Read`、`Glob`、`Grep` 和对候选副本的 `Edit`（`workbench/src/panes.ts:149-160`）。被拒的到底是哪一类命令，没有查清。只观察到一次，当时的模型是 Haiku。

先复现并查清被拒的原因，再让权限和角色卡说同一件事：角色卡要求做的事，权限要放行；权限不放行的事，角色卡不要求。

## Acceptance

- [ ] 真实入口复现：Claude Code 审查员在候选副本里跑完成条件和变异时被拒；记下被拒的命令和拒绝原因。复现不出来就记下试过的命令，本票保持 INCOMPLETE。
- [ ] 查清原因，写进本票。
- [ ] 修后：审查员在候选副本里完成变异检查并提交结论。
- [ ] 反例：审查员写候选副本以外的路径仍被拒；候选 worktree 和 worker 的 worktree 没有被改动。
- [ ] Codex 审查员的现有行为不回归。

---
id: T-285
title: 任务卡的模型与强度留空时取工作台设置里的默认值
type: build
status: open
blocked_by: []
claimed_by:
supersedes:
ready: no
---

## What to build

设置页写着“主控派发新会话时按角色取这里的模型和思考强度”，但任务卡的模型和强度是必填项，模板给的却是空值（`workbench/src/gates/taskCards.ts:122`、`189-190`）。主控只能自己找一个值填上。

- 任务卡的执行器只必填 CLI。模型、强度留空，就在派发时取工作台设置里该角色的值；启动记录照旧写下实际用的值。
- 派发命令里显式给的模型和强度仍然优先。
- 主控能用一条只读命令看到当前的默认值。
- 审查员用什么，与 T-256 的决定保持一致。

来由：两段实跑都撞到这一条。第一段主控去读了用户的 Codex 配置，填了 `gpt-6-astra medium`；第二段保存任务卡被拒 `invalid_task_card`（`executor.model`，隔离库 seq 1270）后，主控到 `~/Library/Application Support/Enchanted` 里找设置文件，那是存放操作员凭据的目录（`evidence/2026-11-13-real-use-audit/STATUS.md` 的越界记录）。

## Acceptance

- [ ] 修前红态，真实入口：模型留空的任务卡保存被拒 `invalid_task_card`。
- [ ] 修后：留空的卡能保存和派发，worker 的启动参数是设置里的值；改了设置以后，下一次派发用新值。
- [ ] 派发命令里给了模型和强度时，用命令里的值。
- [ ] 反例：CLI 留空或不在支持列表里，仍被拒。
- [ ] `a2a help` 和 a2a 技能说明里写明留空的含义。

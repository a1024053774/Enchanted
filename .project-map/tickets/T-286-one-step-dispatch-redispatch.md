---
id: T-286
title: 一步派发与一步重派
type: build
status: open
blocked_by: [T-278]
claimed_by:
supersedes:
ready: no
---

## What to build

主控现在派一张票要 4 条命令（`card_template → card_save → create → dispatch`），修订重派也要 4 条（`card_save → revise → reclaim → dispatch`），还要先手工保存旧执行的编号（`workbench/src/terminalCli.ts:10-58`）。正式库里因此被拒的次数：`card_save invalid_task_card` 9 次、`dispatch path_overlap` 8 次、`create invalid_work_branch` 3 次。

- **一步派发**：给一张任务卡文件，一条命令完成校验、存卡、注册和派发。哪一步被拒，回执里写明是哪一步、为什么。
- **一步重派**：对已注册的任务，一条命令完成回收旧执行（按 T-278 的规则）和派发；带了新卡就同时完成存卡和修订。不用主控保存旧执行的编号。
- 两条命令调用的是同一组门禁检查，不另做一套；原来的分步命令保留，用于排障。
- `a2a help` 的派发说明相应缩短。帮助里针对验收脚本自检的那十来行规则是否保留，不在本票（见发现记录 D2）。

## Acceptance

- [ ] 真实入口：一条命令从任务卡文件到 worker 开始干活。
- [ ] 真实入口：worker 死掉后，一条命令回收并重派，主控没有手抄任何编号。
- [ ] 带新卡的重派：旧交付被撤销，新 worker 按新卡干活，与分步做的结果一致。
- [ ] 反例：路径重叠且没写理由时仍被拒；旧 worker 还在运行时重派被拒，并提示先停止（T-279）。
- [ ] 分步命令的现有测试不回归。

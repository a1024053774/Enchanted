---
id: T-281
title: Codex 的“Trust this folder?”怎么处理
type: decide
status: open
blocked_by: []
claimed_by:
supersedes:
ready: no
---

## Question

项目目录不在用户的 Codex 信任列表里时，派出去的 Codex worker 一启动就停在“Trust this folder?”。这一步由谁来过？

## 事实

- 现在的规则是继承用户的信任，后台不替 worker 按“Trust and continue”（T-141；`workbench/src/panes.ts:1306-1316`）。后台识别到这个画面后，把窗格记为失败，状态记为“未知”。
- Codex 的提示写明：信任会作用到仓库根目录并保存。也就是会写用户的 `~/.codex/config.toml`。
- 实跑第一段：新项目的两个 Codex worker 同时卡在这里，界面上没有任何地方说明原因，回收被拒，最后靠杀进程解决（`evidence/2026-11-13-real-use-audit/RESULTS.md` 的 S1）。换到一个 Codex 已经信任的目录后，同样的派发正常。
- 对 Claude Code worker，后台会替它答信任提示（用户 2026-10-21 的决定）；对 agy，写 `~/.gemini` 的信任是用户批准的唯一全局配置例外。

## 选项

- **A（建议）**：派发前检查。项目目录不在 Codex 的信任列表里时，`dispatch` 直接拒绝并说明原因；界面给一个“让 Codex 信任这个项目”的按钮，用户亲手点了以后，后台才替 worker 按一次。不点就不写 `~/.codex`。
- **B**：后台像对 Claude Code 那样直接替 worker 按“Trust and continue”。这要把写 `~/.codex/config.toml` 列为第二个全局配置例外。
- **C**：维持现状，只把原因显示出来（T-280）。用户自己到终端里信任一次。

不管选哪个，T-280 都要把这个原因显示出来。

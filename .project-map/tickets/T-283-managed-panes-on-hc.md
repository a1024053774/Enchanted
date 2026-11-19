---
id: T-283
title: 受管窗格走 hc：后台重启后接回原来的 worker 与审查员
type: build
status: open
blocked_by: [T-282]
claimed_by:
supersedes:
ready: no
---

## What to build

T-209 已定：后台重启接回原 attempt，取代 T-096 的裁定 B。现在的代码仍是裁定 B：后台一重启，受管 worker 和审查员按规则不恢复，只能回收后重派（`workbench/src/panes.ts:933-937`）。正式库里窗格恢复失败 21 次，原因全部是 `restore_managed_attempt_requires_reclaim`，没有一次成功；每次装新版都要重启后台。

按 [hc 运行时规格](../specs/hc-runtime-2026-10-31.md)的后续切片做最薄的一刀：

- 受管 worker 和审查员的窗格由私有 hc core 托管（现在走 node-pty：`workbench/src/panes.ts:721`、`971`、`1224`）。
- 后台重启后按身份接回同一个进程、同一次执行；之后的交付、验收、审查、集成照常。
- core 崩溃时进程已经不在，按 T-278 的规则回收，界面按 T-280 说明原因。
- 受管窗格的 node-pty 路径删掉，不留两套。
- 修订[恢复规格](../specs/recovery-2026-10-06.md)。

不在本票：状态统一取 hc 事件；worker 卡住经父子通知推给主控（先由 T-280 承担）。

## Acceptance

- [ ] 修前红态，真实入口：worker 在回合中时正常重启后台，重启后这个 worker 显示“未恢复”，只能回收重派。
- [ ] 修后同一场景：worker 进程号不变，回合继续，之后的交付被门禁受理并走到集成。
- [ ] 审查员在审查中时重启后台，审查继续并交出结论。
- [ ] 反例：重启期间窗格里的进程被换掉，接回被拒；另一个 `HC_SESSION` 的终端不被认领。
- [ ] T-282 的六组基线在 hc 上全部通过。
- [ ] 用户自己的 Herdr 和它的 core 前后不受影响：验证前后各记一次进程号和启动时间，两次一致。
- [ ] Codex 只读审查一次，无未处理的阻塞意见。

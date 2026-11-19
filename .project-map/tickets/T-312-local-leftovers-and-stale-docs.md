---
id: T-312
title: 清掉本机遗留，改掉过期的地图条目，拆分 README
type: task
status: open
blocked_by: []
claimed_by:
supersedes:
ready: no
---

## Question

下面这些遗留怎么处理？数字是 2026-11-10 读到的。删除前逐项看一眼目标；正式数据目录里的东西不在这里，见 T-300、T-301。

**本机临时目录**

- 6 个构建目录，各 332 MB（`a2a-build-*`）：删。
- 3 份回滚包，各 397 MB：留 `/private/tmp/enchanted-rollback-t264-20261109`（换上 0.1.7 之前的那一版，回退时用），另两份删。
- `/private/tmp` 下的 `a2a-requests-*`、`a2a-relay-core-*` 等夹具目录：确认没有进程在用后删。
- 本次审视的现场 `/private/tmp/ench-audit`（37 MB）和 `/private/tmp/a2a-cu`：T-278、T-280 取得红态后删。

**仓库工作区**

- 约 470 个未跟踪文件：`evidence/2026-10-23-batch23` 317 个、`evidence/2026-11-08-batch34` 62 个、`evidence/2026-11-09-batch35` 32 个、`.project-map/inbox/` 29 个，其余零散。按证据规则分三类处理：文本摘要提交；大文件和夹具删除并留状态记录；Herdr 期的收件箱文件按 T-302 的决定办。
- 6 个已跟踪文件有未提交改动：三个 `controller-poll.log`（10 月中旬留下）、`dispatch.jsonl`、`records/launches.jsonl`、`evidence/2026-11-09-controller-switch/STATUS.md`。逐个看改动内容，提交或还原。
- 主 checkout 是稀疏检出，提交 `evidence/` 下的新目录前要先把它加进检出范围。

**过期的文档**

- `MAP.md`：T-190～T-195、T-197、T-198 还写着“均未就绪，待用户开工”，这些票已关闭；Notes 里的“Control rule: the Astra Max controller…”早已不是现状。
- `workbench/README.md` 1,598 行：按主题拆开，删掉过期章节（例如“质量串候选（T-076-2，尚未验收）”）。拆完后地图的 Living docs 表要跟着改。

删除本机文件前要用户点头；文档部分可以直接做。

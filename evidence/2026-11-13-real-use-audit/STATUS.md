# Enchanted 0.1.7 真实使用实跑：状态

- 时间：第一段 2026-11-13 11:52～12:13，第二段 2026-11-14 00:15～00:52（本机时间 AST）。
- 实例：已安装的 0.1.7，独立数据目录 `/private/tmp/ench-audit/state`。正式数据目录没有读写；实跑前后正式库 `state.sqlite3` 的修改时间相同（2026-11-10 11:45）。
- 操作者：第一段 Opus 5.5 用 lcu，应用内主控 Haiku；第二段 Codex `gpt-6.1-sol` high 用自带 Computer Use，应用内主控 Opus 5.5 medium。
- 结果：`RESULTS.md`（357 行，两段的原始观察与发现表）；第二段的任务书 `operator-brief.md`。归纳与核对见 [findings/2026-11-13-design-and-defect-audit.md](../../findings/2026-11-13-design-and-defect-audit.md) 的“实跑结果”一节。
- 结论：INCOMPLETE。E5（worker 死后回收重派）FAIL；两票并行集成、修订重派后通过、后台崩溃后的续接没有覆盖。

## 现场

- `/private/tmp/ench-audit`，37 MB：隔离库与 worktree 23 MB、截图 23 张 12 MB、报告与日志。隔离实例已停，没有残留进程。
- `/private/tmp/a2a-cu/project`，248 KB：第二个演示仓库。
- 截图没有入库。
- 保留原因：隔离库里留着“worker 回合中被杀后回收被拒”的现场（任务 `project+T-2`，事件 seq 2393、2426），T-278 取红态时可以对照。
- 删除条件：T-278、T-280 各自取得红态之后，或用户要求时。清理列在 T-312。

## 越界记录

第二段里，应用内的 Opus 主控为了找默认模型，对 `~/Library/Application Support/Enchanted` 运行了 `ls`、一条按内容搜索 `*.json` 的 `grep -ril` 和一条 `find`。输出只有文件名，没有文件内容。依据是该会话自己的记录 `~/.claude/projects/-private-tmp-a2a-cu-project/`。起因见 T-285。

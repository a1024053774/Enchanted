# 执行主控交接：先修 T-257，再继续两个面板

日期：2026-11-08。此文由当前 Codex 桌面会话整理，不冒充用户本人。授权只来自下面逐字引用的本次对话与用户明确要求沿用的原对话。

## 本次用户授权

用户在当前 Codex 桌面对话说：

> 看 enchanted 现在的状态，要重新打包然后再分配任务，不用 Claude 没额度了，打包完后用 astra xhigh 做执行主控，分配任务继续，子 worker 和审查用我在在当前这个 Claude 窗口里说的规则，你先读一遍那个对话，升级构思主控应该需要点，同意你使用 computer use 点击，然后重新打包后可能要 mac 对文稿的访问授权，这些都你来点

核对 T-257 尚未修复后，用户在本次对话的选择题回答：

> 先修 T-257，再继续两个面板（推荐）

已读原 Claude 会话 `/Users/luckye/.claude/projects/-Users-luckye-Documents-Code-a2a/8be1abdd-5af9-4023-bff8-cbc0f40d9a84.jsonl`，第 356 行用户原话（2026-11-08T07:38:19.183Z）：

> 先装新版,然后你自己启动软件继续,这次用 opus5.5 extra 当主控,然后 astra extra 当 worker 和 reviewer

其中主控模型由本次用户原话改为 Codex gpt-6-astra xhigh。worker 和 reviewer 都是 gpt-6-astra xhigh，service_tier=default、fast=false。两个面板最后的独立验收仍由 gpt-6.1-terra 用 Computer Use 加常规测试完成。最多同时 3 个 Codex CLI 会话（主控、worker、reviewer/验收按需轮换），不启动 Claude。

## 上线与身份

你在 Enchanted 的可见普通终端中运行。用户已明确指定你担任执行主控，并授权本次桌面协调者点击批准。先读 a2a help，运行 a2a whoami，再 a2a request executor（等待允许到 600 秒）；桌面协调者会点批准。不要自行审批角色或读操作员凭据来绕过身份。身份就绪后直接做用户已授权的任务，无须再次等待分配。

当前协调者在重打包正式版：文本证据在本目录。package.log 首次因 GitHub 下载 Electron 校验清单 504 失败，package-retry.log 是新 slot 的第二次标准构建。是否安装及实际版本须以当前现场和本目录后续记录为准。没有证据就不要宣称 T-257 已修。

## 已核实停点

仓库 main HEAD 原为 489da2212。project-map status：Problems 0、Stale living docs 0。主工作区有历史日志脏改及许多旧未跟踪证据；都保留。当前协调者只新建本目录文本证据、更新 Enchanted 内 worker 设置，并结束已空闲的旧 Claude 主控终端以释放角色。原 Claude 主控原生会话为 85f804e2-bae9-41c6-8820-1ae4fca0f2e2，完整收尾在该 JSONL 第 632 行；必须先读 .project-map/tickets/T-249-git-graph-panel.md 的进度和 T-257。

T-249 门禁任务 a2a+T-249-1：ready，spec_rev/card_version 4，无 current_attempt。旧 attempt 6bab2eb9-0d63-4bb1-b325-f70fa6df2d2b，launch f36d7d22-41a2-4819-ba48-36ebda96a99a，thread f9804f5b-09fc-419f-81cc-ea4b5720795e：Codex 已结束该回合，门禁 pane 仍 busy，reclaim 返回 worker_working。候选 0c3da7ade 由 keep/T-249-1-a2 保留。过期门禁退回 #32 仍排队；不要往旧 worker 手动输入或恢复它让过期指令执行。先修 T-257，明确核对旧 attempt 的终止与回收，再重派 T-249。

reviewer 设置已在事件 137637 保存为 astra xhigh fast=false。当前协调者也把 worker 默认改为同样配置。每次派发仍显式指定并核对实际 argv；模型设置不是供应商实际层级的证明。

## 顺序和范围

1. 按 project-map session 流程开始。只把 T-257 依据本次明确授权标 ready，引用上面原话及本文件。目标是按票上的 Acceptance 复现 Stop 同 turn 续跑卡 busy，再最小修复，保留修前红态、修后绿态及真实工作中拒绝回收的反例。不要修改冻结的 acceptance/** 或 REVIEW.md。先用 evidence-first-testing 和必要的事实探针核对推断，不能将票里的未证实原因当事实。
2. T-257 代码由受管 worker 写，worker/reviewer 均 astra xhigh；你负责门禁派发、监视、核对、审查与集成。只走 Enchanted 门禁，不用 Herdr 或隐藏的 exec agent。主控可保存卡和运行必须在沙箱外的检查。若因旧 T-249 任务卡宽泛的 workbench/tests/ 路径而重叠，只有确认 T-257 写入具体文件与旧 T-249 候选完全独立时，才可以给这个不同任务写清 overlap_reason；不得用它绕过 T-249 自身的回收条件。遇到无法经门禁前进的缺陷应报告，不手改数据库状态。
3. 不使用自动集成的 run。用 dispatch，主控必须盯到提交和审查结果；状态未变化不等于失败。调用 verify 前确认 submitted；operation_busy 是已知 T-255，应确认请求结果与锁状态再按真实入口处理，不能绕过门禁。T-255/T-256 不在本次已批准修复范围。
4. T-257 的每次审查新开干净只读会话。审查前核对 argv；审查过程中不向 main 提交或创建/移动共享 Git 引用。按 REVIEW.md 判断级别；触及敏感代码时两项 review skill 和用户读证据批准仍不可省。与模型行为相关的验收按 behavioral-acceptance-review 自检，按项目最新规则安排审查。
5. 修复通过后标准打包、安装并重启应用后台，按用户本次授权可做；不得重启用户自己的 Herdr core。安装前保存旧包回退路径、后台身份和失败现场，避免过期 #32 被旧 worker 执行。桌面协调者可协助点击角色批准及 Enchanted/Enchanted Test 的 macOS“文稿”访问允许。这个明确授权取代旧交接的“不代点”限制；别的隐私权限不在授权内。构建结束及时清缓存与夹具，保留必要安装产物和文本证据。
6. 恢复后先按门禁回收旧 T-249 attempt，再用已有 v4 卡重派 T-249-1。保留两条已复现 P2 与 no-panel 变异要求，见票和卡。仍用 dispatch、手动 verify，不用会在 verified 后直接集成的 run。
7. T-249 审查通过后在候选工作区运行 RUN-OUTSIDE-T249.sh；no-panel、parents、order 变异均须命中相应断言并判红。再开 gpt-6.1-terra，通过真实 Enchanted Test 窗口与常规测试逐项验收。T-249 包含敏感打包脚本，集成前仍需将完整证据交用户批准。批准前不要自动集成，不 push。
8. T-249 完成后同样做 T-250。不要代为关闭 T-235、T-138 或其他未点名票。

主目录是 sparse checkout，不 checkout/switch/reapply；不要丢历史文件。保留已存在的审查副本和失败证据，清理经门禁和项目记录规则做。结束用 PASS / INCOMPLETE / BLOCKED / NO_GO，加 Works、No regression、Risk / undo；旧通过不替当前候选背书。

## 交接前安装事实（2026-11-08T10:37Z）

正式版已重新打包并安装到 `/Applications/Enchanted.app`，版本 0.1.6，源码 `489da2212e56e709950c5da38263c4ff2b2976b0`。构建入口未改；GitHub 下载链接两次 504，改由官方 GitHub API 下载固定 Electron 素材后，通过本机临时 HTTP 源提供给原标准打包命令，版本校验与签名检查均通过。成功日志为 `package-official-api.log`，安装收据 `installation.json`；旧包保留在 `/private/tmp/enchanted-rollback-20261108-1/Enchanted.app`。

后台经 `daemon_stop` 正常停止，旧后台 42535、旧 worker shell 6502 / CLI 6505 均已退出。新后台 PID 44606，界面显示“后台已连接”。旧 worker 当前 `stopped:true`、`lifecycle:interrupted`、`queued:[]`，恢复拒绝为 `restore_managed_attempt_requires_reclaim`，这是受管 attempt 需要门禁回收的既有行为。还没执行 reclaim，候选 worktree 与 keep 分支保留。前后事实见 `old-worker-pane-before.json`、`old-worker-pane-after.json`、`old-worker-git-before.json`。重启解除旧进程不等于修复 T-257，仍须先修 T-257 再重派面板。

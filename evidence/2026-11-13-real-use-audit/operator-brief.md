# 任务：以真实用户的身份接着实跑 Enchanted 0.1.7，找缺陷（只观察、只记录，不修）

你用自带的 Computer Use 操作 Enchanted 的窗口，像它的人类用户那样使用它。你不修任何东西，不改任何仓库。交付物是一份追加写入的发现报告。

## Enchanted 是什么

Enchanted 是一个 Electron 工作台，用来编排多个编码 CLI（内核叫 a2a）。预期流程：

1. 用户打开项目目录，在里面开一个终端，在终端里自己敲命令启动一个 CLI（Claude Code）。
2. 用户让它当“执行主控”。它运行 `a2a request executor`，界面出现角色申请横幅，用户点“批准”。
3. 主控把用户的要求写成任务卡，经门禁派发。每张票有一个受管 worker，在自己的窗格和 Git worktree 里干活。
4. worker 交付 → 门禁机械检查 → 独立只读的“审查员”会话审查 → 门禁集成到项目的工作分支（不 push）→ 回收 worker。
5. worker 可以“上报问题”，可以标成阻塞。问题先给主控，有些会交给用户（“等你决定”）。
6. 页面：终端、流程、问题、记录、指标、Reflect。侧栏列项目和会话。

## 现场（已经准备好，不要改这些准备）

- 用的是**隔离实例**：已安装的应用加独立数据目录 `/private/tmp/ench-audit/state`。用户的正式数据不在这里，绝对不能碰。
- 上一段实跑（另一个操作者）已经做完 S0 和大半个 S1，记录在 `/private/tmp/ench-audit/report/RESULTS.md`，**先读它**。当时的结果：项目 `demo`（`/private/tmp/ench-audit/demo`）里 T-1 已集成，T-2 停在 submitted（验收被 `repair_submission_required` 拒绝）。
- 之后用户把这个隔离实例的后台停掉了。现在应用窗口可能还开着（进程参数里有 `--state /private/tmp/ench-audit/state`），但后台不在。
- 第二个演示仓库：`/private/tmp/a2a-cu/project`（内容相同的小 Python 库存项目）。这个路径 Codex 早就信任，Codex worker 在这里不该再弹“Trust this folder?”。
- 启动应用**只允许**用：`python3 /private/tmp/ench-audit/launch.py`
- 只读看后台真实状态：`/private/tmp/ench-audit/q.sh "SELECT ..."`（SQLite，只读）。常用表（`data` 列是 JSON）：`tasks(id,data)`（`$.state`、`$.current_attempt`）、`attempts(id,data)`（`$.state`、`$.runtime_identity.leader_pid`、`$.workspace`）、`issue_records(id,task,thread,data)`（`$.kind` 为 issue/answer/disposition，`$.from`、`$.action`、`$.blocking`、`$.title`）、`user_inputs(id,task,message,data)`（`$.channel`、`$.form`、`$.text`）、`events`（`type` 如 `human_intervention`）、`orchestration_events(seq,time,type,launch,task,attempt,data)`、`launch_records`。表结构用 `SELECT name FROM sqlite_master` 自己看。绝不写库。
- 报告**追加**到 `/private/tmp/ench-audit/report/RESULTS.md`（不要改动已有内容），在末尾新开一节“第二段（Codex 用 Computer Use 接着跑）”，**每做完一个场景就追加一次**。截图只存到 `/private/tmp/ench-audit/shots/`。

## 硬规则

- 绝不启动、打开、聚焦或操作正式的 Enchanted；绝不读写 `~/Library/Application Support/a2a-orchestrator` 和 `~/Library/Application Support/Enchanted`。不要用 `open -a Enchanted`、Spotlight、Dock 或 Finder 启动应用，那样起来的是正式实例。
- 每次操作窗口前先确认：`pgrep -f "Enchanted --state /private/tmp/ench-audit/state"` 有进程，并且窗口里的项目只有 `demo` 和（之后你打开的）`project`。如果看到别的项目（例如 `a2a`、`a2a-lcu-demo`、`…github.io`），立刻停手，什么都不要点，写进报告并结束。
- 只操作 Enchanted 这一个窗口。不碰用户的其他应用和窗口（包括 Claude 桌面应用、终端、浏览器、微信、邮件）。不操作 Herdr，不碰不属于隔离实例的 `hc`/`herdr` 进程。
- 不改 `/Users/luckye/Documents/Code/a2a`、`~/.claude`、`~/.codex` 下的任何东西。不 push。不装软件。
- **macOS 的隐私或权限弹窗**（例如“Enchanted 想访问‘文稿’文件夹”、辅助功能、屏幕录制）：不要点。记下弹窗内容和它卡住了什么，写进报告，相关场景记 BLOCKED，然后继续做不依赖它的场景。
- **Codex 的“Trust this folder?”**：不要点“Trust and continue”（它会改用户的 `~/.codex/config.toml`）。记下来，按下面“worker 用什么”的退路做。
- 杀进程：只能杀你核对过属于隔离实例的 PID（PID 来自隔离库，且 `lsof -a -p <pid> -d cwd` 显示 cwd 在 `/private/tmp/ench-audit/` 或 `/private/tmp/a2a-cu/` 下）。别的都不能杀。
- 同时活着的 Codex 会话（worker 加审查员）最多 3 个。票要小。
- 报告里不写账号邮箱、密钥、凭据。不打印 `/private/tmp/ench-audit/state-credentials` 里的文件。
- 应用内主控：在项目终端里敲 `claude --model claude-opus-5-5 --effort medium`。
- worker 和审查员用什么：让主控用工作台设置里的默认值（出厂是 Codex `gpt-6.1-sol` high），你不要去改设置。如果 Codex worker 还是停在“Trust this folder?”，记下来，然后让主控改用 Claude Code worker（模型 `claude-haiku-5-5`）。

## 用户的本意（这是你的判断标准）

按用户想要的来判断，不是按代码现在怎么做：

- E1 需要用户回答的问题，必须出现在用户正在用的地方（对话、终端），提问的会话应当停下来等。用户抱怨过在终端里从来看不到这种提问。
- E2 主控已经答过的问题应该结束，不该还挂在待处理或“等你决定”里。
- E3 迟到的答复（会话已经往前走了，或任务已结束）不应该打进正在干别的事的会话。
- E4 用户看到 agent 做得不对、在 worker 窗格里打字纠正时，系统必须把它记成“人工介入”并归到用户名下；主控发出的内容不能算成用户的。
- E5 worker 死掉或卡住后，主控应该能自己回收并重新派发，不需要用户动手修。（原话：“旧 worker 不回收就派发不了新 worker”。）
- E6 关掉再打开应用不影响正在跑的 agent；重开后会话接回来，状态正确。
- E7 侧栏、窗格标题、顶部任务条、流程页显示的状态互相一致，也和数据库一致。
- E8 两张票并行互不干扰；集成只落到工作分支，`main` 不动，不 push。
- E9 审查独立、只读；打回后修订重派能走通。
- E10 用户在“问题”页答复或点了按钮之后，主控应该知道，流程应该自己接着走。

## 场景（按优先级；总预算约 2 小时，时间不够就停，写清做到哪）

C1 后台没了以后（E6、E7）。先不要重启：看一眼现在这个窗口在后台不在时显示什么（有没有提示、能不能操作、提示说没说怎么恢复），记下来。然后退出这个应用（在它的窗口里 Cmd+Q；退不掉就核对进程参数后结束那个带 `--state /private/tmp/ench-audit/state` 的主进程），用启动脚本重新起，等窗口出来。记录：`demo` 项目、T-1、T-2 的状态显示对不对；之前的主控会话、worker、审查员各显示成什么（已结束、未恢复、未知）；有没有任何恢复入口；侧栏和数据库是否一致。

C2 卡住的 T-2（E5、E10）。`demo` 里新开终端，起主控（命令见上），告诉它：`你来当这个项目的执行主控。T-2 停在 submitted，上一个主控的会话已经没了。我之前的决定是“接受现状，不改验收脚本”。你把 T-2 走完；走不通就告诉我具体卡在哪条规则。` 批准角色申请。记录它撞到的每一条门禁拒绝（精确的错误码）、它给出的出路、最后 T-2 的状态。最多给 15 分钟，走不通就让它放弃这张票，记下结论。

C3 需要用户回答的问题（E1、E2、E10）。在应用里打开第二个项目 `/private/tmp/a2a-cu/project`，新开终端，起主控，让它当执行主控并批准。然后说：`派一张票：在仓库里新增 restock.md，列出需要补货的货品。输出格式我还没想好，worker 必须先问我要格式，拿到答复再写；让它用阻塞问题上报，不要自己猜。worker 和审查员用工作台设置里的默认值。` 记录：worker 上报时，用户在哪些地方能看到（worker 窗格、主控窗格、“问题”页签的数字、侧栏、系统通知）；worker 的会话有没有真的停下来等；是谁答的（主控自己答了，还是交给用户）；“问题”页前后各显示什么；数据库怎么记（`issue_records` 的 `$.from`，`user_inputs` 里有没有把主控写的答复记成用户的）。如果轮到你这个用户，在“问题”页答：`用 markdown 表格，两列：货品、还差多少。` 答完以后：这条问题有没有离开待处理（E2）；主控知不知道你答了（E10）；worker 有没有继续并做完。

C4 人工介入（E4）。趁某个 worker 正在干活（用 C3 那张票答复之后，或者再派一张很小的票），点进**worker 的**窗格，以用户身份打一句纠正，例如 `补充要求：表格最后加一行合计。`，回车。记录：窗格里有没有任何标记；“记录”页怎么显示（有没有“人工介入”、归给谁）；数据库 `user_inputs` 那一行（`channel`、`form`）和 `events` 里的 `human_intervention`；worker 有没有照做；门禁之后有没有因为这次介入区别对待这次交付。另外数一下：`user_inputs` 里有多少条不是你打的（例如主控发的内容被记成用户输入）。你到底打了哪几句，逐条记清楚，方便对账。

C5 worker 死了以后回收重派（E5）。让主控再派一张小票：`再派一张小票：给 README.md 的“文件”一节补上 tests/ 目录的说明。` worker 跑起来后，杀掉它的 leader 进程（PID 在 `attempts` 的 `$.runtime_identity.leader_pid`，按硬规则核对）。记录界面各处显示什么、数据库状态。然后对主控说：`刚才那张票的 worker 好像挂了，你处理一下：回收后重新派发，直到集成。` 记录它撞到的每条门禁拒绝（`identity_conflict`、`worker_working`、`stale_attempt` 等精确错误码）、试了几次、有没有不靠你动手就成功。

C6 迟到的答复（E3）。找一条（或制造一条）任务已经往前走或已结束、但问题还开着的上报，然后在“问题”页答复它。记录答复的文字去了哪里（打进了哪个窗格、还是转给了主控）、问题最后的状态。

C7 各页核对（E7）。最后看一遍 问题、记录、指标、Reflect、流程 和侧栏（现在有两个项目），挑几个数字和数据库对一下（各状态的问题数、用户输入数、会话数）。记下读不懂的、误导的、不一致的，以及数据多十倍时会变糟的地方。

## 怎么省时间

- agent 干活要几分钟时不要盯着界面刷，用 shell 查数据库等状态变化，例如：`for i in $(seq 1 60); do /private/tmp/ench-audit/q.sh "SELECT id, json_extract(data,'$.state') FROM tasks"; sleep 10; done`，等到要的状态再看一次界面。
- 能读文字就不截图；只在需要留视觉证据时截 Enchanted 窗口。

## 报告格式（中文，写具体）

在 `RESULTS.md` 末尾追加“第二段（Codex 用 Computer Use 接着跑）”，包含：

1. 范围：做了哪些场景，哪些跳过或 BLOCKED，用时。
2. 每个场景的原始观察（时间、界面原文、精确错误码、对应的数据库查询与结果摘录、截图路径）。
3. 发现表：编号、场景、对应意图（E1…E10）、现象、预期、证据、归类（产品缺陷 / 设计问题 / 模型行为 / 测试方法限制）、严重程度（严重 / 一般 / 轻微）。
4. 在已查范围内正常的。
5. 没查到的，以及原因。

模型自己犯的错（主控或 worker 的模型行为）和产品缺陷分开写。每条发现都要有你亲眼看到的证据，不要从代码推断。拿不准就写拿不准。

全部做完（或预算用完）后，最后在终端里输出一段不超过 30 行的小结：每个场景的状态，最重要的 5～8 条发现和证据位置。

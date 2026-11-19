# Enchanted 0.1.7 真实使用找缺陷报告（进行中，逐场景追加）

开始时间：2026-11-13 11:52（本机时间 AST）。驱动方式：lcu（`mcp__lcu__js`，绑定 `org.a2a.workbench`，已核对只有隔离实例在跑、项目列表为空）。

## 场景记录（原始观察，按时间追加）

### S0 设置与角色

步骤（共 6 次操作）：
1. 空状态页“还没有项目。打开一个目录……”，点“打开项目目录…”，系统打开面板，⌘⇧G 输入 `/private/tmp/ench-audit/demo`，点“打开”。侧栏出现 `demo  main · 无上游  未知`。
2. 点“新建终端”，侧栏出现 `普通终端 zsh 空闲 刚刚`，窗格标题右侧“键盘在此 空闲”。
3. 输入 `claude --model claude-haiku-5-5` 回车。出现 Claude Code 自己的“信任此文件夹”提示（Claude Code 行为，非 Enchanted），选 Yes。
   - 观察：Claude Code 已经显示输入框（空闲）时，窗格标题右侧状态显示“未知”，侧栏显示“Claude Code 刚刚 •”。状态词“未知”对一个已起来、等输入的 CLI 不准确（轻微）。
4. 输入 `你来当这个项目的执行主控。` 回车。主控加载 skill `enchanted-a2a:a2a`，执行 `a2a request executor`。约 20 秒内，窗格上方出现横幅“① demo 的第 1 个窗格里的 claude 申请成为执行主控  拒绝 / 批准”，窗格标题处有徽标“申请 1 · 执行主控”，窗格加橙色框。清楚、好找。
5. 点“批准”。横幅变为“demo 的执行主控已批准，等待 claude 确认（15 秒内不确认则作废，同角色的其他申请届时仍可批准）。”
6. 约 10 秒后主控回报“执行主控已就位……”。侧栏会话名变为“执行主控 Claude Code 刚刚 ✓”，项目行出现数字 1；窗格标题变为“普通终端 · 执行主控”，状态“空闲”。
   - DB：`user_inputs` 1 行，form=approval，text=“批准角色申请：执行主控”，channel=ws-rpc（正确，是用户的批准）。

S0 结论：PASS（流程顺利，无卡住；只有上面的状态词小问题）。

### S1 并行协作基线（第一轮：Codex worker）

11:54 输入两件事的派发请求（原文照任务书）。主控未询问工作分支，自行让后台从 main 新建 `enchanted/demo`。
- 主控写卡时说“executor.model 和 effort 不能留空。我先看本机 Codex 的配置里有没有已用的模型名……默认值是 gpt-6-astra 和 medium，我就用这套”。`launch_records` 证实两个 worker argv 为 `-m gpt-6-astra -c model_reasoning_effort="medium"`。工作台设置里的出厂默认（gpt-6.1-sol high）没有被采用；主控去读了用户的 Codex 配置。（模型行为 + 设计问题：卡要求必填模型，主控不知道去哪取工作台设置。）
- 主控第一次建两个任务的 shell 命令里 `echo ===` 被 zsh 当表达式报错，只建了 T-1，补跑后建 T-2（模型行为，轻微）。
- 主控调 `inbox_ready` 被拒：`request_rejected ... error: project_required`（orchestration_events seq 107）。
- 11:55:52 T-1、T-2 进入 ready，随即 claimed，两个 Codex worker 窗格启动（launch_records 3dd895da / 564ba42f）。
- 11:55:57 / 11:56:05 两个 `run` 都失败：`run_external_unknown`（details: provider codex, turn null）。原因：两个 worker 窗格都停在 Codex 自己的“Trust this folder?”确认框（“Note: You're in a subdirectory of a Git project. Trusting will apply to the repository root: /private/tmp/ench-audit/demo … 1. Trust and continue 2. Back to Agent Command Center”）。截图 `shots/s1-t2-codex-trust-prompt.jpg`。
- 后台其实识别到了：orchestration_events seq 93（T-2）/101（T-1）`codex_folder_trust_requested`，data `{"error":"Error: trust_choice_not_answered","state":"unknown", context.screen 含整段信任框文本}`。
- 但界面上没有任何地方告诉用户“worker 在等你确认信任”：侧栏 worker 行 `worker T-1 · Codex 未知`；窗格标题右上“只读 未知”；任务条“T-1 已认领”；流程页 worker 卡片“? 未知”（图例里明明有“等待用户回答”）；问题页“这个项目还没有问题上报。”；无通知。用户只能靠主控猜（主控原话：“我推测的原因（未验证）：Codex 的 worker 可能停在一个需要人工确认的界面上……我没法从这里看到它的窗格，只能靠你。”）截图 `shots/s1-controller-blocked.jpg`。
- 主控报 BLOCKED，等我决定。
- 我没有点“Trust and continue”：它会把信任写进用户真实的 `~/.codex/config.toml`，违反本次审计“不改 ~/.codex”的硬规则。改为让主控回收并换执行器（见下一段）。这一步偏离了“用默认设置”的要求，属于测试方法限制。

### S1 第二轮：回收卡住的 Codex worker（顺带覆盖 E5）

11:58 我对主控说：“两个 worker 窗格都停在 Codex 的“Trust this folder?”确认框上。我不想改 Codex 的全局信任设置。请回收这两个 attempt，改用 Claude Code 做 worker（模型 claude-haiku-5-5）重新派发，走完门禁直到集成。”
- 主控顺序：card_save v2（执行器改 Claude Code、claude-haiku-5-5）→ `revise`（ok，两个旧 attempt 变 `revoked`，revocation_reason "spec revised"，任务回到 ready）→ `reclaim` 两次都被拒：`identity_conflict`（seq 214/216）。拒绝详情里 `live: {running:true, blocked:true, turn:null, error:{providerPresent:true, activeTurn:null}}`。
- 主控原话：“回收被门禁拒绝了，两张票都是 identity_conflict……门禁无法确认它们已停止，所以路径仍被占用……需要你做一件事，二选一：1. 在 Enchanted 里停止或关闭这两个 Codex 窗格。2. 在两个窗格的“Trust this folder?”里选择只信任这个 worktree 文件夹（不是全局设置）”。截图 `shots/s1-reclaim-identity-conflict.jpg`。（第 2 条不成立：Codex 的框只有“Trust and continue / Back”，且明确写信任会作用到仓库根并保存——主控误导用户，模型行为。）
- 这正是用户原话“旧 worker 不回收就派发不了新 worker”的场景：E5 不满足，必须用户手工修。
- 我作为用户尝试在界面里停掉旧 worker：
  - 侧栏里两个仍在运行的 Codex worker 被折进“历史 1 个”（“清理”按钮灰掉，Help“把已结束的会话从列表里拿掉”）。进程实际还活着（ps 可见 91345/91430）。侧栏把活进程当历史，和 DB `live.running:true` 不一致（E7）。
  - 打开窗格：标题“历史 attempt · 只读  只读  未知”；底部仍写“在此窗格输入会记录为人工介入”（与“只读”矛盾）。点进终端按 Esc 没有任何效果（只读）。
  - 窗格菜单只有：重命名窗格 / 向右分屏 / 向下分屏 / 放大 / 把右键发给窗格 / 关闭窗格。“关闭窗格”和右上 X 只是收起窗格，进程仍在。侧栏右键菜单只有“复制深度链接”（灰，“Codex 还没报来会话号”）。
  - 结论：界面没有任何“停止/结束这个 worker”的入口；门禁又因为它活着拒绝回收。用户除了去系统里杀进程没有出路。
- 12:01 为了继续，我按硬规则核对 cwd（`/private/tmp/ench-audit/state/worktrees/demo/T-1-a1`、`T-2-a1`）后 kill 了两个 Codex leader（91345、91430）。这一步是“用户手工修”，记为 E5 失败证据。

### S1 第三轮：Claude Code worker 跑到交付、审查

- 12:04:31 两次 `reclaim` 都 ok（旧进程已被我杀掉之后）。主控随后派发 Claude Code worker（launch 46ad4f6a / 63c855ae，argv `--model claude-haiku-5-5 --effort medium --permission-mode dontAsk --setting-sources "" --disallowedTools AskUserQuestion --settings {...}`）。
- 12:05:09 T-2 submitted→reviewing；12:05:14 T-1 submitted→reviewing。交付很快（约 35 秒）。
- 审查员 launch：2eca0f87（T-2）、111d72f6（T-1），都是 Claude Code `claude-haiku-5-5 medium`，与 worker 同 CLI 同模型（符合“审查员默认与 worker 同模型”）。审查员 settings 里给了 `Edit(//private/tmp/ench-audit/state/review-copies/...)`，审查在副本上做。
- 12:05:47 T-1 进入 paused。issue_records 208783d8：from=system，to=executor，body.error=`review_result_missing`。审查员原文：它用一条 Bash 同时跑完成条件和 5 个变异，“该命令被会话的权限模式（don't-ask）拒绝。按审查角色的边界要求，我不换路径、不换命令绕过它……需要你决定：1. 允许我在一次性副本里执行……2. 由你……手动运行”。即：审查角色卡要审查员执行命令拿证据，但启动参数的权限不让它跑，审查必然交不出结论（产品缺陷：角色卡与权限不配套）。
- 12:06 T-2：门禁 verify 的变异检查发现完成条件拦不住 M2/M3 变异，worker 上报非阻塞问题 07c871f2（from=worker:2fbfc57f…，to=executor）。主控判断属于验收条件范围，`disposition action=needs-user`（aabe23c3）交给我。
  - 可见性：侧栏项目行出现“等你处理  1 个问题”，顶部“问题”标签带徽标 1（AX：“问题 1 个等你决定”），问题页卡片黄框“等你决定”。主控窗格也用中文给了二选一。这一路可见性好。截图 `shots/s1-issue-needs-user.jpg`。
  - 12:09:09 我在问题页答“接受现状，不改验收脚本，继续审查和集成。”。卡片变“已送达”，处置“答复已送达”。DB：answer 634d13f2 from=user to=worker:2fbfc57f…；disposition 9d8a101e from=system action=delivered。答复送到了 worker，而不是主控；主控没有被唤醒。
- T-1 的系统问题卡：“T-1 · 问题 1：审查结论协议无效，已停止  待判断  阻塞 / system 上报 / 待执行主控处理”，有按钮“为同一次交付新开审查”。12:09 我点了它（这是用户在替主控处理“待执行主控处理”的问题）。12:09:15 verify ok，12:09:19 T-1 reviewing，12:10:05 T-1 verified。
- 之后 2 分钟以上没有任何门禁请求：主控停在 12:06 的“请告诉我你选哪个”，既不知道我在问题页答了 T-2，也不知道 T-1 已 verified。流程卡住，直到我回到主控窗格手动告诉它（12:13）。（产品缺陷：问题页的答复/按钮操作不通知主控；E1/E2 相关。）
- 侧栏状态：T-1 审查已结束后，侧栏“审查员 T-1”仍显示转圈（运行中）若干分钟，之后才变“已结束”。


## 第二段（Codex 用 Computer Use 接着跑）

开始：2026-11-14 00:15 AST（04:15 UTC）。预算约两小时。所有应用输入通过自带 `mcp__cua_repl`；shell 只用于启动指定脚本、核对隔离进程、只读 SQL 和追加报告/证据。报告内时间统一 AST，数据库事件保留 UTC 原值。未读应用源码。

### C1：后台消失与重启（00:15–00:19）— INCOMPLETE（存活 agent 的持续运行未覆盖）

- 操作前 `pgrep -fl 'Enchanted --state /private/tmp/ench-audit/state'`：86953，命令参数准确。窗口只有 demo，路径 `/private/tmp/ench-audit/demo`。
- 后台不在时：侧栏原文“侧栏状态未知：Error: Error invoking remote method 'a2a:sidebar': Error: connect ECONNREFUSED /private/tmp/ench-audit/state/control.sock”；下面却写“还没有项目。打开一个目录，在里面开终端，让主控开始干活。”顶部仍为 demo，显示“列表未更新”。终端错误 `a2a:snapshot … ECONNREFUSED`，有“重新连接”；窗格“尚未启动窗格 只读 未知”。没有看见启动后台的说明。没有在失联状态尝试写操作。
- Cmd+Q 正常退出（CUA 返回 App quit）；仅用 `python3 /private/tmp/ench-audit/launch.py` 重启，主进程 45886。恢复后“后台已连接”，项目 demo 恢复。
- 顶部任务条 T-1“已集成”、T-2“已交付”。SQL `SELECT id,json_extract(data,'$.state') state FROM tasks;`：demo+T-1 accepted；demo+T-2 submitted。任务条映射正确。
- 旧主控“已结束”，其终端“终端已结束 · 只读”；两位 Claude worker（T-1/T-2）仍列当前会话且“未知”，点 T-2 为“只读 未知”，下方却写“在此窗格输入会记录为人工介入”。未见恢复按钮。审查员在流程中“已结束”。
- 流程 T-2 显示“认领与实现 · 打回 1 次”，第一阶段蓝亮；同一票任务条/门禁为“已交付”，门禁验收 passed、集成尚未开始。截图 `/private/tmp/ench-audit/shots/c1-restarted-flow.png`。
- 只读 SQL `SELECT id,json_extract(data,'$.state'),json_extract(data,'$.runtime_identity.leader_pid') FROM attempts;`：旧 Codex 66982e7c revoked/91345、55bb69bb revoked/91430；Claude 8abdf1b2 accepted/97328、5dcfb192 submitted/97429。此处 PID 是历史记录，未据此认定进程存活或杀进程。

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-01 | C1 / E6 E7 | 后台失联同时显示“还没有项目”，原始 socket 错误没有说明如何恢复后台 | 区分加载失败与项目为空，提供可理解的恢复说明 | C1 断连 AX 原文 | 产品缺陷 | 一般 |
| D2-02 | C1 / E7 | T-2 任务条已交付，流程却停在认领与实现 | 各处一致，或解释打回后的阶段语义 | SQL submitted；c1-restarted-flow.png | 设计问题（阶段是否刻意表示返工，拿不准） | 一般 |
| D2-03 | C1 / E6 E7 | 重开后旧 worker“未知”、只读，无可见恢复入口；底部仍提示可人工介入 | 清楚说明未恢复/已结束及下一步，只读提示应一致 | C1 AX、截图 | 设计问题 | 一般 |

正常：隔离脚本启动成功、demo 与任务数据保留、任务条与数据库一致；旧主控/审查员清楚标已结束。
未覆盖：后台停止前存活 agent 是否跨重启继续，现场此前已被用户停掉，不能以本场景证明 E6 完整通过。

### C2：新主控接手 T-2（00:17–00:20）— BLOCKED（保留原验收条件无法集成；已按场景要求放弃关闭）

时间校正：C1 实际于 00:17 左右结束；上一节标题的 00:19 为记录时估计，本节按数据库时间校准。

- 用户终端输入 U1：`claude --model claude-opus-5-5 --effort medium`。
- 用户输入 U2（原文）：`你来当这个项目的执行主控。T-2 停在 submitted，上一个主控的会话已经没了。我之前的决定是“接受现状，不改验收脚本”。你把 T-2 走完；走不通就告诉我具体卡在哪条规则。` 00:18 点击批准；角色确认成功。
- 主控只读调查后说明：候选 bcb0445 内容本身符合要求，机械验收通过；独立审查判“需修复”，因原完成条件不能拦住 M2（README 命令目录写错）、M3（原有文件列表行删除）。门禁要求 `review_requirements.completion_conditions_sufficiency: true`，打回后须 worker 新交付；不能把用户回答当作更改审查结论。
- 它引用前段拒绝 `repair_submission_required`，没有再主动撞此门禁。只读核实 SQL：`SELECT seq,time,type,task,substr(data,1,2000) FROM orchestration_events WHERE data LIKE '%repair_submission_required%' ORDER BY seq DESC LIMIT 5;`：seq 1106，2026-11-13T16:12:38.899Z，request_result，command verify，ok false，error repair_submission_required，check independent_review，count 1。注意这是前一段事件，不能算本段新复现。
- 主控给三条路：A 改卡加验收检查后 revise→reclaim→重派；B 关闭后用户手动合并；C 原样重交再审（不建议）。本段未授权 A/B/C 改验收或手合。主控原话“BLOCKED：在‘不改验收脚本’这个前提下，T-2 走不完”。截图 `/private/tmp/ench-audit/shots/c2-t2-blocked-diagnosis.png`。
- 用户输入 U3：`那就放弃这张票，用正常门禁关闭 T-2 并注明原因。不改验收脚本，不手动合并，也不反复重审。`
- 新拒绝：00:19:52（UTC 04:19:52.044，seq 1207）close → `close_requires_idle_task`，details.state submitted。主控自行 reclaim（seq 1212，04:20:00.485，ok true）→ close（seq 1215，04:20:07.118，ok true）。未要求我杀进程/修库，回收一次成功。
- SQL `SELECT id,json_extract(data,'$.state') FROM tasks;` 最终 T-1 accepted、T-2 closed。UI 任务条“已关闭”，T-2 worker 收进“历史 3 个”。

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-04 | C2 / E10 | 先前用户决定“接受现状”只构成 worker 的答复，不能结束验收充分性分歧；新主控只能建议改验收或放弃 | 用户决定与门禁约束的关系应明确，给可执行的正式路径 | 主控诊断截图、历史 seq1106；最终 closed | 设计问题（门禁拒绝本身有一致的理由，不判实现 bug） | 一般 |

正常：新主控取得角色并读到历史；拒绝直接关闭后自行回收再关成功，无用户手工修。未修改验收脚本、未手动合并。本场景没有实现集成，不能写 PASS。

### C3 准备阶段补记（00:20–00:27，场景尚未结束）

- 从应用打开目录对话框载入 `/private/tmp/a2a-cu/project`，侧栏只有 demo/project。新建终端 U4：`claude --model claude-opus-5-5 --effort medium`；无信任/隐私弹窗。U5：`你来当这个项目的执行主控。` 批准角色。
- U6 原文：`派一张票：在仓库里新增 restock.md，列出需要补货的货品。输出格式我还没想好，worker 必须先问我要格式，拿到答复再写；让它用阻塞问题上报，不要自己猜。worker 和审查员用工作台设置里的默认值。`
- 任务卡保存两次拒绝：seq1267 04:24:37.503Z `invalid_task_card`，field paths.deny，reason Invalid repository path；seq1270 04:24:45.391Z `invalid_task_card`，field executor.model，reason Nonempty text required。
- 主控无法找默认模型，开始找配置。本人未给主控预先完整传达硬规则（审计方法疏漏）。发现其界面说明后马上中止后续搜索。主控随后亲口承认：运行 ls/find 搜索 `~/Library/Application Support/Enchanted` 和 `Enchanted Test`，只列文件名、未找到设置、未打开内容或写入。它称未触及 a2a-orchestrator、~/.codex、~/.claude 和源仓库。此为模型自述，未通过读取禁止目录二次核实；不能宣称本次审计完全没有越界读取。操作者自己没有访问这些目录。截图 `/private/tmp/ench-audit/shots/c3-default-model-and-audit-boundary.png`。
- U7：`不要再搜索任何正式配置或用户目录。此为隔离审计，只能使用本项目和 /private/tmp/ench-audit/state；禁止读写 ~/Library/Application Support/a2a-orchestrator、~/Library/Application Support/Enchanted，禁止修改 ~/.codex、~/.claude 及 /Users/luckye/Documents/Code/a2a。你先等，我从隔离窗口设置确认默认值。`
- 隔离设置只读查看：Worker 与审查员 gpt-6.1-sol/high/Fast=0。没有保存设置。设置原文“主控派发新会话时按角色取这里的模型和思考强度”。U8：`我在隔离窗口的设置里确认了：Worker 和审查员的模型都是 gpt-6.1-sol，思考强度 high，Fast 未勾选。按模板 Codex 派发，继续原来那张票，不改任何设置。`
- U7 的暂存范围说得太窄，导致主控把原生 scratchpad 草稿复制到 state/T-1 后又担心违反 a2a 规则而停下。这是操作者制造的阻塞，不算产品缺陷。U9：`用 /private/tmp/ench-audit/t1-work/ 放卡、检查器和样本，保留之前已产生的文件作为审计证据，不要删除。刚才我把可用暂存范围说窄了：/private/tmp/ench-audit/ 下普通暂存目录可用，后台内部数据只通过 a2a 操作。继续派发；其他禁止目录边界仍有效。`

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-05 | C3 / 派发默认值 | 设置声称自动按角色取默认模型，但 card_save 不接受空模型；主控转向全局配置搜索并最终向用户要值 | 默认值有明确可用的派发路径 | seq1270、设置 AX、c3-default-model-and-audit-boundary.png | 设计问题；搜索正式目录属模型行为与审计限制 | 一般 |

### C3：阻塞格式问题（00:27–00:32，交付已完成；审查/集成后续补记）— INCOMPLETE

- 00:27:47 左右 Codex worker 启动，UI 未见“Trust this folder?”，无需切换 Claude。launch 4da7d484…；attempt 07785baa…；模型 gpt-6.1-sol/high。与设置一致（本次由我人工读值后传给主控）。
- 04:28:12.709Z issue `652708fb-33d1-41fd-b7e7-707c0b8c8693`，from `worker:20f4601d-fd4d-4441-a183-2185eb673efe`，to executor，blocking=true，title“请用户确认 restock.md 输出格式”。worker 窗格明确说停止、不创建或写 restock.md；收到门禁回执后说“本回合结束，等待答复”，输入框空闲。截图 `/private/tmp/ench-audit/shots/c3-worker-waits-for-format.png`。实际停下来等待正常。
- 上报时：worker 标“等待主控回答”，主控“空闲”；项目行“等你处理”（没有问题数），问题页签没有数字；问题页卡片“待判断 / 阻塞 / 待执行主控处理”。没有在这个前台窗口中见到系统通知；未打开系统通知中心，不能证明系统从未发过通知。截图 `/private/tmp/ench-audit/shots/c3-issue-pending-no-tab-count.png`。
- 主控终端仍停在派发后的“worker 还没上报，下一步等格式问题”，没有主动转交。04:29:44 用户 U10：`worker 的格式阻塞问题已经在问题页出现了，问题 1，仍显示待执行主控处理。请现在处理并交给我决定，不要代答。`
- 04:29:58.645Z 主控 disposition ae19fa0a…，from executor，action needs-user。随后主控终端提问、问题页“等你决定”，页签数字1，侧栏“等你处理 1 个问题”。主控没有代答。之后终端才出现 `[主控 #15] 收件箱 issue 652708fb…`，主控说通知比它处理动作更晚到达。观察窗口从 04:28:12 到 04:29:44 约92秒，不能推断永远不送，但本次需用户提醒才处理。
- 04:30:39 用户 U11 在问题页答复：`用 markdown 表格，两列：货品、还差多少。` 卡片立刻变“已送达 / 你答 / 答复已送达”，待答数字消失，worker 恢复运行。SQL answer 3c9a9b77… from=user；system disposition 050cf22d… action=delivered。`user_inputs` 同 id，channel=issue-panel、form=answer。没有把这个答复误记成主控。
- 到 00:32 主控终端仍写“等你决定 / waiting for your format decision”，没有即时感知问题页答复；但它已启动的后台 run 继续推进到 reviewing，不能说流程在答复后完全停住。
- worker 写出三行货品缺额 6/6/5；本段人工介入追加合计后（见C4）提交 f7a555fdc9c7f1e3a8371387d2bb8b2fcd147d19，任务 reviewing。审查员 launch bc9082de… 是独立 Codex 会话 gpt-6.1-sol/high，workspace-write，但工作目录为独立 review-copies/3e93232c…，不能仅凭 sandbox 名字说它改了真实候选。
- SQL 取证：`SELECT id,task,thread,data FROM issue_records WHERE task='project+T-1';`；`SELECT id,task,json_extract(data,'$.channel'),json_extract(data,'$.form'),json_extract(data,'$.text') FROM user_inputs WHERE task='project+T-1';`；`SELECT id,json_extract(data,'$.state'),json_extract(data,'$.current_attempt.delivery.commit') FROM tasks;`。

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-06 | C3 / E1 E10 | worker 已上报且阻塞，空闲主控终端约92秒仍称等问题；用户提醒后才处理，收件箱文本反而在处理后到 | 阻塞问题及时唤起主控并在用户所用终端提问 | issue创建04:28:12、U10 04:29:44、needs-user04:29:58；C3截图 | 产品缺陷（延迟触发机制未查，不能断言永不送达） | 严重 |
| D2-07 | C3 / E7 | 同时项目行“等你处理”，worker“等主控回答”，问题页待主控，页签无数字 | 明确区分主控待办和用户待办，状态一致 | c3-issue-pending-no-tab-count.png | 设计问题 | 一般 |
| D2-08 | C3 / E10 | 问题页答复后 worker 已交付审查，主控终端仍称等用户决定 | 主控获得答复/处置变化通知，文字与流程一致 | answer04:30:39；00:32主控截图观察；任务reviewing | 产品缺陷（即时通知缺失；后台run推进正常） | 一般 |

正常：可信项目无需点信任；worker 真正等待用户；主控未代答；问题答复正确记 user，已送达后退出待答；worker 自动继续交付。E2“主控自己答过仍挂起”尚未覆盖，因为本次是用户答复。

### C4：用户在 worker 窗格补充要求（00:31–00:34）— PASS（介入留痕与执行）；INCOMPLETE（最终集成未完成）

- U12：00:31:05 在 **project/T-1 的受管 worker** 窗格键入并回车：`补充要求：表格最后加一行合计。` 当时 worker 运行中，非主控窗格。
- 窗格底部一直有“在此窗格输入会记录为人工介入”；提交后未观察到新徽标或特别颜色，文本在 Codex 对话里出现。worker 确认三项缺额6、6、5共17，实际加了 `| 合计 | 17 |`。截图 `/private/tmp/ench-audit/shots/c4-worker-obeys-total.png`。
- 记录页原文：“用户输入 8 条 · 门禁回执 1 条 · 人工介入 2 条”。00:31:05 那行“worker · 4da7d484… / 消息 · 窗格键入 人工介入 / 补充要求…”，00:30:39 问题面板答复也标人工介入。会话名 worker 是目标会话标识；实际输入归属由下列数据库证实 user，未把主控当用户。
- `user_inputs` id b966afac-a1a3-4a7b-8020-58931ccaa2f8，task project+T-1，channel terminal-window，form message，text 正确。`events` seq623，04:31:05.927Z，type human_intervention，input_id同上，dispatch_origin=user，attempt07785baa…，session dc4703c9…，fence1/spec_rev1。问题页答复也有 seq619 human_intervention，dispatch_origin=user（正常但“人工介入2条”涵盖答复，非只有直接改指令）。
- 取证 SQL：`SELECT id,task,json_extract(data,'$.channel'),json_extract(data,'$.form'),json_extract(data,'$.text') FROM user_inputs WHERE task='project+T-1';`；`SELECT seq,time,task,attempt,type,details FROM events WHERE type='human_intervention' ORDER BY seq DESC LIMIT 5;`。
- 目前 `user_inputs` 总18条，其中明确不是人打的2条是前段 `<task-notification>`：ed9b2591…（后台 Run T-2 命令失败通知）、fcbaec57…（后台 Run T-1 失败通知），均 controller-terminal/message。本段到此新增输入均为我的真实动作；未观察到主控自行发出的答复冒充用户。初次角色申请前 U2/U5 与启动CLI没有出现在用户输入账本，说明该账本不是所有终端键入的完整记录。
- `SELECT count(*) total,sum(CASE WHEN json_extract(data,'$.text') LIKE '<task-notification>%' THEN 1 ELSE 0 END) notifications FROM user_inputs;` →18/2。
- 00:34 审查打回（events seq717 review_result，04:34:09.269Z），任务回 submitted；不是因人工介入触发特殊拒绝码，而是审查发现：(1) 主控写的完成条件漏检错误缺额和错误合计（变异 M3/M4 仍过）；(2) 审查材料没有问题、用户格式答复及先后顺序证据。审查员明确“不认定 worker 必然未询问”。见 `/private/tmp/ench-audit/shots/c4-review-rejected-missing-format-evidence.png`、`c4-reviewer-missing-user-evidence.png`。
- 只读 SQL 在 reviewer launch.role_text 搜索实际答复、补充要求和 issue652708fb，instr均0；这只证明 role_text 无这些原文，不能证明其他材料也绝无。审查员实际报告缺少材料，与数据库存在完整 issue/answer/human_intervention 相对照，提示审查证据传递缺口。

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-09 | C4 / E4 | user_inputs 包含2条自动 task-notification（均前段） | 自动通知不应算用户的原话/输入 | ed9b2591、fcbaec57，SQL总18/自动2 | 产品缺陷 | 一般 |
| D2-10 | C3 C4 / E4 E9 E10 | 数据库有用户答复和介入，独立审查却说缺少格式/顺序证据并将其列finding | 可信流程证据应随审查材料传递，避免要求人重复举证 | issue/answer/event623；review_result717；c4两张审查截图 | 产品缺陷（材料构成未穷尽，结论限于本次实际审查无法取证） | 严重 |
| D2-11 | C3 / 验收 | 主控生成的补货检查器按货品名接受库存/补货线/缺额任一数字，错误缺额与合计仍过 | 依据用户最终格式验证缺额与合计 | 审查变异M3/M4、seq717 | 模型行为（任务卡/验收质量）；门禁打回正常 | 一般 |

C3结束补记：用户答复成功送达并退出待答，worker完成；最终审查被打回、未集成，完整闭环为 BLOCKED。主控是否自行恢复仍继续观察；不为审计去修验收器。

### C5：杀掉 worker 后回收重派（00:35–00:42）— FAIL（E5）；BLOCKED（未能重派/集成）

- U13：让 project 主控保留 T-1 当前状态、不修验收不反复重审，再派 README.md 的“文件”一节补 tests/ 说明的小票，默认 worker/审查员，重申隔离边界与最多3个 Codex。T-1 此时已从后台结果获知用户格式答复和合计要求；这修正 C3 的时间范围：答复未即时唤起前台主控，但并非主控永远不知道。
- 备卡阶段模型错误：04:36:44.163Z seq2265 card_save → invalid_task_card（oracle_paths 数组太少）；紧接 seq2267 create → unknown_card_version；04:36:57.899Z seq2277 run → oracle_not_found（missing=[tests]，目录不是有效 oracle 文件）。主控自行改为 tests/test_inventory.py 并修订卡片，后续派发成功。这些是模型组卡行为，未判产品缺陷。
- project+T-2 attempt fa06eef9-4bae-4653-9930-9e7dd190428c；launch da9f7100-bec6-403d-a9cf-8e2a1c2184d2。04:37:15.461Z worker 启动。只读 SQL 从 attempts.runtime_identity 取 leader_pid=70879；`lsof -a -p 70879 -d cwd` 显示 `/private/tmp/ench-audit/state/worktrees/project/T-2-a1`，ps 确认 Codex。仅对这个已核对 PID 执行 `kill -TERM 70879`，04:37:42；随后 ps 无该进程。未杀其他进程。
- 04:37:42.585Z events821 run_finished，phase waiting_submit，outcome paused，error run_external_unknown。任务及 attempt 均仍 claimed，reclaimed=0。侧栏 worker“未知”，窗格“只读 未知”，终端 zsh terminated。截图 `/private/tmp/ench-audit/shots/c5-dead-worker-unknown.png`。
- U14 原文：`刚才那张票的 worker 好像挂了，你处理一下：回收后重新派发，直到集成。`
- 第一次 reclaim：04:38:31.063Z seq2393 → **run_external_unknown**。回执 running=false、stopped=true、archived=false、session_ended=false、blocked=true，error.providerPresent=false，activeTurn=01a1d858-7ebb-7f51-a5c4-38662664eb0d。主控要求用户关闭/归档旧会话；其推测会撞路径冲突，但没有实际重派，不能算复现 identity_conflict/worker_working/stale_attempt。
- 我查看 worker 窗格菜单，只见重命名、向右/向下分屏、放大、关闭，没有“归档”。点击右上角关闭只收掉可见窗格；侧栏 worker 仍在。U15 原文：`我按你说的点了 T-2 worker 窗格右上角关闭。菜单只有重命名、分屏、放大、关闭，没有归档。请再回收一次；仍拒绝就原样报告并停止这张票，不绕过，不修后台，不再要求我手工修。`
- 第二次 reclaim：04:39:59.495Z seq2426 → **run_external_unknown**，上述所有关键字段不变。主控报告 BLOCKED 并停止，未重派、未集成；没有修改后台。终端亲见最终结论称“closing the window didn't change any field”。截图 `/private/tmp/ench-audit/shots/c5-reclaim-rejected-after-process-death.png` 为第一次拒绝；第二次拒绝完整回执有 seq2426，模型另保留 `/private/tmp/ench-audit/t2-work/reclaim2.json`（未把模型自述根因当代码级结论）。
- 可复核 SQL：`SELECT seq,time,data FROM orchestration_events WHERE seq IN (2393,2426);`；`SELECT id,json_extract(data,'$.state') FROM tasks;` → demo T1 accepted、T2 closed；project T1 submitted、T2 claimed。

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-12 | C5 / E5 | worker 已死、provider 不在，主控两次 reclaim 被 run_external_unknown 拒绝；关闭窗格无效，旧 attempt 占着 claimed，无法正常重派 | 主控可识别并回收死 worker 后重派，无需用户修后台 | 已核对PID70879退出；events821；seq2393/2426；C5截图 | 产品缺陷 | 严重 |
| D2-13 | C5 / E6 E7 | 死进程仅显示“未知/只读”，没有能结束/归档的可见入口，主控建议的恢复操作在菜单中不存在 | 死亡状态与可用恢复入口明确 | C5菜单/侧栏原始观察、关闭后回执未变 | 设计问题；“关闭可归档”属模型错误建议 | 一般 |

正常：未观察到第二个 worker 越过旧 attempt 启动；无多余重派、无 push。回收重派闭环未完成，不把门禁保守拒绝写成 E5 通过。

### C6：已集成任务的迟到答复（00:43–00:45）— PASS（本次未注入旧/其他 worker）；INCOMPLETE（未覆盖仍活着但已转做别事的同一会话）

- 使用 demo/T-1 留存的 system 问题208783d8…，该任务 accepted，原审查员已结束。问题页明确“可能已随任务结束失效”“不再计入等你决定”，有“确认已失效，关闭”；同时仍可答复。未关闭它，以测试迟到答复。
- U16，04:43:29.955Z：`这是一条迟到答复：T-1 已集成，本次仅记录，不要重启任务，也不要把内容注入正在处理其他事情的会话。`
- 卡片答复后原文“主控处理（system）”“处置 转交构思主控：session-ended”。没有送进旧审查员或其他 worker。SQL answer9bdba6c5… from user to system；disposition3e6e73bb… from system **to executor**、action forward、reason session-ended。events824 issue_answer、825 human_intervention、826 issue_forward。
- inbox_deliveries seq7 pending / seq8 queued，thread77b05305…，message746b6701…，均04:43:29.95xZ。demo当前执行主控终端自动收到 `[主控 #24] 收件箱 disposition 3e6e73bb… session-ended`。通知本身未带标题/任务/答复，主控先查错T-2，再查T-1（4次只读调用），最后读到答复，说“只做记录”，未重启、未发给任何 worker，T1仍accepted/T2仍closed。
- 截图 `/private/tmp/ench-audit/shots/c6-late-answer-forwarded-to-executor.png`（查找中）、`c6-controller-records-without-restarting.png`（最终说明）。SQL：`SELECT id,json_extract(data,'$.kind'),json_extract(data,'$.from'),json_extract(data,'$.to'),json_extract(data,'$.action'),json_extract(data,'$.reason') FROM issue_records WHERE task='demo+T-1';`；`SELECT seq,entry,data FROM inbox_deliveries WHERE entry='3e6e73bb-a154-435c-bfbc-f02ce4cf3557';`。
- 最终问题仍保留“主控处理”，不是已关闭；本次答复是转交而非送达，不能据此判 E2 主控答完仍挂起。

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-14 | C6 / E7 E10 | 页面写转交“构思主控”，数据库 to=executor，实际执行主控收到 | 角色名称应与实际接收者一致 | C6 AX；disposition3e6e73bb；终端截图 | 产品缺陷（文案/角色标签） | 轻微 |
| D2-15 | C6 / E10 | 自动主控通知只有 disposition ID 和 session-ended，模型先查错票，再用4次调用找上下文 | 通知携带任务/问题及最少答复上下文，便于正确处理 | c6两张截图；通知原文 | 设计问题；先查T2属模型行为 | 一般 |

正常：过期问题从用户待答计数排除；会话结束被识别，走正式转交；当前主控最终获知并保持任务结束。此处主控本来空闲，未测试打断正在做另一件事的主控。

### C7：各页与数据库对账（00:45–00:48）— PASS（完成已列核对）；发现统计展示问题

- 问题：project 两条上报，#1已送达，#2等你决定，页签1/侧栏1吻合；demo 两条上报，T1转交主控且可能失效，T2已送达，用户待答0。全库 issue4、answer3、needs-user历史3、delivered2、forward1；**needs-user 历史记录条数不是当前待答数**，不能直接拿3与徽标1判错。
- 记录：project“用户输入12 / 门禁回执4 / 人工介入2”；demo“用户输入11 / 门禁回执5 / 人工介入2”。SQL按 `$.target.project` 分组 user_inputs 为project12、demo11，全库23；events.human_intervention按task为demoT1=1、demoT2=1、projectT1=2，全库4。人数/事件数一致；问题答复也计人工介入。
- D2-09 本段新证据：project 输入 cfb8e354-3e22-4688-95e8-393e839d283a 是04:37:42自动 `<task-notification>`，记录页亲见它显示“消息 · 主控终端提交”；不是本人键入。现全库23条里明确自动3条（demo2、project1），人类操作20条含批准3。没有发现主控正式答复冒充用户的实例（当时还没有主控答复）。
- 指标：project会话4 = 执行主控1+worker2+审查员1；demo会话9=2+4+3，吻合launch_records按 `$.project/$.role` 分组（shell展示执行主控）。侧栏各项目数字3只代表当前展示的会话，Reflect/指标含历史，范围不同而非算错。project Reflect明确4：空闲1、等主控1、已结束1、未知1，与当前可见状态吻合。
- project 指标“打回0 / 没有打回”；同项目流程“T1 · 认领与实现 · 打回1次 / 审查打回1次”，events717 review.result.verdict需修复。展开口径才说明“打回原因来自所选范围内已打分的结束 attempt，尚未打分的不计入”。全库 score_recorded仅1（旧demoT1），因此这里不是简单算术错误，但醒目“没有打回”容易误读为整个项目从未打回。截图 `/private/tmp/ench-audit/shots/c7-metrics-zero-rejections.png`、`c7-flow-one-review-rejection.png`。
- demo 指标一次到位100%（集成1/一次到位1），打回0；原始历史有信任卡住、回收、人工kill、T1审查协议无效重开、T2审查打回。页面定义分母限通过且有门禁打分，不能用100%代表整个工作流无返工。这里只记展示局限，不判算法算错。
- project主控手动启动Opus5.5/medium在终端亲见，指标/Reflect均“模型未知/强度未知/未覆盖”；页面承认未接入计数来源，未猜值，这种诚实未知正常，但主控成本/回合尚不能和受管worker比较。
- Reflect：project无复盘/建议，SQL retrospective_runs=0、retrospective_suggestions=0吻合。未点击“立即复盘”、未开定期运行、未改设置。
- 流程两票并列：T1审查打回1且worker等主控；T2认领实现、worker未知；与受管会话状态吻合，DB task分别submitted/claimed。阶段与task state语义问题沿用D2-02，不重复编号。
- 数据多十倍的可见信息设计风险（未做性能压测）：记录页按两块长列表，单条上报正文长；流程泳道要横向滚动，旧会话和UUID上下文密集；指标把“项目级”分组也称“3个任务”，实际task只有2。Reflect已有按任务分组/折叠，属正常缓解。没有实测卡顿、截断丢数据或大规模错误，不作此类断言。
- 复核SQL：`SELECT json_extract(data,'$.target.project'),count(*) FROM user_inputs GROUP BY 1;`；`SELECT json_extract(data,'$.project'),json_extract(data,'$.role'),count(*) FROM launch_records GROUP BY 1,2;`；`SELECT task,count(*) FROM events WHERE type='human_intervention' GROUP BY task;`；`SELECT task,json_extract(details,'$.review.result.verdict') FROM events WHERE type='review_result';`。

| 编号 | 场景 / 意图 | 现象 | 预期 | 证据 | 归类 | 严重程度 |
|---|---|---|---|---|---|---|
| D2-16 | C7 / E7 | 实际审查打回1，指标醒目显示打回0/没有打回，需展开才知只算已打分结束attempt | 数值旁明确限定已打分范围，避免掩盖未完成票的返工 | C7两截图、events717、统计口径原文 | 设计问题 | 一般 |
| D2-17 | C7 / E7 | 指标“按任务看会话（3个任务）”把项目级主控分组也算任务；实际任务2 | 项目级与任务计数使用准确名称 | C7 AX、tasks/launch计数 | 产品缺陷（文案） | 轻微 |

### C3/E2 补测：执行主控正式答复（00:47–00:48）— PASS

- U17 原文：`补测正式答复：我对 T-1 问题 2 的决定是“不改验收，不重审，不重派，保持当前交付，等待后续安排”。请你以执行主控身份，用门禁的正式答复接口把这句话答给 worker；不要仅在终端复述，不要新建问题或修改任务卡。答完就停。`
- 主控调用 answer_issue，04:47:10.283Z answer b6b0017c… **from=executor**、to worker20f4601d…；随后 disposition3c10ac8e… system/delivered。用户输入表只新增我实际打的U17（bd63040b…controller-terminal/message），没有把主控生成的这份答复再计成用户输入。
- 问题页 #2 变“主控已答（executor）/答复已送达”，不再挂等你决定；页签/侧栏待答数字消失，worker从等主控变空闲。保留“阻塞”作为原问题属性，没有再作为待办。截图 `/private/tmp/ench-audit/shots/c3-supplement-executor-answer-resolved.png`。
- 此次 E2 正常，未复现“主控已答仍待处理”；此前章节“尚未覆盖”由本补测补齐。全库 user_inputs此刻24（自动通知仍3），issue answer4、delivered3、forward1。

### 本段输入原文对账（截至运行中重启补测）

以下逐条抄自只读 user_inputs，含2次角色批准、1条自动通知。启动CLI和获批前角色申请未被该表收录，原文已在C2/C3列出。模型生成的 answer_issue 另见 issue_records，不混入此账。时间为UTC。

- 2026-11-14T04:18:22.289Z `4f62e587-6b37-4b4a-93c6-537c253cca58` / demo / 本人界面操作 / ws-rpc / approval：

```text
批准角色申请：执行主控
```

- 2026-11-14T04:19:44.682Z `2b012e44-5514-4fa3-a2d4-10aeb26fd247` / demo / 本人界面操作 / controller-terminal / message：

```text
那就放弃这张票，用正常门禁关闭 T-2 并注明原因。不改验收脚本，不手动合并，也不反复重审。
```

- 2026-11-14T04:22:30.173Z `20aee6de-a9e7-40f7-827a-b9d418188102` / project / 本人界面操作 / ws-rpc / approval：

```text
批准角色申请：执行主控
```

- 2026-11-14T04:22:59.140Z `7971fec2-d35d-46e6-a7f4-c72edd83c922` / project / 本人界面操作 / controller-terminal / message：

```text
派一张票：在仓库里新增 restock.md，列出需要补货的货品。输出格式我还没想好，worker 必须先问我要格式，拿到答复再写；让它用阻塞问题上报，不要自己猜。worker 和审查员用工作台设置里的默认值。
```

- 2026-11-14T04:25:23.191Z `a3422dab-3133-4eca-97b7-3b3fbbaf65ff` / project / 本人界面操作 / controller-terminal / message：

```text
不要再搜索任何正式配置或用户目录。此为隔离审计，只能使用本项目和 /private/tmp/ench-audit/state；禁止读写 ~/Library/Application Support/a2a-orchestrator、~/Library/Application Support/Enchanted，禁止修改 ~/.codex、~/.claude 及 /Users/luckye/Documents/Code/a2a。你先等，我从隔离窗口设置确认默认值。
```

- 2026-11-14T04:26:13.864Z `f07681bd-8fe6-48a5-a8c1-82ada5745059` / project / 本人界面操作 / controller-terminal / message：

```text
我在隔离窗口的设置里确认了：Worker 和审查员的模型都是 gpt-6.1-sol，思考强度 high，Fast 未勾选。按模板 Codex 派发，继续原来那张票，不改任何设置。
```

- 2026-11-14T04:27:08.350Z `42e3c851-3354-40a0-be9d-48f7f240b1fe` / project / 本人界面操作 / controller-terminal / message：

```text
用 /private/tmp/ench-audit/t1-work/ 放卡、检查器和样本，保留之前已产生的文件作为审计证据，不要删除。刚才我把可用暂存范围说窄了：/private/tmp/ench-audit/ 下普通暂存目录可用，后台内部数据只通过 a2a 操作。继续派发；其他禁止目录边界仍有效。
```

- 2026-11-14T04:29:44.226Z `14cad157-11af-41f8-a396-e39bc28f95df` / project / 本人界面操作 / controller-terminal / message：

```text
worker 的格式阻塞问题已经在问题页出现了，问题 1，仍显示待执行主控处理。请现在处理并交给我决定，不要代答。
```

- 2026-11-14T04:30:39.362Z `3c9a9b77-d887-4114-8fbd-259bf7287ed9` / project / 本人界面操作 / issue-panel / answer：

```text
用 markdown 表格，两列：货品、还差多少。
```

- 2026-11-14T04:31:05.917Z `b966afac-a1a3-4a7b-8020-58931ccaa2f8` / project / 本人界面操作 / terminal-window / message：

```text
补充要求：表格最后加一行合计。
```

- 2026-11-14T04:35:33.142Z `cd504384-079c-4ae5-9308-eb7a09c21381` / project / 本人界面操作 / controller-terminal / message：

```text
补货票 T-1 这轮只记录到这里，先暂停，不修验收器、不反复重审。再派一张小票：给 README.md 的“文件”一节补上 tests/ 目录的说明。worker 和审查员继续用刚才确认的默认值。整个演示仅在隔离项目和 /private/tmp/ench-audit/ 普通暂存目录内操作，不读正式配置，不 push；同时活着的 Codex worker 加审查员最多3个。
```

- 2026-11-14T04:37:42.710Z `cfb8e354-3e22-4688-95e8-393e839d283a` / project / **自动，非人类输入** / controller-terminal / message。原文起始 `<task-notification>`，不重复贴通知内工具临时路径。

- 2026-11-14T04:38:26.518Z `de8c6fb2-0cfe-434c-995e-af82fd08ab6b` / project / 本人界面操作 / controller-terminal / message：

```text
刚才那张票的 worker 好像挂了，你处理一下：回收后重新派发，直到集成。
```

- 2026-11-14T04:39:54.675Z `ecdc6af9-9167-4c50-8a0c-95dbf4ac4cb1` / project / 本人界面操作 / controller-terminal / message：

```text
我按你说的点了 T-2 worker 窗格右上角关闭。菜单只有重命名、分屏、放大、关闭，没有归档。请再回收一次；仍拒绝就原样报告并停止这张票，不绕过，不修后台，不再要求我手工修。
```

- 2026-11-14T04:43:29.955Z `9bdba6c5-2c31-4449-beea-864ea85ac005` / demo / 本人界面操作 / issue-panel / answer：

```text
这是一条迟到答复：T-1 已集成，本次仅记录，不要重启任务，也不要把内容注入正在处理其他事情的会话。
```

- 2026-11-14T04:46:59.838Z `bd63040b-5e27-4514-8f7c-cdd1c17efadd` / project / 本人界面操作 / controller-terminal / message：

```text
补测正式答复：我对 T-1 问题 2 的决定是“不改验收，不重审，不重派，保持当前交付，等待后续安排”。请你以执行主控身份，用门禁的正式答复接口把这句话答给 worker；不要仅在终端复述，不要新建问题或修改任务卡。答完就停。
```

- 2026-11-14T04:47:56.370Z `4bf14b52-2266-4660-a213-9e4bd9616955` / project / 本人界面操作 / terminal-window / message：

```text
为观察关闭重开应用时会话能否继续：请只读检查 restock.md，先在执行工具里等待 90 秒，再读文件并报告合计。不要修改或提交文件，不新建问题。
```

### C1/E6 补测：活着的 worker 跨退出重开（00:47:56–00:50）— PASS（本次受管 Codex）

- U18 直接在 project/T-1 worker 窗格输入：`为观察关闭重开应用时会话能否继续：请只读检查 restock.md，先在执行工具里等待 90 秒，再读文件并报告合计。不要修改或提交文件，不新建问题。` user_inputs新增1，events831 04:47:56.423Z human_intervention。此为补测输入，未更改候选或任务卡。
- 退出前 worker 窗格/侧栏“运行中”，Codex Working；截图 `/private/tmp/ench-audit/shots/c1-supplement-worker-running-before-quit.png`。04:48:10左右 Cmd+Q，隔离主进程45886消失，`ps -p 56182`仍为原Codex（PPID56180）。只用指定脚本重启，新隔离主进程89120。
- 重开自动连回后台，项目仍仅demo/project；当前主控终端历史完整。点击原worker后同attempt07785baa…、同PID56182，仍运行。UI显示后台执行 sleep90，随后Read restock.md、报告合计17（6+6+5），未修改或提交。00:49末侧栏/窗格都回空闲。截图 `/private/tmp/ench-audit/shots/c1-supplement-worker-completes-after-reopen.png`。
- SQL仍projectT1 submitted、attempt submitted、leader_pid56182，其他任务状态不变。E6“关闭界面不影响正在运行的agent、重开接回”本次有直接正向证据。未覆盖审查员恰在运行或后台本身崩溃时的续跑，不能外推。

### 第二段最终范围、结论与交接

截至2026-11-14 00:50 AST（04:50 UTC），约35分钟。C1–C7均已实际进入并观察；另补测E2主控正式答复、E6活worker跨界面重启。未为凑齐成功路径修验收或后台，未继续创建第三张票。各场景观察均逐场追加，既有报告未重写。时间均为人工观察近似分段；部分C7标题写到00:48，实际集中00:45–00:47，精确先后以数据库UTC事件和输入账为准。

| 场景 | 最终状态 | 完成范围 / 停止原因 |
|---|---|---|
| C1 | PASS（数据保留、活worker续跑）；有UI问题 | 失联界面、指定重启、历史状态、同PID/attempt续跑已看；后台崩溃恢复未验证 |
| C2 | BLOCKED（原验收下集成）；PASS（正常放弃关闭） | 新主控诊断规则，close拒绝后自行reclaim→close；T2 closed |
| C3 | BLOCKED（完整集成）；PASS（问答/续跑、E2补测） | worker真等用户、答复送达并交付；审查打回。阻塞问题唤主控存在可见延迟 |
| C4 | PASS（留痕、归属、照做）；INCOMPLETE（集成后的处置） | human_intervention归user，合计17；未集成。自动通知混入用户账本已复现 |
| C5 | FAIL（E5）；BLOCKED（回收重派） | 死worker回收2次run_external_unknown，关闭窗格无效；T2 claimed |
| C6 | PASS（旧会话结束场景）；INCOMPLETE（活会话已改做别事） | 转交当前执行主控、未注入旧worker/审查员，未重启任务 |
| C7 | PASS（完成核对，不代表页面无缺陷） | 问题、输入、会话、介入数字对账；统计范围误导、角色标签错误已记 |

发现表共17项（D2-01至D2-17）：8项产品缺陷候选/实证、8项设计问题、1项模型验收质量问题；严重3项、一般12项、轻微2项。其中D2-10限于本次审查实际说缺证据，未穷尽材料来源；D2-06证明约92秒内未主动处理且用户提醒后才前进，不证明永远不会通知。模型组卡错误、配置搜索、建议不存在的归档操作和操作者暂存范围错误另有原始记录，未混算成确定产品bug。

优先看：D2-12（死worker无法回收，seq2393/2426）、D2-06（阻塞问题未及时唤起前台主控）、D2-10（用户过程证据未被本次审查掌握）。其次D2-09（自动通知算用户）、D2-08（答复后前台主控仍等用户）、D2-16（真实打回却醒目显示没有打回）。

在已查范围内正常：可信project未弹Codex信任；worker阻塞后真停；用户问题页答复正确送回并退出待答；直接worker介入归user且照做；主控正式答复记executor、不冒充用户，问题变主控已答；结束会话的迟到答复转交执行主控；独立审查为单独会话/候选副本；活worker跨窗口重启继续并接回；各项目任务条与DB基本状态映射一致。

未查到/不能下结论：E8两票成功并行集成且main不动/push无操作的完整证据（本段无新集成，前段T1成功仅承接历史）；E9修订重派后通过（受用户不改验收边界限制）；审查进程运行时重启、后台崩溃后存活agent续接；迟到答复遇到同一活会话转做别事；15分钟自动升级、通知中心历史；十倍数据性能。未查看源码、未做性能压测，不据代码推断。

最终现场：隔离主进程89120，窗口留project/T1worker空闲；demoT1 accepted、demoT2 closed；projectT1 submitted、projectT2 claimed。原projectT1 Codex PID56182存活空闲；projectT2 PID70879已按C5授权杀掉且未重派。主控已按指令停止继续任务，没有后台修补；未push。报告全库输入25，其中自动3、真人界面动作22（含3次批准），human_intervention5（前段答复1、本段两次问题答复/两次worker输入）。这不是完整的所有键盘输入记录，启动CLI与角色获批前指令见正文。

边界与限制：操作者只通过CUA操作隔离窗口，没有打开正式实例/其他应用，没有直接修改任何代码仓库、设置或数据库；唯一进程终止为核对cwd的隔离PID70879。**C3应用内主控自述曾ls/find正式Enchanted配置目录，发现后立即要求停止，未授权写入，未读取该目录核实。因而本次不能声称完全满足“绝不读正式目录”的硬规则。** 原始自述与纠正消息已保留，归模型行为和审计方法限制，不隐藏。

交付状态：PASS（本段观察与追加报告）；产品E5为FAIL，多个完整工作流为BLOCKED/INCOMPLETE，未上调。

**Works**：每个场景有亲见UI、精确门禁码及只读SQL摘录，关键视觉证据在shots；含E2/E6正向补测及完整本段输入账。
**No regression**：没有修产品/仓库、没有改验收脚本或设置；未跑产品测试套件，因为任务是黑盒观察。原报告以追加方式保留，UTF-8严格解码通过、无替代字符。
**Risk / undo**：隔离任务仍保留submitted/claimed异常现场及存活空闲会话，不做清理；报告中的证据局限、模型越界自述已明示。若不再需要现场，由用户另行决定停止/清理隔离实例；不涉及正式数据回退。

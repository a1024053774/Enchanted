# 重新打包与主控交接结果

日期：2026-11-08。本报告只验收重新打包、安装、模型选择、角色批准与首个任务的派发，不把在做的 T-257 或两个面板记为通过。

**PASS：重打包、切换执行主控、恢复派发。**

**Works：** 标准打包成功，Enchanted 0.1.6（源码 489da2212）已安装在 /Applications/Enchanted.app，安装后签名检查通过，新后台 PID 44606，界面显示“后台已连接”。旧空闲 Claude 主控终端已结束。新可见 Codex 主控原生会话 01a1babe-59d3-77c1-8e46-0ce41f034697，turn_context 确认 gpt-6-astra / xhigh，启动参数指定普通 service tier。角色申请经 Computer Use 点击批准，后台事件 137748 确认 executor 身份生效。首张任务 a2a+T-257-1 已 claimed，attempt 42b3cd31-9194-45ba-85ea-4744b051cfe5，worker launch 6b6a329a-5072-416c-a00f-af1b62183969；实际 argv 确认 gpt-6-astra、xhigh、service_tier=default，工作台侧栏显示“运行中”。

**No regression：** 没有改产品源码或跑产品全量测试。标准构建、固定 hc 与安装签名检查通过；旧后台与旧 worker 已经正常退出，新后台能读原数据并派发新任务；project-map status 为 Problems 0、Stale living docs 0。旧 T-249 工作区与 keep 分支保留；旧失败前后状态分别留证，未把重启后的进程退出当成 T-257 修复。失败构建日志保留，约 1.7 GB 本次构建和下载临时文件已按 cleanup.json 记录后清理。

**Risk / undo：** T-257 仍在执行中，T-249/T-250 未完成，本报告对这些工作为 INCOMPLETE。审查员设置已核对为 astra xhigh fast=false，但新审查尚未启动，执行主控须核对其实际 argv。两个面板仍安排 gpt-6.1-terra 的 Computer Use 和常规独立验收，敏感变更集成前等待用户读证据批准。旧安装包在 /private/tmp/enchanted-rollback-20261108-1/Enchanted.app；若要回退，先经门禁正常停后台并确认本次正在运行的任务处置，再替换应用。当前任务在运行，不能直接覆盖应用。没有 push。

本次没有出现 macOS“文稿”访问对话框，未代点不存在的弹框。用户对此授权和角色批准的授权均已逐字写入 executor-handoff.md，交新执行主控沿用。

主要证据：installation.json、package-official-api.log、build-operations.md、daemon-stop.json、daemon-after.json、controller-role.json、controller-selection.json、controller-process.txt、first-worker-launch.json、old-worker-pane-before.json、old-worker-pane-after.json、cleanup.json、project-status-after.txt。

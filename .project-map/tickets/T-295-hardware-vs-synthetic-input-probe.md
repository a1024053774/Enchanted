---
id: T-295
title: 探针：界面能不能区分硬件按键和 Computer Use 合成的输入
type: research
status: open
blocked_by: []
claimed_by:
supersedes:
ready: no
---

## Question

agent 用 Computer Use 在 Enchanted 窗口里打字，在应用看来和用户亲手打字一样。T-294 的界面令牌分不开这两者。有没有办法在应用里机械地判断一次按键来自硬件还是合成事件？

要回答的事实：

1. macOS 上，Electron 主进程或原生模块能不能读到按键事件的来源（例如事件源状态、发出事件的进程）。
2. Codex 自带的 Computer Use、Claude 桌面应用的 Computer Use、lcu 各自发出的按键，在这些字段上和硬件按键有没有稳定的差别。
3. 粘贴、输入法上屏、辅助功能直接设值这几条路各是什么结果。
4. 要不要新的系统权限；随应用打包一个原生模块的代价。

做法：在隔离实例里，同一段文字分别由人手打、由各家 Computer Use 打入，记下每条路读到的字段。只记事实，不改产品代码。

结论只有两种：能分，给出判定字段和代价；不能分，写明原因。不能分时，T-293 里的角色卡约束就是唯一的防线，记录页要照实写“窗口输入无法排除由 agent 代打”。

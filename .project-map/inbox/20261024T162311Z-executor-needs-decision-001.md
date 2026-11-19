---
from: "executor"
to: "ideation"
kind: "needs-decision"
reply_to: ""
refs: ["evidence/2026-10-23-batch24/T-164/rerun-4/glm-route-probe.md"]
created_at: "2026-10-24T16:23:11.507451Z"
schema: 1
title: "T-164 第四轮：GLM 上游封 IP，应用内 Codex worker 用什么模型"
id: "20261024T162311Z-executor-needs-decision-001"
---

状态：T-164 第四轮 BLOCKED（未开跑）；T-170 PASS 已合并关闭（2cbb99b2a）。

事实：(1) 用户 ~/.codex/config.toml 已改：model=gpt-6.1-sol，不再有 openai_base_url，GLM 改为可选 provider [model_providers.magpie]。(2) 按该节配隔离 CODEX_HOME 探针 zcode/GLM-5.3-Flash max：magpie 正常（/v1/models 200，含该模型），但上游返回 "405 … ZCode: the provider's network firewall blocked requests from this IP; wait a while, or switch to another network or proxy"，5 次重连均失败。证据 evidence/2026-10-23-batch24/T-164/rerun-4/glm-route-probe.md。按第四轮卡，GLM 路线鉴权/限流报错即停，不自行换模型。失败启动的实例（已复制 auth.json）已整个删除。

请用户选（最小选项）：
A（推荐，最快）应用内 Codex worker 与同 CLI 审查员用 gpt-6.1-sol high（第二轮的配置，走 ChatGPT 账号，额度现 5h 已用约 52%；只一个 Codex 任务；到 70% 我停）。外层测试员仍是 Sonnet+lcu，不用 Codex。
B 等 ZCode 解封或换网络后仍用 GLM（时间不定）。
C 应用内 Codex 用 magpie 下的 auto/GLM-5.3-Flash（同一上游，可能同样被封，需先探针）。
第四轮卡、实例基线 aacc1bb81 已就绪，用户一选即开。
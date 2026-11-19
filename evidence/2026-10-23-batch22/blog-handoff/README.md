# 博客改写交接（给博客项目的执行主控）

写于 2026-10-23，由 a2a 项目的执行主控准备。

用户原话：“博客内容让 agy里的 gemini3.8 flash high 去改写,写完内容由 codex 更新 a1024053774.github.io 的内容.” 后续又说：“这个 agy 和 codex 都应该在我的 Enchanted 软件里启动,让我能看到,不能在后台启动”。agy 在 worker 沙箱里连不了网（worker 启动参数关了网络），所以用户选的是：agy 在博客项目的普通 Enchanted 终端里跑，再由 Codex worker 经门禁把稿子写进仓库。

本目录记作 `H`，即 `/Users/luckye/Documents/Code/a2a/evidence/2026-10-23-batch22/blog-handoff`；博客仓库记作 `B`，即 `/Users/luckye/Documents/Code/a1024053774.github.io`（默认分支 `main`，2026-10-23 时与 `origin/main` 一致，都是 `ea2d68c`）。

## 改写范围

只改写 `_posts/2026-10-20-a2a-multi-agent-design.md`，链接不变（`/2026/10/11/a2a-multi-agent-design/`），产品页导航里的“文档”指向它。要把它改写成 Enchanted 的理念与设计说明，用作软件说明。

## 步骤

1. **放验收脚本**：在 `B` 里把 `H/enchanted_post_check.py` 复制成 `_checks/enchanted_post_check.py`，只提交这一个文件到 `main`。以 `_` 开头的目录不会被 Jekyll 发布。这个脚本在原文章和 agy 第一版稿上都失败，在改正后的稿子上通过。
2. **跑 agy**：在本项目里新开一个普通终端（⌘T），运行下面的命令，让用户能看到。不要放到后台跑：

   ```sh
   cd /Users/luckye/Documents/Code/a1024053774.github.io
   agy --model gemini-3.8-flash-high --mode plan \
     --add-dir /Users/luckye/Documents/Code/a2a --add-dir /Users/luckye/Documents/Code/a1024053774.github.io \
     --print-timeout 0s \
     --print="$(cat /Users/luckye/Documents/Code/a2a/evidence/2026-10-23-batch22/blog-handoff/agy-prompt.txt)" \
     > /Users/luckye/Documents/Code/a2a/evidence/2026-10-23-batch22/blog-handoff/draft.md
   ```

3. **核对稿子**：对照 `agy-prompt.txt` 里列的事实材料，逐条核对 `H/draft.md`，再在 `B` 外的临时副本里跑一次验收脚本。有错就把错处列给 agy，在同一个终端里让它改，输出写成 `draft.md`。内容由 agy 写，主控不改内容。上一轮在后台跑时，agy 写错过几处：安装包文件名、构思主控的职责、复盘在哪里跑；还写了没有依据的“仍用 Herdr”。现在的提示词已经点明这几处。
4. **派 Codex worker**：任务卡是 `H/card.json`（任务号 `T-1`），不用另起，复制到 `B` 外面再用，`a2a call` 的 `card` 参数写复制后的路径。依次执行：
   - `card_save`，`expected_version` 为 0；
   - `create`，`project` 为本项目，`repo` 为 `B`，`branch` 为 `refs/heads/main`；
   - `dispatch`，`runtimeMode` 为 `workspace-write`，`model` 为 `gpt-6.1-sol`，`effort` 为 `high`。
5. **验收与集成**：`state` 变成 `submitted` 后发 `verify`；变成 `verified` 后写打分文件，用 `integrate` 集成到本地 `main`。门禁不 push。
6. **发布**：沿用本仓库的 PR 习惯，例如 #21、#22。从集成后的 `main` 建分支 `codex/enchanted-design-post` 并推送。SSH 在这台机器上不可用，用：

   ```sh
   GIT_TERMINAL_PROMPT=0 git -c credential.helper= -c 'credential.helper=!gh auth git-credential' push origin codex/enchanted-design-post
   ```

   然后开 PR，用 `gh pr merge --merge` 合并，再把本地 `main` 快进到 `origin/main`。
7. **线上核对**：等 `gh api repos/a1024053774/a1024053774.github.io/pages/builds/latest` 显示构建完成，再用 curl 确认三项：`https://a1024053774.github.io/2026/10/11/a2a-multi-agent-design/` 返回 200；页面标题是稿子里的 title；`roles.svg`、`gate.svg` 两张图都返回 200。
8. **向用户报告**：用中文，每项状态只写 PASS、INCOMPLETE、BLOCKED 或 NO_GO 之一。写上提交号、PR 链接、Pages 构建结果和线上核对的输出。没做完的如实写。

## 不要做

- 不写 `~/.claude`、`~/.codex` 等全局配置。
- 不往 worker 窗格里直接打字，有问题用 `issues` 和 `answer_issue`。涉及范围、权限、不可逆操作的问题先问用户。
- 不改其他文章、模板和插图。

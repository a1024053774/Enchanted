# 打包操作记录（2026-11-08）

所有 npm 命令在 `/Users/luckye/Documents/Code/a2a/workbench` 执行，源码没有改动。当前固定 Electron 为 43.4.1，hc 为 0.1.15。

1. `TMPDIR=/private/tmp npm run package:mac -- --slot switch-astra-20261108-1`：官方清单下载 504，保留 package.log。
2. `TMPDIR=/private/tmp npm run package:mac -- --slot switch-astra-20261108-2`：官方 zip 下载 504，保留 package-retry.log。
3. 用 `gh api repos/electron/electron/releases/tags/v43.4.1` 查询，官方 zip asset id 为 520132552，清单 id 为 520140333。`gh api -H 'Accept: application/octet-stream' repos/electron/electron/releases/assets/520140333` 取得官方清单，和 npm 镜像清单逐字节一致。
4. `TMPDIR=/private/tmp ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/ npm run package:mac -- --slot switch-astra-20261108-3`：下载太慢，保留 package-mirror.log 后结束这个构建进程。
5. `gh api -H 'Accept: application/octet-stream' repos/electron/electron/releases/assets/520132552` 取得官方 zip，字节数 122238952，与官方 API 元数据一致。zip 和官方 SHASUMS256.txt 放在临时目录的 `v43.4.1/` 中。用标准 `python3 -m http.server 18743 --bind 127.0.0.1 --directory <临时目录>` 提供本机源；服务以 `subprocess.Popen(..., start_new_session=True)` 启动。
6. `TMPDIR=/private/tmp ELECTRON_MIRROR=http://127.0.0.1:18743/ npm run package:mac -- --slot switch-astra-20261108-4`：成功。@electron/get 继续执行原来的文件校验，package.mjs 继续执行原来的签名与固定 hc 检查；没有关闭任何校验。结果见 package-official-api.log。
7. 用 Computer Use 退出旧界面；通过既有操作员凭据与唯一门禁入口发送 daemon_stop，核对旧后台与旧 worker 进程均已退出；旧安装包移动到 `/private/tmp/enchanted-rollback-20261108-1/Enchanted.app`，新包移动到 `/Applications/Enchanted.app`，再执行 `codesign --verify --deep --strict /Applications/Enchanted.app`。此后从 Computer Use 启动新应用。
8. 停止本次本机下载服务，先保存 cleanup.json 的目录、时间、文件数、字节数、结果，再清理四次构建临时目录与下载素材；失败日志保留。约 1.7 GB 的本次临时文件已删除，旧安装包供回退而保留。

重跑时需换全新 slot 和临时目录，不能复用或覆盖失败现场。全程未改用户全局配置、源码或依赖版本。

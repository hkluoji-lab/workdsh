# dsh.10ge.cn 系统更新面板：每 15 天检测 + 手动备份升级 + 回退（2027-01-02）

用户指令：

1. 「升级功能在哪体现看到」——需要在页面上可见地看到升级能力。
2. 「改为每15天自动检测官网功能」——自动检测从每 6 小时改为每 15 天。
3. 「手动运行按钮升级」——由管理员在页面上点击按钮手动触发升级（不自动升级）。
4. 「升级前对所有要注意安全相关插件进行备份与回退功能」——升级前自动备份全部重要/安全相关插件与配置，并支持自动回退与手动回退。

> 首版（同日上午）只做了检测 + 门户提示，边界见 [dsh-auto-update-notice.md](dsh-auto-update-notice.md)；本文是其升级扩展。

## 升级功能在哪看到

- 地址：`https://dsh.10ge.cn/portal`（**仅管理员登录后可见**；未登录/普通用户完全隐藏且接口返回 401/403）。
- 位置：门户首页底部新增「**系统更新**」区块（`#system-update`），页脚导航同时出现「系统更新」入口；原新版本提示条文案改为引导管理员到「系统更新」操作。
- 区块内容：
  - 当前线上版本、官网最新版本、上次检测时间、下次自动检测时间、升级状态、升级 worker 在线状态；
  - 按钮：**立即检测官网版本**、**备份并升级到 vX**（有新版本时出现）、**回退到升级前版本 vX**（存在升级前回退点时出现）；
  - 二次确认弹层（说明备份范围 / 自动回退 / 安全备份）、任务步骤与日志进度、升级/回退记录与备份清单。

## 实现结构

```
管理员浏览器（门户 /portal）
  │  GET  /api/portal/update/admin/state                 （admin 会话）
  │  POST /api/portal/update/admin/{check|upgrade|rollback}
  ▼
门户服务（容器内 127.0.0.1:3083，node 用户）
  ├─ 读 data/dsh/tmp/dsh-update-status.json / dsh-upgrade-state.json / worker-heartbeat
  └─ 写 data/dsh/tmp/update-jobs/requests/<jobId>.json（原子 rename）
  ▼
主机 root systemd 服务 dsh-upgrade-worker.service（data/dsh/bin/dsh-upgrade-worker.py）
  ├─ 守护进程每秒扫描 requests/，串行执行任务，写 jobs/<id>.json、state、日志、心跳
  ├─ check    → /usr/bin/python3 dsh-update-check.py --force
  ├─ upgrade  → 预检（版本/回退基线镜像/目标镜像）→ 备份 → 切换 compose 镜像并重建容器
  │             → 健康/版本/门户接口/启动日志验证；任一步失败 → 自动恢复备份与旧镜像
  └─ rollback → 先备份当前状态（安全备份）→ 恢复指定升级前备份 → 重建并验证
                → 失败则自动恢复到回退前状态
```

### 检测（每 15 天）

- `data/dsh/bin/dsh-update-check.py` 升级为 schema 2：
  - 新增 `--force`（忽略周期立即检测）；默认运行检查 `nextCheckAt`，未到期直接记录 `SKIP` 并退出。
  - 成功检测后 `nextCheckAt = 当前 + 15 天`；失败保留上次 `latest` 并 24 小时后重试。
  - 新增 `latestImage` / `latestImagePresent`（检查 `1panel/deepseek-harness:<latest>` 本地镜像是否已存在）。
- `/etc/cron.d/dsh-update-check` 改为每日 `17 3 * * *` 触发一次（脚本内部按 15 天门控），以 root 运行。

### 升级/回退 worker（主机）

- 新脚本 `data/dsh/bin/dsh-upgrade-worker.py`（root，systemd `dsh-upgrade-worker.service`，开机自启，Restart=always）。
- **备份范围**（`/opt/dsh-auto-upgrade/backups/<backupId>/backup.tar` + `manifest.json`，sha256 校验）：
  - 全部 profile 插件与依赖：`profiles/web/node_modules`（workdsh 套件 + 第三方插件 dsh-expert / dsh-image-gen / dsh-mcp-manager-plus / dsh-deja / dsh-prompt / skillhub / browser-use 三包及全部依赖）
  - 兼容/补丁/安装配置：`profiles/web/{package.json,compatibility.json,cordis.patch.yml,cordis.yml,.npmrc,workdsh-package-assets,local-packages,.plugin-manager,.workdsh-workbench-archives}`
  - 门户与安全配置：`portal/`（账号 users.json、accounts.json、会话密钥 session.key、identity-bridge.key、portal.env、站点与服务端源码）
  - 业务数据与历史：`storages/`、`sessions/`、`skills/`、`library/`、`agents/`、`image-gen/`、`mirror/`、`liveshare/`、`llm-deepseek/`
  - 派生挂载与脚本：`tmp/{docker-entrypoint.sh,Caddyfile,sse-keepalive.mjs,dsh-client-ui-conversation.client.js}`、`bin/`、`docker-compose.yml`、`.env`
  - manifest 记录 30 个插件版本（27 个 profile 非官方插件 + 3 个 browser-use）、条目清单与归档 sha256。
- **升级流程**：预检（目标版本=最新检测结果、目标镜像本地存在或尝试拉取 90s、回退基线镜像存在）→ 备份 → 改写 compose image → `docker compose up -d --force-recreate --pull never` → 验证（healthy、RestartCount=0、容器内版本=目标版本、门户 3083 状态接口 200 JSON、启动日志无 `did not activate / failed to import / disabling profile plugin row / did not load / Cannot find module / ERR_MODULE_NOT_FOUND`）→ 记录 `restorePoint` 与历史，刷新检测状态。
- **自动回退**：切换或验证任一失败 → 恢复备份 tar（数据+compose+.env）→ 重建旧镜像 → 验证 healthy/版本/日志无告警；`history` 标记 `autoRolledBack`。
- **手动回退**：校验备份存在、目标旧镜像存在、当前不是目标版本 → 先自动创建回退前安全备份（kind `pre-rollback`）→ 恢复目标备份 → 重建并验证；失败自动恢复到回退前状态（`autoRestored`）；成功后清除 `restorePoint`。
- 备份保留最近 5 份（始终保留回退点与本次安全备份）；历史保留 30 条。
- 运行态文件：`data/dsh/tmp/update-jobs/{requests,jobs,worker.log,worker-heartbeat}`、`data/dsh/tmp/dsh-upgrade-state.json`；`requests/` 属主与 `data/dsh` 一致（门户容器内 node 用户可写），状态文件 644 供门户读取。

### 门户服务端与页面

- `portal/src/server.mjs` 新增（标记 `DSH_UPDATE_CONSOLE_V1`）：
  - `GET /api/portal/update/admin/state`：管理员读取状态 + 备份/历史/当前任务 + worker 在线；`Cache-Control: no-store`。
  - `POST /api/portal/update/admin/check`、`/upgrade`（body `{version}`，必须等于当前检测 `latest` 且 `updateAvailable=true`）、`/rollback`（body `{backupId}`，必须在备份列表中）。
  - 未登录 401、非管理员 403；任务互斥（已有任务执行中返回 409 busy）；审计日志 `update.job-requested`。
- `portal/site/index.html`：新增管理员区块 `#system-update` 与页脚 `#updateConsoleNav`（默认 `hidden`）。
- `portal/site/portal.js`：`/api/portal/me` 确认 `role=admin` 后才显示并轮询（任务中 2.5s / 空闲 12s）；全部服务端数据用 `textContent` 渲染；二次确认；无内联脚本/样式（符合门户 CSP）。
- `portal/site/styles.css`：新增 `.update-console*` 样式（沿用门户变量，含 720/460px 响应式）。
- `portal/site/portal.js` 新版本提示条文案改为「管理员可在门户首页「系统更新」中确认后备份并升级」。
- 备份：`data/dsh/portal/.bak.update-console.20270102/{server.mjs,index.html,portal.js,styles.css}`。
- 生效方式：`docker compose restart`（容器 `dsh` 约 10 秒 `healthy`）。

## 验证（2027-01-02）

| 项目 | 结果 |
| --- | --- |
| worker 沙箱（假 docker + 独立目录，`/tmp/worker-sandbox-test.py`） | **32/32 PASS**：check；upgrade 成功（compose 切换、备份含插件/门户/storages/派生文件、restorePoint）；rollback 成功（数据恢复、安全备份、restorePoint 清除）；升级预检镜像缺失失败且零改动（无备份、无 compose up、compose 未变）；容器退出验证失败自动回退；启动日志告警自动回退 |
| 线上真实备份能力（`dsh-upgrade-worker.py --backup-only`） | 53 秒生成 2,764,165,120 字节（2636.1 MB）归档，232,461 个条目，25 项 0 缺失，30 个插件（含 `@deepseek-ai/dsh-browser-use@0.4.0-rc.2` 三包），含 `portal/users.json`、`profiles/web/node_modules/dsh-expert`、`storages/workspace.json`、`app/docker-compose.yml`、派生 entrypoint；测试备份已清理，磁盘仍剩 319G |
| 15 天门控 | `--force` 立即检测并写 `nextCheckAt=2027-01-17T14:04:06Z`；默认运行输出 `SKIP next auto check ... interval=15d`；把状态改为已到期后默认运行实际检测并刷新 `nextCheckAt`；临时每分钟 cron 实测触发（日志新增 `SKIP`），测试 cron 已删除；正式 cron 保留每日 03:17 门控，当前下次自动检测 `2027-01-17T14:13:22Z` |
| 管理员鉴权 | `GET /api/portal/update/admin/state`：未登录 401、普通用户 403、管理员 200 且 `workerOnline=true`；`/api/portal/me` 确认 admin |
| 立即检测按钮（UI + API） | 管理员点击后生成 `check-*` 请求，worker 1–2 秒完成，界面进度显示「立即检测官网版本 已完成」，状态刷新为 `v0.4.0-rc.2 / 已是最新版本`，并写审计日志 |
| 升级按钮预检安全（API） | 模拟状态 `latest=0.4.0-rc.3, updateAvailable=true`：版本不匹配返回 409；点击升级生成 `upgrade-*` 任务，预检尝试拉取 `1panel/deepseek-harness:0.4.0-rc.3` 因镜像源 TLS 超时失败，任务失败信息明确提示「目标镜像不可用…本次未做任何改动」；核对 compose md5（`4e2b2df1…`）不变、容器 `StartedAt` 不变（`2027-01-02T14:03:49.495066261Z`）、备份数仍为 0、`restorePoint=null` |
| 回退参数校验（API） | 非法 backupId → 400 `invalid-backup`；不存在备份 → 404 `backup-not-found` |
| 管理员面板 UI（Playwright 本机 Chrome 公网访问 `/portal`） | **23/23 PASS**：面板仅管理员可见（匿名/普通用户隐藏且高度 0）；显示当前/最新/上次检测/下次检测/worker；模拟新版本时「备份并升级到 v0.4.0-rc.3」按钮出现且提示目标镜像未在本地；确认弹层文案含备份范围/自动回退，取消关闭；点击「立即检测」真实执行并刷新为已是最新、升级按钮隐藏；刷新后状态保持；移动端 390×844 可见无横向溢出；桌面端 0 console error / 0 pageerror |
| 回退 UI（注入伪 `restorePoint` + 伪已升级状态） | **7/7 PASS**：当前 v0.4.0-rc.3 时「回退到升级前版本 v0.4.0-rc.2」按钮出现；记录区显示升级记录与备份清单（2636.1 MB · 插件 30 个）；确认弹层说明「恢复到升级前备份（v0.4.0-rc.2）…先自动另存为安全备份…失败自动恢复」，取消关闭；0 页面错误。测试后恢复干净状态 |
| 最终线上状态 | 检测：`ok:true, current=0.4.0-rc.2, latest=0.4.0-rc.2, updateAvailable:false, nextCheckAt=2027-01-17T14:13:22Z`；升级状态：`backups=[] history=[] restorePoint=null`；worker `active` 且心跳正常；容器 `healthy`、`Up`；`/portal` 200、`/` 302→`/portal`；无新增门户错误日志 |

## 边界与注意事项

- **目标镜像来源是当前唯一硬门槛**：服务器无法访问 Docker Hub / `registry-1.docker.io` / `auth.docker.io`，镜像加速源 `docker.1panel.live`、`docker.1ms.run`、`docker.xuanyuan.me`、`docker.m.daocloud.io` 均不可用（403/401/TLS 超时）。官网发布新版本后，需先通过 1Panel 面板或离线导入 `1panel/deepseek-harness:<target>` 到本地（`docker images` 可见），再点击「备份并升级」；否则升级按钮会在预检阶段安全失败且不产生任何改动。
- **跨版本兼容适配不自动完成**：跨大版本通常还需要 `compatibility.json` 追加、工作台包重发、客户端补丁重派生（见 [dsh-0.4.0-rc.2-upgrade.md](dsh-0.4.0-rc.2-upgrade.md)）。本流程以健康检查 + 版本 + 门户接口 + 启动日志告警作为门槛，任何不满足都会自动回退到旧镜像与备份数据；若升级后出现日志未覆盖到的功能异常，管理员可用「回退」按钮恢复升级前备份（会先自动备份当前状态）。
- 备份包含 `storages/` 与 `sessions/`，单份约 2.6 GB、耗时约 1 分钟；回退会恢复升级前数据，因此回退前的数据会自动另存为安全备份。备份保留最近 5 份（约 13 GB），319 GB 可用空间充足。
- 未做：未自动拉取镜像并切换（网络受限）；未接入外部通知；alpha 通道不跟进。

## 回滚本次改动

1. 用 `.bak.update-console.20270102/` 还原 `portal/src/server.mjs`、`portal/site/{index.html,portal.js,styles.css}`，重启 `dsh` 容器。
2. `systemctl disable --now dsh-upgrade-worker.service`，删除 `/etc/systemd/system/dsh-upgrade-worker.service` 并 `systemctl daemon-reload`。
3. 将 `/etc/cron.d/dsh-update-check` 还原为每 6 小时版本（或保留每日门控），还原 `data/dsh/bin/dsh-update-check.py` 到首版脚本并删除 `dsh-upgrade-worker.py`。
4. 删除 `data/dsh/tmp/update-jobs/`、`dsh-upgrade-state.json`；按需删除 `/opt/dsh-auto-upgrade/`（备份目录）。

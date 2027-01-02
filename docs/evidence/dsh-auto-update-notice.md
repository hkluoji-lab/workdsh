# dsh.10ge.cn 官网新版本自动发现与门户提示（2027-01-02）

> 后续扩展（同日）：用户要求每 15 天自动检测、页面可见的管理员升级面板、手动按钮升级与升级前备份/回退，见 [dsh-update-console.md](dsh-update-console.md)。本文保留首版检测 + 门户提示的记录。

用户指令：「能否给 dsh.10ge.cn 添加一个自动发现官网有新版本，本网站获得版本，自动升级同步的功能。」

经确认的边界（AskUserQuestion 选择）：

- **自动化级别**：仅自动发现 + 通知（推荐）。定时查询官网版本并写入状态/日志/门户提示，**不自动改线上**；升级仍由人工确认兼容性、备份后执行。
- **版本通道**：`latest`（忽略 alpha；当前线上 `@deepseek-ai/dsh@0.4.0-rc.2`）。
- **通知方式**：门户页提示条 + 状态文件/日志。

## 架构

```
/etc/cron.d/dsh-update-check（root，每 6 小时 17 分）
  └─ /usr/bin/python3 data/dsh/bin/dsh-update-check.py
       ├─ docker exec dsh node -p require('@deepseek-ai/dsh/package.json').version   （当前版本；失败回退镜像 tag）
       ├─ GET https://registry.npmjs.org/@deepseek-ai/dsh（备用 registry.npmmirror.com）
       │    └─ dist-tags.latest + time[latest]
       ├─ semver 比较（release > prerelease；数字段数值比较）
       ├─ 原子写 data/dsh/tmp/dsh-update-status.json（临时文件 + os.replace，0644）
       └─ 追加 data/dsh/tmp/dsh-update-check.log（>1MB 轮转 .1）

门户服务 data/dsh/portal/src/server.mjs
  └─ GET /api/portal/update-status（公开只读，Cache-Control: no-store，仅版本/时间字段）
       └─ 读取容器内 /data/dsh/tmp/dsh-update-status.json

门户前端 site/portal.js + site/styles.css（无内联脚本/样式，兼容门户 CSP）
  └─ fetch('/api/portal/update-status')：仅 ok===true && updateAvailable===true && latest 时
       在 .site-header 下方显示可关闭提示条；按 localStorage `dsh-update-dismissed:<latest>` 记忆关闭
```

## 服务器改动

- **新增检测脚本**：`/opt/1panel/apps/deepseek-harness/deepseek-harness/data/dsh/bin/dsh-update-check.py`（`luoji:luoji`，755）。
  - 状态字段：`schema/ok/channel/source/current/latest/updateAvailable/latestPublishedAt/checkedAt/image/error/note`。
  - 拉取失败：`ok:false, updateAvailable:false`，保留上次 `latest` 并记录 `error`，页面不提示。
  - 检测成功日志：`UPDATE AVAILABLE current=… latest=… channel=latest` 或 `UP-TO-DATE …`。
- **新增 cron**：`/etc/cron.d/dsh-update-check`（`root:root` 644，`SHELL=/bin/sh`，显式 `PATH`）：

  ```
  17 */6 * * * root /usr/bin/python3 /opt/1panel/apps/deepseek-harness/deepseek-harness/data/dsh/bin/dsh-update-check.py >/dev/null 2>&1
  ```

  以 `root` 运行是因为 `data/dsh/tmp` 为 `root:root`（与现有 `dsh-crash-watch` 一致），`/usr/bin/docker` 与 `/usr/bin/python3` 在 cron PATH 内。
- **门户补丁（幂等，标记 `DSH_UPDATE_NOTICE_V1`）**：
  - `portal/src/server.mjs`：新增 `UPDATE_STATUS_FILE`（`resolve(config.siteDir, '../../tmp/dsh-update-status.json')`，可用 `DSH_UPDATE_STATUS_FILE` 覆盖）与 `handleUpdateStatus()`；在 logout 路由后新增 `GET/HEAD /api/portal/update-status`（其他方法 405）。
  - `portal/site/portal.js`：追加 IIFE 提示条逻辑（`.update-banner[role=status]`，文案「新版本 官网已发布 DSH vX（当前 vY），门户与工作台将在人工确认兼容性与备份后同步升级。」+ 关闭按钮）。
  - `portal/site/styles.css`：追加 `.update-banner*` 样式（沿用 `--brand/--ice/--shell/--line/--muted/--text` 变量，含 ≤560px 响应式）。
  - 备份：`data/dsh/portal/.bak.update-check.20270102/{server.mjs,portal.js,styles.css}`。
  - 未改 `index.html` 与 Caddyfile；依赖既有 `CACHE_CODE='no-cache'` + ETag 使浏览器回源校验新 JS/CSS。
- **生效方式**：`docker compose restart`（容器 `dsh` 约 15 秒恢复 `healthy`）。

## 验证（2027-01-02）

| 项目 | 结果 |
| --- | --- |
| `node --check` server.mjs / portal.js（容器内） | 通过 |
| 手动运行检测脚本（root） | 退出 0；日志 `UP-TO-DATE current=0.4.0-rc.2 latest=0.4.0-rc.2 channel=latest` |
| 状态文件 `dsh-update-status.json` | `ok:true, current:0.4.0-rc.2, latest:0.4.0-rc.2, updateAvailable:false, source:npm:@deepseek-ai/dsh#dist-tags.latest, latestPublishedAt:2026-12-29T11:51:58.925Z` |
| `/api/portal/update-status`（容器内 3083 与公网 `https://dsh.10ge.cn`） | HTTP 200，`Cache-Control: no-store`，`updateAvailable:false` |
| cron 真实触发 | 临时加 `* * * * *` 测试行，1 分钟内日志新增一条（21:48:02），随后删除测试行；保留每 6 小时正式 cron；`systemctl is-active cron` = active |
| 模拟有新版本（临时状态 `latest:0.4.0-rc.3, updateAvailable:true`）Playwright（本机 Chrome，公网访问 `/portal`） | **14/14 PASS**：桌面 1440×900 提示条显示、文案含 v0.4.0-rc.3 与当前 v0.4.0-rc.2、位于 header 下方、有 `role=status` 与关闭按钮；点关闭后隐藏并写 `localStorage['dsh-update-dismissed:0.4.0-rc.3']='1'`，刷新后仍隐藏；移动端 390×844 可见且无横向溢出；0 console error / 0 pageerror；桌面/移动截图已核验 |
| 恢复真实状态后 | 重新运行检测脚本 → `updateAvailable:false`；Playwright 实测 `.update-banner` `hidden=true, display:none, height=0`，0 console error |
| 回归 | 公网 `/portal` 200、`/api/portal/update-status` 200、容器 `healthy`、`Up`；`/` 既有门禁未改动 |

## 边界与后续升级

- 服务器无法直连 Docker Hub / `registry-1.docker.io`（超时），仅能可靠查询 npm registry；因此本 scheme **只发现版本，不拉取镜像、不自动切换**。镜像同步与线上切换继续走人工流程（参照 [dsh-0.4.0-rc.2-upgrade.md](dsh-0.4.0-rc.2-upgrade.md)：备份 → 探针验证 → 兼容声明/工作台发布/客户端补丁重派生 → 切换 → 浏览器验收）。
- 发现新版本后的操作：查看日志/状态文件或门户提示条 → 评估官方变更与兼容性 → 备份 `data/dsh` → 按升级证据流程执行。
- 未做/未验证：未接入企业微信/邮件等外部通知（用户未选）；未实现自动镜像拉取与自动切换（用户选择仅通知）；alpha 通道不跟进。
- 回滚本次改动：用 `.bak.update-check.20270102` 还原 `server.mjs/portal.js/styles.css`，删除 `/etc/cron.d/dsh-update-check` 与 `bin/dsh-update-check.py`，删除 `data/dsh/tmp/dsh-update-status.json`、`dsh-update-check.log`，重启 `dsh` 容器。

# DSH 0.2.2-rc.5 → 0.3.0-rc.5 升级记录（仓库基线适配 + 线上升级前清单）

> **对象**：仓库开发基线（`/Users/apple/Documents/AI-luoji/workdsh`）↔ 线上 `dsh.10ge.cn`（192.168.11.205，1Panel 容器 `dsh`）
> **取证/实施时间**：2026-12-26（Asia/Shanghai）
> **状态**：**已完成**——仓库基线切到 `0.3.0-rc.5` 并通过本地门禁与真实探针；线上 `dsh.10ge.cn` 已切换为 `1panel/deepseek-harness:0.3.0-rc.5`（`healthy`、`RestartCount=0`）；第三方插件已升级并线上验收（见第六节）。未 commit（需授权）。
> **关联**：[dsh-0.3.0-rc.5-upgrade-assessment.md](dsh-0.3.0-rc.5-upgrade-assessment.md)（升级评估与隔离探针，含失败清单）。

---

## 一、结论摘要

| 项 | 结果 |
| --- | --- |
| 新基线 | `@deepseek-ai/dsh@0.3.0-rc.5`（npm `latest` = `next` = `0.3.0-rc.5`，2026-12-23） |
| 引擎 | `node: ^24.22.3 || >=26.13.1`（本机改用 Node `24.24.0`，`.node-version` 同步；官方镜像内为 v24.24.0） |
| Cordis 族 | `cordis 4.2.1`、`cordis-plugin-group 1.2.1`、`cordis-plugin-include 1.2.1`、`cordis-plugin-loader 1.2.1`、`cordis-plugin-timer 1.3.1`、`schemastery 3.20.1` |
| overrides | `382` 个 `@deepseek-ai/dsh*` 全部钉 `0.3.0-rc.5`（闭包 379 + 额外保留 `dsh-client-store` / `dsh-experimental-computer-use-cua-driver-native` / `dsh-typert-generator`）；退役的 9 个包已从 overrides 移除 |
| 本地门禁 | `pnpm install`（Node 24.24.0）通过；`pnpm typecheck` / `pnpm build` 通过；`check:versions` PASS（758 条锁）；`check:plan` PASS |
| 自动化测试 | `tests/integration` **111/111**；`test:planning 2/2`、`test:activity 14/14`、`test:library 7/7`、`test:projects 10/10`、`test:assistant 4/4`、`test:access 21/21`、`test:identity 12/12` |
| 线上 | 仍 `1panel/deepseek-harness:0.2.2-rc.5`（未动）；0.3.0-rc.5 官方镜像已导入本地（ID `5c9aed06b9ad`，1.7GB），等适配复核后切换 |

### 退役/改名包处理

- **0.3.0-rc.5 已无发布（已移除）**：`dsh-client-ui-settings-plugin-inventory`、`dsh-client-ui-settings-plugins`、`dsh-cua-bundle`、`dsh-experimental-cua-macos`、`dsh-personalized-recommendations`、`dsh-tool-executor-native`、`dsh-tool-executor-ptc`、`dsh-tool-office`、`dsh-tool-working-directory`。
- **改名**：`dsh-tool-executor-native` → `dsh-tool-registry-native`（插件名 `native-tool-registry`；`ctx.tools.setRoot(registry)`）；根 `devDependencies` 与测试已同步。
- **仍发布（保留）**：`dsh-client-store`、`dsh-experimental-computer-use-cua-driver-native`、`dsh-typert-generator`（`0.3.0-rc.5`）。

---

## 二、仓库改动清单（基线适配）

### 2.1 版本与依赖（机械同步）

- 根 `package.json`：`engines.node` → `^24.22.3 || >=26.13.1`；27 个 `@deepseek-ai/dsh*` devDeps → `0.3.0-rc.5`；新增 `dsh-session-store`、`dsh-session-data-persisted`、`dsh-tool-registry-native`；`pnpm.overrides` 重建为 382 个 dsh 包 + 配套包新版本（`zod 4.6.6` / `prosemirror-*` 保留）。
- 16 个 `packages/**/package.json` + 9 个 `deploy/tools/**/package.json`：`@deepseek-ai/dsh*` 版本串（含 `^`）→ `0.3.0-rc.5`；Cordis 族与 schemastery 同步到新版本。
- `.node-version`：`22.19.0` → `24.24.0`。
- `scripts/check-published-versions.mjs`：`expected` → `0.3.0-rc.5`，`companions` 改为 `4.2.1 / 1.2.1 / 1.2.1 / 1.2.1 / 1.3.1 / 3.20.1`。
- **未改**：`deploy/profile/*`（线上部署态真源，仍对应 `0.2.2-rc.5` 实况；线上切换时另行更新）。
- **未做模块版本 bump**：本轮为基线适配，不形成功能发布；打包/发布前再按 MODULE-VERSIONS 规则统一 bump。

### 2.2 源码适配（3 处真实破坏性接口）

| 文件 | 0.2.2 写法 | 0.3.0 适配 | 依据 |
| --- | --- | --- | --- |
| `packages/plugins/connectors/src/manager.ts` | `ctx.tools.schemas()`（工具名枚举） | `ctx.tools.getAll()`（返回 `ToolDefinition[]`，含 `name`） | 官方 `v0.2.3-alpha.2/tool-registry-roots`：`schemas()`/`definitions()` 移除 |
| `packages/plugins/skills/src/client/management.ts` | `ctx.remote.session.openWorkspacePath({path, action:'reveal'})` | `ctx.remote.desktopFiles.open({path, action:'reveal'})` | 官方 `v0.2.3-alpha.3/desktop-files-remote`：桌面文件操作迁至 `desktopFiles` 命名空间，参数/结果不变 |
| `packages/plugins/office/src/content/tools.ts` | 注册前 `ctx.tools.get(name)` 判重 | `ctx.tools.get()` 读到 `TOOL_REGISTRY_UNAVAILABLE`（组合未挂根注册表）时跳过预检，否则照旧抛错；重复注册由官方 `ctx.tools.register()` 拒绝 | `v0.2.3-alpha.2/tool-registry-roots`：`get()/getAll()` 只读已选根注册表 |

### 2.3 组合（bundle）适配

- `packages/bundle/cordis.patch.yml`：移除 `computer-use`（`@deepseek-ai/dsh-computer-use`）与 `computer-use-cua-driver-native` 两行；保留 `workdsh-installation-probe` 与 `auto-review`。
  - 依据：0.3.0 官方 `dsh-web-app` 已自带 `cua.patch.yml`（`ui-cua` / `cua-runtime` 组 / `dsh-computer-use` / `cua-macos` / `cua-windows` / `frame-forwarding` / `app-cast` / `cua-animations`）；`v0.3.0-rc.1/cua-bundle-retired` 说明自动电脑操作迁入内置插件配置，Web profile 已包含该配置。再用旧行会重复提供 CUA 服务。
  - 已用 `DSH_HOME=<tmp> dsh --profile web --dump-config` 实测 0.3.0 shipped web 组合含上述 CUA 行、不含 `auto-review` 行。
- `packages/bundle/package.json`：`dependencies` 仅保留 `@deepseek-ai/dsh-experimental-auto-review` + `yaml`；`dsh-experimental-computer-use-cua-driver-native` 降为 `devDependencies`（供 `scripts/probe-computer-use-native.mjs` 解析 SDK 路径）。
- `scripts/probe-install.mjs`：断言改为只校验 `workdsh-installation-probe` 与 `auto-review`，不再断言 `dsh-computer-use` / `cua-driver-native`（CUA 行归官方 web-app 所有）。

### 2.4 测试辅助适配

- `tests/helpers/skill-runtime.mjs`：`Sessions` 改从 `@deepseek-ai/dsh-session-store` 导入（`dsh-session` 在 0.3.0 不再是插件）；新增 `SessionData`（`@deepseek-ai/dsh-session-data-persisted` 的 `PersistedSessionDataService`）导出。
- `tests/integration/skill-session.test.mjs`、`tests/integration/expert-manager.test.mjs`、`tests/helpers/skill-persistence-worker.mjs`：插件组合加入 `SessionData`。
- `tests/integration/skill-plugin-lifecycle.test.mjs`、`tests/integration/office-content.test.mjs`：组合在 `Tools` 后挂载 `@deepseek-ai/dsh-tool-registry-native`（0.3.0 要求先选根注册表，`ctx.tools.get()` 才可用）。
- `tests/integration/preset-authoring.test.mjs`：Loader 行 `dsh-session` → `dsh-session-store`，并补 `dsh-session-data-persisted`。
- `tests/integration/skill-creator-host.test.mjs`、`tests/integration/tool-access-bridge.test.mjs`、`tests/helpers/skill-runtime.mjs`：`dsh-tool-executor-native` → `dsh-tool-registry-native`。

### 2.5 其它

- `packages/plugins/experts/cordis.patch.yml` 注释里的版本串更新为 `0.3.0-rc.5`。
- 新增官方文档镜像 `docs/dsh-v0.3.0-rc.5/`（802 文件，来自 npm 锁定的 `@deepseek-ai/dsh@0.3.0-rc.5` 包内 `docs/`；无 `.i18n.yaml` 附带文件）。
- `docs/STATUS.md` 增加本轮记录。

---

## 三、本地门禁实测（Node v24.24.0，pnpm 10.34.5）

| 命令 | 结果 |
| --- | --- |
| `corepack pnpm install --no-frozen-lockfile` | 通过（解析 1290 包；提示忽略 `@deepseek-ai/dsh-subprocess-local@0.3.0-rc.5` 构建脚本，属官方包行为） |
| `corepack pnpm typecheck` | 通过（21 个 workspace 成员） |
| `corepack pnpm build` | 通过 |
| `corepack pnpm check:versions` | `PASS: 758 DSH lock entries pinned to 0.3.0-rc.5; Cordis 4.2.1 family only` |
| `corepack pnpm check:plan` | `PASS: 34 modules; 50 documents; ...` |
| `node --test tests/integration/*.test.mjs` | tests 111 / pass 111 / fail 0 |
| `pnpm test:planning` / `test:activity` / `test:library` / `test:projects` / `test:assistant` / `test:access` / `test:identity` | 2/2、14/14、7/7、10/10、4/4、21/21、12/12 全通过 |

**未执行**：`probe:install` / `probe:browser` / `probe:skills` / `probe:experts` 等真实安装与浏览器探针（需要重建 preview/profile 与打包制品，本轮未跑）；线上 `dsh.10ge.cn` 切换；模块版本 bump 与 CHANGELOG；`git commit` / `git push`。

---

## 四、线上升级前清单（含 entrypoint / Caddyfile 重新派生）

> 前置事实见 [评估记录第九节](dsh-0.3.0-rc.5-upgrade-assessment.md#九补充2026-12-26-晚官方-030-rc5-镜像与-entrypoint-兼容复核)。

### 4.1 镜像与入口

1. 镜像：`1panel/deepseek-harness:0.3.0-rc.5`（Docker Hub 已发布；本机 OCI 下载 + 服务器 `docker load` 已导入成功，ID `5c9aed06b9ad`，`docker tag` 后按 tag 可用）。内测：Node **v24.24.0**、CLI/Dsh **0.3.0-rc.5**、Cordis **4.2.1**。
2. **重新派生 entrypoint（必须）**：以 0.3.0 官方 `/usr/local/bin/docker-entrypoint.sh`（sha256 `a7a72ddc543e…`）为基础，合并现有派生副本（`43f507d4085b…`，基于 0.2.2）的全部定制：
   - 保留 `portal_password="$auth_password"`（官方 do 会 unset）；
   - `start_dsh()` 重试循环（`DSH_STARTUP_ATTEMPTS` 默认 10、就绪等待 240s、GC 旗标 `--no-concurrent-marking --no-concurrent-sweeping` 需在 Node 24.24 复核仍被接受）；
   - 门户服务看护（127.0.0.1:3083，`/data/dsh/portal/src/server.mjs`）、`/plugins/events` 空闲心跳中继（127.0.0.1:3081，`/data/dsh/tmp/sse-keepalive.mjs`）；
   - `wait_for_port portal 3083 90` / `wait_for_port sse-keepalive 3081 30`；`wait -n` 加入 portal_pid / sse_pid；
   - **并入 0.3.0 新增**：`proxy_token="$(node -p 'require("node:crypto").randomBytes(32).toString("hex")')"`；向 dsh 与 caddy 同时注入 `ONEPANEL_DSH_PROXY_TOKEN="$proxy_token"`。
3. **重新派生 Caddyfile（必须）**：以 0.3.0 官方 Caddyfile 为基础，重放现有定制（删除 `basic_auth`、`(portal_gate)`/`(portal_gate_root)`、`@portal_public`/`@portal_root`/其它 `reverse_proxy 127.0.0.1:3080` 与 3081/3083/192.168.11.3:8867 路由），并在**每一个** `reverse_proxy 127.0.0.1:3080` 块中加入 `header_up X-1Panel-Dsh-Token {env.ONEPANEL_DSH_PROXY_TOKEN}`（0.3.0 官方新增；现有派生副本 3 处 3080 代理均无此头）。
4. **鉴权语义（阻断点，务必核对）**：
   - 0.2.2：`dsh-client-connection` 的 `isAuthenticated()` 在 `ONEPANEL_DSH_AUTH_PROXY === "1"` 时直接 `true`；
   - 0.3.0：仅在 `ONEPANEL_DSH_AUTH_PROXY=1` **且** `ONEPANEL_DSH_PROXY_TOKEN` 存在（且 `webServer.host === "127.0.0.1"`）才注册 owner peer，并要求 `x-1panel-dsh-token === token`（或 `GET /` 且 `Host: 127.0.0.1:<port>`）。**缺 token/头 → 所有经 Caddy/门户转发的请求 401**。
5. 校验：容器 `run` 后 `dsh --version` = `0.3.0-rc.5`；确认 `ONEPANEL_DSH_AUTH_PROXY` 与 `ONEPANEL_DSH_PROXY_TOKEN` 同时出现在 dsh 进程环境；Caddyfile `caddy validate`；curl `127.0.0.1:3080` + 公网 `https://dsh.10ge.cn/`（302→/portal→200）。

### 4.2 线上 profile / 插件

6. profile 依赖与 overrides：线上 `profiles/web/package.json` 与 `pnpm-workspace.yaml` 里官方 `@deepseek-ai/*` 仍大量 `0.2.2-rc.3`/`rc.5`；升级时需按官方闭包（379 个 dsh 包）重解析为 `0.3.0-rc.5` 并移除 9 个退役包。**不得盲跑 profile `pnpm install`**（会遮蔽镜像鉴权补丁，见 rc.5 升级记录第 1.5 条）。
7. `compatibility.json`：20 键追加 `"0.3.0-rc.5"`（隔离探针已验证：加了之后 workdsh 全套可加载；不加则 20 个 bundle 被跳过）。
8. 组合清理：
   - 移除 `@deepseek-ai/dsh-personalized-recommendations`（0.3.0 无此包）；
   - `@deepseek-ai/dsh-experimental-auto-review`、`@deepseek-ai/dsh-experimental-computer-use-cua-driver-native`、`@deepseek-ai/dsh-experimental-browser-use-playwright-mcp` 等官方实验 bundle 需按 0.3.0 现状逐个核对（CUA 归入 web-app `cua.patch.yml`，无需旧 driver-native 行）；
   - 检查 `session-controller` 行残留的 `nativeOpen` 配置（0.3.0 会让配置加载失败，需迁到 `workspace-files` 行，见 `v0.2.3-alpha.3/desktop-files-remote`）。
9. workdsh 插件：本轮已把源码基线适配到 0.3.0-rc.5；切换前需 **重新 build + pack 全部 21 个成员**，安装到探针/线上 profile（`workdsh-package-assets` 的 file: tgz），并保留/重打本地补丁（如「行业应用」能力标签的 `client.browser.js` 补丁）。
10. 第三方插件（前一轮探针失败清单，仍待处理）：
    - `dsh-image-gen@0.11.4`（客户端 import 失败，peer React `<19`）→ 升到 `0.14.x` 或替换；
    - `dsh-mcp-manager-plus@0.4.5`（peer 明确 `<0.3.0-0`）→ 等新版/替换；
    - `dsh-expert@0.5.28`、`@cocofhu/skillhub@0.2.16`（peer `react ^18.2.0`）→ 验证 React 19 下客户端行为或换版；`dsh-deja` / `dsh-prompt` 逐项验证。
11. 回归：隔离环境全页面（专家/技能/连接器/资料库/Office 在线编辑/项目/自动化/工作台/使用中心/身份门户）+ 真实会话与数据迁移验证 + 截图对照，再切生产。

### 4.3 回滚锚点（切换时记录）

- 备份：容器镜像 tag、`/data/dsh/profiles/web` 的 `{package.json, pnpm-workspace.yaml, pnpm-lock.yaml, compatibility.json, cordis.patch.yml}` 与 `cordis.yml`、宿主机派生 entrypoint/Caddyfile。
- 回滚：compose `image` 改回 `1panel/deepseek-harness:0.2.2-rc.5` + `docker compose up -d --force-recreate` + 还原 profile 备份；探针容器 `dsh-probe-030`（已 stop，数据 `/opt/dsh-probe-030`）保留现场。

---

## 五、未执行 / 待办（2026-12-26 晚已执行，见第六节）

- ~~用 `0.3.0-rc.5` 真镜像重跑完整隔离探针~~ → 已完成（`dsh-probe-031`）；
- ~~重新打包全部 21 个 workdsh 成员并在 0.3.0 profile 中真实安装、浏览器回归~~ → 已完成（`probe:install`/`probe:browser`/`probe:skills` PASS；`.artifacts/0.3.0-rc.5-release/` 21 包；线上不替换其较新谱系插件）；
- ~~线上 `dsh.10ge.cn` 切换（镜像/entrypoint/Caddyfile/profile/插件/补丁）~~ → 已完成；
- ~~第三方插件升级/替换~~ → 已完成（详见 6.4；工作台兼容见 6.6）；
- ~~模块版本 bump、CHANGELOG、发布清单~~ → 采用先例「基线适配不 bump，折入未发布增量 + CHANGELOG 条目 + 本地制品清单」；
- 仍未执行：`git commit`/`git push`（需授权；`docs/**` 需 `git add -f`）。

---

## 六、执行结果（2026-12-26 晚，线上切换与验收）

### 6.1 重派生部署文件（并入 0.3.0 proxy token）

线上仍以 `data/dsh/tmp/{docker-entrypoint.sh,Caddyfile,sse-keepalive.mjs}` 为派生真源（compose bind mount）：

| 文件 | 核心改动 |
| --- | --- |
| `docker-entrypoint.sh` | 以线上派生版为底：`password_hash=...` 后新增 `proxy_token="$(node -p 'require("node:crypto").randomBytes(32).toString("hex")')"`；`start_dsh()` 的 `ONEPANEL_DSH_AUTH_PROXY=1` 后注入 `ONEPANEL_DSH_PROXY_TOKEN="$proxy_token"`；sse-keepalive 循环 env 注入同一 token；caddy env 注入同一 token。保留 `portal_password`、`start_dsh` 重试循环、GC 旗标、portal 3083 / sse 3081 看护、`wait -n` 集合。`bash -n` 通过；Node 24.24 接受 `--no-concurrent-marking --no-concurrent-sweeping`。 |
| `Caddyfile` | 以线上派生版为底，3 处 `reverse_proxy 127.0.0.1:3080`（`@portal_root`、`@settings_api`、兜底 `route`）首行插入 `header_up X-1Panel-Dsh-Token {env.ONEPANEL_DSH_PROXY_TOKEN}`；门户/SSE/知识库/网盘/scheme 探针/https 301 路由原样保留。 |
| `sse-keepalive.mjs` | 上游请求在 `delete headers['accept-encoding']` 后附加 `x-1panel-dsh-token`（有 token 时）。 |

0.3.0 已移除匿名 `GET /plugins/events`（改走鉴权 Remote `pluginEvents/follow`），该路由已登录返回 404 属预期；Caddy 路由与中继保留为无害回退。

### 6.2 真镜像隔离演习（`dsh-probe-031`，3092→8443）

- 镜像 `1panel/deepseek-harness:0.3.0-rc.5`，数据 `/opt/dsh-probe-030/dsh`（线上副本，profile 已含 0.3.0 豁免），派生的 entrypoint/Caddyfile/sse 挂载，env 与线上一致。
- 结果：`healthy`；启动仅 2 条已知警告（`auto-review` 禁用、`computer-use-cua-driver-native` import 失败）；门户 200、登录 303 + Cookie、首页 200、`/api/settings/describe` 到网关（token 鉴权链生效）、静态资源 200；真实 Chromium：首页/技能页正常（可安装 93 / 已安装 37 / 19 分类含 OPC），无页面错误。
- 探针期间尝试用官方 `dsh plugin --profile web add` 升级第三方：pnpm 阶段成功但 CLI 因 profile 内官方包仍为 `0.2.2-rc.3` 而拒绝并回滚（并恢复 node_modules）；直接 `pnpm add` 会把 `node_modules/@deepseek-ai/*` 的**符号链接**（指向镜像全局 `dsh/node_modules`）替换为 0.2.2 实体目录，导致 0.3.0 启动失败 → **结论：不改线上实体的官方包链接，仅手工替换第三方包目录**（见 6.4）。探针容器与 `dsh-probe-030` 已删除，`/opt/dsh-probe-030` 数据副本暂留。

### 6.3 线上切换步骤与复验

1. 备份：`/opt/dsh-upgrade-030/backup-20261226-132604/`（`app/{docker-compose.yml,.env}`、`tmp/{docker-entrypoint.sh,Caddyfile,sse-keepalive.mjs}`、`profile/{package.json,compatibility.json,cordis.patch.yml,cordis.yml}`、`dsh-container-inspect.json`、`image-022.txt`，已 `chmod -R a-w`）。
2. 落位派生文件（`data/dsh/tmp/`，root:root 755/644）。
3. profile：
   - `compatibility.json`：线上 20 键各追加 `"0.3.0-rc.5"`，并新增 4 键（`dsh-mcp-manager-plus@0.4.5`、`workdsh-plugin-activity@0.1.0-alpha.7`、`workdsh-plugin-drive@0.1.0-alpha.9`、`workdsh-plugin-assistant@0.1.0-alpha.1`）= 24 键，全部含 `0.3.0-rc.5`。
   - `package.json`：移除 `dsh.profile.bundles` 中 `@deepseek-ai/dsh-personalized-recommendations`（43 → 42 项；该包在 0.3.0 已无）。
   - `cordis.patch.yml` 未改（与探针副本逐字节一致；无退役行残留）。
4. `docker-compose.yml`：`image: 1panel/deepseek-harness:0.2.2-rc.5` → `0.3.0-rc.5`。
5. `docker compose up -d --force-recreate` → 约 15s 内 `healthy`；`docker exec dsh node -p ...version` = `0.3.0-rc.5`，Node `v24.24.0`，`RestartCount=0`。
6. 复验：公网 302→`/portal`→登录 303→Cookie→`/` 200；`/portal` 200；首页 JS 资源 200（459,556 B）；`/plugins/events` 未登录 302、已登录 404；启动仅 2 条已知警告（见 6.6）。

### 6.4 第三方插件升级（线上 + 探针验证后落位）

| 插件 | 旧 → 新 | 说明 |
| --- | --- | --- |
| `dsh-image-gen` | `0.11.4` → **`0.14.3`** | 修复 React 19 下 `ReactCurrentBatchConfig` 客户端崩溃（Plugins 页红色同步失败消失）；新增侧栏「视觉创作 / Visual Studio」入口；依赖仍为 `undici 8.13.1`（线上已有）。 |
| `dsh-mcp-manager-plus` | `0.4.5` → **`0.5.3`** | peer `@deepseek-ai/dsh >=0.2.0-0 <0.4.0-0`，原生支持 0.3.0；依赖仍为 `js-yaml ^4.1.0`。 |
| `dsh-expert` | `0.5.28` 保持 | 最新 `0.5.34` 仍声明 `react ^18.2.0`；实测 0.5.28 在 0.3.0/React 19 下正常加载与渲染。 |
| `@cocofhu/skillhub` | `0.2.16` 保持 | 最新 `0.2.17` 仍 `react ^18.2.0`；实测 self-check ok、技能页正常。 |
| `dsh-deja` / `dsh-prompt` | 保持 | 实测正常加载（无错误）。 |

- 落位方式：备份旧目录与 profile `package.json`/`pnpm-lock.yaml` 到 `/opt/dsh-upgrade-030/plugins-backup-20261226/` → 用 `npm pack` 取新包解包替换 `profiles/web/node_modules/{dsh-image-gen,dsh-mcp-manager-plus}`（保持 `luoji:luoji`）→ `package.json` specifiers 改 `^0.14.3` / `0.5.3` → `pnpm-lock.yaml` 从探针 `pnpm install --lockfile-only` 重算后落位 → `docker compose restart` → `healthy`。
- **禁止**对线上 profile 运行 `pnpm install`/`dsh plugin add`（会破坏官方包符号链接，6.2 已实证）。

### 6.5 验收证据

- **线上真实 Chromium（`https://dsh.10ge.cn`）**：门户 302→`/portal`；登录成功；首页侧栏 12 项完整（Plugins/助理/Automation tasks/视觉创作/项目/Code review/专家·技能·连接器/工作台/资料库/网盘/More/Workspaces）；专家页 3 个专家（工作复盘顾问、文档评审顾问、需求分析顾问）及标签；技能页 37 已安装 / 93 可安装 / 19 分类含 `OPC·一人公司`；Plugins 页无同步错误、无 console error；历史会话 `提取清晰红章JPG` 打开后正文、工具卡、附件卡正常渲染（旧会话标记 `Session unavailable`，可查看）。
- **仓库真实探针（Node v24.24.0 / pnpm 10.34.5）**：
  - `probe:install` PASS：`packed bundle installed; Host activated; anonymous 401 and authenticated Web 200` / `removed bundle absent...` / `reinstallation activates plugin after restart; live CLI removal remains unverified`。
  - `probe:browser` PASS：官方侧栏所有权、Workspace/Session 原生菜单、品牌与面板、技能库真实 Remote 清单与重连、路由归一化、导入/卸载/恢复、两次冷启动持久化、移除技能层后工作台保留、移除组合包后客户端图不含 workdsh-bundle 等全部通过。
  - `probe:skills` PASS：9 项（外部安装、目录状态、浏览器市场安装、详情/编辑/冲突、启用停用、卸载恢复、冷移除保留原生文件、重启持久化、损坏目录降级）。
  - 适配：`scripts/probe-browser.mjs` 的 `dismissSetup()` 改为轮询关闭官方引导弹窗（0.2.x `Continue`/`Configure later` + 0.3.0 `Get started` 的 `Close`/`关闭`），并在技能页整页导航后调用。
- **本地制品**：`.artifacts/0.3.0-rc.5-release/` = 21 个 `.tgz` + `SHA256SUMS`（`shasum -a 256 -c` 21/21 OK）+ `release-manifest.json`（`harness: 0.3.0-rc.5`、`worktreeDirty: true`、`sourceCommit: 8261af0661a98289459f91c26a929e4c60a62529`）。（`.artifacts/` 不入库；本批仅作本地交付资产。）
- **CHANGELOG / 版本**：connectors、skills、office、bundle 追加 2026-12-26 适配条目；`docs/MODULE-VERSIONS.md` 新增说明；按 0.1.7-alpha.1 先例**不 bump 模块版本**（无新对外契约，折入现有未发布增量）。

### 6.6 已知限制与未处理项

1. `auto-review`：profile 内 `@deepseek-ai/dsh-experimental-auto-review@0.2.2-rc.3` 被 0.3.0 兼容检查禁用（日志 2 行提示）；非阻断。
2. `computer-use-cua-driver-native`：live `workdsh-bundle@0.1.0-alpha.53` 注入的旧行 import 失败（`dsh-computer-use` 的 `./brand` 导出在 0.3.0 不存在），启动 `warning: 1 entry did not activate`；0.3.0 CUA 已由官方 `web-app/cua.patch.yml` 提供（默认关闭）。
3. **「工作台」两个业务工作台版本不兼容**：`质量分析`、`门店库存核查` 声明 `hostCompatibility: { sdk: ^3.0.0-alpha.49, harness: ^0.2.2-rc.1 }`，工作台插件 `workdsh-plugin-workbenches@3.0.0-alpha.49` 的宿主兼容闸门判定 `0.3.0-rc.5` 不在范围内，页面显示「版本不兼容」。本轮未改声明、未伪造兼容；需按 0.3.0 重新验证并发布兼容版本（或回退 0.2.2-rc.5 才能恢复）。
4. `/kb`、`/pan` 反代上游 `192.168.11.3:8867`（ai-suite）不可达（`no route to host` / timeout，升级前既有外部服务问题）；Caddy 返回 502，与本次升级无关。
5. 未执行：`git commit`/`git push`（待授权；`docs/**` 须 `git add -f`）；`probe:experts`/`probe:presets` 等未跑；`auto-review` 与旧 CUA 行的 profile 级升级未做。

### 6.7 回滚锚点

- 服务器备份：`/opt/dsh-upgrade-030/backup-20261226-132604/`、`/opt/dsh-upgrade-030/plugins-backup-20261226/`（路径记于 `/opt/dsh-upgrade-030/current-backup-path`）。
- 回滚步骤：还原 `data/dsh/tmp/{docker-entrypoint.sh,Caddyfile,sse-keepalive.mjs}`、`data/dsh/profiles/web/{package.json,compatibility.json,pnpm-lock.yaml}` 与 `node_modules/{dsh-image-gen,dsh-mcp-manager-plus}`（来自 plugins-backup）→ compose `image` 改回 `1panel/deepseek-harness:0.2.2-rc.5` → `docker compose up -d --force-recreate` → 复验 `healthy` 与公网 302。
- 镜像仍在本地（`0.2.2-rc.5` tag 未删）；`/opt/dsh-probe-030` 数据副本（约 5.3G）暂留可删。

---

## 七、升级后全面复查与补充修复（2026-12-26 补）

用户指令「针对以上升级是否还有未完成的请全面分析总结，针对有问题的进行升级」。复查发现并修复线上 2 处 0.3.0 接口真实回归，并关闭 3 项遗留；工作台兼容性经探针实测判定不兼容，未伪造。

### 7.1 修复线上真实回归（线上已验证）

| 位置（live profile `node_modules`） | 问题 | 修复 |
| --- | --- | --- |
| `workdsh-plugin-connectors/dist/manager.js`（2 处） | 调用 0.3.0 已移除的 `ctx.tools.schemas()`；新建会话时 `applyRestriction()` 抛 `TypeError: this.ctx.tools.schemas is not a function` → `session create failed`；连接器健康检查同样受影响 | `this.ctx.tools.schemas()` → `this.ctx.tools.getAll()`（与仓库 `packages/plugins/connectors/src/manager.ts` 同一改法） |
| `workdsh-plugin-skills/dist/client/management.js` 与 `client.browser.js` | 调用 0.3.0 已移除的 `ctx.remote.session.openWorkspacePath()` | `.remote.session.openWorkspacePath(` → `.remote.desktopFiles.open(`（同仓库改法） |
| `workdsh-bundle/package.json` | `dependencies` 声明 `@deepseek-ai/dsh-experimental-auto-review@0.2.2-rc.1` 并带嵌套 0.2.2-rc.3 副本 → `auto-review` 行被 0.3.0 禁用 | 按官方 `v0.2.3-alpha.2/bundle-row-package-selection` 指南从 `dependencies` 移除该项，行解析到 profile 顶层 0.3.0-rc.5 |
| `profiles/web/cordis.patch.yml` | 旧 `workdsh-bundle@0.1.0-alpha.53` 注入的 `computer-use` / `computer-use-cua-driver-native`（0.2.2）在 0.3.0 重复/导入失败（`./brand` 不存在），产生 `1 entry did not activate` | 追加两行 `disabled: true`（0.3.0 官方 `ui-cua/cua-runtime` 已接管，Linux 容器旧原生驱动本不可用） |
| `node_modules/@deepseek-ai/{dsh-browser-use,dsh-experimental-browser-use-runtime,dsh-experimental-browser-use-playwright-mcp}` | 实体目录为 0.2.2-rc.3（0.3.0 已无这些包） | 替换为 npm `0.3.0-rc.5` 包（保留 `@playwright/mcp 0.0.80` 与 Chromium 路径配置） |

- 同步修正服务器构建源码：`workdsh-src/packages/plugins/connectors/src/manager.ts`、`workdsh-src/packages/plugins/skills/src/client/management.ts`。
- 备份：`/opt/dsh-upgrade-030/hotfix-20261226/`（含 `connectors-manager.js`、`skills-dist_client_management.js`、`skills-dist_client_browser.js`、`workdsh-bundle-package.json`、`cordis.patch.yml`、3 个 browser-use 旧目录、`src-connectors-manager.ts`、`src-skills-management.ts`）。
- 线上复验：`docker compose restart` 后 `healthy`、`RestartCount=0`、启动扫描 `did not activate|failed to import|disabling profile|startup failed` 全部为 0；真实 Chromium：新建会话恢复成功（不再有 `tools.schemas` 警告）、连接器页「1 已连接 / 2 个工具」、技能页正常（技能市场+OPC，37 已装/93 可装）、首页/Plugins/工作台/资料库/网盘/项目/助理/自动化页无 error/warning。

### 7.2 工作台兼容性修复（已部署并线上验收）

- **根因（两层）**：
  1. 工作台插件宿主兼容闸门：`semver.satisfies("1.0.0", hostCompatibility.sdk) && semver.satisfies("0.3.0-rc.5", hostCompatibility.harness)`；`quality-analysis` 声明 `harness: "0.2.2-rc.1"`（源码 `0.2.1-rc.5`），`inventory-check` 声明 `sdk: "^3.0.0-alpha.49"` 与 `harness: "^0.2.2-rc.1"` → 均不满足。
  2. **架构缺口**：`workdsh-plugin-workbenches` 的「打开 ↗」通过 `slots.register({name:"main", key:"workdsh-workbench:<id>"})` 注册一个 layoutEffect，真正的工作台页面由 `ctx.slots.inject("workdsh.workbench.frame", ...)` 注册的 `Frame` 组件渲染；该槽位由 WorkDSH 对官方 `@deepseek-ai/dsh-client-ui-conversation` 的 **native-workbench-frame-patch** 注入（preview/Desktop 历史上通过 `scripts/native-workbench-frame-patch.mjs` 仅支持 0.2.1-rc.5 精确字节）。0.3.0 升级后，profile 的官方包符号链接指向镜像内未打补丁的新客户端文件，缺少 `workdsh.workbench.frame` 槽位声明 → 点击打开触发 `frame.activate()` 后 `selectPanel(null)` 回落会话页。
- **修复**：
  - 从服务器 `workdsh-src`（线上插件谱系构建源）重建并打包：`workdsh-plugin-quality-analysis@3.0.0-alpha.58`（`hostCompatibility: {sdk:"^1.0.0", harness:">=0.2.2-rc.1 <0.4.0-0"}`，官方 peer 升级 `0.3.0-rc.5`、cordis `^4.2.1`）、`workdsh-workbench-inventory-check@0.1.1`（`{sdk:"^1.0.0", harness:">=0.2.2-rc.1 <0.4.0-0"}`）。
  - 将官方 `@deepseek-ai/dsh-client-ui-conversation/lib/client.js`（0.3.0-rc.5，原 sha256 `6bc8a50d…3d53`）按新锚点适配补丁：
    - `function ConversationPanel({renderSlot}){return renderSlot(\`main.conversation\`,{})}` → `const conversation=renderSlot(\`main.conversation\`,{});return renderSlot(\`workdsh.workbench.frame\`,{conversation},{fallback:conversation})`
    - `main` keyed 槽注册 `children:{"main.conversation":{kind:\`single\`,scope:\`session-maybe\`,inject:shellInjected}}` → 增加 `"workdsh.workbench.frame":{kind:\`single\`,scope:\`root\`}`
    产出补丁文件 `data/dsh/tmp/dsh-client-ui-conversation.client.js`（sha256 `1d5280ce…7a49`），在 compose 增加只读 bind mount 覆盖镜像内该文件。
  - 线上 profile：新增两份归档到 `workdsh-package-assets/<sha>.tgz` 与 `.workdsh-workbench-archives/<sha>.tgz`，替换 `node_modules/{workdsh-plugin-quality-analysis,workdsh-workbench-inventory-check}`，更新 `package.json` 两处 `file:` 指针（`4f6b22ef…`、`96f1a63a…`），在 `storages/workdsh_install_archives_*.json` 增加 3.0.0-alpha.58 / 0.1.1 的安装收据；`workdsh-src` 同步到这套源码并重建 dist。
  - `docker compose up -d --force-recreate` 后 `healthy`、启动 0 告警。
- **线上验收（真实 Chromium）**：工作台列表两项均显示「可用」；点击「打开 ↗」后：
  - 质量分析页面正常渲染（返回工作台/质量分析/设为常用/从一份检验表开始/我的分析/新建分析）；
  - 门店库存核查页面正常渲染（返回工作台/门店库存核查/总览·差异清单·设置/页面骨架）；
  - 无 console error / pageerror；首页、新会话、连接器、技能页回归正常。
- **备份/回滚锚点**：`/opt/dsh-upgrade-030/workbench-deploy-20261226/`（compose、profile `package.json`、归档状态 json、旧工作台两包 `node_modules`）；回滚需同时还原 compose 挂载与 `node_modules`/指针/收据。

### 7.3 仓库探针补齐（2026-12-26 追加）

- `scripts/probe-presets.mjs` 适配 0.3.0：创造模式官方技能由旧 4 个（`cordis-plugin-development`、`editing-cordis-compositions` 等）改为 `dsh-doc`（官方 `v0.2.2-rc.1/dsh-doc-skill`）；`minimal` 预设现仍提供 2 个宿主内置产品技能 `computer-use`、`office`，相应调整断言（非预设隔离不再断言空数组）。运行 `corepack pnpm probe:presets` **PASS**（预设切换、非空会话锁定、双会话目录隔离、冷重启重建、改补丁后历史会话解析新组合、删除预设回退均有输出）。
- `corepack pnpm probe:experts` **PASS**（13 项：六个独立 Profile 层安装、专家 Host+身份/授权/审计、真实原生 Session 绑定、召唤草稿交接、创建专家入口、桌面/平板/手机编辑器、Skill 引用选择与保存、已保存用法预览、草稿深链只读确认发布、草稿/已发布隔离、浏览器专家面板、两次冷重启持久化）。

### 7.4 其它复查结论

- `/api/tTeam/getCatalog`（第三方 `dsh-expert@0.5.28` Typert Remote）：curl 直连网关可正常响应 `gateway/bad-request`（正常协议校验）；完整重载技能页时客户端偶见 `Failed to fetch` / cordis inventory 瞬态 abort（无 HTTP 4xx/5xx 记录，重试/再加载恢复），不影响页面功能，暂不升级（`dsh-expert@0.5.34` 无 DSH 0.3.0 适配声明）。
- `/kb` `/pan`：上游 `192.168.11.3:8867` 仍不可达（服务器 ping 100% 丢包、无路由响应，升级前既有外部主机/服务问题，需外部主机恢复）。
- 探针容器 `dsh-probe-031` 与 SSH 隧道已停止；`/opt/dsh-probe-030` 数据副本暂留（含实验与补丁副本）可删。
- 已执行：`git commit` `c24e4f6653`（+ 提交 `39078d5eef`）并推送 `fork` / `mygitee` 的 `main`（`8261af0661..c24e4f6653`）。

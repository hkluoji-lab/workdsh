# DSH 0.2.2-rc.5 → 0.3.0-rc.5 升级评估与隔离探针结果

> **对象**：线上 `dsh.10ge.cn`（192.168.11.205，1Panel 容器 `dsh`）↔ npm 官方 `@deepseek-ai/dsh`
> **取证时间**：2026-12-26（Asia/Shanghai）
> **方式**：npm registry 实查 + 线上只读 SSH 探针 + 线上数据复制到隔离目录 + 临时容器（`dsh-probe-030`）内换 0.3.0-rc.5 CLI 实测 + 浏览器端冒烟
> **状态**：仅评估与隔离探针，**线上任何文件/容器未改动**；未 commit（需授权）。

---

## 一、结论摘要

| 判定项 | 实测结果 |
| --- | --- |
| 线上版本 | **`0.2.2-rc.5`**（容器 `1panel/deepseek-harness:0.2.2-rc.5`；`dsh-app-boot` = rc.5；Node `v24.22.3`；profile Cordis `4.1.0`） |
| npm `latest` / `next` | **`0.3.0-rc.5`**（2026-12-23T08:53:49Z） |
| npm `alpha` | `0.4.0-alpha.2`（2026-12-26T07:37:06Z，不建议） |
| 0.3.0-rc.5 engines | `node: ^24.22.3 \|\| >=26.13.1` → 线上 Node `v24.22.3` **刚好等于下限** |
| Cordis | 0.2.2-rc.5 = `~4.1.0`；0.3.0-rc.5 = `~4.2.1`（探针容器内实测 `4.2.1`） |
| 官方升级条目 | `0.2.2-rc.5 → 0.3.0-rc.5` 共 **83 条**（跨 7 档：`v0.2.3-alpha.1`~`v0.3.0-rc.2`） |
| 线上 profile bundles | **43 个**（21 个 workdsh 命名 bundle + 6 个第三方 + 其余官方/实验 bundle） |
| 线上 `compatibility.json` | **20 键**，值仅 `["0.2.2-rc.3","0.2.2-rc.5"]` |
| 探针·基线（不改豁免） | **20 个 bundle 被官方门禁跳过**（19 个 workdsh + `dsh-mcp-manager-plus`），其余 23 个加载；1 项 pending（`workdsh-workbench-inventory-check` 等服务） |
| 探针·加 0.3.0-rc.5 豁免后 | **0 个跳过**；workdsh 全套加载，`[workdsh:probe] activated`；API（skills/experts/projects/library/drive/assistant）200；浏览器渲染正常（含 `OPC·一人公司` 分类） |
| 探针·剩余失败 | 4 项（见第五节）：`dsh-image-gen` 客户端 import 失败；`dsh-mcp-manager-plus` 拒绝 0.3.x；`dsh-experimental-auto-review@0.2.2-rc.3` 被禁用；`computer-use-cua-driver-native` import 失败（`./brand` 子路径已不存在） |
| 可升级性结论 | **不建议直接切生产**。目标版本 = **`0.3.0-rc.5`**；须先完成插件适配（workdsh peer/API、4 项残留失败、官方实验行迁移、自定义补丁重打），再以隔离环境复跑后切换。当前可保持 `0.2.2-rc.5` |

---

## 二、版本与依赖事实（只读实测）

### 2.1 npm registry

| title | 实测 |
| --- | --- |
| `dist-tags` | `latest: 0.3.0-rc.5`、`next: 0.3.0-rc.5`、`alpha: 0.4.0-alpha.2` |
| 0.2.2-rc.5 之后 | `0.2.3-alpha.1~4` → `0.3.0-alpha.1` → `0.3.0-rc.1~5`（**无 0.2.x 后续稳定版**） |
| 0.3.0-rc.5 关键依赖 | `@deepseek-ai/cordis ~4.2.1`、`@deepseek-ai/schemastery ~3.20.1`、`dsh-*` 全族 `0.3.0-rc.5` |

### 2.2 线上 profile（只读）

- 容器：`1panel/deepseek-harness:0.2.2-rc.5`，`dsh` 运行 `Up 37 hours (healthy)`、`RestartCount=0`；挂载 `/data/dsh`（宿主机 `/opt/1panel/apps/deepseek-harness/deepseek-harness/data/dsh`）。
- 运行对象：容器内 `/usr/local/lib/node_modules/@deepseek-ai/dsh` = `0.2.2-rc.5`；profile `node_modules/@deepseek-ai/*` 为**指向镜像树**的绝对路径软链（`dsh` 本体除外，为实体目录）。
- 线上 profile 依赖：官方包大量声明 `0.2.2-rc.3`（运行真源仍是容器 CLI rc.5）；workdsh 包为 `file:` 本地 `.tgz`（`workdsh-package-assets/`）。
- `compatibility.json` 20 键 = 16 个 workdsh 键 + 4 个官方键（`dsh-computer-use`、`dsh-browser-use`、`dsh-experimental-browser-use-playwright-mcp`、`dsh-experimental-computer-use-cua-driver-native`），值均为 `["0.2.2-rc.3","0.2.2-rc.5"]`。
- profile 依赖包面：扫描 `node_modules` 1143 个包、335 个插件类包、**219 条 DSH peer 范围**（131 个不同 `@deepseek-ai/*` 包）；其中仅 3 个包声明了 `engines.dsh`（且非 0.3 语义）。

### 2.3 0.3.0 存在性核对（npm 逐包）

- 线上 131 个 `@deepseek-ai/*` 依赖包名：**130 个在 0.3.0-rc.5 仍发布**；仅 `@deepseek-ai/schemastery` 走独立版本线（`~3.20.1`）。
- 线上 16 个官方 bundle：15 个在 0.3.0-rc.5 存在；**`@deepseek-ai/dsh-personalized-recommendations` 在 0.3.0-rc.5 已不存在（npm 404）**，需从 profile 组合移除/迁移。

### 2.4 官方破坏性变更（83 条中的关键项）

- 客户端 **React 18 → React 19**；Slot 标准 props 增加 `useTheme`（及 `usePresentation`）；`list slot` / `hoc slot` DOM 结构变化。
- Session 数据模型重构：`ctx.sessionData`、`@deepseek-ai/dsh-session-store`、`sessionActivities → sessionPanelActivities`、`Session` 构造/fork 接口变更。
- 包/工具改名或退役：`dsh-tool-office → dsh-tool-document`；`dsh-client-ui-rewind` 移除；Computer Use 由可选 bundle 改为内置插件设置；`@deepseek-ai/dsh-personalized-recommendations` 移除；`dsh-tool-cordis/host` 入口移除。
- 模型目录变更（pi-ai 1.8/1.9 删模型 ID）；`workspace-changes.timeoutMs` 默认 30s→3s 等。

---

## 三、隔离探针环境（不改线上）

| 项 | 做法 |
| --- | --- |
| 数据 | `rsync` 复制线上 `data/dsh` → `/opt/dsh-probe-030/dsh`（排除 `home/szluoji`、`sessions`、`.pnpm-store` 等大目录；4.9G）。**只读源，不写回** |
| 容器 | `docker run --name dsh-probe-030`，基于现有 `1panel/deepseek-harness:0.2.2-rc.5`（`--entrypoint /bin/sleep`，不跑线上定制 entrypoint，不发布端口），挂载 `/opt/dsh-probe-030/dsh:/data/dsh` |
| CLI 换版 | 容器内 `npm install -g @deepseek-ai/dsh@0.3.0-rc.5`（Node v24.22.3 满足 engines）；验证：CLI/`dsh-app-boot`/`dsh-base`/`dsh-web-app` 等 = `0.3.0-rc.5`、Cordis `4.2.1`；profile 软链自动解析到新树 |
| 启动 | `gosu node env HOME=/data/dsh/home DSH_HOME=/data/dsh DSH_TELEMETRY_DISABLED=1 ONEPANEL_DSH_AUTH_PROXY=1 node --expose-internals /usr/local/lib/node_modules/@deepseek-ai/dsh/lib/bin.js web --no-open --host 127.0.0.1 --port 3080 --trusted-host 127.0.0.1:3080 dsh.10ge.cn` |
| 限制（重要） | 1Panel 镜像 `0.3.0-rc.5` 本次未能拉取（`docker.1panel.live` 403、`docker.1ms.run` 上游限流中断），故用「旧镜像 + npm 装新 CLI」近似；npm 可能保留旧嵌套依赖 → **探针结果偏宽松**，正式升级须用真正 0.3.0-rc.5 镜像复核 |

日志归档：`.artifacts/dsh-0.3.0-rc.5-probe/`（`01-phase1-baseline.log`、`02-phase2-with-exemptions.log`、`03-phase3-bind-host.log`、`patch-compat.sh.txt`）。

---

## 四、探针阶段 1：基线启动（不改 `compatibility.json`）

启动日志（`01-phase1-baseline.log`）：

- `dsh web` 正常起来：`127.0.0.1:3080` 返回 **401**（需登录，服务在）。
- **20 个 bundle 被官方门禁跳过**（`skipping profile bundle ... incompatible with dsh 0.3.0-rc.5 ... Exact-version exemption: not active`）：

| # | 被跳过的 bundle | 版本 | 说明 |
| --- | --- | --- | --- |
| 1 | `workdsh-bundle` | 0.1.0-alpha.53 | 全部 workdsh 插件的基础 bundle |
| 2 | `workdsh-plugin-access` | 0.1.0-alpha.7 | |
| 3 | `workdsh-plugin-audit` | 0.1.0-alpha.6 | |
| 4 | `workdsh-plugin-connectors` | 0.1.0-alpha.4 | |
| 5 | `workdsh-plugin-experts` | 0.1.0-alpha.11 | |
| 6 | `workdsh-plugin-library` | 0.1.0-alpha.8 | |
| 7 | `workdsh-plugin-skills` | 0.1.0-alpha.50 | |
| 8 | `workdsh-plugin-workbenches` | 3.0.0-alpha.49 | |
| 9 | `workdsh-provider-browser-session` | 0.1.0-alpha.2 | |
| 10 | `workdsh-provider-identity-local` | 0.1.0-alpha.7 | |
| 11 | **`dsh-mcp-manager-plus`** | 0.4.5 | 第三方；peer 明确 `<0.3.0-0` |
| 12 | `workdsh-plugin-activity` | 0.1.0-alpha.7 | |
| 13 | `workdsh-plugin-office` | 0.1.0-alpha.10 | |
| 14 | `workdsh-plugin-projects` | 0.1.0-alpha.4 | |
| 15 | `workdsh-plugin-quality-analysis` | 3.0.0-alpha.57 | |
| 16 | `workdsh-plugin-industry-apps` | 0.1.0-alpha.1 | |
| 17 | `workdsh-identity-portal` | 0.1.0-alpha.1 | |
| 18 | `workdsh-usage-center` | 0.1.0-alpha.2 | |
| 19 | `workdsh-plugin-drive` | 0.1.0-alpha.9 | |
| 20 | `workdsh-plugin-assistant` | 0.1.0-alpha.1 | |

- 未跳过（加载成功）的 23 个：官方 base/web-app 及大部分 experimental bundle、`@cocofhu/skillhub`、`dsh-expert`、`dsh-image-gen`、`dsh-deja`、`dsh-prompt`、`workdsh-prompt-optimize`、`workdsh-workbench-inventory-check` 等。
- `warning: 1 entry did not activate` → `workdsh-workbench-inventory-check: pending (waiting for service: workdshWorkbenchRegistration)`（因 workdsh 插件被跳过，属连带现象）。
- 探针阶段 1 未出现其他服务端异常；`[skillhub] self-check ok`。

---

## 五、探针阶段 2：为被跳过 bundle 补 `0.3.0-rc.5` 豁免后

操作（仅探针 profile）：备份 `compatibility.json.probe-orig`，把 20 个被跳过 bundle 的 `name@version` 键（及原有 20 键）追加 `"0.3.0-rc.5"`，共 24 键；重启 `dsh web`（`02-phase2-with-exemptions.log`）。

### 5.1 结果：0 个 bundle 被跳过，workdsh 全部加载

- `[workdsh:probe] activated`；`dsh web` 返回 token 链接，3080 可访问（401/登录 303/带 cookie 200）。
- HTTP API 实测（带 token cookie）：`workdsh-skills`（catalog 就绪、条目返回）、`workdsh-experts`（items 返回）、`workdsh-projects`、`workdsh-library`、`workdsh-drive`、`workdsh-assistant` 均 `{"ok":true,...}`；`workdsh-connectors` 返回 `connector/internal` 错误（未定性，可能为探针数据缺失）；`workdsh-office` 因测试用 `list` 端点参数不符返回 `INVALID_INPUT`（非加载失败）。
- 浏览器端（隔离容器 + 本地端口转发，真机 Chromium 冒烟）：
  - 首页加载成功：标题 `DeepSeek Harness`，左侧导航含 `专家 · 技能 · 连接器`、`资料库`、`网盘`、`项目`、`自动化任务`、`工作台` 等；无错误浮层；网络请求 53 条全部 2xx。
  - `?workdsh-view=skills` 技能页渲染正常：能力页签 `专家/技能/连接器/行业应用` 可见；技能市场显示 `可安装 93`、`共 37 个已安装技能`；卡片正常；**分类栏 19 项含 `OPC·一人公司`**。

### 5.2 实际失败清单（阶段 2 仍不通过者）

| # | 对象 | 现象 | 根因/判断 | 处理方向 |
| --- | --- | --- | --- | --- |
| 1 | `dsh-image-gen`（0.11.4） | 浏览器 `web boot: warning: 1 entry did not activate` + `dsh-image-gen: import failed`（未取到更细堆栈；服务端日志无该条） | 旧版客户端模块与 0.3.0 客户端不兼容（其 `peerDependencies.react` 为 `>=18.2.0 <19`，0.3.0 为 React 19） | 升级到支持 React 19 的版本（npm 最新 `0.14.3` peer 放宽到 `<20`）后复测 |
| 2 | `dsh-mcp-manager-plus@0.4.5` | 无豁免时被跳过（`requirements {"@deepseek-ai/dsh":">=0.1.6-alpha.1 <0.2.0-0 || >=0.2.0-rc.1 <0.3.0-0"}`）；加豁免后能过门禁但未验证行为 | 插件声明**明确排除 0.3.x** | 等上游新版或替换/移除 |
| 3 | `@deepseek-ai/dsh-experimental-auto-review@0.2.2-rc.3` | `dsh: disabling profile plugin row "auto-review"`（官方行，`requirements` 精确 `0.2.2-rc.3`） | 官方实验 bundle 未随镜像前移（profile 仍锁 0.2.2-rc.3） | 升级该包/行版本或按官方指引移除 |
| 4 | `@deepseek-ai/dsh-experimental-computer-use-cua-driver-native`（0.2.2-rc.3） | `failed to import: Error [ERR_PACKAGE_PATH_NOT_EXPORTED]: Package subpath './brand' is not defined by "exports" in .../dsh-computer-use/package.json` | 0.3.0 的 `dsh-computer-use` 已移除 `./brand` 子路径导出（Computer Use 改动） | 跟随官方迁移：Computer Use 改为内置插件设置，不再用该实验 bundle 行 |

### 5.3 探针环境噪声（非 0.3.0 缺陷，勿计入结论）

- `[t-team] 专家目录不存在：/data/dsh/home/.t-team/experts`（探针未复制 `home/szluoji`）；
- `initial Session restoration failed: EACCES mkdir '/data/dsh/home/szluoji'`（探针 `home` 权限/目录缺失）；
- 上述两条仅因探针复制裁剪，线上正常。

---

## 六、建议（下一步升级方案）

1. **目标版本确定**：`0.3.0-rc.5`（`latest` = `next`；`0.4.0-alpha.2` 不跟进；`0.2.3-alpha.*` 不采用）。
2. **不要直接在线换镜像**；按以下顺序推进：
   - **A. 镜像可用性**：先找到可拉取的 `0.3.0-rc.5` 镜像（本次 `docker.1panel.live` 403、`docker.1ms.run` 限流；可重试或确认 1Panel 商店版本），并复核官方 entrypoint 与线上派生 entrypoint 的兼容性。
   - **B. workdsh 插件适配**：19 个被门禁跳过的包更新 dsh peer/engines 到 `^0.3.0-rc.5`（或官方兼容写法）、Cordis 4.2、React 19；按 83 条升级条目逐条自检（Session 数据模型、slot 标准 props、`dsh-tool-office → dsh-tool-document` 等）；重新 pack 并安装。
   - **C. 第三方插件处置**：`dsh-mcp-manager-plus`（等新版/移除）、`dsh-image-gen`（升 0.14.x）、`dsh-expert`/`@cocofhu/skillhub`（peer React 18，需新版或实测）、`dsh-deja`/`dsh-prompt` 逐项验证。
   - **D. 官方组合清理**：移除/迁移 `@deepseek-ai/dsh-personalized-recommendations`（0.3.0 无该包）、`@deepseek-ai/dsh-experimental-computer-use-cua-driver-native`、`@deepseek-ai/dsh-experimental-auto-review`；按 0.3.0 指引迁移 Computer Use 设置。
   - **E. 门禁与补丁**：`compatibility.json` 只为过渡豁免（探针证明加 `0.3.0-rc.5` 可让 workdsh 全量加载）；最终应让插件声明与 0.3.0 一致。重打本地补丁（「行业应用」tab 等）。
   - **F. 回归与切换**：隔离环境全页面回归（专家/技能/连接器/资料库/Office/项目/自动化/工作台/使用中心/身份门户）+ 截图对照；备份线上镜像/数据；按回滚锚点切换。
3. **AGENTS.md 约束**：升级须单独记录兼容证据（本文即评估记录；落地时另建 `docs/dsh-v0.3.0-rc.5/` 与升级证据文档），并同步 `docs/STATUS.md`、`docs/development-order.json`；`docs/**` 被 `.gitignore` 忽略，入库需 `git add -f`。

---

## 七、未执行 / 未验证

- 官方 `0.3.0-rc.5` 镜像已获取（见第九节），但探针仍为「旧镜像 + npm 装新 CLI」近似（可能保留旧嵌套依赖），**未用真镜像重跑探针**；
- 未做全站页面回归（仅首页 + 技能页浏览器冒烟）；未验证连接器、Office 在线编辑、资料库写回、项目、自动化、使用中心、身份门户等业务链路；
- 未做真实会话/数据迁移与「数据不丢」验证（`sessionData`/存储变更需专项）；
- 未验证客户端 UI 像素级风格差异、React 19 下第三方插件前端；
- 线上 profile 的 `pnpm-lock`/`package.json` 官方依赖仍为 `0.2.2-rc.3`，正式升级需同步盘点；
- 未 commit / 未 push（`docs/**` 需 `git add -f`，需授权）。

## 八、清理与回滚

- 线上未改动（复核：`dsh` 容器 `Up 37 hours (healthy)`、镜像 `0.2.2-rc.5`、`RestartCount=0`、`https://dsh.10ge.cn/` → 302）。
- 探针容器 `dsh-probe-030` 已 `docker stop`（保留现场，可 `docker start` 复用）；数据副本 `/opt/dsh-probe-030`（4.9G）。
- 彻底清理：`sudo docker rm dsh-probe-030 && sudo rm -rf /opt/dsh-probe-030`（本次未执行，留待确认）。
- 本地日志归档：`.artifacts/dsh-0.3.0-rc.5-probe/`。
- 服务器已 `docker load` 官方 0.3.0-rc.5 镜像（见第九节），占 1.7GB，未运行；可在复核后决定去留。

## 九、补充（2026-12-26 晚）：官方 0.3.0-rc.5 镜像与 entrypoint 兼容复核

### 9.1 镜像获取

| 途径 | 结果 |
| --- | --- |
| 服务器直连 Docker Hub | TLS handshake timeout（不可用） |
| `docker.1panel.live`（默认 mirror） | 403 Forbidden（对 0.3.0-rc.5） |
| `docker.1ms.run` | 多次「上游限流」中断 |
| 本机从 Docker Hub 取 OCI layout（linux/amd64，377MB / 16 层）→ 传输服务器 → `docker load` | **成功**：`1panel/deepseek-harness:0.3.0-rc.5`（ID `5c9aed06b9ad`，1.7GB）；`docker load` 后需 `docker tag 5c9aed06b9ad 1panel/deepseek-harness:0.3.0-rc.5` 才能按 tag `docker run`（之前 by tag 报 No such image，by ID 正常） |

镜像内实测：Node **v24.24.0**（满足 engines `^24.22.3`）、CLI **0.3.0-rc.5**、Cordis **4.2.1**。

### 9.2 entrypoint / Caddyfile 有变（必须重新派生）

| 项 | 0.2.2-rc.5 官方 | 0.3.0-rc.5 官方 |
| --- | --- | --- |
| entrypoint sha256 | `3920b489…` | **`a7a72ddc…`**（变化） |
| 线上派生副本 sha256 | `43f507d4…`（基于 0.2.2 派生，含 portal/SSE/重试定制） | 未更新 |
| 新增 env | — | `proxy_token="$(node -p 'require("node:crypto").randomBytes(32).toString("hex")')"`；向 dsh 与 caddy 注入 `ONEPANEL_DSH_PROXY_TOKEN="$proxy_token"` |
| 官方 Caddyfile | 无 token 头 | 两处 `reverse_proxy 127.0.0.1:3080` 增加 `header_up X-1Panel-Dsh-Token {env.ONEPANEL_DSH_PROXY_TOKEN}` |
| dsh 启动参数 | `web --no-open --host 127.0.0.1 --port 3080 --trusted-host 127.0.0.1:3080 "$access_host"` | **相同**；`ONEPANEL_DSH_AUTH_PROXY=1` 仍保留 |

### 9.3 鉴权代理语义变更（关键阻断点）

- **0.2.2 镜像**（`dsh-client-connection/lib/index.js`）：`isAuthenticated()` 首行 `if (process.env.ONEPANEL_DSH_AUTH_PROXY === "1") return true;` —— 只要容器有该 env，代理（Caddy）转发来的请求即视为已认证。
- **0.3.0 镜像**（同文件）：仅当 `ONEPANEL_DSH_AUTH_PROXY === "1"` **且 `ONEPANEL_DSH_PROXY_TOKEN` 存在**（且 `webServer.host === "127.0.0.1"`）才注册 owner peer；`authenticate()` 要求请求头 `x-1panel-dsh-token === token`（或 `GET /` 且 `host === 127.0.0.1:<port>`）。
- **线上现状**：派生 entrypoint 只设置 `ONEPANEL_DSH_AUTH_PROXY=1`（无 token）；派生 Caddyfile 有 3 处 `reverse_proxy 127.0.0.1:3080`（门户公开面/根路径/其余）与 portal `forward_auth`，均无 `X-1Panel-Dsh-Token`。
- **推论**：若直接把镜像换成 0.3.0-rc.5 而沿用现有派生 entrypoint + Caddyfile → dsh 不会注册代理身份 → 所有经 Caddy/门户转发、且没有 dsh 自身 cookie 的请求返回 **401**，站点不可用。**升级前必须按 0.3.0 官方 entrypoint/Caddyfile 重新派生（保留 portal_gate / 门户 / SSE / 启动重试等既有定制），并补 `ONEPANEL_DSH_PROXY_TOKEN` 与 `X-1Panel-Dsh-Token`。**
- 探针（阶段 2）未覆盖此点：探针直接 `dsh web`（无 Caddy/门户门禁），且未使用 0.3.0 官方 entrypoint。

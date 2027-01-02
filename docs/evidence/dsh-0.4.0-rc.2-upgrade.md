# DSH 基线升级记录：`0.3.0-rc.5` → `0.4.0-rc.2`（2027-01-02）

> **结论**：官网最新稳定通道为 `@deepseek-ai/dsh@0.4.0-rc.2`（`latest`/`next`，2026-12-29 发布；镜像 `1panel/deepseek-harness:latest` = `0.4.0-rc.2`，2026-12-30）。经隔离探针与实际线上切换验证，**可以升级**；线上 `dsh.10ge.cn` 已于 2027-01-02 切换为 `1panel/deepseek-harness:0.4.0-rc.2`（`healthy`、`RestartCount=0`、启动零告警）。`alpha` 通道 `0.4.1-alpha.2` 不跟进。本仓库基线与线上 `browser-use` 三包已同批对齐到 `0.4.0-rc.2`（提交 `8a5769fbea`）。

## 一、目标版本与差异要点

- npm dist-tags（registry.npmjs.org）：`latest`=`next`=`0.4.0-rc.2`，`alpha`=`0.4.1-alpha.2`；时间线：`0.3.0-rc.5`(12-23) → `0.4.0-alpha.1`(12-23) → `alpha.2`(12-26) → `alpha.3`(12-26) → `rc.1`(12-26) → `rc.2`(12-29) → `0.4.1-alpha.2`(01-01)。
- 镜像：`1panel/deepseek-harness:0.4.0-rc.2`（Docker Hub OCI 下载导入，镜像 ID `256be65710b6`，1.71GB，Node `v24.24.0`，内置 CLI `0.4.0-rc.2`；导入后需按 ID 重新 `docker tag` 才可按 tag 运行）。
- 依赖族变化：`@deepseek-ai/cordis 4.3.0`、`cordis-plugin-loader/include 1.3.0`、`cordis-plugin-timer 1.4.0`、`schemastery 3.21.0`；Node engines 仍为 `^24.22.3 || >=26.13.1`。
- 官方升级指南 `docs/upgrade-guide`（`package/docs` 随 npm 包发布）0.4.0 相关破坏性条目：
  - **v0.4.0-alpha.1**：Cordis 关联服务键改用 `:`（`remote:<namespace>`、`connection:authentication`、`uiSession:sessionStatus`；当前版本对旧 `.` 仍静默兼容，后续破坏版本移除）；`ctx.on/once` 第三参改为 `EventOptions`（布尔 `prepend` 不再生效）；`agentCarrier` 移除；辅助模型/标题/时间线/翻译配置迁移 `auxiliary-model`；`JobRegistry.detach()` 与 `'detached'`；`newFilePreview` 失效；pi-ai 1.11 模型目录移除 57 条；**workspace 存储域升级 v3**（workspace 拥有 environments/directories，移除 `Workspace.path`；旧版本拒绝读取重写后的文件）；**schedule 存储域 v3**（任务按 `workspaceId` 命名）。
  - **v0.4.0-alpha.2**：`ctx.agents.create()` 替代 `ctx.agentLoop.create()`；`client-commands` 需先于 `ui-commands`；Conversation 滚动标记；timer 服务迁至 `std:timer`（`inject:['timer']` 不再激活）；Workspace Files 需显式 `WorkspaceLocation` 坐标并移除 `WorkspaceFileScope.workspaceRoot`；forge 拆分；input trigger 服务；PTC 运行时收敛；`session/searchStream` 替代 `session/search`；sessionSearch provider；会话 fork/团队模式/内容宽度/批量停止等。
  - **v0.4.0-alpha.3**：LLM 映射表条目改在 `@deepseek-ai/dsh-llm/types` 声明。
  - **v0.4.0-rc.2**：POSIX 新建文本文件默认权限 `0644`。

## 二、升级前功能盘点与备份

- 升级前线上 `0.3.0-rc.5` 功能/定制（需完整保留）：
  - WorkDSH 谱系插件（profile `dsh.profile.bundles` 42 项）：`workdsh-bundle@0.1.0-alpha.53`、skills α.50、experts α.11、connectors α.4、office α.10、library α.8、drive α.9、projects α.4、activity α.7、assistant α.1、industry-apps α.1、identity-portal α.1、usage-center α.2、quality-analysis α.58、workbenches α.49、workbench-inventory-check 0.1.1 等；
  - 第三方：`dsh-image-gen@0.14.3`、`dsh-mcp-manager-plus@0.5.3`、`dsh-expert@0.5.28`、`@cocofhu/skillhub@0.2.16`、`dsh-deja`、`dsh-prompt`；
  - 部署派生与补丁：`data/dsh/tmp/{docker-entrypoint.sh,Caddyfile,sse-keepalive.mjs}`（门户 3083/入口 3080 鉴权 `ONEPANEL_DSH_PROXY_TOKEN` 等）、`dsh-client-ui-conversation.client.js`（`workdsh.workbench.frame` 会话客户端补丁，compose 只读挂载）、profile `compatibility.json`（24 豁免键）、`package.json`（42 bundles）、`cordis.patch.yml`（CUA 旧行禁用、browser-use 配置）、connectors/skills/auto-review 热修；
  - 数据：sessions、storages（workspace/schedule 等）、portal 用户（6 账号）、技能目录 `/data/dsh/skills`、`/data/dsh/home/szluoji/workdsh-skill-catalog`、资料库/项目/助理等数据；
  - 已知外部问题：`/kb`、`/pan` 上游 `192.168.11.3:8867` 仍不可达（升级前既有）。
- **升级前完整备份**：`/opt/dsh-upgrade-040/backup-20270102-130236`（约 18G，切换前做了一次增量刷新）：
  - `app/{docker-compose.yml,.env}`、`tmp/{docker-entrypoint.sh,Caddyfile,sse-keepalive.mjs,dsh-client-ui-conversation.client.js}`、`profile/{package.json,compatibility.json,cordis.patch.yml,cordis.yml,pnpm-lock.yaml}`、`storages/`、`portal-users.json`、`dsh-container-inspect.json`、`docker-images.txt`；
  - `data/dsh/` 全量副本（含 `profiles/web`、`storages`、`sessions`、`portal`、`home` 等）。
- **重要数据迁移**：`0.4.0` 启动时已把 `storages/workspace.json` 迁移为 **version 3**（探针与线上均确认）。`0.3.0` 会拒绝读取 v3 workspace 文件，因此**回滚 0.3.0 必须恢复 `data/dsh` 全量备份（或至少 `storages/workspace.json` 等迁移文件），不能只换回镜像**。`schedule.json` 仍为 v2 且任务读取/调度正常（UI 中「每晚刷新站点导航面板」保留，下次运行可见）。

## 三、兼容适配与部署步骤

1. **隔离探针**（`/opt/dsh-probe-040`，复制线上数据，0.4.0 镜像 + 派生入口 + 补丁客户端，`healthy`，启动零告警）：
   - 实测 live WorkDSH 插件谱系、第三方插件在 0.4.0 下启动与主要页面正常；未触发射手级别的 Cordis 旧键等问题的实际阻断（社区 `.` 兼容层仍生效）。
   - 发现并修正两处升级准备项：`compatibility.json` 扩展、工作台宿主兼容声明不含 `0.4.0-rc.2`（`<0.4.0-0` 排除所有 0.4.0 预发布）需重发；会话客户端补丁需按 0.4.0 文件重新生成。
2. **profile 兼容豁免 `compatibility.json` → 33 键**（全部追加 `0.4.0-rc.2`）：新增 `workdsh-plugin-quality-analysis@3.0.0-alpha.58`、`workdsh-workbench-inventory-check@0.1.1`、`@deepseek-ai/dsh-browser-use@0.3.0-rc.5`、`@deepseek-ai/dsh-experimental-browser-use-runtime@0.3.0-rc.5`、`@deepseek-ai/dsh-experimental-browser-use-playwright-mcp@0.3.0-rc.5`、`dsh-image-gen@0.14.3`、`dsh-mcp-manager-plus@0.5.3`，以及新工作台版本键 `workdsh-plugin-quality-analysis@3.0.0-alpha.59`、`workdsh-workbench-inventory-check@0.1.2`。
3. **工作台兼容重发**（workdsh-src 源码同步并重建 dist/打包）：
   - `workdsh-plugin-quality-analysis`：`3.0.0-alpha.58` → **`3.0.0-alpha.59`**，`hostCompatibility: { sdk:"^1.0.0", harness:">=0.2.2-rc.1 <0.5.0-0" }`（sha256 `349f0849…`）；
   - `workdsh-workbench-inventory-check`：`0.1.1` → **`0.1.2`**，同 harness 范围（sha256 `c18f030f…`）；
   - 落位 live：`workdsh-package-assets` + `.workdsh-workbench-archives`、`node_modules` 替换、profile `package.json` 指针、`storages/workdsh_install_archives_*.json` 收据追加。
4. **官方会话客户端补丁（`workdsh.workbench.frame`）按 0.4.0 重新派生**：
   - 原文件 `@deepseek-ai/dsh-client-ui-conversation/lib/client.js`（0.4.0-rc.2，sha256 `47a2b1c1…a5d8edf`）锚点一致（`ConversationPanel` 与 `main` keyed children 各 1 处）；
   - 修补后 sha256 `d8fa0724…6818513`，写入 `data/dsh/tmp/dsh-client-ui-conversation.client.js`（compose 既有只读挂载保持生效）。
5. **派生入口加固（OOM 防护）**：`data/dsh/tmp/docker-entrypoint.sh` 的 DSH node 启动参数增加 `--max-old-space-size=6144`（容器内存限额 8G，原 Node 默认 ~2G 堆在 12-27 曾导致 OOM 重启；`bash -n` 通过）。
6. **镜像切换**：`docker-compose.yml` `image` → `1panel/deepseek-harness:0.4.0-rc.2`；`docker compose up -d --force-recreate` → 约 12s `healthy`。
7. 线上复验（真实 Chromium，经直连隧道避免测试导航中断请求）：首页/Workspaces/历史会话列表正常；技能页 38 已安装 / 93 可安装 / SkillHub 304,978 条；连接器 1 已连接 / 2 工具；工作台两项「可用」且质量分析/门店库存核查均可打开；项目/资料库/助理/Plugins 正常；零 console error / pageerror / API 失败；Workspaces 迁移 v3 后会话列表与历史会话渲染完整；Automation tasks 定时任务保留（下次 2027-01-03 04:15）。
   - 说明：自动化脚本在登录后二次 `goto('/')` 会中断首个页面的在途请求，出现 `Failed to fetch`/`aborting with incomplete response` 警告，属测试动作而非线上故障；单次加载无该错误。

## 四、回滚锚点

- 备份：`/opt/dsh-upgrade-040/backup-20270102-130236`（18G，路径记于 `/opt/dsh-upgrade-040/current-backup-path`）。
- 回滚步骤（因 workspace v3 不可逆，必须还原数据）：
  1. 停止容器；用备份恢复 `data/dsh`（至少 `profiles/web` 指针与 `storages/`、`sessions/`，建议全量还原 `data/dsh`）、`data/dsh/tmp` 派生文件与 `docker-compose.yml`/`.env`；
  2. `docker-compose.yml` 镜像改回 `1panel/deepseek-harness:0.3.0-rc.5`（镜像保留在本地，ID `5c9aed06b9ad`）；
  3. `docker compose up -d --force-recreate`；验证 `healthy`、启动零告警与公网 `302 → /portal`。
- 原 `0.3.0-rc.5` 镜像、`0.2.2-rc.5` 镜像均在本地保留；`/opt/dsh-probe-040` 探针数据副本暂留可删。

## 五、升级后补充：仓库基线对齐与 browser-use 升级（2027-01-02 完成）

### 5.1 仓库基线 `0.3.0-rc.5` → `0.4.0-rc.2`

- **依赖闭包**：用 `pnpm install --lockfile-only` 解析 `@deepseek-ai/dsh@0.4.0-rc.2` 官方闭包（382 个 `@deepseek-ai/dsh*` 包，全部 `0.4.0-rc.2`），更新根 `package.json`（devDependencies、`pnpm.overrides` 391 键）与 25 个 workspace/deploy-tools `package.json`；按新闭包替换 11 个包（新增 `dsh-auxiliary-model`、`dsh-client-commands`、`dsh-client-input-trigger`、`dsh-client-ui-code-viewer`、`dsh-client-ui-worktree`、`dsh-exec-host-policy`、`dsh-progress-updates`、`dsh-session-environment`、`dsh-session-search`、`dsh-session-search-sqlite`、`dsh-util-text-detection`；移除 `dsh-agent-tool-presentation`、`dsh-client-ui-workflow-run`、`dsh-experimental-ralph-bundle`、`dsh-tool-exec-host`、`dsh-tool-ralph`、`dsh-tool-workflow`、`dsh-workflow`、`dsh-workflow-ptc` 等）。
- **Cordis 族**：`@deepseek-ai/cordis` `4.2.1`→`4.3.0`；`cordis-plugin-group/include/loader` `1.2.1`→`1.3.0`；`cordis-plugin-timer` `1.3.1`→`1.4.0`；`schemastery` `3.20.1`→`3.21.0`；`scripts/check-published-versions.mjs` 期望版本与 companions 同步更新（`PASS: 762 DSH lock entries pinned to 0.4.0-rc.2; Cordis 4.3.0 family only`）。
- **类型/探针专用显式 devDependencies**：`dsh-client-store`（0.4 CLI 闭包不再含，但 session-controller `.d.ts` 仍引用其类型，否则 skills 类型检查 `row` 退化为 `unknown`）、`dsh-typert-generator`、`dsh-experimental-computer-use-cua-driver-native`（均为 `0.4.0-rc.2`，写入 root overrides 与相应 devDependencies；`activity`/`projects` 中不再需要的 `dsh-client-store` 依赖已移除）。
- **源码适配**：本批 **0 行业务源码改动**（0.4.0 对 Cordis 旧 `.` 键仍静默兼容；`typecheck`、`build` 与全部测试/探针一次通过）；按先例不 bump 模块版本，`docs/MODULE-VERSIONS.md` 已记。
- **门禁复跑（Node v24.24.0 / pnpm 10.34.5）**：`typecheck` PASS、`build` PASS、`check:versions` PASS、`check:plan` PASS；`test:integration` 111/111、`test:planning`、`test:activity`、`test:library`、`test:projects`、`test:assistant`、`test:access`、`test:identity`、`test:office:content`、`test:office:csv`、`test:skill-quality` 全部 PASS；`probe:install`、`probe:browser`、`probe:skills`、`probe:presets`、`probe:experts` 全部 PASS。
- **已知非门禁项**：`probe:remote:generate` 为 D01 历史已知缺口（`examples/remote-probe` 仅测试夹具），0.4.0 生成器报 `workdsh-remote-probe-fixture publishes Remote artifacts but has no Remote methods`，本轮未修复、不作为基线门禁。
- **文档**：新增官方镜像 `docs/dsh-v0.4.0-rc.2/`（12M，来自 npm 包 `docs/`）；`AGENTS.md` 基线改为 `@deepseek-ai/dsh@0.4.0-rc.2` 并追加本证据链接；`docs/STATUS.md` 与本文件更新。

### 5.2 线上 browser-use 三包升级

- 备份旧目录到 `/opt/dsh-upgrade-040/browser-use-backup-20270102/`（`dsh-browser-use`、`dsh-experimental-browser-use-runtime`、`dsh-experimental-browser-use-playwright-mcp` 原 0.3.0-rc.5）。
- 从 npm 取 `0.4.0-rc.2` 三包替换线上 profile `node_modules/@deepseek-ai/*` 实体目录（保留 `@playwright/mcp 0.0.80` 与 Chromium 配置；`@deepseek-ai/dsh-brand` 等符号链接指向镜像全局 0.4.0 包）。
- `docker compose restart` 后 `healthy`、启动**零告警**、公网 `302 → /portal` 正常。

### 5.3 仍未解决

- `/kb`、`/pan` 上游 `192.168.11.3:8867` 仍不可达（既有外部主机问题）。
- 旧 `compatibility.json` 中 0.2.2/0.3.0 历史豁免键保留（无害）；`schedule.json` 仍为 v2 但 0.4.0 下正常读取与调度。
- 本轮仓库与文档改动已提交并推送到 `fork` / `mygitee`：提交 `8a5769fbea`（`c1c9b8a859..8a5769fbea`，`docs/**` 以 `git add -f` 入库）。

# PATCHES — 相对上游 base `6118a9a` 的改造点

完整 diff 见 `fork.diff`；本地 commit 列表见 `F7-FORK-PATCHES.md`。所有改动均在 `vendors/dynamic-apps` 内，
保留上游 package 名称、授权与目录结构。

## 1. Rivet 3.x 适配（移植上游 PR #307 `e6b77ec`）

- 采纳上游 open PR #307 `feat: run RivetKit apps as always-on envoys on Rivet v3`
  （`https://github.com/rivet-dev/dynamic-apps/pull/307`）：
  - 移除 2.x serverless callback / runner-config 路径，`deployApp`/registry 改走 Rivet Engine 3
    的 namespace/pool + envoy 模型（`envoy-supervisor.ts`、`envoy-reconciler.ts`）。
  - 新增 `startDynamicAppsHost()`；`appsRouter` 增加 `/api/rivet/*` 私网处理；host registry 使用
    `setup({...}).startAndWait()`。
  - RivetKit app 需导出 `registry`，不再挂 `registry.handler()`；release 激活时先在 app namespace/pool
    启动 envoy 并等待连接，再 drain 旧版本。
  - 自托管 namespace 创建只 POST `{ name }`（规避上游 issue #305 的 Engine 3 `display_name` 422）。
  - 补齐 e2e sanity/verify/failover 用例与 packet 边界检查脚本。
- 未改动 upstream 2.x 历史文档/旧版本说明以外的功能语义；未引入 npm `@rivet-dev/dynamic-apps@2.x` 依赖。

## 2. 依赖版本固定（Rivet 3.1.6 / agentOS 0.4.9）

- `rivetkit`: `3.0.2` -> `3.1.6`
- `@rivetkit/rivetkit-wasm`: `3.0.2` -> `3.1.6`
- `@rivetkit/engine-cli`: `3.0.2` -> `3.1.6`
- `@rivetkit/react`: `3.0.2` -> `3.1.6`（override 同步）
- `@rivet-dev/agentos-core` / `@rivet-dev/agentos-toolchain`: `0.4.3` -> `0.4.9`
- 同步更新 `pnpm-workspace.yaml` overrides/catalog、各 package/example/e2e/benchmark fixture 的版本字面量、
  `packages/dynamic-apps/src/skills.ts` 生成模板、`scripts/check-boundaries.mjs` 精确版本断言、`pnpm-lock.yaml`。
- 理由：Rivet 3.1.6 为实施日 npm `latest` 稳定 3.x 与 Engine 3.1.6 tag 对应版本；agentOS 0.4.9 为当前稳定版且移除了
  0.4.3 的 `better-sqlite3`/`googleapis` 等重依赖（0.4.3 在本机安装 native prebuild 失败）。

## 3. `/dapps/<appId>/*` 路由转发 Request 兼容修补

文件：`packages/dynamic-apps-core/src/router.ts`

- 问题（实测）：`@hono/node-server@2.1.1` 在 Node 26 上为 HTTP/1.1 请求构造自定义
  `Request` 子类；`new Request(url, original)` 复制该 Request 作为 init 时抛出
  `ERR_INVALID_THIS: Illegal invocation`（Hono `server.request()` 等价进程内请求不触发，
  仅真实 `serve()` HTTP 请求触发）。
- 修补：改用显式 RequestInit（`method`/`headers`/`body`/`duplex: "half"`/`signal`/`redirect`）
  构造改写 basePath 后的 Request；GET/HEAD 不带 body。保留 `appsRouter` 对外契约。
- 验证：S3/S4 实测 `@hono/node-server` 真实 HTTP 与 F5 dev-proxy 透传均 200；单测通过。

## 4. 构建 VM 读取 artifact 的 macOS 兼容修补

文件：`packages/dynamic-apps-core/src/build.ts`（`createBuildVmFactory`）

- 问题（实测）：
  1. 旧实现把 tar 输出写进 agentOS `host_dir` 挂载（`/agentos-app-output`），在 macOS + agentOS 0.4.9
     上 `tar` 返回 `Operation not permitted (os error 63)`（已用最小 AgentOs 复现：写 host-dir mount 的 tar 必失败，
     写 VM `/tmp` 成功）。
  2. 改为单次 `vm.filesystem.readFile()` 读取 15.8MB artifact 时被 agentOS stdio terminal response 8MiB
     上限拒绝：`ERR_AGENTOS_TERMINAL_RESPONSE_LIMIT`（`configured_limit: 8388608`）。
- 修补：artifact tar 写入 VM 内 `/tmp/agentos-app.tar`；`artifactSize()` 用 `vm.filesystem.stat().size`；
  `readArtifact()` 用 `vm.process.spawn("cat", [...])` + `onStdout` 流式收集（避开单次 8MiB terminal 响应上限），
  再交给 `packAospkgFromTarBytes`。移除该工厂不再使用的 host-dir mount 与临时目录。
- 该修补不改变 artifact 格式/发布校验逻辑，只修复构建 VM 到 host 的取回路径。

## 5. 大型依赖树 build VM 支持（F7 S5 app-local Pi）

文件：`packages/dynamic-apps-core/src/build.ts`、`packages/dynamic-apps-builder/cli/apps-builder.mjs`

- 问题（实测）：
  1. `f7-pi-lab`（Pi Durable 0.5.9 + Pi AI 1.7.0）的依赖树在 agentOS 0.4.9 build VM 默认
     `limits.resources.maxInodeCount = 16384` 下执行 `npm install` 触发
     `ENOSPC maximum inode count limit reached`（观测 13108/16384，HTTP 400
     `dynamic_apps_install_failed`）。
  2. 大依赖树并发下载会压垮 agentOS VM TLS bridge（16 并发 socket 出现
     `ERR_AGENTOS_NODE_SYNC_RPC: socket read: tls handshake eof`）。
  3. esbuild 产物单文件超过 agentOS Node fs bridge 单请求 16MiB 上限，builder `writeFile`
     报 `ERR_AGENTOS_RESOURCE_LIMIT bridgeRequestBytes limit=16777216`。
- 修补：
  - 新增 `DEFAULT_MAX_BUILD_INODE_COUNT = 131_072`，在 `createBuildVmFactory` 的 `limits.resources`
    设置 `maxInodeCount`（仅 build VM）。
  - `npm install` 参数改为 `--maxsockets=4` 并增加 fetch retry/timeout 参数，降低 TLS bridge 并发压力。
  - `apps-builder.mjs` 大文件写入改为 8MiB 分块 `open` + `FileHandle.write`（`writeBoundedFile`）。
  - 新增可选环境变量 `DYNAMIC_APPS_BUILD_PREINSTALLED_NODE_MODULES`：指向宿主已准备好的
    `node_modules` 目录（其父目录 `package.json` 的 `name` 必须与被部署 app 的包名一致）；匹配时
    build VM 以只读 `host_dir` 挂载到 `/workspace/node_modules`，跳过 `npm install` / `npm run build` /
    `npm prune`，仍执行 native `.node` 扫描与 apps-builder 打包。不设置时行为保持原样。
- 验证：真实 Engine 3.1.6 + 真实 Dynamic Apps build VM/app VM 部署 `f7-pi-lab` 返回 200；
  `pi_echo.echo_turn` 固定 `f7.echo_turn.v1` 契约、`echo_state`、`pi_no_model` 与 S5 smoke 全部通过
  （见 `docs/research/F7-外部风险验证报告.md` §5.3）。

## 已知未移植项（如实记录）

- 上游 PR #309（`createNamespace: false` 时 commit 仍调用 namespace provisioning）：PR #307 基础上尚未包含，
  F7 验证默认 `createNamespace: true`（每个 app 独立 namespace），不阻塞；后续生产转正前需跟进。
- 上游 PR #310（Engine 2 `display_name` + Engine 3 422 重试）：仅针对 2.x 旧路径；PR #307 自托管路径已只发
  `{ name }`，本 fork 不引入 2.x 逻辑。
- 无官方 release rollback API（PR #307 未提供）；回滚只能由宿主保存旧源重新 `deployApp`，F7 标记 `[LIMITED]`。

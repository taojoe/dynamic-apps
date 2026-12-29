# F7-FORK-PATCHES — dynamic-apps fork 改造记录（F7-0）

> 本文记录 2026-12-28 F7-0 在 owner fork 基础上为 Rivet 3.x 所做的全部改造。
> 未向主仓库做 git commit；本地 fork 工作副本 commit 仅用于生成可复现 diff。

## 仓库与 commit

| 项 | 值 |
| --- | --- |
| Fork origin | `git@github.com:taojoe/dynamic-apps.git`（`main` @ `6118a9a`，SSH clone 成功） |
| Upstream | `https://github.com/rivet-dev/dynamic-apps.git` |
| Base commit | `6118a9a49ef3a6f0c83c13abf0c1627473ea5931` |
| 引入的上游 PR | PR #307 head `e6b77ec864cb34a734fa0b54b6510b2da1f9b870`（`feat: run RivetKit apps as always-on envoys on Rivet v3`） |
| 本地合并 commit | `73c462f`（merge `pr307` into `f7-rivet3`） |
| 本地 F7 修补 commit | `b301fbb`（`F7: adapt dynamic-apps fork to RivetKit 3.1.6 and agentOS 0.4.9`） |
| 本地路由修补 commit | `0b4d84e`（`fix(f7): construct rewritten Request from explicit init for @hono/node-server`） |
| 本地大型依赖树 build VM 修补 commit | `5799757`（`fix(f7): raise build inode limit, chunk bundle writes, allow preinstalled deps`） |
| 本地文档 commit | `ad6db47`（`docs(f7): record upstream base, patches and license for vendor fork`） |
| 完整 diff | `fork.diff`（`git diff --binary 6118a9a f7-rivet3`，sha256 `dba0c69a51618495396637a9032a5a8bbcbc14d033919d63a498c42d7aafa982`） |
| 变更规模 | 60 files changed, 2356 insertions(+), 1442 deletions(-)（含 `pnpm-lock.yaml`、上游 PR #307、许可与 vendor 文档） |

## 改造清单

1. **Rivet 3.x 运行时模型（PR #307）**：移除 2.x serverless callback / runner-config 路径；app 的 RivetKit
   registry 作为 always-on envoy 运行在 agentOS VM，由 app actor 监督与升级 drain；新增
   `startDynamicAppsHost()`；`appsRouter` 处理 `/api/rivet/*`；app namespace/pool 自托管 provision；
   `deployApp`/`commitReleasePublish` 等待 envoy 连接后原子切换 active release。
2. **版本固定**：`rivetkit`、`@rivetkit/rivetkit-wasm`、`@rivetkit/engine-cli`、`@rivetkit/react` → `3.1.6`；
   `@rivet-dev/agentos-core`、`@rivet-dev/agentos-toolchain` → `0.4.9`；同步 workspace overrides/catalog、
   package/example/e2e/benchmark fixture、skills 模板、`check-boundaries.mjs`、`pnpm-lock.yaml`。
3. **路由 Request 构造修补**（`packages/dynamic-apps-core/src/router.ts`）：`new Request(url, original)` 改为显式
   RequestInit（兼容 `@hono/node-server@2.1.1` + Node 26，避免真实 HTTP 请求 `ERR_INVALID_THIS`）。
4. **构建 artifact 取回修补**（`packages/dynamic-apps-core/src/build.ts`）：tar 在 VM 内 `/tmp/agentos-app.tar`
   生成；`stat` 取大小；`cat` stdout 流式读取（修复 macOS host-dir mount `EPERM` 与 8MiB terminal response 上限）。
5. **许可证**：新增根 `LICENSE`（Apache-2.0，上游 package 声明但仓库缺文件；见 `UPSTREAM.md`）。
6. **大型依赖树 build VM 修补**（`packages/dynamic-apps-core/src/build.ts`、
   `packages/dynamic-apps-builder/cli/apps-builder.mjs`）：build VM `maxInodeCount` 提高到 `131072`；
   npm install 降低并发并增加重试；builder 超过 8MiB 的 bundle 分块写入；支持按包名匹配只读挂载
   宿主预安装 `node_modules`（`DYNAMIC_APPS_BUILD_PREINSTALLED_NODE_MODULES`）并跳过 install/build/prune。

## 3.1.x `deployApp` 已知问题复现与结论

- 上游 issue #5995（`@rivet-dev/dynamic-apps` 0.3.2 + `rivetkit` 2.3.29 对 Engine 3.1.1：
  `failed to upsert local runner config default: 404 Not Found`）根因是 2.x runner-config API 已被 Engine 3 移除。
  - 复现路径：上游 npm 0.3.2 仍锁 `rivetkit 2.3.29`；PR #307 将依赖升至 RivetKit 3.x 并删除 runner-config/serverless
    路径后该错误不再出现。
  - 本 fork 固定 `rivetkit 3.1.6` + `@rivetkit/engine-cli 3.1.6`（真实 Engine 3.1.6）实测 `deployApp`
    成功（见 `docs/research/F7-外部风险验证报告.md` S3/S0 证据；上游 e2e sanity `dynamic_apps_sanity_passed`）。
  - 未回退 2.x，未使用 npm `@rivet-dev/dynamic-apps@0.3.2`。
- 上游 issue #305（Engine 3 namespace create 拒绝 `display_name` 422）：PR #307 自托管创建只发送 `{ name }`，
  本 fork 实测自托管 Engine 3.1.6 创建 app namespace 成功。
- 上游 PR #309（`createNamespace: false`）：未包含；F7 默认 `createNamespace: true`，记录为后续项。
- 回滚：PR #307 无官方 rollback action；F7 宿主持旧源重部署并标 `[LIMITED]`。

## 复现命令

```sh
# 在 vendors/dynamic-apps（独立 lock/node_modules）
pnpm install --frozen-lockfile --ignore-scripts
pnpm build
pnpm check-types
pnpm check-boundaries
pnpm --filter @rivet-dev/dynamic-apps-core test
pnpm --filter @rivet-dev/dynamic-apps-builder test
pnpm --filter @rivet-dev/dynamic-apps test

# 上游真实 Engine 3.1.6 e2e sanity（本机本地真实 Engine 二进制，失败回退 Docker pull 502）
cd tests/e2e/dynamic-apps && npx tsx src/run.ts --sanity --fast
```

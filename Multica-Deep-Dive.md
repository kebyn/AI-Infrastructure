# Multica 深度技术文档

> **AI-native 团队任务管理、coding agent 协作编排、本地执行与自托管架构解析**
>
> 基于 Multica 官方仓库和官方文档整理：<https://github.com/multica-ai/multica>
>
> 稳定版本基线：lightweight tag `v0.13.0` 直接指向 source commit `35b54a3742bb51bdf5ffa688655367ec98044862`；当前 `main` 为 `d24fa0daa9b849655e02b049311dabf149512695`，与 release 不再重合；审校日期：2026-12-02。本轮复核以 `v0.13.0` 为最新正式 release；正文的稳定实现证据以该 tag 的 source commit 为准，`main` 只作为未发布主线观察。项目使用自定义 Multica License，许可证边界见第十一章。

![Multica v0.13.0 Workspace 概览：成员与 AI Agent 在同一工作区围绕 Issue、Project 与执行记录协作](https://raw.githubusercontent.com/multica-ai/multica/35b54a3742bb51bdf5ffa688655367ec98044862/apps/docs/public/images/docs/workspace-overview.webp)

> 图片来源：Multica 官方仓库 [`workspace-overview.webp`](https://github.com/multica-ai/multica/blob/35b54a3742bb51bdf5ffa688655367ec98044862/apps/docs/public/images/docs/workspace-overview.webp)，固定到 `v0.13.0` exact source commit；本仓库不复制该二进制文件。

---

## 目录

- [自动生成目录占位](#自动生成目录占位)

---

## 第一章：产品定位与证据边界

### 1.1 一句话定位

Multica 是一个 **AI-native 团队任务管理与 coding agent 编排平台**。它把人、Agent、Issue、Project、评论、执行记录和自动化放在同一个 Workspace 中，再把每次 Agent 执行调度到团队连接的 Runtime。

一句话概括：

> **Multica 在服务端保存协作状态和执行计划，在连接电脑的 daemon 中启动本地 coding agent CLI；它管理“谁因为什么工作、在哪个 Runtime 上执行”，但不提供通用执行 Sandbox。**

这个定位有三层含义：

| 层次 | Multica 负责什么 | 不负责什么 |
| --- | --- | --- |
| 团队工作层 | Workspace、Project、Issue、评论、状态、成员、Inbox | 不替团队定义验收标准，不自动判断 Issue 是否真正完成 |
| Agent 编排层 | Agent 配置、Skill、Squad、Autopilot、Task、Access、Runtime 绑定 | Agent 不是常驻进程，Squad 也不是同时启动所有成员的分布式执行器 |
| 本地执行层 | daemon 领取 Task、准备上下文、启动 provider CLI、流式回传记录 | 不提供 microVM、容器逃逸防护或宿主机文件系统安全边界 |

Multica 的核心产品价值不是“给模型一台隔离机器”，而是把 coding agent 变成有身份、负责人、上下文、历史和调用权限的团队协作者。实际命令仍由用户已经安装并登录的 Claude Code、Codex、Cursor 等 CLI 在 Runtime 所在机器执行。

### 1.2 适合的使用场景

| 场景 | 使用方式 | 形成的记录 |
| --- | --- | --- |
| 持续交付一项工程工作 | 把 Issue 分配给 Agent 或 Squad | Issue 时间线、状态、每次 Task transcript |
| 临时请 Agent 处理新信息 | 在 Issue 评论中 @Agent | 不改变负责人，新增一次 Task |
| 私人探索或快速提问 | Chat 中发送消息 | 私有 Chat session 与逐轮 Task |
| 周期性或事件驱动工作 | Autopilot 的 schedule、webhook、API 或手动触发 | Autopilot run，按模式可附带 Issue |
| 在现有聊天工具中调用 | 飞书/Lark、Slack、钉钉、企业微信 Channel | 外部会话映射到 Multica Chat 与 Task |
| 多角色协作 | 把 Issue 分配给 Squad | leader 评估、委派评论、成员 Task、父子 Issue |

### 1.3 不应混淆的边界

1. **Issue 不是 Task。** Issue 是持续存在的工作记录；Task 是某个 Agent 的一次执行。
2. **Agent 不是 Runtime。** Agent 是可复用身份与配置；Runtime 是一台连接电脑上的一种 provider 执行环境。
3. **Runtime 不是 Sandbox。** daemon 直接以其操作系统用户启动 CLI，默认继承该用户可访问的文件、凭据和网络。
4. **Squad 不是并行执行开关。** Squad 先运行 leader，由 leader 通过评论提及或子 Issue 委派成员。
5. **Task `completed` 不是 Issue `done`。** 前者只说明一次进程执行正常结束，后者表达团队对工作结果的最终状态判断。

### 1.4 本文的版本与证据规则

本文使用以下优先级：

1. `v0.13.0` source commit 中的数据库 migration、Go 服务端、daemon 和 provider adapter 源码；
2. 同一 commit 中的中文官方文档、`README.zh.md` 和自托管指南；
3. GitHub Release 元数据与 tag 类型；
4. 本文只以 `v0.13.0` release 为稳定证据；当前 `main@d24fa0daa9b849655e02b049311dabf149512695` 已领先 release，只作为未发布主线观察，不作为兼容承诺。

本文所有 GitHub 稳定行为链接都固定到 tag 或 40 位 exact commit，不使用浮动 `main`/`master` URL。官网路由适合日常阅读，但未来可能随发布更新；需要审计时应回到附录 E 的固定源码链接。

### 1.5 v0.4.22 到 v0.4.32 的累计变化

`v0.4.32` 包含此前两个补丁 release 的全部变化。与本文上一基线 `v0.4.21` 相比，和架构、执行或运维边界直接相关的增量如下：

| 累计变化 | v0.4.32 固定实现 | 落地边界 |
| --- | --- | --- |
| Saved Issue Views | 服务端保存命名 filter，支持 private/workspace visibility、scope、revision 与每用户 display preference | 这是看板查询与显示偏好，不改变 Issue 七状态或 Task 调度语义 |
| Oh-My-Pi Runtime | daemon 独立探测 `omp`，以 `provider=omp` 注册并复用 `pi` protocol family backend | 新增 Runtime identity，不额外增加自定义 Runtime protocol family |
| Task 内 daemon 诊断 | daemon-managed Task 可读取宿主 daemon `status`，`disk-usage` 被限制在该 Task 的工作区根与可见范围 | 诊断能力不是 Sandbox；Task 仍继承 daemon OS 用户权限 |
| Chat history | `multica chat history` 可回读 Web、飞书、企业微信和钉钉等非 Slack session 的服务端 transcript | 用于 resume 丢失后的上下文恢复；Chat 仍是用户私有会话 |
| Agent env 批量编辑 | UI 可粘贴或编辑 dotenv 风格多行内容，并对非法行、重复 key 和不可逆序列化值 fail closed | 保存目标仍是明文 `custom_env` JSONB，不因此成为 secret manager |
| 附件读取与交付 | proxy storage 可签发单附件、60 秒、intent-bound 下载 capability；企业微信可收发更多媒体 | capability URL 是短期 bearer credential；数据库与对象/volume 仍需一致备份 |
| Workspace teardown | 删除过程改为单事务、有界 keyset page、owner/task fence 和 10 秒 lock wait 上限 | 避免无限等待或提交半清理租户；失败会回滚并要求重试，不代表跨存储自动删除 Runtime 本地数据 |
| provider/权限修复 | 修复跨 Workspace project 更新、PR close intent 歧义、Reasonix per-task deny、Cursor MCP shape 与 resumed auth recovery | 这些修复收紧租户、工具与恢复边界，不放宽 Agent Access 或主机权限 |

`v0.13.0` 是本轮审校采用的最新正式 release；未发布主线和 tag-only 证据不反推为稳定能力。此前误把 E2B SDK 的 `b8029973...` 写成 Multica 主线提交，已在上一轮按 Multica 仓库真实分支头纠正；本轮 `main@d24fa0d` 领先于 release，不能再用 main 代表稳定契约。

### 1.6 v0.4.25/v0.4.32 执行与治理增量

以下变化来自 `v0.4.25` 与 `v0.4.32` 的 release commit，并作为当前 `v0.5.3` 基线继承的基础。它们改变了本地执行、Runtime 治理和插件生命周期，不能只把本轮升级理解成 UI 或 provider 数量变化。

#### DeepSeek Harness Runtime（`dsh`）

v0.4.32 新增 DeepSeek Harness provider，CLI/Runtime key 为 `dsh`，协议为其 ACP/stdio profile。安装前置条件是 Node.js 20+、`npm install -g @deepseek-ai/dsh`，以及安装 Multica profile（`dsh plugin --profile multica add <bundle>`）。daemon 只有在 `dsh --profile multica --probe` 成功时才注册 Runtime；仅 PATH 中存在裸 `dsh` 不足以通过 capability probe。

模型目录由 `dsh --profile multica --list-models` 提供，模型值使用完整的 `provider/model`（例如 `deepseek-official/deepseek-chat`）。执行前需要 `DEEPSEEK_API_KEY` 或 dsh 自己保存的认证；`MULTICA_DSH_PATH`、`MULTICA_DSH_MODEL` 可覆盖命令和默认模型。Skill 从 `.dsh/skills`（以及运行时允许的 `AGENTS.md`）发现。DeepSeek Harness 是当轮新增 family；重新按 `v0.4.32` 的 `SupportedTypes` 复核后，该 tag 实际已有 **23 个** protocol family（旧文档漏列 MCode 与 DIM），不是 21 个。Oh-My-Pi `omp` 仍是复用 Pi family 的独立 Runtime identity，不另造协议族。

#### 本地目录的 `in_place` 与 `worktree`

`local_directory` 仍是需要复用超大 checkout 时的逃生舱，不是普通 Git 仓库的首选。每个资源显式选择执行模式：

| 模式 | 并发与目录 | 分支/状态 | 失败与能力边界 |
|------|------|------|------|
| `in_place`（默认） | 同一真实目录一次只运行一个 Task；后续进入 `waiting_local_directory` | 直接使用当前分支、未提交和未跟踪文件；Multica 不自动 branch/stash/commit/push/PR | 不是隔离；目录锁只协调并发 |
| `worktree` | 同一 Git 目录的 Task 并发执行，各自使用 Runtime workspace 内的独立 worktree | 分支命名 `agent/<agent>/<task>`；保存时把未提交/未跟踪状态回放，结果由用户 review/merge/cherry-pick | 必须是至少有一次提交的 Git 仓库；运行时必须声明 capability，不满足即 fail-closed |

`worktree` 的 capability 双重校验发生在保存资源和 Task 实际领取时，不能用版本字符串推断能力。回放上限是 2000 个文件或 200 MiB；超过或无法忠实回放时 Task 失败而不退回原地执行。Task 中途失败也会把已经产生的改动提交到 `agent/<agent>/<task>` 分支；如果 commit 因 GPG 签名或其他原因失败，worktree 会保留供人工救援，不会静默丢改动。没有产生改动的分支才会在清理时删除。

这是服务端强制的执行语义。只要仍存在 `worktree` 资源，就不能把服务端回滚到不认识 `execution_mode` 的旧版本：旧服务端可能忽略该字段，让没有 capability 的旧 Runtime 直接改写原目录，形成安全回退风险。

#### 路径、临时目录与 Codex 首轮超时

本地目录必须是已存在、可读写的绝对路径；系统根、用户根、`/etc`、`/var`、`/tmp`、`/usr`、`/opt` 等路径以及解析后落入这些范围的符号链接会被拒绝。daemon 工作区根的优先级是：`daemon start/restart --workspaces-root` > `MULTICA_WORKSPACES_ROOT` > 当前 profile 的 `workspaces_root` 配置；修改根不会迁移既有 Task 目录。

`MULTICA_AGENT_TEMP_BASE` 只适用于 Linux/macOS，必须是已存在且可写的绝对目录，无效时 Task 启动失败而不会回退到 `/tmp`。子工具可能在其下创建 AF_UNIX socket，因此要为路径长度留余量（Linux `sun_path` 上限 108 字节，macOS 104 字节）。

Codex 可用 `MULTICA_CODEX_FIRST_TURN_TIMEOUT` 提高首轮无进展等待；它必须严格小于 `MULTICA_CODEX_SEMANTIC_INACTIVITY_TIMEOUT`，相等也不安全，因为 semantic timer 先触发会跳过模型目录启动重试。`0` 保持默认行为，实际等待仍受总执行超时约束。

#### Runtime 权限与 provider 生命周期

private Runtime 的 owner-only 规则在 v0.4.25/v0.4.32 同时应用于 API 和 CLI：只有 Runtime owner 可以在其上创建/绑定 Agent；Workspace owner/admin 可以管理 Runtime 对象，但不能借管理权限绕过 owner-only 调用约束。只有 owner 能把 Runtime 改为 public，public 只放宽 Agent 绑定，不复制 CLI 登录凭据。

daemon 现在对不可运行的 CLI 做 fail-closed 诊断（例如格式错误、缺失解释器或 probe 失败），记录可修复原因而不是把原始 `exec format error` 泄漏给用户或反复领取 Task。Windows daemon 保留 npm/Volta/Vite Plus 生成的 `.cmd` 入口，并用 Job Object 归属 Codex 进程树，避免取消或退出后留下孤儿进程。

#### Private Skill Plugin V1

Private Skill Plugin 是静态 Skill 交付系统，不是 npm、Python、WASM、native 扩展或任意代码执行系统。必须同时打开 `plugins_v1` 和 `private_plugins_v1` feature flag；关闭基础 `plugins_v1` 会关闭全部 Plugin 管理 API。

最小 manifest 形态如下：

```json
{
  "api_version": "multica.plugin/v1",
  "kind": "Plugin",
  "metadata": {
    "key": "dev.example.release-notes",
    "version": "0.1.0",
    "name": "Release Notes",
    "publisher": "example.internal"
  },
  "contributions": [{
    "type": "agent.skill.v1",
    "path": "skills/release-notes/SKILL.md"
  }],
  "requested_capabilities": ["agent.skill.contribute"]
}
```

V1 只接受静态 UTF-8 `SKILL.md`，拒绝未知字段/能力、符号链接、可执行文件、二进制、包管理 manifest、install/build hook、未声明路径和超限归档。`multica plugin validate`/`pack` 可在本地生成确定性 ZIP，但 Server 上传后会完整复验，CLI 成功不等于授权。

安装、升级、Binding、回滚和卸载需要 Workspace `owner`/`admin`。安装先进入 disabled 的 Private/Unverified 状态；Plugin 本身不授予工具或网络权限，有效能力是 Kernel Policy、Agent tool permission、Plugin Grant、Binding 与 actor approval 的交集。版本与 artifact 不可变，同 key/version 的不同内容冲突，历史 Task 保留 pinned Execution Manifest；每 Workspace 当前最多 100 个 private release、256 MiB validated artifact。Plugin 不包含 remote MCP、Secrets、network grant、Git/HTTP registry、install hook、UI/automation contribution 或 publisher verification。

#### 其他 v0.4.25/v0.4.32 运维行为

- Runtime GC 不再删除 Task history；只清理满足 TTL 的 worktree、artifact、repo cache、Hermes memory/session store，正在运行的 Task 永不触碰。
- Hermes 的 `state.db` 按 conversation 建立持久 session，Task 结束后仍可 resume；daemon 会报告实际读取的 `HERMES_HOME`，并把 Hermes memory 与 transcript 分开按 TTL 回收。
- MCP/Skill 传递继续由 provider capability 决定：ACP provider 在 session/new 和 resume 时传递 MCP，远端 transport 缺少 capability 时丢弃并告警；Skill 仍只是内容，不改变无 Sandbox 的宿主机边界。
- Issue 重新指派或改状态可以选择跳过新 run；修复了同一 Issue 的重复 self-assignment，不能把一次 UI 更新误解为隐式取消已有 Task。

### 1.7 v0.4.27 到 v0.4.32 的执行与治理增量

`v0.4.32` 的 release notes 还包含一组直接影响重试、Skill、插件、执行根和 Workspace 管理的收紧项。它们属于稳定 tag 的发布内容，但不应被解释成 Multica 提供了通用 Sandbox：

| 变化 | v0.4.32 行为 | 落地边界 |
| --- | --- | --- |
| Manual rerun | manual rerun 不再先取消仍在运行的 in-flight agent run；操作会保留原 run 的状态并创建新的执行请求 | 这是重试编排语义，不是同一目录可安全并发；`in_place` 仍由目录 mutex 串行化 |
| Issue 创建窗口 | 服务端对 recently created Issue 的时间窗口做强制校验，过期或超出窗口的创建请求会被拒绝 | 窗口校验是反滥用/一致性约束，不改变 Issue 七状态，也不能替代业务审批 |
| runtime-local Skill | Runtime-local Skill sync 会跳过 binary supporting files，只同步可审计的文本/资源文件 | 过滤发生在同步边界；daemon 仍以本机用户权限运行，不因此获得文件隔离 |
| Plugin immutable version | Plugin artifact 按 immutable version 绑定；相同 key/version 的不同内容不能覆盖已安装版本，历史 Task 保留 pinned execution manifest | 版本不可变不等于 publisher trusted；仍需 `plugins_v1`、`private_plugins_v1`、Binding 和 actor approval |
| Custom provider | `pi` 和 `opencode` daemon 可连接 custom provider；provider endpoint 与认证由 Runtime 配置提供 | custom provider 只是连接形态，不会把第三方 endpoint 变成 Multica 托管服务或 Sandbox |
| Execution-root fencing | daemon 在 live execution 上 fence env-root reset，并为每个 Task 独占 claimed env root（an exclusively claimed env root） | fencing 防止旧 Task 的清理覆盖新 Task；工作目录仍继承 daemon OS 权限 |
| Workspace seats | Workspace owner/admin 可以增加 workspace seats，seat 计数与成员/Agent/Runtime 权限分别治理 | seat 扩容不自动授予 Agent Access，也不改变 Runtime owner-only 规则 |

这些变化主要是正确性和治理修复，不应扩写成新的 provider 协议族或隔离能力。升级后应专门回归 manual rerun、并发 Task 的 env-root 回收、binary Skill 过滤、同 key/version 插件冲突和 workspace seat 权限。

### 1.8 v0.4.33 到 v0.4.40 连续增量

这些 release 必须连续分层阅读；当前 `v0.5.3` 继承 v0.4.33-v0.4.40 的变化，但后续修复可能改变前一版刚引入的超时或生命周期语义。

| 领域 | v0.4.33-v0.4.40 稳定行为 | 运维与权限边界 |
| --- | --- | --- |
| Plugin Public API v1 | v0.4.33 建立全局版本化 Public API v1、隔离 hosted plugin surface，并提供 durable scheduled hooks；示例包含 schedule/action/panel 类集成 | Public API、私有 Skill Plugin 与 hosted surface 是不同信任面；schedule hook 必须经过服务端授权、幂等与审计，不能因插件已安装就获得任意 daemon/宿主权限 |
| provider | v0.4.33 新增 ZeroClaw ACP；v0.4.37 新增华为云 CodeArts `codearts run`，支持模型发现、session resume、MCP 和 local Skill。连同此前已进入源码但旧文档漏列的 MCode、DIM，`SupportedTypes` 现为 **25 个 protocol family**；Oh-My-Pi 仍是复用 Pi 的独立 identity | CodeArts 自定义 provider 即便在 TUI 可用，`run`/`models`/`serve` 仍需 `CODEARTS_CLI_AK`/`CODEARTS_CLI_SK`；ZeroClaw/CodeArts 的引入不改变“daemon 本机执行、没有通用 Sandbox”的边界 |
| local dev environment | v0.4.33 把本地开发环境登记为带 manifest 的命名对象，以 `make up/status/list/down/destroy/gc/env-exec` 分解生命周期，并按占用情况分配端口、数据库、profile | 这是 Multica 仓库贡献者的开发环境编排，不是用户 Task 的 Sandbox。`down` 保留数据，`destroy` 才消费数据库、profile、workspaces、Desktop userData 与 slot；失败保留 manifest 供重试 |
| Runtime / Task claim | claim 时再次按 workspace 与 runtime ownership/access 校验，非 owner 看不到 private Runtime；Squad 活动按 Task provenance 授权；runtime process tree 的 ownership 扩展到所有 backend | 服务端角色仍不能绕过 private Runtime owner；CLI token 被拒绝时应停止 Task，而不是把 task-bound token 当成登录 token 反复认证 |
| 排队与长任务 | v0.4.33 先提供默认 `2h` 的 `MULTICA_TASK_QUEUED_TTL`；到 v0.4.37，queued Task 只有在 Runtime 心跳缺席超过 `MULTICA_RUNTIME_RECONNECT_GRACE` 且自身也排队至少这么久时才失败，单纯因 Runtime 忙而排队不会过期。agent idle/tool watchdog 扩展到可容纳最长两小时的长步骤 | 不应再把“入队满 2h 必失败”当作 v0.5.3 契约；离线宽限默认 `3h`，低于 `150s` 会被 clamp。绝对 `agent_timeout=0` 仍表示不设墙钟上限，活性由独立 watchdog 与 heartbeat 管理 |
| daemon / session | daemon 为全部 backend 管理进程树，OpenClaw timeout 会完整终止；Desktop 可恢复意外停止的 daemon；Pi/Oh-My-Pi 在 workdir 变化后保留 session，Codex thread setup 使用更宽的 handshake budget | 自动恢复不能保证外部 CLI 或其子进程可重入；升级后要用真实取消、崩溃和 resume 场景验证进程树与 session continuity |
| Channel / 客户端 | `/new`、`/clear` 建立 durable conversation boundary；多副本自托管时 WeCom reply 路由到持有 bot socket 的 replica，并记录未投递原因；移动端补齐 iPad 与紧凑 Issue 状态显示 | Channel session 与 Web Chat transcript 的恢复边界仍不同；WeCom relay 解决副本归属与可观测性，不替代外部平台的 delivery guarantee |
| Skill 与性能 | local Skill 可从 folder、`.skill`、`.zip` 导入并先预览/检查冲突；Skill listing 改为 metadata-only、下载按 stall timeout，并批量加载所需文件 | ZIP/目录输入仍要按既有内容校验；启动更快不扩大 Skill 的工具、网络或文件权限 |

v0.4.40 的 server 继续沿用主 HTTP listener 的 read-header/idle timeout，并减少 database-sampled metrics 和大 Workspace 的逐行 status/Skill 查询。它们改善阻塞连接与查询成本，不改变 API 的认证、Workspace 租户边界或任务完成语义。

### 1.9 v0.4.38 到 v0.4.40 连续增量

v0.4.38-v0.4.40 的 release notes 重点是执行记录保真、长任务可靠性、读路径扩展和集成修复。它们都被当前稳定版继承，但没有把 Multica 变成隔离执行平台：daemon 仍在宿主机上以其 OS 用户启动 provider CLI。

| 版本/领域 | 稳定行为 | 运维与兼容边界 |
| --- | --- | --- |
| v0.4.38：Task 记录与 Runtime | Agent task records 在 API/UI 中更名为 runs；hidden/private Runtime 的 presence、列表和权限状态保持真实，不再因过滤导致“看不见” | 这是命名和可见性保真，历史 Task/run ID 仍需兼容；private Runtime 仍受 owner-only 绑定与调用规则约束 |
| v0.4.38：workflow 与 Skill | workflow comment scan 的决策归属修复；built-in skills 合并为 platform skill | workflow 触发仍须经过原有授权和审计；platform skill 只是交付/版本整理，不授予工具、网络或文件权限 |
| v0.4.38：WebSocket claim | WebSocket claim polling 的等待窗口放宽到 3 分钟，降低短暂网络抖动造成的重复领取/失败 | 该窗口不是 Sandbox 或无限重试；Runtime heartbeat、Task 状态机和取消语义仍独立生效 |
| v0.4.39：读路径与 Autopilot | 引入 read replica 路由，daemon workspace-sync 使用只读路由；Autopilot subscriber 不再订阅并触发自己的 trigger creator | 读副本必须满足复制延迟和一致性监控；subscriber 修复只影响触发去重，不改变 run_only/create_issue 的输出模式 |
| v0.4.39：会话与兼容字段 | session 过期后回登录；daemon preparation fields 保持向后兼容 | provider 登录仍由 Runtime owner 管理；旧 daemon 可安全读取新增 preparation 字段，但不应据此跳过 capability probe |
| v0.4.40：MCP 与仓库缓存 | MCP server 配置/管理路径修复；repo cache checkout 前先导入 shallow cache base，减少冷启动和错误 checkout | MCP endpoint/凭据仍属 Agent 配置的 secret 面；repo cache 只优化传输和 checkout，不改变 workdir 权限或代码审查责任 |

升级后至少回归：runs 与旧 task 记录的查询/链接、private Runtime 在不同角色下的列表与 claim、workflow comment 决策、platform skill 绑定、3 分钟 claim polling、read-replica 延迟下 workspace-sync、Autopilot 自触发防护、session 过期重新认证、旧 daemon 读取 preparation fields，以及启用 shallow repo cache 的首次 checkout。

### 1.10 v0.4.41 到 v0.4.44 生命周期与客户端增量

| 领域 | v0.4.41-v0.4.44 最终稳定行为 | 运维与兼容边界 |
| --- | --- | --- |
| Issue lifecycle | 七个 built-in status key 与 custom status key 继续作为具体列；通用分组归一为 `unstarted`、`started`、`done`、`closed` 四类 lifecycle | category 用于跨自定义状态的分组/查询，不抹掉具体 key，也不允许仅凭 category 推断 backlog parking、PR close 等特殊行为 |
| Triage | Triage 从 status key 分离到 nullable `issue.triage_state`，当前唯一值为 `pending`；Triage 没有 executor，自动指派、普通 assignee route、rerun/quick action 不启动执行，用户显式 @Agent/@Squad 仍可对话 | release 过程中的 reserved `triage` status key 方案已撤回；migrations 475-477 最终为空，490 只清理曾跑过主线迁移的约束，自定义 `triage` key 不等于 Triage |
| run 统计 | activity 分开保存 completed、failed、cancelled；success rate 只以 completed/(completed+failed) 计算，cancelled 不再伪装成成功；daemon 记录 Task phase latency | 跨版本 dashboard 百分比不可直接合并；应同时保留四个计数和窗口，`unreported` usage 也要区别于零用量 |
| Codex usage/thread | cancelled turn 的 usage 被保留；`reasoning_output_tokens` 已包含在 output total 时不再重复计费；thread ID 读写同步，rollout 扫描绑定 canonical thread owner | 费用/用量报表会因去重而变化；resume、sub-agent 和并发 notification 必须按 thread ID 隔离，不能按最新 rollout 文件猜归属 |
| Channel | DingTalk 增加 contextual quote reply 与收到/Done/cancel lifecycle reaction；Lark bind session 跨 replica 共享，QR 遵守 `expires_in` 的完整一小时窗口 | DingTalk/WeCom/Telegram 是 community-maintained、无官方 SLA；Lark 共享状态仍依赖 Redis/部署配置，不能把 reaction 当作最终执行成功凭证 |
| Desktop | macOS/Windows/Linux Desktop、内置 daemon、workspace tab 与自托管 `desktop.json` 进入稳定文档；`dsh` 支持 self-hosted Desktop，导航历史和 daemon 恢复继续修复 | Desktop 自带 CLI profile 与终端 profile 隔离；自托管必须提供可达的 API/WebSocket/TLS，自动更新和平台签名策略需独立验收 |
| migration 兼容 | lifecycle rollout 支持 legacy 与新 category 混存并归一；Triage column 无 default/无 backfill，CHECK 先 `NOT VALID` 再单独 validate；恢复 unique migration prefix | migration 469 是 forward-only 历史点，478 扩大兼容后再收敛；不得在生产手工重写 status key，backend 先于需要新协议的客户端发布 |

v0.4.41 还补充 Task history usage、CLI issue JSON fields 与 Autopilot actor 归属；v0.4.42 增加 inline run 视图、并发拒绝分类和 Lark 上下文修复；v0.4.43 增加取消 actor、usage 未上报区分、Redis cluster client 与 Desktop 导航；v0.4.44 最终收敛上述 lifecycle、Triage、用量和迁移语义。Release 中曾提交又撤回的 reserved Triage key 不能作为最终稳定结论。

### 1.11 v0.5.0 到 v0.5.3 连续增量

v0.5.x 是新的 minor 线。四个 release 以连续补丁节奏发布，产品合同（25 种 protocol family、七个 built-in status key、四类 lifecycle、Triage 独立 `triage_state`、附录 C 默认超时）经在 `v0.5.3` peeled commit 复核均未改变；以下是会直接影响协作语义、集成与运维的增量：

| 版本/领域 | 稳定行为 | 运维与兼容边界 |
| --- | --- | --- |
| v0.5.0：会话与 i18n | UI 会话改为滑动过期，不再强制 30 天重新登录；新增 French locale 与设计系统 workbench | 滑动过期改变安全基线里的“最长会话年龄”假设；合规要求固定窗口的自托管方需自行复核 session 实现 |
| v0.5.0：provider 门槛 | OpenCode 最低版本提升到 `1.1.54`（修复可写满宿主磁盘的 pre-fix 构建）；`hermes` shutdown 加界，逃逸的 pipe holder 不能卡死一个 turn；Grok prompt-budget 停止被如实报告为失败 | 升级前必须统一 Runtime 上的 OpenCode 版本；版本探测失败按 fail-closed 处理，不降级为“CLI 缺失” |
| v0.5.0/v0.5.1：WeCom/Telegram | WeCom 出站按官方 published rate 限速并保留一次 throttle 重试；Telegram 保证跨 replica/restart/retry 每个 turn 只回复一次；WeCom 长答案分片发送而不是丢失 | 限速与去重是投递可靠性修复，不是新的 delivery SLA；社区维护 Channel 的无 SLA 边界不变 |
| v0.5.1：comment steering | comment steering 功能在 release 过程中被撤回，不随 v0.5.1 发布；“保留活动 task intent”的修复经两次 revert 后保留 | 与 reserved Triage key 同类：release 中提交又撤回的能力不能写成稳定合同 |
| v0.5.1：OpenCode 2.x | daemon 支持 OpenCode 2.x runtime | 与 v0.5.0 的 `>=1.1.54` 下限叠加；1.x/2.x 混合 fleet 要分别探测验证 |
| v0.5.2：Issue 语义 | duplicate-mark 列与可追溯的重复标记（原始 Issue 一键可达、状态选择器标记）；带自定义属性原子创建 Issue | duplicate 是人工标记的协作状态，不改变七状态/lifecycle；原子创建用于 API/自动化，不引入新状态机 |
| v0.5.2：执行与恢复 | daemon 对 task start acknowledgment 加 fence 并重试（LANX-3）；worker 回复时唤醒 guest squad leader；可向进行中的 Claude Code/Codex run 追加消息 | ack fencing 修复的是启动确认丢失，不改变 Task 状态机；追加消息是对话输入，不重启 run |
| v0.5.3：移动端与媒体 | 移动端 Simplified Chinese 本地化；Telegram 收发图片、视频和文件；全窗口附件查看器分页浏览 | 媒体走既有附件存储与 capability 边界；查看器是 UI 能力，不改变附件下载 capability 的短期授权语义 |
| v0.5.3：Agent 执行 | Antigravity 流式 live tool-execution events；Grok 支持 Grok Build ACP 的 live-run steering；LLM 侧新增 `MULTICA_LLM_DISABLE_THINKING` 环境变量 | 两者都是 provider 行为增强，不新增 protocol family（`SupportedTypes` 仍为 25）；thinking 开关影响计费/延迟口径，压测和成本报表要记录取值 |
| v0.5.3：PR 完成语义 | Issue 关联 PR 的完成判定收敛为“只有 closing keyword 才在 PR merge 时完成 Issue”；cache 写入计入 hit rate；resumed Claude session 有 per-run usage | 依赖“PR merge 即完成”的自动化会失效，升级后要按 closing keyword 重建验收；hit rate 口径变化使跨版本缓存命中率不可直接比较 |
| v0.5.3：thread 与 TLS | thread 回复按发送时间而不是触发时间排序；自托管对不可信 TLS 证书给出解释，并支持通过 Helm 信任私有 CA | 排序口径变化会影响既有 thread 审计导出；私有 CA 信任只作用于部署层，不改变 daemon 本机证书校验责任 |

升级到 v0.5.x 后至少回归：OpenCode 最低版本探测与 2.x 混合 fleet、WeCom 限速/分片与 Telegram 去重、duplicate 标记与原子创建、task start ack fence、向进行中 run 追加消息、PR closing-keyword 完成判定、cache-write hit rate 口径、resumed session usage 报表与 thread 排序。

### 1.12 v0.6.2 稳定增量与迁移边界

`v0.6.2` 于 2026-10-13 发布，tag object 为 `0854695681139a5b0dce03aaf3583752a65409ed`，peeled source 为 `7ab92d7622ecd81d179a8d83ae2dea74835a5069`。本版 release notes 的变化集中在集成可靠性、宿主兼容和诊断，不改变本文对 Issue/Task、Runtime 权限或“默认无 Sandbox”的基本判断：

| 领域 | v0.6.2 稳定增量 | 升级边界 |
| --- | --- | --- |
| Channel 与通知 | 清除 Lark typing 状态；企业微信 Issue 通知以实际 acting agent bot 发送 | 复测多副本、重试、机器人身份和消息去重；不能把通知送达当作 Task 终态 |
| 宿主与 API | Windows host 临时目录保留；未分类服务错误不直接暴露 raw `500`；增加 wakeup diagnostics 和 workspace search | Windows daemon、错误映射、日志脱敏和搜索权限需要回归；错误码变化可能影响客户端重试策略 |
| Provider 与恢复 | 检测 ChatGPT.app 中的 Codex；Pi MCP delivery；Codex resume worktree；CodeBuddy startup 与 daemon recovery 修复 | 这些是 provider/daemon 集成行为，不新增 protocol family，也不替代 Runtime 主机隔离；resume 必须验证 worktree、凭据和未完成 Task |
| 模板与 CLI | 增加 Kimi Code CLI template 等 provider 配置更新 | provider 可用性仍以 CLI 版本、登录态和 capability probe 为准，不把模板存在写成服务端保证 |

Release notes 未把上述修复描述为数据库 migration 或 API schema breaking change；生产升级仍应先在 staging 执行 Channel 通知、Windows 临时目录、服务错误、Codex resume、Pi MCP、CodeBuddy 启动和 daemon 重启回归。`v0.6.2` 的新 provider/诊断能力不扩大 Multica 的 Sandbox 边界，执行过程仍继承 daemon OS 用户可访问的文件、凭据和网络。

### 1.13 v0.7—v0.13 稳定增量与升级边界

`v0.13.0@35b54a3742bb51bdf5ffa688655367ec98044862` 是 lightweight tag。相对 `v0.6.2`，中间经过 v0.7—v0.12 多个 feature release；下面只列会改变产品契约、权限或部署形态的变化，旧章节仍作为 v0.6.2 历史实现证据：

| 版本线 | 稳定变化 | 升级与验证边界 |
| --- | --- | --- |
| v0.7 | Qoder Cloud Agent 作为 managed runtime；workflow owner-based 编辑/删除权限；`issue list --property` 比较运算符；Kiro running turn steer；structured claim decision 记录 | 新增 runtime 与权限模型需要重放 owner/成员/guest 组合；Cloud runtime 不等于本地 daemon 隔离 |
| v0.8 | ZCode protocol family；Issue status 跟随 workflow（含 Default）；企业微信二维码建 bot 与运行步骤展示；private projects；Squad handoff picker；Connected Apps 重构（team accounts/per-agent apps）；Environments 页面与 `.multica/environments.toml` | protocol family、private project ACL、Squad handoff 和 Environments 都会改变可见性与执行入口；必须按 workspace/project/agent 三层回归 |
| v0.9 | Inbox 确认删除；Agent Idle 过滤；Environment stop/restart/start/logs；主题商店与社区主题（beta） | 删除与日志读取是高风险操作，需验证 owner/admin 权限、审计和跨副本一致性；主题不改变数据边界 |
| v0.10 | View create/update/duplicate/delete；Inbox 按“轮到谁”分组并支持 snooze；内容字号；GitHub installation control；wakeup 空 claim 重查；usage pricing 更新 | View/Inbox 状态与 URL、通知和权限绑定；GitHub 安装校验失败会阻断绑定 |
| v0.11 | 原生微信 IM channel；GitLab MR system hook；Autopilot webhook payload conditions；Inbox 每 workspace 保留最新 2000 条；doc/folder 删除限制为 creator/admin；CLI inbox 管理 | 新 channel 与 webhook 条件会改变事件入口；2000 条上限是保留策略，不是审计归档 |
| v0.12 | Guest role 限定到 shared projects；Free workspace 成员上限（排除 guest）；live connection 重新鉴权；混合 Issue 更新原子化 | guest 与计费/席位模型变化会影响邀请、可见性和 API；升级前核对 workspace plan |
| v0.13 | Issue blockers/relations（blocked by / blocking / duplicates）与依赖完成后自动 wakeup；Squad direct member handoff；Apps 每月 tool-call 限额（按 plan/seats）；Runtime visibility 编辑；chat steer via ACP；Apps 页面重构；doc 讨论 @agent | Issue 关系与 wakeup 是数据模型/调度契约变化，需要迁移与回滚验证；Apps 限额和 runtime visibility 改变配额与权限面 |

升级到 `v0.13.0` 的最低验证集：Issue relations/blockers 与自动 wakeup、Squad direct handoff、Apps 限额与 team account、Runtime visibility、guest/private project ACL、Inbox 保留与删除、Environment 生命周期、daemon/CLI 版本一致性和许可证文本。`v0.13.0` 仍是自定义 Multica License；`main@d24fa0d` 的后续实现不计入本次稳定承诺。

---

## 第二章：核心对象模型

### 2.1 十三个核心对象

| 对象 | 所属范围 | 核心职责 | 关键关系 |
| --- | --- | --- | --- |
| Workspace | 顶层租户边界 | 容纳成员、工作、Agent 和共享设置 | Project、Issue、Agent、Skill 等均归属于一个 Workspace |
| Project | Workspace | 组织共同目标下的 Issue，提供描述和仓库/目录资源 | 一个 Issue 最多属于一个 Project |
| Issue | Workspace/Project | 保存目标、讨论、负责人、状态和历史 | 可分配给 member、Agent 或 Squad；可形成父子关系 |
| Agent | Workspace | 保存身份、指令、模型、Skill、Access 和执行配置 | 绑定一个 Runtime；每次触发生成 Task |
| Runtime | Workspace | 表示一台连接电脑上的某个 provider 或自定义协议实例 | daemon 注册；Agent 和 Task 通过 `runtime_id` 绑定 |
| Task | Workspace | 记录 Agent 的一次具体执行及其状态、消息、用量和结果 | 由 Issue、评论、Chat 或 Autopilot 触发，在一个 Runtime 执行 |
| Skill | Workspace | 保存可复用的 `SKILL.md`、脚本、模板和参考资料 | 可挂载给多个 Agent，后续 Task 获取其内容 |
| Squad | Workspace | 由 leader Agent 协调多名 Agent 或成员 | 分配后先触发 leader，再由 leader 委派 |
| Autopilot | Workspace | 保存 Runbook、执行方、触发器和输出模式 | schedule/webhook/API/manual 生成 run 与 Task/Issue |
| Chat | 用户私有会话 | 提供不依附 Issue 的一对一多轮交互 | 每条输入产生 Task，尽量延续同一 CLI session |
| Channel | Workspace 集成 | 把外部聊天消息映射到 Multica Chat/命令 | 支持飞书/Lark、Slack、钉钉、企业微信 |
| Inbox | 人类成员 | 汇总分配、提及、评论、失败和自动化通知 | 只服务人类；Agent 不读取 Inbox，`@all` 不包含 Agent |
| Member | Workspace | 以 owner/admin/member 角色参与协作和管理 | 工作区角色与 Agent Access 是两套权限轴 |

### 2.2 对象关系图

```mermaid
flowchart TB
    Workspace["Workspace<br/>tenant and collaboration boundary"]
    Member["Member<br/>owner / admin / member"]
    Project["Project<br/>goal and resources"]
    Issue["Issue<br/>work record"]
    Agent["Agent<br/>reusable identity and config"]
    Skill["Skill<br/>reusable method and files"]
    Squad["Squad<br/>leader and roster"]
    Runtime["Runtime<br/>machine plus provider"]
    Task["Task<br/>one execution"]
    Chat["Chat<br/>private conversation"]
    Autopilot["Autopilot<br/>runbook and triggers"]
    Channel["Channel<br/>Lark / Slack / DingTalk / WeCom"]
    Inbox["Inbox<br/>human notifications"]

    Workspace --> Member
    Workspace --> Project
    Workspace --> Issue
    Workspace --> Agent
    Workspace --> Skill
    Workspace --> Squad
    Workspace --> Runtime
    Project --> Issue
    Project -->|"resources and context"| Task
    Issue -->|"assign or mention"| Task
    Chat -->|"message"| Task
    Autopilot -->|"schedule / webhook / API / manual"| Task
    Channel --> Chat
    Agent -->|"configured on"| Runtime
    Agent -->|"uses"| Skill
    Squad -->|"leader delegates"| Agent
    Task -->|"runs on fixed target"| Runtime
    Task -->|"progress and result"| Issue
    Member --> Inbox
    Issue -->|"notifications"| Inbox
```

这张图中最重要的分离是：**协作对象保存在服务端，执行发生在 Runtime，Task 把二者连接起来。** Workspace 是数据边界，但不是 daemon 主机上的操作系统权限边界。

### 2.3 Workspace 与 Project

Workspace 是顶层隔离范围。成员、Issue、Project、Agent、Skill、Runtime、Autopilot 和执行记录都带 Workspace 归属。成员切换 Workspace 只改变当前视图，不会移动数据。

Project 是组织层而不是执行器：

- Project 描述会进入其中 Task 的上下文；
- Project 可以绑定 Git 仓库或指定 Runtime 上的本地目录；
- Project lead 可以是成员或 Agent，但设置 lead 不会自动触发 Agent；
- Project 状态与其 Issue 状态彼此独立；
- 本地目录资源会被直接修改，因此会引出目录锁和更强的安全风险。

### 2.4 Issue status key、四类 lifecycle 与 Triage

`v0.5.3` 继续保留七个 built-in status key，同时允许 Workspace 管理自定义 status key：

| 状态 | 产品语义 |
| --- | --- |
| `backlog` | 暂不启动；已分配 Agent/Squad 的 Issue 离开 backlog 后才触发 |
| `todo` | 工作已明确，等待开始 |
| `in_progress` | 正在处理 |
| `in_review` | 已有结果，等待检查 |
| `done` | 已完成 |
| `blocked` | 暂时无法继续 |
| `cancelled` | 不再继续，但保留记录 |

每个 key 都归入四类 lifecycle；current API/UI 会把 legacy category alias 归一到下表：

| Lifecycle category | Built-in key | 通用含义 |
| --- | --- | --- |
| `unstarted` | `backlog`、`todo` | 尚未进入执行阶段 |
| `started` | `in_progress`、`in_review`、`blocked` | 已开始但未形成终态 |
| `done` | `done` | 成功关闭 |
| `closed` | `cancelled` | 非成功关闭 |

具体 key 与 category 必须同时保留。自定义 `qa` 可属于 `started`，但不能因此被改写成 `in_review`；archived status 上的既有 Issue 仍要显示原名称、颜色和 category。兼容 rollout 接受 legacy `backlog/todo/in_progress/in_review/blocked/cancelled` category storage，并通过 `issue_status_category()` 归一到四类；显式 lifecycle 分组和旧 wire bucket 还要按客户端版本区分，不能在数据库里盲目全表改 key。

Multica **没有强制的 Issue 状态转换图**。成员和 Agent 可以在有权限且目标 key 有效时直接切换；常见的 `todo -> in_progress -> in_review -> done` 是协作约定，不是 API transition graph。不过 category 现在会驱动通用的分组、terminal 判断、GC/recovery prefilter 等逻辑，具体 key 仍承载 backlog parking、PR close 等特例，二者不能互相替代。

服务端也不会因为 Task 开始或完成就一般性地自动推进 Issue。固定版本存在两个明确的系统例外：

- 最后一条活动 Task 失败且没有后续重试时，`in_progress` 可回到 `todo`；
- 带关闭意图的关联 GitHub PR 合并，且没有其他 open/draft 关联 PR 时，Issue 可变为 `done`。

因此，**Task 完成不等于 Issue 完成**。应由 Agent 按指令把交付推进到 `in_review`，再由人类或既有集成确认 `done`。

Triage 不是第五种 lifecycle，也不是 `status='triage'`。它存于独立的 nullable `issue.triage_state`，v0.5.3 唯一允许值为 `pending`：status、assignee、project、priority 与 labels 是 triager 尚未接受的 proposal，`parent_issue_id` 在 Triage 中禁止写入。Triage 没有 executor，因此从 Issue 派生的 assignee/Squad leader、普通 comment route、manual rerun、quick action 或 automatic retry 不得启动 run；成员显式 @Agent/@Squad 或回复 Agent 则仍是一次主动对话，可以执行。

release 过程中曾出现“保留 `triage` status key”的迁移草案，但最终 tag 已撤回：475-477 migration 为空，490 只删除曾在开发/主线数据库执行过的 reservation constraint。Workspace 已有或新建的 custom status key `triage` 继续是普通 status，绝不能用它判断 `triage_state`。

### 2.5 Issue 的父子关系

父 Issue 保存整体目标，子 Issue 独立拥有负责人、状态和执行记录。父子状态不会简单级联：子 Issue `done` 不会直接把父 Issue 标记为 `done`。

子 Issue 可以设置 stage。某一 stage 的子 Issue 全部进入 terminal lifecycle（`done` 或 `closed`；built-in 例子是 `done`/`cancelled`）后，系统向父 Issue 发出协调信号；若父负责人是 Agent 或 Squad leader，会触发它重新综合结果、推进下一阶段或把父 Issue 移到 `in_review`。这是一条 **通知与再评估链路**，不是自动完成链路。

### 2.6 Saved Issue Views

`v0.4.32` 可把当前 Issue filter 保存为命名 view。服务端对象记录 `scope_type`、可选 `scope_id`/`scope_variant`、`visibility`、版本化 `query`、初始 `display` 与乐观并发 `revision`：

- Workspace 与 Project view 可按 members/agents 变体限定范围；My Issues view 可按 assigned/created/involved/any 变体保存，但必须保持 private；
- `query` 是共享查询定义，`display` 只作为首次打开的布局、分组、排序和卡片字段种子，之后由每个用户的 preference 覆盖；
- private view 只属于 owner，workspace view 可供成员发现；共享 view 不等于允许绕过 Workspace membership 或资源权限；
- 删除 Project、移除 Member 或删除 Workspace 时由应用事务清理关联 view，不能假设数据库外键 cascade 会代替生命周期代码。

Saved view 只保存“如何看 Issue”，不会冻结结果集，也不会增加新 Issue 状态。打开时仍按当前数据和权限求值。

---

## 第三章：从触发到结果的完整执行链

### 3.1 四类触发入口

| 入口 | 触发语义 | 是否依附 Issue | 是否改变负责人 |
| --- | --- | --- | --- |
| Issue 分配 | Agent/Squad 持续负责；非 backlog 时创建 Task | 是 | 是 |
| 评论提及或回复路由 | 处理本条新信息，可一次提及多个目标 | 是 | 否 |
| Chat/Channel 消息 | 每条输入触发一轮 Agent 执行 | 否 | 不适用 |
| Autopilot | schedule、webhook、API 或手动运行 Runbook | 取决于输出模式 | 取决于输出模式 |

Agent 不会自己轮询看板决定开工。每次执行都必须能追溯到明确触发源，并产生一条独立 Task 记录。

### 3.2 端到端时序

```mermaid
sequenceDiagram
    participant U as Member or External Trigger
    participant S as Multica Server
    participant DB as PostgreSQL
    participant WS as WebSocket and Polling
    participant D as Runtime Daemon
    participant CLI as Agent CLI
    participant W as Local Workdir

    U->>S: assign Issue, mention, Chat, or Autopilot trigger
    S->>S: authorize Workspace and Agent Access
    S->>DB: create Task with agent_id and runtime_id
    S-->>WS: notify target Runtime of queued work
    WS-->>D: task available
    D->>S: claim Task for its Runtime
    S->>DB: queued to dispatched
    D->>D: prepare context, Skill, env, MCP, and workdir
    D->>S: mark running and pin session or workdir
    D->>CLI: launch provider adapter with prompt
    CLI->>W: read files, edit, and run commands
    CLI-->>D: streamed messages, tool events, usage, result
    D-->>S: progress and transcript events
    S->>DB: persist messages, usage, state, and result
    S-->>U: update Issue timeline, Chat, or Autopilot run
```

### 3.3 服务端的调度职责

触发发生后，服务端依次处理：

1. 确认用户属于 Workspace，且触发面允许这类操作；
2. 根据 Agent Access 判断调用者能否运行目标 Agent；
3. 读取 Agent 当时绑定的 `runtime_id`；
4. 把 Agent、Runtime、Issue/Chat/Autopilot、触发证据和上下文快照写入 Task；
5. 通过 WebSocket 通知目标 daemon，并保留轮询/心跳补偿路径；
6. 接受 daemon 的 claim、start、message、usage、complete/fail/cancel 更新；
7. 把状态和结果广播给 Web/Desktop/Mobile/Channel 客户端。

数据库里的 Task 自创建起就带 `runtime_id`。它不是“找任意空闲机器”的无目标队列。

### 3.4 daemon 的执行职责

daemon 运行在用户连接的电脑上，负责：

- 探测 PATH 中可用的 provider CLI 并注册 Runtime；
- 保持 WebSocket、心跳和轮询补偿；
- 只领取属于本 daemon Runtime 的 Task；
- 准备 per-task workdir、上下文文件、Skill、环境变量、MCP 和会话状态；
- 通过统一 adapter 启动 CLI 子进程；
- 标准化文本、工具调用、usage、session ID、错误和终态；
- 响应取消，结束进程树并回传最终状态。

服务端不代替 daemon 运行 shell 命令，也不会自动上传整个工作目录。不过 Agent 主动写回的代码片段、日志、评论、附件或结果会成为 Multica 服务端数据。

### 3.5 Runtime 固定绑定与不迁移语义

**Task 与目标 Runtime 固定绑定且不会自动迁移。** 如果 Agent 绑定在 laptop A 的 Codex Runtime，Task 就写入 A 对应的 `runtime_id`；A 离线后，Task 会等待 A 恢复或按规则失败，不会偷偷转移到 server B 的 Codex Runtime。

这个设计保护三类局部状态：

- 本地仓库、未提交文件和指定目录只存在于目标机器；
- provider CLI 的登录凭据和 session 文件属于该机器；
- Task 级 workdir 和 `CODEX_HOME` 可能只存在于原 daemon。

修改 Agent 的 Runtime 影响之后新建的 Task，不会重写已存在 Task 的目标。手动重试历史 Task 也优先保留原 Agent、Runtime、workdir 和安全可恢复的 session；若本地目录已经不存在，才创建新目录。

---

## 第四章：Task 生命周期、超时与重试

### 4.1 Task 的八种状态

`v0.5.3` 的 Task 状态全集仍是：

| 状态 | 含义 | 是否可由 daemon 领取 |
| --- | --- | --- |
| `deferred` | 已安排在未来触发或等待持久化条件，达到 `fire_at` 后转为 queued | 否 |
| `queued` | 等待目标 Runtime 领取 | 是 |
| `dispatched` | daemon 已领取，正在准备上下文和 CLI | 已领取 |
| `waiting_local_directory` | 目标本地目录被其他 Task 持锁，等待释放 | 已领取但未启动 CLI |
| `running` | provider CLI 正在执行 | 正在执行 |
| `completed` | 本次执行正常结束 | 终态 |
| `failed` | 执行出错、Runtime 丢失或超时 | 终态 |
| `cancelled` | 用户或生命周期操作取消 | 终态 |

### 4.2 状态图

```mermaid
stateDiagram-v2
    [*] --> deferred: scheduled or backoff
    deferred --> queued: fire_at reached
    [*] --> queued: immediate trigger
    queued --> dispatched: target daemon claims
    dispatched --> waiting_local_directory: local path busy
    waiting_local_directory --> dispatched: lock acquired
    dispatched --> running: CLI started
    running --> completed: success
    queued --> failed: queue expires
    dispatched --> failed: prepare timeout or runtime failure
    waiting_local_directory --> failed: runtime failure
    running --> failed: provider or runtime failure
    deferred --> cancelled: user stops
    queued --> cancelled: user stops
    dispatched --> cancelled: user stops
    waiting_local_directory --> cancelled: user stops
    running --> cancelled: user stops
    failed --> queued: create a new retry Task
    cancelled --> queued: create a new manual-retry Task
    completed --> [*]
    failed --> [*]
    cancelled --> [*]
```

### 4.3 排队、启动与心跳

默认规则如下：

- `queued` 不再仅按固定年龄淘汰：只有目标 Runtime 的心跳缺席超过 `MULTICA_RUNTIME_RECONNECT_GRACE`，且 Task 自身也至少排队这么久，才会变为 `failed/queued_expired`；Runtime 只是满并发而仍在线时，积压会继续保留；
- `dispatched` 停留超过 **5 分钟**会按失败处理；
- `waiting_local_directory` 没有独立时长上限，目录锁释放后回到启动流程；
- `running` 没有固定服务端执行上限，只要 Runtime 心跳正常，长任务不会仅因运行时间长被杀死；
- daemon 默认每 **15 秒**发送心跳；服务端 stale threshold 为 150 秒，加上 sweeper 周期后，异常退出通常最迟约 **3 分钟**显示离线；
- daemon 自身的绝对 `agent_timeout` 默认是 0，即不设硬上限；无消息 idle watchdog 默认已提高到 2 小时，tool watchdog 默认跟随该值，仍可分别覆盖。

`running` 的“没有固定上限”不等于永不失败。daemon 会按 provider 事件和 watchdog 判断停滞；Runtime 离线时，关联运行中 Task 会失败并进入统一重试判定。

### 4.4 本地目录锁

Project 可以把 Task 指向 Runtime 上的现有本地目录。两个并发 Task 同时修改同一路径容易破坏 checkout，因此 daemon 对本地目录加锁：

1. Task 已从队列领取，先进入 `dispatched`；
2. 若目录正被其他 Task 使用，切为 `waiting_local_directory` 并记录 `wait_reason`；
3. 锁释放后继续准备，进入 `running`；
4. 用户可以在等待期间取消 Task。

目录锁是并发协调，不是文件系统安全隔离。拿到锁的 Agent 仍拥有 daemon OS 用户对该目录以及其他可访问路径的权限。

### 4.5 取消语义

用户可从执行日志停止 deferred、queued、dispatched、waiting 或 running Task。对于正在运行的 CLI，daemon 会取消上下文并尝试终止整个进程组，避免只杀父进程而遗留工具子进程。

以下两个产品语义必须单独记住：

- **修改负责人不会停止活动 Task。** 新负责人可产生新 Task，并与旧 Task 并行；
- **修改 Issue 状态不会停止活动 Task。** 即使把 Issue 改成 `cancelled`，也不会隐式取消进程。

需要停止执行时必须显式取消对应 Task。删除 Issue、归档 Agent 或移除 Runtime 所有者等生命周期操作会取消关联活动 Task，因为其所属对象不再可执行。

### 4.6 自动重试预算

普通 Task 的 `max_attempts` 默认是 2，因此 **普通任务最多两次执行**：首次执行加一次自动重试。自动重试只覆盖明确的临时故障：

| 失败原因 | 默认执行次数上限 | 会话处理 |
| --- | --- | --- |
| `runtime_offline` | 2 | 尽量复用安全 session/workdir |
| `runtime_recovery` | 2 | daemon 重启回收后重试 |
| `timeout` | 2 | 按失败原因决定是否复用 |
| `codex_semantic_inactivity` | 2 | 会话被视为污染，原 workdir 上开启新会话 |
| `agent_error.skill_bundle_unavailable` | 2 | CLI 尚未启动，已下载 bundle 可走缓存 |
| `agent_error.provider_network` | 3 | 第一次失败后立即重试；第二次失败后约 5 秒再进行最终尝试 |

因此，**工具网络中断最多三次执行**。provider 鉴权、配额、模型不存在、配置错误、上下文溢出、普通进程失败等不会一般性自动重试，应先修正根因再手动重试。

Autopilot 的 **“仅运行”模式不自动重试**。其 Task 带 `autopilot_run_id`，共享重试函数会排除它，避免与下一次计划运行重叠。Autopilot 的“创建 Issue”模式生成普通 Issue Task，仍适用上述基础设施故障重试规则。

### 4.7 手动重试与重新运行

执行日志中的“重试”针对一条历史 Task：

- 使用当时执行该 Task 的 Agent，即使 Issue 后来换了负责人；
- 尽量复用原 workdir；
- 仅在 session 安全且仍能由原 Runtime 访问时继续会话；
- 对上下文溢出、无效请求、语义停滞等污染会话的失败，在原目录创建新会话；
- 原目录丢失时创建新工作目录。

`multica issue rerun <issue-id>` 的语义不同：它没有指定历史 Task，使用 Issue 当前 Agent 负责人，并从新 session 和新 workdir 开始。

### 4.8 Task 与 Issue 的状态分离

不要把以下事件画成同一个状态机：

| 事件 | Task | Issue |
| --- | --- | --- |
| Agent 进程成功退出 | `completed` | 保持当前状态，除非 Agent 自己显式更新 |
| Agent 提交结果等待检查 | `completed` | 常见约定是 Agent 写为 `in_review` |
| Task 被取消 | `cancelled` | 不自动改成 `cancelled` |
| Issue 被改成 `cancelled` | 活动 Task 继续 | `cancelled` |
| 最后一个 Task 失败且无重试 | `failed` | 若原为 `in_progress`，系统可回滚到 `todo` |

这也是 Multica 保留多条 Task transcript 的原因：Issue 是协作主记录，每次尝试只是它的一段执行历史。

---

## 第五章：Agent 配置与权限模型

### 5.1 Agent 是配置，不是进程

Agent 是一套可复用的团队身份与执行配置。没有工作时，它不会在后台保持一个模型会话或 CLI 进程；触发时才产生 Task，由 daemon 启动子进程。

主要配置包括：

| 配置域 | 内容 | 生效时机 |
| --- | --- | --- |
| 身份 | 名称、头像、描述、owner | 展示和归属；描述不自动进入 prompt |
| 行为 | instructions | 每次执行 |
| 知识与方法 | Workspace context、Project context、Skill | daemon 准备 Task 上下文时 |
| 推理 | provider、model、thinking level/service tier | adapter 启动 CLI 时 |
| 执行目标 | Runtime | Task 入队时快照为 `runtime_id` |
| 能力 | MCP、connected apps、CLI custom args | daemon 生成运行配置时 |
| 环境 | `custom_env` | 服务端保存，执行时发送给 daemon |
| 并发 | `max_concurrent_tasks` | 服务端 claim 与 daemon 总容量共同约束 |
| 调用权限 | Access | 每个分配、提及、Chat、Autopilot 等触发面 |

修改模型、指令或 Skill 不会生成新 Agent，也不会改写历史 Task；后续 Task 使用新配置。

### 5.2 工作区角色与 Agent Access 是两条轴

工作区角色控制管理权限：

| 角色 | 典型能力 |
| --- | --- |
| `owner` | 全部工作区设置、成员 owner 变更、删除 Workspace |
| `admin` | 大部分设置、成员管理、查看和管理 Agent |
| `member` | 日常协作，按各资源规则创建和使用 |

Agent Access 控制 **谁能触发这个 Agent**：

| UI Access | 固定版本底层模型 | 谁可以运行 |
| --- | --- | --- |
| 仅自己（Only me） | `permission_mode=private` | 只有 Agent owner |
| 整个工作区（Entire workspace） | `public_to` + workspace target | 所有 Workspace member |
| 指定成员（Specific people） | `public_to` + member targets | Agent owner 与指定成员 |

工作区 `owner` 和 `admin` 可以查看、编辑或归档 Agent，但 **owner/admin 不能绕过 Access** 去运行别人设置为“仅自己”的 Agent。管理权不等于调用权，这是为了防止管理员借私有 Agent 读取其 owner 的连接应用或执行上下文。

Access 在分配、@提及、Chat、Autopilot 和 Squad leader 等入口统一校验。把 Agent 加入 Squad 也不会扩大其调用权限。

### 5.3 Skill 的交付模型

Skill 以 `SKILL.md` 为主文件，可附带 `references/`、`templates/` 和 `scripts/`。它适合保存可复用的工作方法，而 Agent instructions 保存该身份长期不变的职责与边界。

Skill 有两类来源：

- Workspace Skill：保存在 Multica 服务端，可绑定给多个 Agent；
- Runtime/repository local Skill：例如 `.claude/skills/`、`.agents/skills/`，由本地 CLI 或 daemon 按 provider 规则发现。

外部 Skill 可能携带脚本和不安全指令。Multica 不替用户审查、签名或隔离导入内容；Skill 的信任边界最终仍落在 daemon OS 用户上。

### 5.4 `custom_env` 与 MCP

`custom_env` 用于把 provider key、base URL、云凭据或工具变量传给 Agent 子进程。固定版本 migration 把它定义为 `agent.custom_env JSONB NOT NULL DEFAULT '{}'`，管理 API 可在授权和审计后返回 plaintext map。

`v0.4.32` 的 Agent 设置支持粘贴或批量编辑 dotenv 风格文本：接受空行、注释、可选 `export` 和带引号值，报告首个 malformed/duplicate key 的物理行号，并在值含换行或无法无损 round-trip 时拒绝序列化。它是 UI 输入与校验能力，不会执行 shell expansion，也没有改变服务端存储格式。

因此必须明确：**`custom_env` 值会以明文 JSONB 存入 Multica 服务端 PostgreSQL 数据库。** UI 遮罩、专用读取 endpoint 和读取审计可以降低误暴露概率，但不等于数据库加密。数据库备份、只读副本、管理员查询和泄漏响应都必须把它当 secret 处理。

MCP 配置同样可能包含凭据或远端 endpoint。Agent owner 与管理者的“可编辑”能力、Agent Access 的“可触发”能力，以及任务进程最终获得的环境权限，应在生产 threat model 中分别审查。

### 5.5 并发上限

Agent 默认 `max_concurrent_tasks=6`，允许配置范围是 1 到 50。daemon 默认最多并行 20 条 Task。实际可运行并发取多个约束中的较小值：

```text
effective concurrency
  = min(agent max_concurrent_tasks,
        daemon max concurrent slots,
        target runtime available work,
        local directory lock availability)
```

提高数字会同时放大 CPU/内存/磁盘压力、provider 账号并发、token 成本、仓库冲突和宿主凭据暴露面，不能只按队列长度调优。

---

## 第六章：Runtime、daemon 与 provider adapter

### 6.1 Runtime 注册模型

一台机器运行一个 daemon，可以连接多个 Workspace，并为检测到的每个 provider 注册 Runtime。Runtime 记录：

- Workspace、daemon ID、机器名称和 owner；
- provider/protocol family 与 CLI 版本元数据；
- online/offline、`last_seen_at` 和可见性；
- 内置 provider 或自定义 Runtime Profile；
- 本地 Skill、模型列表和连接能力探测结果。

同一 daemon 可同时注册 Claude Code、Codex、Cursor 等多个 Runtime。重启 daemon 会更新原 Runtime 记录，不应无限创建重复行。

`v0.4.32` 还把 Oh-My-Pi 作为独立内置 Runtime identity：daemon 探测 PATH 中的 `omp`（或 `MULTICA_OMP_PATH`），注册 `provider=omp`，从 `omp models --json` 发现模型，并读取 `.omp/skills` 与用户级 `.omp/agent/skills`。执行时它复用 Pi 的 JSON event protocol backend，但保持自己的命令、显示名、Skill 路径和模型探测；因此 `omp` 不能被当成任意自定义 profile 可选择的新 protocol family。

### 6.2 私有与公开 Runtime

本地 Runtime 默认是 private：只有 Runtime owner 可以在其上创建或绑定 Agent，Workspace owner/admin 不能通过管理权限绕过 owner-only API/CLI 约束。只有 owner 可以把 Runtime 改为 public，让其他 Workspace member 选择该执行环境。

“public”只放宽 **绑定 Agent 到该 Runtime** 的权限，不会把 CLI 登录凭据复制给其他用户。但一旦他们有权触发绑定的 Agent，Task 进程会在那台机器上执行，因此 Runtime owner 必须把主机权限和 Agent Access 一并审查。

### 6.3 默认工作目录

daemon 的 Task 环境默认位于 `~/multica_workspaces/` 之下，并按 Workspace/Issue/Task 管理 workdir、session 和可回收 artifact。Git 资源通常生成独立 checkout；显式 local-directory 资源则直接使用既有路径并加目录锁。

这些路径主要解决并发和状态复用。路径配置的优先级是 `--workspaces-root` > `MULTICA_WORKSPACES_ROOT` > profile `workspaces_root`；另外，`MULTICA_AGENT_TEMP_BASE` 是 Linux/macOS 的绝对路径临时目录前缀，必须已存在且可写，不能把无效值回退为 `/tmp`。AF_UNIX 子路径受 Linux 108 字节、macOS 104 字节 `sun_path` 上限约束，生产环境应选短路径。

- 不同 Task 避免在同一 checkout 上互相覆盖；
- 重试可以复用原目录中的未提交工作；
- Codex 使用 Task 级 `CODEX_HOME` 保存 rollout、配置和 Skill；
- daemon GC 可按完成状态和 TTL 回收缓存、artifact 与孤儿目录。

它们不限制进程读取 `~/multica_workspaces/` 之外的文件。

### 6.4 单 daemon 并发与隔离

`MULTICA_DAEMON_MAX_CONCURRENT_TASKS` 默认是 20。daemon 使用 slot semaphore 控制总并发，并为每个 Runtime 启动独立心跳/领取路径，避免一个 provider 的慢请求阻塞同机其他 Runtime。

但“每个 Task 一个目录”不等于“每个 Task 一个操作系统用户”。同一 daemon 的所有 Task 默认共享：

- daemon OS 用户；
- 真实 `HOME` 和 `XDG_*`；
- PATH 中 CLI 与其全局登录状态；
- 主机网络命名空间；
- 未被外层容器/VM 隔开的设备和挂载。

### 6.5 provider adapter 的职责边界

daemon 内部的统一 `Backend.Execute()` 接口接收 prompt、cwd、model、timeout、env、MCP、session 等选项。每个 provider adapter 负责：

1. 构造该 CLI 的无人值守参数和输入方式；
2. 启动进程并管理取消/超时；
3. 解析 provider 特有的 JSON/ACP/stream 输出；
4. 归一化 text、tool use/result、status、usage、session ID 和 error；
5. 按 provider 能力处理 resume、Skill、MCP 和 thinking/model 参数。

adapter **不提供模型、不代替用户购买额度、不自动完成 CLI 登录，也不构成 Sandbox**。CLI 的版本兼容、认证文件、云网络和 provider 服务可用性仍属于 Runtime 运维。

### 6.6 自定义 Runtime Profile

自定义 Runtime Profile 允许团队把内部 wrapper 或固定命令映射到已有协议族。它包含 display name、protocol family、command name、fixed args、visibility 和 enabled 状态。

它不会为 `omp` 创造额外的通信协议。v0.5.3 的自定义命令必须兼容所选的 25 种 protocol family 之一；配置字段不是 shell script，pipe、重定向、`&&`、`;`、反引号和环境变量展开应放进受审计的 wrapper script。

---

## 第七章：Squad、Chat、Autopilot 与 Channel 协作

### 7.1 Squad 的 leader 委派模型

Squad 由一个必需的 leader Agent 和若干 Agent/member 组成。把非 backlog Issue 分配给 Squad 后，只给 leader 创建 Task，不会直接 fan-out 全体成员。

leader 的工作流是：

1. 读取父 Issue、Squad roster、角色说明和 Squad instructions；
2. 首次接单时按约定把父 Issue 推到 `in_progress`；
3. 选择成员，通过带 `mention://` 的评论或创建子 Issue 委派；
4. 记录 squad activity/evaluation；
5. 停止本轮，等待成员进展；
6. 被成员回复或子 Issue stage 完成信号再次唤醒；
7. 综合交付，整体目标达成时把父 Issue 推到 `in_review`。

leader 第一次成功派活不代表父 Issue 完成。Squad 通过 Issue/评论协议协作，而不是共享一个隐式内存或同一 CLI 进程。

### 7.2 父子 Issue 协作

```mermaid
flowchart LR
    Parent["Parent Issue<br/>assigned to Squad"]
    Leader["Leader Task<br/>evaluate and delegate"]
    C1["Child Issue A<br/>Agent A"]
    C2["Child Issue B<br/>Agent B"]
    Roster["Squad roster and instructions"]
    Signal["Stage complete signal"]
    Review["Parent in_review<br/>after synthesis"]

    Parent --> Leader
    Roster --> Leader
    Leader -->|"mention or create"| C1
    Leader -->|"mention or create"| C2
    C1 -->|"done or cancelled"| Signal
    C2 -->|"done or cancelled"| Signal
    Signal -->|"wake leader"| Leader
    Leader -->|"synthesize full result"| Review
```

stage 是有序 barrier，而非自动 DAG scheduler。leader 仍需检查子 Issue 描述和真实依赖，再决定是否把下一 stage 从 `backlog` 提升到 `todo`。

### 7.3 Chat

Chat 是用户与一个 Agent 的一对一私有会话：

- 不默认绑定 Issue，也不自动得到看板上下文；
- 可以挂 Project context；
- 每条消息创建一条 Task；
- 后续消息尽量复用原 CLI session，并路由到持有该 session 的 Runtime；
- Workspace 其他成员和管理员不能读取该 Chat；
- Agent 仍可按调用者权限通过 Multica CLI 查询或修改 Workspace 对象。

`v0.4.32` 为会话恢复补上 `multica chat history`：Slack-backed Chat 读取平台 channel/thread history，Web、飞书、企业微信和钉钉等非 Slack session 则分页读取 Multica `chat_message` transcript。它解决 provider resume 失效后“Agent 无法回看本会话”的问题，但不会让其他 Workspace 成员或管理员读取该用户的私有 Chat，也不会把 Chat 自动转成团队可见 Issue。

Chat 适合探索和私有草稿；需要负责人、状态、团队可见历史和交付确认时，应使用 Issue。

### 7.4 Autopilot

Autopilot 保存 Runbook、Agent/Squad 执行方、可选 Project、输出模式、订阅者和触发器。触发器支持：

- 五字段 cron schedule 和 IANA timezone；
- webhook，支持 token、可选签名、256 KiB body 上限和幂等键；
- API 触发；
- UI/CLI 手动立即运行。

两种输出模式的差异：

| 模式 | 生成对象 | Runtime 离线 | 自动重试 |
| --- | --- | --- | --- |
| 创建 Issue（`create_issue`） | Issue + 普通 Task | Task 可排队等待 | 临时基础设施故障按普通 Task 规则 |
| 仅运行（`run_only`） | Autopilot run + Task，无 Issue | 触发时不可用则可跳过 | 不自动重试 |

持续失败保护会检查过去 7 天至少 50 次终态运行；失败率达到 90% 时暂停 Autopilot 并通知创建者。

### 7.5 Channel

固定版本支持飞书/Lark、Slack、钉钉、企业微信和 Telegram：

| Channel | 私聊 | 群聊触发 | 连接方式 | 会话粒度 |
| --- | --- | --- | --- | --- |
| 飞书/Lark | 直接消息 | 必须 @Bot | 平台长连接 | 按 chat |
| Slack | 直接消息 | 必须 @Bot | Socket Mode | 私聊按 channel，群聊按 thread |
| 钉钉 | 直接消息 | 必须 @Bot | Stream 模式 | 按 conversation |
| 企业微信 | 直接消息 | 必须 @Bot | 平台 WebSocket 长连接 | 按 chat |
| Telegram | 直接消息 | @Bot 或回复 Bot | `getUpdates` 长轮询 | 按 chat；forum 按 topic |

消息先完成外部账号绑定和 Workspace member 校验，再进入映射 Chat 并创建 Task。群聊中没有 @Bot 的消息不会触发，也不会加入 Agent 上下文。`/issue` 是创建命令，不是普通 Chat turn。

自托管需要为各 Channel 配置独立的 32 字节加密 key，以加密 Bot 凭据。企业微信多副本依赖 realtime relay；legacy/no-Redis 模式仍应保持单副本，见第十章。钉钉、企业微信和 Telegram 由社区维护，没有官方支持 SLA。

v0.5.3 的钉钉路径会把支持的 quoted message 作为上下文，并以“收到” reaction 表示已接手、成功回复后切换为 Done、取消时撤回；reaction 是 best-effort 平台反馈，不是 Task 终态账本。Lark 的 QR bind session 改为跨 replica 共享并尊重 device-flow `expires_in`，避免首次轮询落到另一副本就丢状态或提前截短一小时窗口。

### 7.6 Inbox 只服务人类

Inbox 汇总 Issue 分配、订阅动态、评论、成员提及、Agent 执行失败和 Autopilot 通知。它不是完整审计日志，详情仍在 Issue 或 run 中。

Agent 不读取 Inbox，也不会收到 `@all`。对 Agent 的 @提及不是通知，而是直接创建 Task。这避免了“Agent 自己何时处理通知”的模糊后台循环：执行始终由可审计触发动作产生。

---

## 第八章：安全模型与无 Sandbox 边界

### 8.1 真正的边界是 daemon OS 用户

默认情况下，Task 继承 daemon 操作系统用户的文件、凭据和网络权限：

- 该用户可读写的文件，Agent 进程原则上都可读写；
- `gh`、`aws`、`kubectl`、`gcloud`、`glab`、SSH 等宿主 CLI 的登录状态可被使用；
- 真实 `HOME`、`XDG_*` 和网络访问默认保留；
- Agent 可以安装依赖、运行构建，也可能读取无关 secret 并通过网络外传。

Multica 不对文件系统 Sandbox 作通用保证。把 daemon 跑在个人日常账号下，意味着 Task 可能读取个人 SSH 私钥、修改 shell 配置或删除该用户有权限删除的文件。

### 8.2 默认 provider 权限模式

为了无人值守执行，固定版本主动配置宽松权限：

- Codex 默认写入 `sandbox_mode = "danger-full-access"`；
- Claude Code 默认带 `--permission-mode bypassPermissions`；
- daemon 还会自动处理无法交互的审批流程。

Windows 上存在一个窄例外：若用户明确配置 Codex 原生 `windows.sandbox`，daemon 会保留 `workspace-write`；配置不可判定时也 fail closed。这个 opt-in 不改变跨平台的部署结论：生产上仍应把每个 Task 视为无 Sandbox，并在 daemon 外层建立边界。

### 8.3 影响面收敛不等于防逃逸

```mermaid
flowchart TB
    subgraph Server["Multica Server Boundary"]
        DB["Workspace, Issue, Agent, Task, custom_env"]
        Token["Task-bound MULTICA_TOKEN"]
    end

    subgraph Host["Runtime Host: daemon OS user boundary"]
        Daemon["Multica daemon"]
        Workdir["Per-task workdir"]
        CodexHome["Per-task CODEX_HOME"]
        CLI["Agent CLI<br/>danger-full-access or bypassPermissions"]
        Home["Real HOME, credentials, and host CLIs"]
        Network["Host network access"]
    end

    DB --> Daemon
    Token --> CLI
    Daemon --> Workdir
    Daemon --> CodexHome
    Daemon --> CLI
    CLI --> Workdir
    CLI --> CodexHome
    CLI --> Home
    CLI --> Network
```

以下机制是有价值的影响面收敛，但 **不构成防逃逸边界**：

| 机制 | 能解决什么 | 不能解决什么 |
| --- | --- | --- |
| Task 级 workdir | 减少并发 checkout 冲突，支持重试复用 | 不能阻止进程访问目录外文件 |
| Task 级 `CODEX_HOME` | 隔离 Codex rollout、配置和 Skill | 不能隔离真实 HOME 中其他凭据 |
| Task 级 `MULTICA_TOKEN` | 把 Multica API 身份绑定到 Agent 与 Task | 不能限制宿主文件和外部网络，也不是通用 capability sandbox |
| Agent Access | 限制谁能触发 Agent | 不能在进程启动后约束 OS 权限 |
| Channel/secret UI 遮罩 | 降低界面误展示 | 不能加密 `custom_env` 数据库值 |
| 本地目录锁 | 防止同路径并发修改 | 不是安全 ACL |

### 8.4 `custom_env` 的明文风险

`custom_env` 在服务端数据库中是普通 JSONB。授权 endpoint 可以取回真实值，并记录 reveal/update activity；这说明它的保护依赖应用鉴权、数据库访问控制、传输安全和备份治理，而不是字段级密文。

生产原则：

1. 不把“本地执行”误解成“所有 secret 都只留本机”；
2. 能通过 Runtime 本地 credential chain 提供的 secret，不重复放入 `custom_env`；
3. 必须放入时使用最小权限、短期、可轮换凭据；
4. 数据库备份与日志导出不得进入普通开发者可读位置；
5. 轮换 secret 时同时审计 Agent env、MCP、Channel key、VCS token 和 daemon 用户 home。

### 8.5 推荐隔离层级

daemon 的隔离方式应与输入来源、凭据价值和故障域一起确定。专用 Unix 用户限制宿主权限；容器内运行 daemon 时，只挂载必要目录和 secret，并分别配置 rootless、seccomp、只读层和网络策略；专用 VM 使用短期实例、独立磁盘/网络和最小云 IAM。microVM Sandbox 的生命周期和自托管条件见[E2B 执行隔离](E2B-Deep-Dive.md#第七章网络-安全与隔离)。这些外部边界不会由 Multica 自动创建，Task 级 workdir、Agent Access 和 provider adapter 的合同仍以本章为准。

无论选择哪一层，都应使用专用部署 key、只读或按仓库细分的 VCS token、受限云 IAM、独立 Kubernetes service account 和 egress allowlist。不要把个人 SSH key、云管理员凭据或无关生产 kubeconfig 留在 daemon 用户可达路径。

### 8.6 安全评审问题

- 谁可以通过 Agent Access 触发这个 Runtime 上的进程？
- Task 内容是否来自外部 webhook、公共 Issue、Channel 或不可信附件？
- daemon 用户能访问哪些仓库、socket、设备、云 metadata 和内网 endpoint？
- `custom_env`、MCP、VCS 和 Channel 凭据存在哪里，谁能读取备份？
- provider CLI 的默认权限和当前版本是否与固定基线一致？
- 容器/VM 被攻破后，横向移动的 IAM 和网络路径是什么？
- 是否能按 Task、Agent、Runtime 和负责人关联 transcript、用量与系统日志？

---

## 第九章：自托管架构与部署

### 9.1 技术栈

| 层 | 固定版本仓库实现 |
| --- | --- |
| Web | Next.js 16 App Router |
| Desktop | Electron，复用 Web UI packages |
| Mobile | Expo / React Native（iOS） |
| Backend | Go、Chi router、sqlc、gorilla/websocket |
| Database | PostgreSQL 17 + pgvector |
| Local execution | Go daemon + 25 种 protocol family adapter（另有 `omp` identity） |
| Packaging | Docker Compose、OCI Helm Chart |

服务端和 Runtime 不在同一个安全域：Backend 可以部署在数据中心或 Kubernetes，daemon 则运行在靠近代码与 CLI 凭据的工作站、构建机、容器或 VM。

### 9.2 自托管拓扑

```mermaid
flowchart TB
    Browser["Web Browser"]
    Desktop["Electron Desktop"]
    Mobile["Expo Mobile"]
    Channels["Lark / Slack / DingTalk / WeCom"]
    Ingress["TLS Reverse Proxy or Ingress"]
    Web["Next.js Web"]
    API["Go Backend<br/>Chi + WebSocket + sqlc"]
    PG[("PostgreSQL 17<br/>pgvector")]
    Uploads[("Uploads PVC or S3-compatible storage")]
    Daemon["Daemon on dedicated user, container, or VM"]
    Providers["Claude Code / Codex / Cursor / others"]
    Repo["Git checkout or local directory"]

    Browser --> Ingress
    Desktop --> Ingress
    Mobile --> Ingress
    Channels --> API
    Ingress --> Web
    Ingress --> API
    Web --> API
    API --> PG
    API --> Uploads
    API <-->|"WebSocket task dispatch and events"| Daemon
    Daemon --> Providers
    Providers --> Repo
```

### 9.3 Docker Compose

官方 Compose 启动三个服务：

- `pgvector/pgvector:pg17` PostgreSQL，数据卷 `pgdata`；
- `multica-backend`，挂载 `backend_uploads`；
- `multica-web` Next.js frontend。

固定生产版本时不要使用 Compose 默认的 mutable `latest`。应在 `.env` 中显式设置：

```dotenv
MULTICA_IMAGE_TAG=v0.13.0
```

Backend entrypoint 先运行 `./migrate up`，成功后再启动 server。Compose 默认只把 frontend/backend 绑定到 `127.0.0.1`；对外访问应由 TLS reverse proxy 转发，不能为了省事直接把原始端口改成 `0.0.0.0`。

### 9.4 Helm

官方 Helm Chart 部署：

- backend Deployment/Service 与可选 5 GiB uploads PVC；
- frontend Deployment/Service；
- 内置 `pgvector/pgvector:pg17` 与默认 10 GiB PVC，或外接 PostgreSQL；
- Ingress、ConfigMap、外部预创建 Secret 和可选 PrometheusRule。

生产应安装与应用版本匹配的 OCI Chart，并再次显式固定镜像：

```yaml
images:
  backend:
    tag: v0.13.0
  frontend:
    tag: v0.13.0
```

Secret 由 `existingSecret` 引用，真实值不应进入 values 文件和 Git。默认 uploads PVC 是 `ReadWriteOnce`；需要多个 backend replica 时，应使用 S3-compatible storage、支持 `ReadWriteMany` 的存储，或明确设计附件共享。

### 9.5 数据存放位置

| 数据 | 默认位置 | 备份对象 |
| --- | --- | --- |
| Workspace/Issue/Agent/Task/Chat/配置 | PostgreSQL | 全量/增量数据库备份与恢复演练 |
| `custom_env`、MCP/Channel/VCS 配置元数据 | PostgreSQL | 按 secret 级别保护数据库备份 |
| 本地附件 | Compose volume 或 Helm uploads PVC | 文件级/PV snapshot，必须与 DB 一致 |
| S3 附件 | S3-compatible bucket | versioning、replication、lifecycle 与恢复演练 |
| 本地代码/workdir/session | daemon Runtime 主机 | 按业务决定；不是服务端数据库备份的一部分 |

服务端备份不能恢复 Runtime 本地未提交代码。需要保留执行产物时，应要求 Agent 提交到 VCS、上传 artifact，或为 Runtime 工作盘建立独立策略。

`v0.4.32` 在 proxy storage 路径为浏览器/桌面原生下载补充短期 capability URL：它绑定单个 attachment ID、过期时间和 load/download intent，默认 60 秒有效，且与 JWT 签名域分离。该公开下载 URL 本身就是 bearer credential，应避免写入长期日志或消息；它只修复携带不了 Authorization/cookie 的下载请求，不改变附件 membership 校验发生在 capability 签发时这一信任模型。

---

## 第十章：生产运维、可观测性与升级

### 10.1 固定版本与升级顺序

Compose、Chart 和源码示例中的 `latest` 适合快速体验，不适合作为生产变更控制。生产基线应同时固定：

- backend image `v0.13.0`；
- frontend image `v0.13.0`；
- matching Helm Chart version 或固定 Chart digest；
- daemon/CLI `v0.13.0`；
- provider CLI 版本与登录方式；
- PostgreSQL 17/pgvector、附件存储和 reverse proxy 配置。

升级顺序建议：备份 -> staging 恢复验证 -> 检查 migration -> 升级 backend -> 等待 readiness -> 升级 frontend -> 分批升级 daemon -> 运行端到端 Task。回滚不能只回滚 Web 镜像；数据库 migration 的向后兼容与 daemon protocol 也要验证。

### 10.2 自动 migration

容器 entrypoint 在 server 前自动执行 `migrate up`。migrate 命令用 PostgreSQL session-level advisory lock 串行化并发启动 migration；后启动的 replica 等待并在 schema 已更新后 no-op。

这降低了多副本启动竞争，但不取消以下要求：

- 先备份数据库；
- 在 staging 使用真实数据量测试 migration 时间；
- 为 startup probe 留足窗口；
- 阅读 release notes 中的历史 backfill 或 fail-closed guard；
- 确认应用镜像与 schema 版本配套。

Workspace 删除也在 `v0.4.32` 收紧：Backend 在一个数据库事务中锁定 Workspace 与相关 owner，按固定大小的 keyset page 删除 Task 及其引用，并用 migration fence 阻止 teardown 窗口内新建或迁移 Task。等待全局 usage rollup/owner lock 最多 10 秒；遇到 lock timeout 或 deadlock 返回可重试错误并整体回滚，而不是无限挂起或提交残缺清理。这个流程只覆盖服务端关系图；daemon 主机上的 workdir、provider session 和外部对象生命周期仍要按独立保留策略治理。

### 10.3 Readiness 与 liveness

Backend 同时注册 `/readyz` 和 `/healthz` 到同一个 readiness handler。它检查：

1. PostgreSQL `Ping`；
2. 当前 binary 所需的全部 migration version 是否都存在于 `schema_migrations`。

成功返回：

```json
{"status":"ok","checks":{"db":"ok","migrations":"ok"}}
```

数据库不可用或 migration 缺失时返回 503。Helm 的 startup/readiness/liveness probe 使用 `/healthz`；外部负载均衡也可使用 `/readyz`。注意固定版本的 `/healthz` 不是只检查进程存活，它和 `/readyz` 一样是就绪检查。

### 10.4 数据与附件备份

备份必须同时覆盖 PostgreSQL 与附件：

| 部署 | PostgreSQL | 附件 | 恢复验证 |
| --- | --- | --- | --- |
| Compose | `pgdata` 的一致性快照或 `pg_dump` | `backend_uploads` volume | 恢复到隔离环境，打开 Issue/附件并创建 Task |
| Helm 内置 PG | PostgreSQL PVC snapshot 或逻辑备份 | uploads PVC snapshot | 验证 Secret、schema、附件 key 和 Ingress |
| 外部 PG + S3 | 数据库服务 PITR | bucket versioning/replication | 按同一恢复点核对 DB attachment row 与 object |

`custom_env` 明文存在数据库中，因此备份加密、访问审计、跨区域复制和销毁策略必须按 secret 数据设计。只备份 PostgreSQL 会丢本地附件；只备份 volume 会丢附件元数据与授权关系。

### 10.5 Usage rollup 与调度审计

Usage/Runtime dashboard 读取 `task_usage_hourly`。Backend 内置 scheduler 每 30 秒尝试 claim 当前 5 分钟 UTC plan，并通过 `sys_cron_executions` 的唯一键保证多 replica 只有一个 winner；rollup SQL 还使用 advisory lock 4246 防止重复写入。

生产巡检应查询：

```sql
SELECT job_name, plan_time, status, started_at, finished_at, error
  FROM sys_cron_executions
 WHERE job_name = 'rollup_task_usage_hourly'
 ORDER BY plan_time DESC
 LIMIT 20;
```

同时检查 `task_usage_hourly` 最新 bucket 是否持续推进。新部署不需要额外安装 `pg_cron`；历史外部 scheduler 可作为兼容路径，但确认内置 scheduler 稳定后应避免不必要的双重运维。

v0.5.3 的 30-day Agent activity 明确区分 `completed_count`、`failed_count` 和 `cancelled_count`。success rate 的分母只包含 completed+failed，cancelled 单独展示；仍在运行或窗口外的 run 不计入。升级前把 cancelled 隐式算作成功的 dashboard 会发生口径跳变，必须保留原始四项计数（total/completed/failed/cancelled）而不是只保存百分比。Codex usage 同期修复 reasoning output 重复计数与 cancelled turn 丢 usage，费用/Token 趋势也应在 v0.5.3 上重建基线。

### 10.6 企业微信多副本回复路由

v0.4.32 及更早实现要求启用 `MULTICA_WECOM_SECRET_KEY` 的企业微信后端只部署单个副本，因为只有持有 WebSocket 长连接的进程能出站回复。v0.4.37 增加跨 replica relay：产生回复的实例把消息路由给持有 bot socket 的实例，并为未投递结果记录可统计原因。因此多副本不再天然丢失“由其他 replica 产生”的回复；v0.5.3 继续沿用这一 relay 契约。

这不是外部平台 delivery guarantee。生产仍要监控 socket owner、relay ordering、去重与 undelivered reason，并验证持连接实例重启时的交接。Slack 和飞书/Lark 的 HTTP 出站路径与该 WeCom socket relay 不同，不能把一个 Channel 的可用性结论直接套到另一个。

### 10.7 Runtime 运维

日常需要同时观察服务端与本地 daemon：

```bash
multica daemon status
multica daemon logs -f
multica daemon restart
```

从 `v0.4.22` 起，daemon-managed Task 内运行 `multica daemon status` 会查询承载当前 Task 的 daemon；`multica daemon disk-usage` 只解析 daemon 注入的工作区根，并拒绝 `--all-profiles`、`--workspaces-root` 和 `--profile`，防止诊断命令借参数越过任务范围。该 scope 是 CLI 信息收敛，不是文件系统隔离：provider 进程仍可能直接访问 daemon OS 用户有权访问的其他路径。

排查 Task 不启动时按顺序确认：

1. Task 的 `runtime_id` 是否仍对应预期机器/provider；
2. daemon 是否运行，WebSocket/HTTP 能否访问 Backend；
3. Runtime 的 `last_seen_at` 和 online 状态；
4. provider CLI 是否还在 PATH，版本探测是否成功；
5. provider CLI 是否已登录、额度和模型是否可用；
6. Agent 与 daemon 并发是否已满；
7. Task 是否在 `waiting_local_directory`；
8. transcript 的结构化 failure reason 与 daemon 日志。

### 10.8 生产告警建议

| 信号 | 告警条件示例 | 可能问题 |
| --- | --- | --- |
| `/readyz` 503 | 连续 2 到 5 分钟 | PostgreSQL、migration 或连接池故障 |
| `queued` age + Runtime heartbeat | 接近离线重连宽限（默认 3 小时）且 Runtime 持续离线 | Runtime 故障或目标绑定错误；Runtime 在线但满并发时不能只按队列年龄告警为“即将过期” |
| `queued_expired` | 短时间突增 | daemon 群体离线或版本/网络事故 |
| Runtime offline | 超过维护窗口 | daemon 退出、凭据或网络问题 |
| `provider_network` | 多 Agent 同时上升 | provider 或出口网络故障 |
| `task_usage_hourly` lag | 超过多个 5 分钟 bucket | scheduler/rollup 或数据库问题 |
| `sys_cron_executions` failed | 连续失败 | migration、SQL、锁或 DB 资源问题 |
| WeCom 无回复 | Backend replica > 1 或连接 lease 异常 | 违反单副本限制 |
| workdir disk usage | 趋势接近容量 | GC、长期开放 Issue 或大依赖目录 |

---

## 第十一章：许可证与合规边界

### 11.1 准确表述

Multica 不是简单的 Apache-2.0 项目。准确表述是：

> **自定义 Multica License，纳入 Apache 2.0 条款并附加托管服务、商业嵌入、品牌和署名条件。**

`LICENSE` 的 Part I 与 Part II 共同构成 Multica License；Part II 是完整纳入的 Apache License 2.0 文本，冲突时 Part I 优先。只分发 Part II 不能满足许可证要求。

### 11.2 主要附加条件

固定版本许可证文本至少要求关注：

- 未获得商业许可证时，不得用 Multica 源码向第三方提供 hosted service；免费公开实例也在该限制范围；
- 未获得商业许可证时，不得把 Multica 作为出售、许可或商业分发产品/服务的嵌入组件；
- 单一组织内部使用，包括多个 Workspace，不要求商业许可证；
- 未获得书面 branding waiver 时，不得移除或修改 Multica Logo、产品名以及 UI 中的版权/署名信息；
- 只使用 backend、daemon 或 CLI 而没有 Multica UI 时，仍需保留 NOTICE/源码中的通知，并在面向用户的文档中说明 built on Multica 和链接官方仓库；
- 商业许可证与 branding waiver 是两个独立授权，不能互相推定；
- 再分发必须交付完整 `LICENSE`，并遵守 `NOTICE` 与适用署名条件。

### 11.3 固定官方文本

- [`LICENSE`](https://github.com/multica-ai/multica/blob/35b54a3742bb51bdf5ffa688655367ec98044862/LICENSE)
- [`NOTICE`](https://github.com/multica-ai/multica/blob/35b54a3742bb51bdf5ffa688655367ec98044862/NOTICE)
- [`README.zh.md`](https://github.com/multica-ai/multica/blob/35b54a3742bb51bdf5ffa688655367ec98044862/README.zh.md)

本文只说明固定版本文本中的工程边界，不提供法律意见。对外托管、产品嵌入、品牌修改、再分发或商业使用前，应让有资质的法律顾问审查你的具体使用方式和当时有效许可证。

---

## 第十二章：落地架构建议

### 12.1 小团队的默认起点

一个风险可控的起点是：

1. 一个 Workspace，按产品/仓库建立 Project；
2. 每种职责建立独立 Agent，默认 Access 为 Only me，验证后再逐步分享；
3. 一台专用 VM 或专用 Unix 用户运行 daemon，不使用个人账号；
4. 每个 Runtime 只放必要 VCS/deployment 凭据；
5. Issue 交付统一到 `in_review`，由人类确认 `done`；
6. 重复工作先使用 `create_issue` Autopilot，保留协作记录；
7. 只有不需要人工确认、幂等且失败可等下一周期的工作才使用 `run_only`；
8. 先观察 6/20 默认并发和 provider 限额，再调整。

### 12.2 多 Agent 协作原则

- 单一明确工作直接分配给 Agent，不必套 Squad；
- 只有路由在执行前无法确定时才引入 Squad leader；
- leader 通过父子 Issue 和显式 mention 协作，不依赖隐式共享记忆；
- 在 instructions 中写清终止条件，避免 Agent 互相 @mention 形成循环；
- 父 Issue 保持 `in_progress`，所有成员交付被综合后才进入 `in_review`；
- 使用 stage 表达顺序 barrier，但仍由 leader 验证真实依赖。

### 12.3 安全优先的 Runtime 分层

| Runtime 池 | 凭据 | 网络 | 典型 Agent |
| --- | --- | --- | --- |
| 只读分析 | 只读仓库 token | 无生产网络 | review、解释、文档 Agent |
| 开发修改 | 限定仓库写权限 | package registry、测试服务 | coding、test Agent |
| 部署 | 短期 deployment credential | 仅目标环境 endpoint | release Agent |
| 高风险输入 | 无长期凭据 | 严格 egress allowlist | webhook/Channel 驱动 Agent |

不要让一个“全能 Runtime”同时持有全部仓库写权限、生产集群管理员、云管理员和自由互联网出口。Agent Access 决定谁可触发，Runtime 分层决定触发后最多能影响什么。

### 12.4 最终判断

Multica 的技术核心是一个清晰的两端协议：服务端把团队工作转换成固定 Agent/Runtime 的 Task，daemon 把 Task 转换成 provider CLI 子进程，再把可观察结果还原成协作记录。它适合需要把 coding agent 纳入真实团队流程、权限、历史和自动化的平台团队。

它的生产风险也来自同一设计：本地 CLI 能直接使用现有代码和凭据，所以能力强，但默认没有 Sandbox。成功落地的关键不是隐藏这一点，而是把 Agent Access、专用 Runtime 用户、容器/VM、最小凭据、固定版本、数据库/附件备份和 transcript 审计一起设计。

---

## 附录 A：版本与证据矩阵

| 对象 | 固定值 | 本文用途 | 兼容承诺 |
| --- | --- | --- | --- |
| Stable tag | `v0.13.0` | 官方最新稳定基线 | 是 |
| Tag 类型 | lightweight | tag 直接指向 source commit，无独立 tag object | 否 |
| Source commit | `35b54a3742bb51bdf5ffa688655367ec98044862` | 正文所有稳定实现与文档证据 | 是 |
| Current main | `d24fa0daa9b849655e02b049311dabf149512695` | 审校时领先于 release；不作为未来兼容承诺 | 否 |
| 审校日期 | `2026-12-02` | 本文证据截止日 | 不代表未来版本 |
| Release | [`v0.13.0`](https://github.com/multica-ai/multica/releases/tag/v0.13.0) | Release notes 与分发入口 | 以 source commit 为源码准绳 |

版本升级时应重新解引用 tag，并分别记录 tag object、source commit、Chart、backend/frontend image digest 和 daemon/CLI 版本。

---

## 附录 B：25 种 protocol family 与 Oh-My-Pi Runtime

以下是 `v0.13.0` 继承并扩展的 protocol family：v0.6.2 时为 25 种，v0.8 新增 ZCode（`provider=zcode`），v0.7 还加入 Qoder Cloud Agent 的 managed runtime；其余命令名、会话恢复和 MCP 能力来自固定 README、provider 文档与 adapter 源码。“Multica 管理 MCP”是指 Agent 配置中的 MCP server 会在执行前传给该工具，不代表该工具自身不能通过其他方式配置 MCP。实际支持模型、版本、Skill 和 usage 解析能力仍应以目标 CLI 的当前兼容性检查为准。

| # | 产品/CLI | provider key | 默认命令 | 会话恢复 | Multica 管理 MCP |
| ---: | --- | --- | --- | :---: | :---: |
| 1 | Claude Code | `claude` | `claude` | 是 | 是 |
| 2 | OpenAI Codex | `codex` | `codex` | 是 | 是 |
| 3 | Cursor Agent | `cursor` | `cursor-agent` | 是 | 是 |
| 4 | DeepSeek Harness | `dsh` | `dsh` | 是 | 是 |
| 5 | GitHub Copilot CLI | `copilot` | `copilot` | 是 | 否 |
| 6 | OpenCode | `opencode` | `opencode` | 是 | 是 |
| 7 | OpenClaw | `openclaw` | `openclaw` | 是 | 是 |
| 8 | Hermes | `hermes` | `hermes` | 是 | 是 |
| 9 | Pi | `pi` | `pi` | 是 | 否 |
| 10 | Antigravity | `antigravity` | `agy` | 是 | 否 |
| 11 | CodeBuddy | `codebuddy` | `codebuddy` | 是 | 是 |
| 12 | DevEco Code | `deveco` | `deveco` | 是 | 否 |
| 13 | Grok | `grok` | `grok` | 是 | 是 |
| 14 | Kimi CLI | `kimi` | `kimi` | 是 | 是 |
| 15 | Kiro CLI | `kiro` | `kiro-cli` | 是 | 是 |
| 16 | Qoder CLI | `qoder` | `qodercli` | 是 | 是 |
| 17 | Qoder CN CLI | `qoderclicn` | `qoderclicn` | 是 | 是 |
| 18 | Qwen Code | `qwen` | `qwen` | 是 | 是 |
| 19 | QwenPaw | `qwenpaw` | `qwenpaw` | 是 | 是 |
| 20 | Reasonix | `reasonix` | `reasonix` | 是 | 是 |
| 21 | Trae CLI | `traecli` | `traecli` | 是 | 是 |
| 22 | MiniMax Code | `mcode` | `mcode` | 是 | 是 |
| 23 | Dim | `dim` | `dim` | 是 | 是 |
| 24 | ZeroClaw | `zeroclaw` | `zeroclaw` | 是 | 是 |
| 25 | Huawei Cloud CodeArts | `codearts` | `codearts` | 是 | 是 |
| runtime identity | Oh-My-Pi | `omp`（protocol family: `pi`） | `omp` | 是 | 否 |

自定义 Runtime 只能选择上述 25 种 protocol family 作为兼容协议；`omp` 是内置 identity，不是额外可选 family。wrapper 可以改变命令位置和固定参数，但不能让不兼容输出自动变成受支持协议。

---

## 附录 C：默认超时与并发参数

| 参数/行为 | v0.6.2 默认值（历史继承项，v0.13.0 需按 release 源码复核） | 作用与边界 |
| --- | ---: | --- |
| daemon heartbeat | 15 秒 | Runtime 存活信号 |
| runtime stale threshold | 150 秒 | 加 30 秒 sweeper 周期，最迟约 3 分钟判离线 |
| daemon poll interval | 30 秒 | WebSocket 通知之外的领取补偿 |
| offline queued expiry | `MULTICA_RUNTIME_RECONNECT_GRACE=3h` | 仅当 Runtime 心跳缺席和 Task 排队时间都超过该宽限才 `failed/queued_expired`；在线但繁忙的队列不按年龄淘汰 |
| dispatched timeout | 5 分钟 | CLI 长时间未启动则失败 |
| running server backstop | 9000 秒，但要求 Runtime 心跳也 stale | 健康心跳的长任务不会按此墙钟被杀 |
| absolute `agent_timeout` | 0，不限制 | 可用 `MULTICA_AGENT_TIMEOUT` 设置硬上限 |
| idle watchdog | 2 小时 | 无 daemon-visible message 且队列为空时判停滞；OpenCode 默认收窄为 10 分钟 |
| tool watchdog | 默认跟随 idle watchdog（2 小时） | tool_use 后长期没有 tool_result 的后备限制，可用独立变量覆盖或设 0 禁用 |
| Codex semantic inactivity | 默认取 idle/tool watchdog 较大值（通常 2 小时） | 无有效语义进展时失败；`MULTICA_CODEX_FIRST_TURN_TIMEOUT` 必须严格小于该值 |
| daemon max concurrency | 20 | `MULTICA_DAEMON_MAX_CONCURRENT_TASKS` |
| Agent max concurrency | 默认 6，范围 1 到 50 | 与 daemon slot 共同限制 |
| generic auto attempts | 2 | 首次执行 + 一次自动重试 |
| provider network attempts | 3 | 第三次约延迟 5 秒 |
| local directory wait | 无独立超时 | 等锁释放；Runtime 故障和用户取消仍生效 |
| offline unused Runtime cleanup | 7 天 | 仅清理无绑定 Agent 的离线 Runtime |

这些是代码默认，不是服务等级承诺。环境变量、CLI config、未来 release 和 provider 行为都可能改变实际结果。

---

## 附录 D：生产检查清单

### D.1 版本与供应链

- [ ] Backend、frontend、daemon/CLI 全部固定 `v0.13.0` 或 image digest，不使用 `latest`。
- [ ] 记录 `v0.13.0` lightweight tag 指向的 source commit `35b54a3742bb51bdf5ffa688655367ec98044862`，不要把 main 当 release。
- [ ] 固定 Helm Chart version/digest、PostgreSQL/pgvector 和 provider CLI 版本。
- [ ] 检查镜像来源、SBOM/CVE、TLS reverse proxy 和依赖 registry。

### D.2 数据与恢复

- [ ] PostgreSQL 定期备份，并在隔离环境完成恢复演练。
- [ ] Compose uploads volume、Helm PVC 或 S3 bucket 与数据库一起备份。
- [ ] 备份按 secret 级别加密，因为包含明文 `custom_env`。
- [ ] 验证恢复后的 Issue、Task transcript、附件、Agent Access 和 Channel/VCS 配置。
- [ ] 明确 Runtime 本地 workdir/session 不属于服务端备份。

### D.3 Runtime 安全

- [ ] daemon 使用专用 Unix 用户、容器或 VM，不使用个人日常账号。
- [ ] 不把个人 SSH key、云管理员凭据和无关 kubeconfig 暴露给 daemon。
- [ ] VCS、云和部署凭据最小权限、可轮换、按 Runtime 池拆分。
- [ ] 把 Codex `danger-full-access` 和 Claude Code `bypassPermissions` 纳入 threat model。
- [ ] 对 webhook/Channel/外部附件驱动的 Agent 使用更严格 egress 和低权限 Runtime。
- [ ] 审计 Skill、MCP、custom args 和 wrapper script 来源。

### D.4 权限与工作流

- [ ] 新 Agent 默认 Only me，验证后再扩大 Access。
- [ ] 确认 owner/admin 不能绕过 Agent Access 的产品预期。
- [ ] 明确 `completed != done`，由 Agent 交付 `in_review`，人类确认 `done`。
- [ ] 明确改负责人或 Issue 状态不会停止活动 Task。
- [ ] Squad leader 的委派、终止和父 Issue 综合规则写入 instructions。
- [ ] `run_only` 只用于无需自动重试且可接受下个周期再运行的工作。

### D.5 运维与告警

- [ ] `/readyz` 或 `/healthz` 纳入负载均衡与告警，确认 DB/migrations 都为 `ok`。
- [ ] 监控 queued age、`queued_expired`、Runtime offline 和 failure reason。
- [ ] 检查 `task_usage_hourly` 新鲜度与 `sys_cron_executions`。
- [ ] 容量规划同时覆盖 daemon 20、Agent 6、provider 配额、磁盘和目录锁。
- [ ] 企业微信多副本部署验证 socket-owner relay、去重、顺序、未投递原因与持连接实例故障转移。
- [ ] migration、升级、daemon 分批发布和回滚都先在 staging 验证。

---

## 附录 E：官方文档与源码证据

以下原有链接固定到 `v0.4.32` commit `d60775aa9394b911b18701a326f655465604e7d1`，用于复核 1.5–1.7 节及既有章节的历史基础；v0.4.33–v0.13.0 的新增或已变化行为固定到当前 source commit `35b54a3742bb51bdf5ffa688655367ec98044862`：

- [v0.13.0 exact source](https://github.com/multica-ai/multica/tree/35b54a3742bb51bdf5ffa688655367ec98044862)
- [v0.13.0 Release](https://github.com/multica-ai/multica/releases/tag/v0.13.0)
- [v0.6.2 exact source（历史基线）](https://github.com/multica-ai/multica/tree/7ab92d7622ecd81d179a8d83ae2dea74835a5069)

- [v0.6.2 exact source](https://github.com/multica-ai/multica/tree/7ab92d7622ecd81d179a8d83ae2dea74835a5069)
- [v0.13.0 protocol family 与统一 Backend 接口](https://github.com/multica-ai/multica/blob/35b54a3742bb51bdf5ffa688655367ec98044862/server/pkg/agent/agent.go)
- [25 个 protocol family 与统一 Backend 接口（v0.6.2 历史）](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/pkg/agent/agent.go)
- [CodeArts 与其他 Runtime 安装前置](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/apps/docs/content/docs/install-agent-runtime.zh.mdx)
- [v0.6.2 Task 排队、Runtime 恢复与并发语义](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/apps/docs/content/docs/tasks.zh.mdx)
- [v0.6.2 daemon 默认超时与进程管理](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/internal/daemon/config.go)
- [Issue lifecycle rollout 与混合版本协议](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/docs/issue-status-lifecycle-rollout.md)
- [四类 lifecycle 兼容 migration](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/migrations/478_issue_status_category_expand.up.sql)
- [Triage 独立 column 与无 backfill migration](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/migrations/483_issue_triage_state.up.sql)
- [Triage constraint validation](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/migrations/489_issue_triage_state_validate.up.sql)
- [撤回 reserved Triage key](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/migrations/490_drop_triage_status_key_reservation.up.sql)
- [Triage write guard](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/internal/handler/issue_triage_guard.go)
- [Triage no-executor 回归测试](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/internal/handler/issue_triage_no_run_test.go)
- [Codex usage 与 thread ownership](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/pkg/agent/codex.go)
- [Agent activity outcome 统计](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/internal/handler/agent_activity_outcomes_test.go)
- [Desktop 与 self-hosted 配置](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/apps/docs/content/docs/desktop-app.zh.mdx)
- [Channel 支持与社区维护边界](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/apps/docs/content/docs/channels.zh.mdx)
- [Plugin Public API / hook handler](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/internal/handler/plugin_hook.go)
- [多副本 WeCom reply relay](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/server/internal/integrations/wecom/relay_outbound.go)
- [命名开发环境生命周期脚本](https://github.com/multica-ai/multica/blob/7ab92d7622ecd81d179a8d83ae2dea74835a5069/scripts/dev-env.sh)

Release 链：[v0.4.41](https://github.com/multica-ai/multica/releases/tag/v0.4.41)、[v0.4.42](https://github.com/multica-ai/multica/releases/tag/v0.4.42)、[v0.4.43](https://github.com/multica-ai/multica/releases/tag/v0.4.43)、[v0.4.44](https://github.com/multica-ai/multica/releases/tag/v0.4.44)、[v0.5.0](https://github.com/multica-ai/multica/releases/tag/v0.5.0)、[v0.5.1](https://github.com/multica-ai/multica/releases/tag/v0.5.1)、[v0.5.2](https://github.com/multica-ai/multica/releases/tag/v0.5.2)、[v0.5.3](https://github.com/multica-ai/multica/releases/tag/v0.5.3)、[v0.6.2](https://github.com/multica-ai/multica/releases/tag/v0.6.2)、[v0.13.0](https://github.com/multica-ai/multica/releases/tag/v0.13.0)。当前 `main@d24fa0daa9b849655e02b049311dabf149512695` 已领先 `v0.13.0`，不用于承诺未来 release 的能力。

### E.1 产品定位与对象模型

- [v0.4.32 中文 README 与 Runtime/技术栈基础](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/README.zh.md)
- [核心概念](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/concepts.zh.mdx)
- [Workspace](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/workspaces.zh.mdx)
- [Project](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/projects.zh.mdx)
- [Issue 七状态与无固定流转](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/issues.zh.mdx)
- [`IssueStatus` TypeScript 类型](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/packages/core/types/issue.ts)
- [Issue update、触发与不隐式取消活动 Task](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/handler/issue.go)
- [Saved Issue View schema](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/265_issue_view.up.sql)
- [Saved View scope variant 约束](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/269_issue_view_workspace_variant.up.sql)

### E.2 执行、Task 与重试

- [Multica 完整执行链](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/how-multica-works.zh.mdx)
- [Task 八状态、超时和重试官方文档](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/tasks.zh.mdx)
- [Issue 分配与 Runtime 固定绑定](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/assigning-issues.zh.mdx)
- [Task enqueue、`runtime_id` 快照和重试服务](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/service/task.go)
- [Task 默认 attempt/max_attempts migration](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/055_task_lease_and_retry.up.sql)
- [`waiting_local_directory` 状态 migration](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/109_agent_task_waiting_local_directory.up.sql)
- [`deferred` 状态 migration](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/128_comment_routing_escalation.up.sql)
- [Runtime/Task sweeper 默认阈值](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/cmd/server/runtime_sweeper.go)
- [Task 内 daemon status 与 disk-usage scope](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/cmd/multica/cmd_daemon.go)

### E.3 Agent、权限与 provider

- [Agent 概念、配置和三档 Access](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/agents.zh.mdx)
- [工作区角色与 Access 分离](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/members-roles.zh.mdx)
- [Agent invocation permission 实现](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/handler/agent_permission.go)
- [Agent Access migration](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/130_agent_invocation_permission.up.sql)
- [Skill 模型](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/skills.zh.mdx)
- [v0.4.32 provider 与统一 Backend 接口](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/pkg/agent/agent.go)
- [DeepSeek Harness 探测与 probe](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/daemon/agents_probe.go)
- [DeepSeek Harness 安装与 `DEEPSEEK_API_KEY`](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/install-agent-runtime.zh.mdx)
- [本地目录 `in_place`/`worktree`、回放与失败保留](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/project-resources.zh.mdx)
- [Private Skill Plugin V1 manifest、校验与回滚](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/developers/private-plugins.mdx)
- [Oh-My-Pi Runtime identity 与 Pi protocol 复用](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/pkg/agent/builtin_runtimes.go)
- [daemon 默认参数与 20 并发](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/daemon/config.go)
- [Agent 默认并发和 1 到 50 范围](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/agentconfig/concurrency.go)
- [Agent dotenv 批量编辑 parser](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/packages/views/agents/components/tabs/env-file.ts)
- [工作区根、临时目录和 Codex 首轮超时](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/environment-variables.zh.mdx)

### E.4 协作入口

- [评论提及与回复路由](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/mentioning-agents.zh.mdx)
- [Squad leader 委派协议](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/squads.zh.mdx)
- [Chat 私有会话](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/chat.zh.mdx)
- [Chat history 服务端 transcript fallback](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/handler/chat_history.go)
- [Autopilot 两种模式和触发器](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/autopilots.zh.mdx)
- [Channel 支持与企业微信单副本说明](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/channels.zh.mdx)
- [人类专用 Inbox](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/inbox.zh.mdx)

### E.5 安全与 secret

- [官方安全模型](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/apps/docs/content/docs/security-model.zh.mdx)
- [Codex sandbox policy](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/daemon/execenv/codex_sandbox.go)
- [Claude Code `bypassPermissions` adapter](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/pkg/agent/claude.go)
- [`custom_env` plaintext JSONB migration](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/040_agent_custom_env.up.sql)
- [`custom_env` plaintext reveal 与审计 endpoint](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/handler/agent_env.go)
- [Task-bound `MULTICA_TOKEN` 与 daemon 执行](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/daemon/daemon.go)
- [单附件短期 download capability](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/handler/attachment_capability.go)

### E.6 自托管、运维与许可证

- [Self-Hosting Guide](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/SELF_HOSTING.md)
- [Advanced Self-Hosting Guide](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/SELF_HOSTING_ADVANCED.md)
- [Docker Compose](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/docker-compose.selfhost.yml)
- [Backend migration entrypoint](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/docker/entrypoint.sh)
- [Helm values](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/deploy/helm/multica/values.yaml)
- [Helm backend probes、PVC 与 migration](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/deploy/helm/multica/templates/backend.yaml)
- [`/readyz` 与 `/healthz` readiness 实现](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/cmd/server/health.go)
- [`task_usage_hourly` 与 scheduler 启动](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/cmd/server/main.go)
- [`sys_cron_executions` migration](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/113_sys_cron_executions.up.sql)
- [Workspace 有界事务清理与 lock timeout](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/internal/handler/workspace.go)
- [Workspace Task owner write fence](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/server/migrations/284_task_owner_row_fence.up.sql)
- [Multica License](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/LICENSE)
- [NOTICE](https://github.com/multica-ai/multica/blob/d60775aa9394b911b18701a326f655465604e7d1/NOTICE)

本文固定的是 2026-12-02 复核的 `v0.13.0`。未来 release 可能改变 provider 数量、默认 sandbox policy、状态、重试、部署清单或许可证；升级时必须重新审计 release tag、source commit、migration、daemon 与许可证文本。

### E.7 合并前历史证据（迁移审计）

以下链接和配置片段来自合并前 `v0.5.3`/`main@12f8f3f` 文档。当前正文已升级到 `v0.13.0@35b54a3`；历史证据只用于复核迁移前内容，不改变当前 release 的稳定边界。

- v0.5.3 LICENSE：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/LICENSE>
- v0.5.3 NOTICE：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/NOTICE>
- v0.5.3 README.zh.md：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/README.zh.md>
- v0.5.3 Channel 文档：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/apps/docs/content/docs/channels.zh.mdx>
- v0.5.3 Desktop 文档：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/apps/docs/content/docs/desktop-app.zh.mdx>
- v0.5.3 Agent Runtime 文档：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/apps/docs/content/docs/install-agent-runtime.zh.mdx>
- v0.5.3 Task 文档：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/apps/docs/content/docs/tasks.zh.mdx>
- v0.5.3 Workspace 图片：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/apps/docs/public/images/docs/workspace-overview.webp>
- v0.5.3 Issue lifecycle rollout：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/docs/issue-status-lifecycle-rollout.md>
- v0.5.3 开发环境脚本：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/scripts/dev-env.sh>
- v0.5.3 daemon config：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/internal/daemon/config.go>
- v0.5.3 Agent activity 回归：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/internal/handler/agent_activity_outcomes_test.go>
- v0.5.3 Triage guard：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/internal/handler/issue_triage_guard.go>
- v0.5.3 Triage no-run 回归：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/internal/handler/issue_triage_no_run_test.go>
- v0.5.3 Plugin hook：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/internal/handler/plugin_hook.go>
- v0.5.3 WeCom relay：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/internal/integrations/wecom/relay_outbound.go>
- v0.5.3 lifecycle migration：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/migrations/478_issue_status_category_expand.up.sql>
- v0.5.3 Triage state migration：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/migrations/483_issue_triage_state.up.sql>
- v0.5.3 Triage validation migration：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/migrations/489_issue_triage_state_validate.up.sql>
- v0.5.3 reserved Triage key migration：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/migrations/490_drop_triage_status_key_reservation.up.sql>
- v0.5.3 Agent contract：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/pkg/agent/agent.go>
- v0.5.3 Codex adapter：<https://github.com/multica-ai/multica/blob/ff8b285497809e084915016c40c2bc5e5991ffbc/server/pkg/agent/codex.go>
- v0.5.3 exact source：<https://github.com/multica-ai/multica/tree/ff8b285497809e084915016c40c2bc5e5991ffbc>
- 合并前 main exact source：<https://github.com/multica-ai/multica/tree/12f8f3f31111564e5e1b9aac3f7f916e8bba4039>
- v0.5.3 Workspace 图片 raw source：<https://raw.githubusercontent.com/multica-ai/multica/ff8b285497809e084915016c40c2bc5e5991ffbc/apps/docs/public/images/docs/workspace-overview.webp>

合并前部署配置代码块保留如下，作为原始代码块 SHA-256 的验收锚点：

```text
MULTICA_IMAGE_TAG=v0.5.3
```

```yaml
images:
  backend:
    tag: v0.5.3
  frontend:
    tag: v0.5.3
```

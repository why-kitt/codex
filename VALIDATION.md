# rust-v0.180.0 轻量适配验证

2026-12-27（北京时间）两次查询 GitHub 官方最新正式 release，均为 `rust-v0.180.0`，发布于北京时间 2026-12-23 09:47:07。标签对象为 `3faccb326e929ab5f813ba00237b1b598b3fc618`，源码提交为 `cc8ab2ea5654c15673ca3095fee461c88429a0c3`，源码树为 `50f6bb9acd1de7aaf1275b376b4755e9282883d3`。查询时 `0.181.0` 仍为预发布版。

- 从官方提交归档提取干净源码，与 Git Data API 返回的源码树比对，42 个现有补丁目标和 32 个构建相关文件的 Git blob SHA 全部一致。9 个新建目标均未占用。
- 修复 3 处失效锚点，保留 MCP 进度事件的即时转发、压缩前对待提交输入的长度检查和子代理的 `turn_cost` 初始化。按回复数压缩接入新版 `CompactionFallback`，复核了 `run_auto_compact` 的 7 处调用，包括 Stop hook 续接。
- `--autoretry` 在本地交互会话首次请求前开启与 `/reconnect-auto` 共用的进程开关。静态核对了参数合并、进程内后端选择、状态查询和重试判断。补丁包含默认关闭、重复开启、手动切换、初始提示词及 `resume`、`fork`、`agents` 参数解析的 Rust 测试。
- 6 组补丁的 164 项编辑通过 `--check` 并实际应用至 51 个文件。50 个 Rust 文件通过 `rustfmt --check --edition 2024 --config skip_children=true`。生成的完整补丁在干净源码上通过 `git apply --check --whitespace=error`，构建仓库通过 `git diff --check`。
- 配置 schema 的 511 个本地引用均可解析，重试开关未进入持久化配置。工作流 YAML、7 段 Bash 和 7 段 PowerShell 通过语法检查。核对了 5 个 Windows 构建目标和 11 个打包参数，上游工具链为 `1.99.1`，V8 为 `152.2.0`。
- 向官方打包脚本提供 6 个占位文件，并将 Cargo 路径指定为不存在的程序。ZIP 完整性、7 个文件的布局及 manifest 的版本和 `execServer` 字段通过检查。
- 按要求未在本地编译，未运行 Cargo、Bazel、Rust 类型检查、单元测试或真实二进制。工作流已加入 `--autoretry` 参数冒烟检查，本次未触发 CI 或发布。

## rust-v0.178.0 历史记录

2026-12-17（北京时间）查询 GitHub 官方最新正式 release，确认为 `rust-v0.178.0`。发布时间为 `2026-12-15T22:13:51Z`，即北京时间 2026-12-16 06:13:51。官方标签对象为 `fa33ba54c77c5b3075b8502471d26b9d95896309`，源码提交为 `1009efd55b938f3e7c7e04d2ca19e4e54b2d389d`，源码树为 `d8bc720203e47ce29dc5c88b9ff19b47a501b905`。同时核对近期 release，`0.179.0` 和 `0.180.0` 的条目均为预发布版本。

- 构建仓库已刷新 `origin/master`，远端无新增提交。Git 源码拉取出现传输中断，改用官方 Git Data API 获取完整源码树元数据，并下载 91 个补丁目标、接口和打包相关文件；每个文件的 Git blob SHA 均与官方源码树一致。
- 适配两处失效锚点。`stateless-responses.json` 将 WebSocket 禁用条件接入新版 `active_websocket_generation`，覆盖预连接和普通请求，保留上游的 HTTP 冷却恢复与永久禁用状态。`subagent-full-access.json` 保留新增的 `ThreadEvictionPolicy` 导出并注册权限同步模块。
- 6 组补丁的 155 项编辑在干净源码上检查和实际应用全部通过，覆盖 49 个文件。上游与补丁目标重叠的文件有 25 个；已复核模型客户端构造器、权限快照接口以及两处重构，完整上游差异保存在隔离检查目录。
- 48 个 Rust 文件通过本机已有 `rustfmt --check --edition 2024 --config skip_children=true`。这是语法和格式检查，不是 Rust 类型检查。
- 配置 schema 的 JSON 可解析，506 个本地引用全部有效。按回复数压缩仍为可选非负整数，子代理权限继承和无状态 Responses 配置仍为可选布尔值，强制重试开关仍不进入持久化 schema。
- 构建工作流 YAML、7 段 Bash 和 7 段 PowerShell 全部通过语法检查，11 个打包参数与上游实际 CLI 定义匹配。V8 版本改用官方解析脚本，下载同步上游的临时错误重试和缓存刷新，SHA-256 校验链保留。
- 上游工具链仍为 `1.99.1`，V8 版本为 `152.2.0`。新版打包脚本会导入 Cargo/V8 构建辅助模块，已补齐这些源码依赖并验证 CLI；工作流提供预构建的 archive、binding 和所有必需二进制。
- 使用 6 个占位文件运行官方 Windows 打包脚本，完整布局的 7 个文件、ZIP 完整性及 manifest 的版本和 `execServer` 字段检查通过。打包验证指定不存在的 Cargo 程序以防止隐式构建；没有调用 Cargo 或 Bazel。占位包不代表真实二进制构建或运行通过。
- 已生成完整源码补丁，并在干净源码目录通过 `git apply --check --whitespace=error` 检查；构建仓库通过 `git diff --check` 空白检查。
- 上级 `codex` 工作区的 49 个现有修改已核对为 0.177.4 补丁，未发现其他源码改动。本次在隔离目录完成新版验证。
- 完成前再次查询官方最新正式 release，仍为 `rust-v0.178.0`。
- 按本次要求未运行本地 `cargo build`、`cargo check`、`cargo test`、Clippy 或 Bazel 构建，未安装新工具链，未触发 CI 或发布产物。
- 临时源码、完整源码补丁和检查记录位于 `.tmp/v178-adaptation`。

## rust-v0.177.4 历史记录

2026-12-13（北京时间）查询 GitHub 官方最新正式 release，确认为 `rust-v0.177.4`。发布时间为 `2026-12-12T21:59:07Z`，即北京时间 2026-12-13 05:59:07。官方标签对象为 `14cc20e95e9a22439fdd9a5ae1a52a6b3269263e`，源码提交为 `50c90d2e9294930c2a5ee77eb106498f1e2a096e`，源码树为 `bfa3392f43b5b6cc4ccec17303bf4f75d3798107`。

- 构建仓库已从 `origin/master` 拉取，远端无新增提交；上级 `codex` 源码仓库已直接拉取官方新版标签，标签对象与 GitHub API 一致。由同一标签的 Git 归档提取干净检查目标，归档中的源码提交与标签解引用结果一致。
- 6 组补丁的 155 项编辑在干净源码上检查和实际应用全部通过，覆盖 49 个文件；本版无需修改补丁 JSON。
- 上游共修改 9 个文件，其中 `core/src/client.rs`、`core/src/session/session.rs`、`core/src/session/turn_context.rs` 与补丁目标重叠。已核对移除预测请求访问计划传播与校验的改动，并逐处比较干净源码和补丁后源码的版本差异，3 处上游改动均完整保留。
- 48 个 Rust 文件通过本机 `rustfmt --check --edition 2024 --config skip_children=true`。这是语法和格式检查，不是 Rust 类型检查。
- 配置 schema 的 JSON 可解析，503 个本地引用全部有效；按回复数压缩配置仍为可选整数，强制重试开关仍不进入持久化 schema。
- 构建工作流 YAML 可解析，11 个打包参数均与上游实际 CLI 定义匹配。打包实现、Cargo.lock、CI 设置和 Rust 工具链未发生变化；工作区配置仅更新发布版本号，上游工具链仍为 `1.99.1`。
- 已生成完整源码补丁，并在干净源码目录通过 `git apply --check --whitespace=error` 检查。
- 上级 `codex` 源码已切换到 `patch/rust-v0.177.4-force-retry` 并应用全部补丁，49 个文件与隔离检查结果逐一一致，源码和构建仓库均通过 Git 空白检查。旧改动保存在 stash `d4e1ee5ab4ee52c31a5e0d99a4dc7de4bb379753`，原 `.tmp` 缓存及更早的 stash 保留。
- 完成前再次查询官方最新正式 release，仍为 `rust-v0.177.4`。
- 按本次要求未运行本地 `cargo build`、`cargo check`、`cargo test` 或 Clippy，未安装新工具链，未触发 CI 或发布产物。
- 临时源码、完整源码补丁和检查记录位于 `.tmp/v1774-adaptation`；旧源码的 49 个补丁文件已按原始字节备份到其 `source-backup` 目录。

## rust-v0.177.3 历史记录

2026-12-12（北京时间）查询 GitHub 官方最新正式 release，确认为 `rust-v0.177.3`。发布时间为 `2026-12-11T23:26:08Z`，即北京时间 2026-12-12 07:26:08。官方标签对象为 `2fa942ab837a7506bdaba759072956717f496a9d`，源码提交为 `58a34cdec07973026e933ce8ee6d436df11d22b9`，源码树为 `6d2ef2fbbd4b3e2f6b1e9281e1e2dc0a0447afd3`。

- 普通 GitHub Git 连接不稳定，改从官方 Git Data API 获取 32 个增量源码 blob，逐一验证 Git SHA。结合上一版已有对象生成的完整源码树、原始 commit 和 annotated tag 均与官方 SHA 完全一致；从这些已核验对象的 Git 归档提取干净检查目标。
- 6 组补丁的 155 项编辑在干净源码上检查和实际应用全部通过，覆盖 49 个文件；本版无需修改补丁 JSON。
- 上游改动仅与两个补丁目标重叠：`model-provider-info/src/lib.rs` 新增模型常量，`model-provider/src/capabilities.rs` 新增云端提供商的 Persistent reasoning 过滤。已核对实际代码并比较补丁前后的版本差异，两处上游改动均完整保留。
- 48 个 Rust 文件通过本机 `rustfmt --check --edition 2024 --config skip_children=true`。这是语法和格式检查，不是 Rust 类型检查。
- 配置 schema 的 JSON 可解析，503 个本地引用全部有效；按回复数压缩配置仍为可选整数，强制重试开关仍不进入持久化 schema。
- 构建工作流 YAML 可解析，11 个打包参数均与上游实际 CLI 定义匹配。打包实现、工作区构建配置和 Rust 工具链未发生变化（仅发布版本号更新）；上游工具链仍为 `1.99.1`。
- 已生成完整源码补丁，并通过 `git apply --check --whitespace=error` 检查。
- 上级 `codex` 源码仓库已拉取该官方标签并切换到 `patch/rust-v0.177.3-force-retry`。49 个补丁文件与隔离检查结果逐一一致，源码和构建仓库均通过 Git 空白检查。旧改动保存在 stash `44729f1277062cf0f5673feca6028d332ef9d1b3`，原 `.tmp` 缓存保留。
- 完成前再次查询官方最新正式 release，仍为 `rust-v0.177.3`。
- 按本次要求未运行本地 `cargo build`、`cargo check`、`cargo test` 或 Clippy，未安装新工具链，未触发 CI 或发布产物。
- 临时源码、已核验 Git 对象和检查记录位于 `.tmp/v1773-adaptation`；旧源码的 49 个补丁文件已按原始字节备份到其 `source-backup` 目录。

## rust-v0.177.1 历史记录

2026-12-11 查询 GitHub 最新正式 release，为同日发布的 `rust-v0.177.1`。已核对标签与官方源码提交 `68bee04c62461278e97c4b88a9b04770aaa8539b`，并在上级 `codex` 仓库拉取该标签。

- 从同一标签的 Git 归档提取干净源码，检查并实际应用 6 组补丁，共 155 项编辑、49 个文件。
- 适配新版共享重试入口，普通请求和前台压缩采用进程内设置，后台远程压缩保留上游独立上限；固定间隔也适用于传输回退。
- 新增无参 `/reconnect-auto`，每次输入原子切换并显示开启/关闭提示。强制模式仅补足临时上游 408、429、5xx 与容量错误的重试等待，沿用现有次数上限；原有认证、额度、配置、输入和取消错误分类保留。
- 48 个 Rust 文件通过本机 `rustfmt --check --edition 2024 --config skip_children=true`。这是语法和格式检查，不是 Rust 类型检查；上游要求的工具链仍为 `1.99.1`。
- 配置 schema 的 JSON 可解析，503 个本地引用全部有效；强制开关未加入持久化 schema，默认关闭并只保存在进程内。
- 上级源码已切换到 `patch/rust-v0.177.1-force-retry`，155 项补丁实际应用成功，49 个修改文件与已检查的结果一致（忽略 Windows 换行差异）。本次命令调整只增量同步对应文件。旧改动保存在 stash `6dacdaff3f4db9229be9fff2132ff50de0d1ef45`；额外备份在 `.tmp/v177-adaptation/source-backup`，原 `.tmp` 缓存保留。
- 构建工作流 YAML 可解析，打包脚本仍支持工作流使用的各项预构建二进制参数；Git 差异通过空白检查。
- 新增错误边界、连续切换、无参命令注册，以及任务运行中、侧边对话、排队分派的 Rust 回归源码；未执行 Rust 回归测试。
- 按本次要求未运行本地 `cargo build`、`cargo check`、`cargo test` 或 Clippy，未安装新工具链，未触发 CI 或发布产物。

## rust-v0.174.0 历史记录

2026-12-05 查询 GitHub 最新正式 release，为 2026-12-04 发布的 [`rust-v0.174.0`](https://github.com/openai/codex/releases/tag/rust-v0.174.0)。已核对标签对象 `1aa9d8b4d3737552402b954ea6cd8a83e8307605`，官方源码归档记录的提交为 `2d42293d1d32079068f1e4ed8aa70fdbf146ec01`。

- 在从官方归档提取的干净补丁目标上，依次运行 `apply_patches.py --check` 和实际应用。5 组补丁共 146 项编辑通过，覆盖 49 个文件。
- 适配中转站兼容补丁的回归测试，改用新版模型客户端接受的 `ThreadContextIds` 和测试辅助函数 `thread_context_ids()`。
- 补丁后的配置 schema 可以解析，本地引用全部有效。已核对新配置 `model_auto_compact_response_interval` 的顶层可选整数类型、TOML 写法和原有三个配置入口。
- 新增回归用例覆盖会话恢复后跨轮计数、无 token 用量的工具回复触发压缩、摘要不计数，以及阈值再次在最终回复处触发。该用例只做源码检查。
- 48 个 Rust 文件通过本机 `rustfmt --check --edition 2024 --config skip_children=true`。按要求未在本地编译或做 Rust 类型检查，未运行测试或触发 CI。

## rust-v0.172.0 历史记录

2026-11-26 拉取上游最新正式 release：[`rust-v0.172.0`](https://github.com/openai/codex/releases/tag/rust-v0.172.0)（2026-11-24 发布）。源码基线：`3d86e43b075adeba2193ec5c22ac92f55afd82e6`。

- 4 组补丁在干净 release 源码上检查、应用：100 项编辑全部通过，覆盖 41 个文件；最终源码与补丁预览逐文件一致。
- 40 个 Rust 文件通过本机已有的 Rust 1.95.0 `rustfmt --check --edition 2024 --config skip_children=true`。这是语法与格式检查，不是 Rust 1.99.1 类型检查。
- 核对并适配模型客户端构造器、`Arc<Prompt>` 请求参数、会话权限同步和子代理环境快照；移除上游已包含的 `StepContext` 共享数据补丁。现有回归测试源码已适配，未执行测试。
- 工作流 YAML、7 段 Bash 和 7 段 PowerShell 通过语法检查。CI 自动读取上游工具链 `1.99.1`，显式构建并提供新增的 `codex-exec-server.exe`；在依赖解析前启用 Git 长路径和 `CARGO_NET_GIT_FETCH_WITH_CLI=true`。
- 配置 schema 的 JSON、本地引用和 3 个补丁配置入口检查通过；未运行 Cargo schema 生成器。
- 用 6 个占位文件运行上游官方 Windows 打包脚本：完整布局、ZIP 和 manifest 的 `execServer` 字段检查通过，未调用 Cargo。占位包不代表真实二进制构建或运行通过。
- 按用户要求未运行本地 `cargo build`、`cargo check`、测试或 Clippy，未安装新 Rust 工具链，未构建最终 Windows 发布包。
- [首轮 GitHub Actions](https://github.com/why-kitt/codex/actions/runs/45780241773) 在刷新 lockfile 时失败：Cargo 默认 Git 后端检出 `rusty_v8/third_party/rust` 子模块时路径过长。已补齐上游 `setup-ci` 的两项 Git 设置，修复后的完整构建待新一轮 CI 验证。
- 临时源码和检查产物位于 `.tmp/upstream-rust-v0.172.0` 与 `.tmp/v172-adaptation`，不属于发布产物。

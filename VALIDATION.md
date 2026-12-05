# rust-v0.174.0 轻量适配验证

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

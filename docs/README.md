# Protocol 文档索引

kurobridge-ws 协议的文档入口。帧名与字段的唯一事实来源是 `src/` 的 zod schema——任何文档与
schema 冲突时以 schema 为准并回改文档（AGENTS.md 硬性约束）。

## 按读者意图导航

| 你要做的事 | 读这些 |
|---|---|
| 实现 WS 对端客户端（协议端） | [连接生命周期](protocol/lifecycle.md) → [帧目录](protocol/frames.md) → [对端业务约定](guides/peer-conventions.md) |
| 主仓 IPC 接线（Java 薄壳 ↔ Node 子进程） | [IPC 内部通道](protocol/ipc.md) |
| 演进协议、判断版本 bump | [版本模型与 bump 规则](protocol/versioning.md) |
| 消费 / 维护金样本 | [金样本契约](protocol/fixtures.md) |
| 理解本包结构与设计 | [架构总览](architecture/overview.md)、[决策档案](architecture/decisions.md) |

## 仓库地图

- `src/` —— zod schema SSOT（`meta` / `frame` / `messages/ws` / `messages/ipc` / `fixtures` / `index`）
- `fixtures/v1.0/` —— 现行金样本集与 `SHA256SUMS`，随 npm 包分发的物理契约（`v0.4/`、`v0.5/` 为历史只读夹具）
- `scripts/` —— 门禁脚本（金样本三方校验、版本锚、文档死链），盘点见 [scripts/readme.md](../scripts/readme.md)
- `.github/workflows/` —— CI 门禁（`ci.yml`）与 OIDC 发布流水线（`release.yml`）
- 工作流与硬性约束见仓库根 [AGENTS.md](../AGENTS.md)

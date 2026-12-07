# Protocol 工程指南

> **上下文省流铁律（必读）**：
>
> 1. **按需读文档**：严禁开局通读全仓文档。仅在修改协议帧、版本或夹具时按需读取对应的 `docs/protocol/` 或 `docs/architecture/` 文档。
> 2. **禁止全量刷屏**：日常修改优先精确跑单文件测试（`pnpm exec vitest run <文件>`）；构建使用 `pnpm build:quiet`；`pnpm check` / `pnpm gate` 已覆盖静态检查与静默构建，严禁在已跑门禁后重复跑 `lint` 或裸 `pnpm build`。
> 3. **不读产物与依赖目录**：严禁读取 `dist/`、`node_modules/` 及无关的历史只读夹具目录。

## 项目概览

Protocol（发布包名 `@kuro-bridge/protocol`，MIT 协议）：`kurobridge-ws` 线协议的唯一契约源（SSOT），向 MC 服务端实现（`Omni`、`PureJE`、`PureBE`）与聊天对端（`Adapter-Koishi`、第三方对端）提供 zod schema、跨仓规格文档与随包分发的金样本夹具。技术栈：pnpm + TypeScript (ESM + CJS 双格式) + tsdown + Biome + Fallow + Vitest。

## 硬性约束

1. **SSOT 唯一**：`src/` 的 zod schema 是 `kurobridge-ws` 消息类型的唯一来源。任何消费方严禁手写消息类型，必须从 `@kuro-bridge/protocol` 导入。
2. **四件套同改**：任何协议变更必须在同一次提交内同步更新：① `src/` schema、② `docs/protocol/` 规格文档（按变更面更新 `lifecycle.md` / `frames.md` / `ipc.md`）、③ `fixtures/` 金样本（结构格式变更同步更新 `docs/protocol/fixtures.md`）、④ `docs/protocol/versioning.md`。缺一不可；协议语义严禁自行发明，须先在 `docs/protocol/versioning.md` 立条目后再改 schema。
3. **包版本与协议版本恒等**：`package.json` 的 `version` 必须严格等于 `src/meta.ts` 的 `PROTOCOL_VERSION`（由 `pnpm verify:version` 校验）；协议版本演进即包版本演进，不引入 changesets。
4. **`src/` 零 Node API**：`tsconfig.json` 配置 `types: []`，`src/` 与 `tests/` 严禁引入 `fs`、`process`、`ws` 等 Node API（夹具测试通过静态 JSON import 引入），target 为 ES2020，保证 QuickJS 等轻量运行时可直接执行。
5. **fixtures 物理契约**：`fixtures/` 按 `v<major>.<minor>/` 分目录存放（版本目录由 `package.json` 版本号推导）；已发布历史版本目录严格只读，只随新协议版本新增目录，不回改已发布夹具。新增金样本须同步更新对应 `SHA256SUMS` 与 `tests/fixtures.test.ts` 注册表。
6. **文档与 schema 一致**：`docs/protocol/` 为跨仓规格契约；文档与 schema 冲突时以 `src/` schema 为准并回改文档。
7. **IPC 命名空间边界**：`src/messages/ipc.ts` 为 `Omni` 全量线（Java 薄壳与 Node 子进程间通道）专用，本仓只托管 schema，`PureJE` 与 WS 对端不消费。
8. **发布链唯一**：发包仅通过 `.github/workflows/release.yml`（OIDC 可信发布与 `release` environment 审批）完成，禁止本地手动发布。

## 代码风格

- **格式与模块卫生**：4 空格缩进、LF 行尾、双引号、分号、尾逗号、行宽 100（以 `biome.jsonc` 为准）；类型导入一律使用 `import type`；禁止 `export *`；相对导入必须带 `.js` 扩展名（NodeNext + ESM）。
- **强类型约束**：开启 `strict`、`noUncheckedIndexedAccess`、`exactOptionalPropertyTypes`、`verbatimModuleSyntax`、`erasableSyntaxOnly`、`noUnusedLocals`、`noUnusedParameters`；禁止裸 `any`（确需例外须注释说明原因），外部未知输入通过 `zod` 收窄。
- **架构分层（由 `.fallowrc.jsonc` `boundaries` 强制）**：`src/meta.ts` 与 `src/frame.ts` 为零内部依赖底层；`src/messages/` 仅依赖 `src/frame.ts`；`src/fixtures.ts` 仅依赖 `src/frame.ts` 与 `src/messages/`；`src/index.ts` 为聚合公开入口；`scripts/` 保持零 `src/` 运行时依赖。
- **门禁冲突先请示**：若 Biome 或 Fallow 规则阻塞了清晰直观的实现，严禁为凑绿强拆函数、扭曲代码或擅自放宽核心配置；必须说明触发规则与根因后由维护者裁决。
- **注释规范**：注释只写当前不变量、协议语义约束与外部边界原因；严禁写入日期戳、阶段编号或历史修改流水账。

## 工作流与门禁

```bash
pnpm install                       # 安装依赖并同步 lockfile
pnpm exec vitest run <测试文件>     # 日常单文件精确测试
pnpm build:quiet                   # 静默构建双格式产物（ESM + CJS + d.ts）
pnpm check                         # Biome 检查 + 双域 TS 类型检查（src + scripts）
pnpm check:fallow                  # Fallow 死代码、依赖卫生与架构边界检查
pnpm fix                           # Biome 自动修复 + TS 类型检查
pnpm gate                          # 提交前唯一权威门禁：check + check:fallow + test + build:quiet + verify:fixtures + verify:version + verify:docs
pnpm verify:release                # 发布前终验（依赖 build 产物；校验版本锚、夹具目录、版本史与 npm pack 清单）
```

- `pnpm verify:trust` 仅在发布流水线 `publish` 阶段（具备 `id-token: write`）执行，本地运行会直接报错。
- 根 `README.md` 面向公开受众维护；修改 `package.json` 依赖时须同步更新 `pnpm-lock.yaml`。

## 文档地图

- [docs/README.md](docs/README.md)：文档总索引与意图导航
- [docs/protocol/lifecycle.md](docs/protocol/lifecycle.md)：WS 连接生命周期、握手、鉴权、能力协商与重连策略
- [docs/protocol/frames.md](docs/protocol/frames.md)：线格式、错误码、WS 帧目录与流式分段状态机
- [docs/protocol/ipc.md](docs/protocol/ipc.md)：`Omni` 全量线 IPC 通道帧规范
- [docs/protocol/fixtures.md](docs/protocol/fixtures.md)：金样本格式约定与维护流程
- [docs/protocol/versioning.md](docs/protocol/versioning.md)：双层版本模型、兼容判定与版本简史
- [docs/architecture/overview.md](docs/architecture/overview.md)：包结构、模块地图与核心设计
- [docs/architecture/decisions.md](docs/architecture/decisions.md)：协议仓架构决策档案（ADR）
- [docs/guides/peer-conventions.md](docs/guides/peer-conventions.md)：对端业务映射与跨语言序列化约定
- [scripts/readme.md](scripts/readme.md)：门禁与校验脚本清单

### Zico Zhou

[English](README.md) | **简体中文**

独立 AI 开发者，专注 **Agent 工具链**、**评测框架** 与 **开源开发者系统**。

#### 核心开源项目
- **[`honestdiff`](https://github.com/ZicoZhou10/honestdiff)**（[简体中文文档](https://github.com/ZicoZhou10/honestdiff/blob/main/README.zh-CN.md)）—— 零第三方运行时依赖、`<0.5s` 离线 Python AST 门禁，在 `git diff` 中拦截 AI 编程 Agent 悄悄删改/削弱测试（`audit`），并提供隔离留出测试回放框架（`pack` + `replay`）。基于 200 个真实开源 Python PR 离线校准（前向 PR 真误报 `0.00%` `0/197`、未过滤告警 `1.00%` `2/200`、30 例篡改召回 `100.0%`、`98.65 ms/PR`），并完成 96 次 2026-H2 高难留出实测研究（`Claude 5.5` `n=3` 对比 `Gemini 4 Neon` `n=1`，Bare 对比 `+karpathy_claude.md`）。

#### 其他开源项目
- [`mesh-eval-kit`](https://github.com/ZicoZhou10/mesh-eval-kit) — 轻量零重型依赖的 3D 网格评测框架与几何对齐基准（纯 NumPy）。
- [`agent-character-design`](https://github.com/agent-character-design/agent-character-design) — 面向行为闭环 AI Agent 设计的实践指南、规范与 [MCP Server](https://github.com/agent-character-design/acd-persona-generator-mcp)。

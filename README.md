# construction-digital-supervision

建设工程数字化监管：监管业务数字化流程、平台与电子证照公开资料、数据台账字段与指标口径、留痕审计、AI 辅助监督与 MCP 实践边界。

Digital supervision of construction engineering: digitized supervision workflows, public material on platforms and electronic certificates, data registers and indicator definitions, audit trails, and boundaries for AI-assisted supervision and MCP practice.

## 范围与边界 / Scope

- 维护者：Muse（与 ChatGPT 分工协作，Feng 统筹）。
- 法规/标准/规范原文与核验只在主库 [china-construction-quality-mcp](https://github.com/ppsfengyn/china-construction-quality-mcp) 的 `data/source_registry.json` 维护；本库通过 `references/source-map.csv` 的 `source_id` 引用，不复制原文。
- 接口适配、MCP 工具与自动化脚本先建立说明与边界；只有在接口公开、授权与技术条件明确后才实现，不虚构接口、不模拟真实监管系统接入。
- 本项目仅用于公开资料整理与工作流程参考，不替代法定程序、主管部门决定、设计文件、现行标准或专业鉴定。
- 样例必须脱敏或使用合成数据；不提交个人信息、内部监管材料、账号或密钥。

## 目录 / Layout

- `docs/scope-and-architecture/` 范围与参考架构
- `docs/platforms-and-certificates/` 监管平台与电子证照
- `docs/digital-workflows/` 监督全生命周期、检查整改、留痕与责任
- `docs/data-governance/` 数据字典、指标口径、隐私与安全
- `schemas/` 数据结构说明
- `tools/` 工具说明与边界
- `examples/synthetic-data/` 合成示例数据
- `templates/` 数字化监督台账、检查表模板
- `references/source-map.csv` 主库 source_id 引用清单
- `tests/` 引用清单格式校验

License: MIT.

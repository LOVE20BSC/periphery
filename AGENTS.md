# Agent 指引

- 开始前读 [本仓 README](README.md)，实现、接口、测试和部署入口分别查 `src/`、`test/` 与 `script/`。
- 修改外围合约行为时核对本仓接口、实现和测试，Core 行为以 `lib/core` 固定版本为准。涉及职责划分或架构取舍时按需查[仓库清单](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/repositories.md)和[相关决策](https://github.com/LOVE20BSC/matt-gov/tree/main/docs/adr)。
- 接口、依赖、事件或错误变更时按 [合约开发规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/dev-standards.md)、[事件规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/event-standards.md) 和 [错误规范](https://github.com/LOVE20BSC/matt-gov/blob/main/docs/error-standards.md) 查阅相关章节。
- 按 [README 的部署说明](README.md#部署) 与本仓 `script/deploy/` 入口验证改动，并检查对应测试。

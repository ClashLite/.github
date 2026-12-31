# 参与 Clash Lite

欢迎补充文档、验证预览版、完善规则和提交代码。可以用中文或英文参与。各仓库有自己的贡献指南时，请先按该仓库的说明操作。

## 找到合适的入口

- 使用问题请到[问答区](https://github.com/ClashLite/Clash-Lite/discussions/categories/q-a)。如果已有解答，可以在原讨论里补充适用版本。
- 新想法可以先在[建议区](https://github.com/ClashLite/Clash-Lite/discussions/categories/ideas)描述场景。需要跟进的缺陷请按[支持指南](SUPPORT.md)选择仓库。
- 涉及隐私或安全风险时，请[私下报告](SECURITY.md)。请勿在公开记录里粘贴凭据、订阅或可识别个人网络的信息。

## 提交更改

1. 搜索已有的 Issue、讨论和[公开路线图](https://github.com/orgs/ClashLite/projects/1)。准备做比较大的改动时，先说明目标、受影响的平台和取舍，方便其他人协作。
2. 从目标仓库的最新默认分支创建短期分支，例如 `fix/install-path`、`docs/linux-guide` 或 `feat/routing-preset`。客户端的公开 PR 目标为 `main`，构建和验证细节见[客户端贡献指南](https://github.com/ClashLite/Clash-Lite/blob/main/CONTRIBUTING.md)。
3. 一个 PR 聚焦一个问题。说明之前和现在的行为、验证结果和未覆盖的平台。界面改动请附脱敏后的明暗主题截图，规则改动请提供虚构域名及预期分流结果。
4. 运行对应项目的本地检查，确认没有引入个人路径、调试数据或无关的生成文件。只有文档改动时，检查示例和链接即可。提交后可在原分支持续更新。

## 维护看板

收到的建议放在「收集建议」。确认范围后移到「已确认」，开始实现时移到「开发中」，有可验证版本后移到「测试中」。确认已发布或已部署后，再移到「已发布」。合并代码和关闭 Issue 都不会直接代表上线。

请按公开信息填写模块和涉及的平台。范围尚未确认时可以留空。看板只跟踪适合公开的事项，时间安排以实际发布记录为准。

## Contributing in English

Questions and ideas are welcome in [Discussions](https://github.com/orgs/ClashLite/discussions). Start a focused branch from the target repository’s default branch. Link the original issue and describe what changed, what you tested, and any remaining limitations. Use synthetic examples and remove private data from logs and screenshots.

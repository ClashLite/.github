# Clash Lite 社区

[参与讨论](https://github.com/orgs/ClashLite/discussions) · [开发路线图](https://github.com/orgs/ClashLite/projects/1) · [使用手册](https://clashlite.github.io/ClashLite-web/guide.html) · [English guide](https://github.com/ClashLite/Clash-Lite/blob/main/README.en.md)

这里维护 Clash Lite 的[组织首页](profile/README.md)、共创指南和 GitHub 默认模板。选择和你遇到的问题最接近的入口，就能找到对应的维护仓库。

| 想做什么 | 从这里开始 |
| --- | --- |
| 下载应用或查看源码 | [桌面端与 Android](https://github.com/ClashLite/Clash-Lite) · [发布记录](https://github.com/ClashLite/Clash-Lite/releases) |
| 了解安装方式 | [Windows · Scoop](https://github.com/ClashLite/scoop-bucket) · [macOS · Homebrew](https://github.com/ClashLite/homebrew-tap) |
| 修改路由规则或文档 | [分流预设](https://github.com/ClashLite/ClashLite-Rules) · [官网](https://github.com/ClashLite/ClashLite-web) |
| 讨论用法或新想法 | [问答](https://github.com/ClashLite/Clash-Lite/discussions/categories/q-a) · [建议](https://github.com/ClashLite/Clash-Lite/discussions/categories/ideas) · [预览版](https://github.com/ClashLite/Clash-Lite/discussions/categories/beta-testing) |
| 排查故障或报告安全问题 | [支持指南](SUPPORT.md) · [私下报告](SECURITY.md) |

## 参与维护

先看[共创指南](CONTRIBUTING.md)和[社区行为准则](CODE_OF_CONDUCT.md)。路线图可在[看板](https://github.com/orgs/ClashLite/projects/1/views/1)和[分类表](https://github.com/orgs/ClashLite/projects/1/views/2)之间切换。点选模块标签即可筛选，平台可多选。

这里提供[反馈表单](.github/ISSUE_TEMPLATE)、[讨论表单](.github/DISCUSSION_TEMPLATE)和[合并请求模板](.github/pull_request_template.md)。各仓库可以保留自己的指南和表单。

[社区文件检查](.github/workflows/community.yml)在本仓库推送到 `main` 时运行。其他项目可以在现有工作流中通过 `jobs.<job_id>.uses` 调用 `ClashLite/.github/.github/workflows/community.yml@main`，并授予 `contents: read`。调用前建议把引用固定到经过审核的提交。它只读检查当前仓库中的 Markdown 链接和表单，不会发布内容或变更项目设置。

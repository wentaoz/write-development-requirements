# 通用开发需求文档技能

用于编写、评审和更新中文开发需求文档。适用于 App、后台、业务流程、运营活动和三方接入。正文按本次需求组织，已有主文档可按评审结论就地修订。

## 使用

首次安装可以把仓库克隆到 Codex 的个人技能目录。

```bash
git clone https://github.com/wentaoz/write-development-requirements.git ~/.codex/skills/write-development-requirements
```

在对话中使用 `$write-development-requirements`，附上需求描述、已有文档或评审意见。

涉及合适的页面或交互时，技能会主动询问是否需要原型，供选择只写文档、Figma 原型或可交互 HTML 原型。选择 Figma 后会检查 MCP 和目标文件权限。 [Figma MCP 接入说明](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/#codex)

需求涉及业务流程或页面流程时，技能会主动询问是否要流程图。选择加入后，流程图会显示在需求文档的独立章节中。

需要给技术整理统计指标时，也可以选择附上中文指标名、英文字段名和统计口径。粘到 Wiki 时可交付富文本表格。

[技能说明](SKILL.md) · [使用示例](references/usage-examples.md)

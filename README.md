# 微信公众号内容智能体

一个面向 Codex 的 Skill-only Plugin，用一次安装提供完整微信公众号内容生产能力：

- 选题研究与内容统筹
- 文章写作
- 封面生成
- 文章配图

## 使用

通过 PilotHub 导入：

```text
https://github.com/LiYeshu/wechat-content-expert-team
```

安装后新建 Codex 任务，例如：

```text
围绕 PilotHub 0.10.0-alpha.2 写一篇微信公众号文章，并生成封面和文章配图。
```

图片 Skills 会遵循各自的确认和图片生成后端规则。

## 运行边界

这是一个面向 **Codex** 的本地 Skill-only Plugin。请在 PilotHub 导入并安装后，在 Codex 中新建任务进行测试；`plugin://...@pilothub-local` 是本机 marketplace 引用，不能随 ChatGPT 共享对话一起迁移。在 ChatGPT 共享页面中直接调用可能出现 `Resource not found`，这表示运行环境没有挂载本机 Plugin，并不代表仓库 manifest 无效。

## 结构

```text
.codex-plugin/plugin.json
skills/
├── content-director
├── article-writer
├── baoyu-cover-image
└── baoyu-article-illustrator
```

这是逻辑专家团：Codex 是唯一执行环境，Skills 提供统筹与专业工作流。它不包含独立多 Agent Runtime、MCP 或 Hooks。

## 上游

`baoyu-cover-image` 和 `baoyu-article-illustrator` 来自 [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills)，固定版本与许可信息见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

## License

MIT

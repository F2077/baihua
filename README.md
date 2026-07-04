# 白话（baihua）

> 白话对文言。`wen` 让 Claude 说文言，`baihua` 让 Claude 说人话——全链路去 AI 味。

Claude Code 插件。SessionStart 注入，默认 ON，无需命令。让模型在对话、commit、PR、文档、代码注释里都说平实、具体、不绕弯子的话，避开「赋能 / 标志着 / 携手」和 `serves as` / `landscape` 这类 AI 套路。

## 为什么

LLM 统计上偏爱最「安全」、最通用的表达，结果是满屏「赋能、助力、携手、标志着……的重要里程碑」和 `serves as a testament to` / `nestled in the landscape`。信息密度低，读着累。

`baihua` 把这些套路列成黑名单，在 SessionStart 全量注入会话上下文，让模型每次开口或落笔前都看得见——必须显式摆出来，否则模型识别不出「赋能」这种它本觉得正常的词。

灵感来自 [humanizer](https://github.com/blader/humanizer) skill（去 AI 味的 33 条 pattern），但 `baihua` 面向中文（英文套路也带），且作为插件自动注入，不用手动 `/humanizer`。

## 覆盖范围

全链路生效：

- 对话回复
- commit message
- PR 描述
- 文档、README
- 代码注释

唯一豁免：**代码本身**（标识符、语句、结构）——那不是说话。

`baihua` 与 `git-commits`、`code-style` 等规则体系相互独立，各管各的，模型自行综合。

## 安装

在 `~/.claude/settings.json` 加两段：

```json
"extraKnownMarketplaces": {
  "baihua-marketplace": {
    "source": { "source": "git", "url": "https://github.com/F2077/baihua.git" }
  }
},
"enabledPlugins": {
  "baihua@baihua-marketplace": true
}
```

下次开会话自动生效。想关就把 `true` 改 `false`。

## 设计

- **注入策略：全量内联。** 套路每次都在 context 里。去 AI 味和加风格不一样——加风格给个原则模型能演，去 AI 味必须让模型每次都看见黑名单，否则它统计上的偏爱会赢。
- **不动工作流。** 只有 SessionStart hook，纯提示词注入，不拦截任何工具调用。
- **默认 ON，无命令。** 仿 `wen`。会话一开就生效。

详细套路表和改写示范见 [`references/平实要略.md`](references/平实要略.md)。

## 和其他插件的关系

| 插件 | 关系 |
|---|---|
| `wen`（文言） | 白话对文言，设计对仗。同时开会打架，别这么做。 |
| `fangyan`（方言） | 方言加风格，baihua 减套路，互不冲突。 |
| `humanizer`（skill） | 手动调用去 AI 味；baihua 自动注入，常驻。 |

## License

MIT

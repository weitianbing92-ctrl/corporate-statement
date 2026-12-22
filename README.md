# 企业声明写作 · corporate-statement

一个专写中文声明的 Agent Skill。给它一份草稿，或几句还没理顺的情况说明，它会把事情的来龙去脉、读者最关心的问题和已经确定的安排写成一份完整声明。

适用于企业决策说明、公开回应、致歉声明和品牌公开信。默认只给成稿，语气和篇幅随场合调整。

## 安装

用 [Skills CLI](https://github.com/vercel-labs/skills) 安装到你选择的 Agent。

```sh
npx skills add weitianbing92-ctrl/corporate-statement
```

也可以[下载 ZIP](https://github.com/weitianbing92-ctrl/corporate-statement/archive/refs/heads/main.zip)。解压后，把包含 [SKILL.md](SKILL.md) 的文件夹改名为 `corporate-statement`，整体放进所用工具的技能目录。保留 `references/`、`agents/` 和 `LICENSE`。技能本身不依赖脚本、密钥或外部服务。

## 用法

在 Codex 中用 `$corporate-statement` 调用。其他支持 [Agent Skills](https://agentskills.io/specification) 的工具按各自的方式调用即可。

告诉它**谁在发声、发生了什么、哪些安排已经确定**。有特别在意的读者、语气、渠道或字数，也可以一并告诉它。

## 示例

以下场景为虚构。

**给 Agent 的话**

> 用 `$corporate-statement` 帮江岚客运写一份说明。我们原本打算取消工作日早上 6 点 10 分从北岸到县城的渡船，因为坐的人少。听了乘客的意见，决定保留。县城早班 7 点半到岗，下一班船 7 点 40 分才开。希望说清楚为什么改了主意，语气朴实些。

**成稿示例**

> **江岚客运关于保留北岸早班渡船的说明**
>
> 听取大家的意见后，我们决定保留工作日早上6点10分从北岸开往县城的这班船。
>
> 这班船坐的人少，我们原本打算取消。可在县城上早班的乘客，7点半就得赶到单位。那时候，下一班船还要再过10分钟才从北岸出发。
>
> 安排班次，得看一班船有多少人坐，也得看坐这班船的人能不能等下一班。
>
> 谢谢大家提醒我们。工作日早上6点10分，这班船照常开。
>
> 江岚客运

更多写作示例见[如何解释一项有争议的决定](references/decision.md)和[致歉、澄清、告别等场景的写法](references/voices.md)。

## 许可

本仓库采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)，属于源码可用许可。除协议列明的排除方外，使用者可按条款使用、修改、分发和商用，分发时须保留版权和许可声明。有关 Anthropic 及关联方的限制和第三方工具使用条件，以 [LICENSE](LICENSE) 全文为准。

[协议来源](https://github.com/the-shop/mitnc) · `LicenseRef-MITNC-1.0`

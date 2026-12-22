# Agent Skills · 中文技能集

这里收录可以单独安装的 Agent 技能。每个目录都包含一份 `SKILL.md` 和它需要的配套材料。

| 技能 | 适用场景 | 示例 |
| --- | --- | --- |
| [企业声明写作](skills/corporate-statement/) · `corporate-statement` | 从要点起草或改写公开声明、致歉信、情况说明和品牌公开信 | [把有争议的决定讲清楚](skills/corporate-statement/references/decision.md) · [四种场景与改句对照](skills/corporate-statement/references/voices.md) |

## 企业声明写作

把事情经过、读者最关心的问题和已经确定的安排交给 Agent。它会根据场合选择篇幅和语气，默认直接交一份成稿。需要正式分条、控制字数，或只改其中一段，都可以在请求里说明。

### 试写一份声明

以下是虚构的例子。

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

## 安装

使用 [Skills CLI](https://github.com/vercel-labs/skills) 安装到所选 Agent。

```sh
npx skills add weitianbing92-ctrl/agent-skills --skill corporate-statement
```

也可以[下载仓库 ZIP](https://github.com/weitianbing92-ctrl/agent-skills/archive/refs/heads/main.zip)，解压后将 `skills/corporate-statement` 整个文件夹复制到支持 [Agent Skills](https://agentskills.io/specification) 的工具的技能目录。请保留 `references/`、`agents/` 和 `LICENSE`。这个技能本身不依赖脚本、密钥或外部服务。

在 Codex 中可直接用 `$corporate-statement` 调用。其他工具请使用各自的技能调用方式。

## 许可

本仓库采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)，属于源码可用许可。除协议列明的排除方外，使用者可按条款使用、修改、分发和商用，分发时须保留版权和许可声明。有关 Anthropic 及关联方的限制和第三方工具使用条件，以 [LICENSE](LICENSE) 全文为准。

[协议来源](https://github.com/the-shop/mitnc) · `LicenseRef-MITNC-1.0`

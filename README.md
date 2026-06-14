# X Algorithm Analyzer — For You Reply Strategist

> A skill that reads X's open-source recommendation algorithm (`xai-org/x-algorithm`) and turns it into one practical question: **which reply is the algorithm more likely to push?**
>
> 一个把 X 开源推荐算法（`xai-org/x-algorithm`）原理翻译成可执行判断的 skill，只回答一个问题：**哪种回复更可能被算法推广？**

---

## What it does · 它做什么

You paste a post from your For You feed. The skill reads it, checks how trustworthy it is, and gives you reply angles ranked by how well they fit the algorithm — plus 2–3 ready-to-use draft replies.

你从 For You 粘一条帖子进来。它会读懂帖子、核查可信度、按**算法契合度**给你排好回复角度，再附上 2–3 条可直接用的回复草稿。

**Pipeline · 工作流程**

- **Read** the post and profile it · 读懂帖子并画像
- **Verify** the source before writing · 写之前先核查信源
- **Rank** reply angles by algorithm fit (high / mid / low) · 按契合度排序角度
- **Flag** the traps that get suppressed · 标出会被压制的雷区
- **Output** a writing brief + draft replies · 产出撰写简报与候选回复

---

## How it works · 原理依据

It's grounded in what the public repo actually says:

它的依据来自开源仓库里**真实写明**的内容：

- **Phoenix** ranks every candidate by predicting ~a dozen engagement behaviors at once · Phoenix 同时预测十几种互动行为概率来打分
- Deep actions (`reply`, `follow_author`, `profile_click`, `dwell`) signal real interest — aim for those, not just likes · 深度行为信号价值更高，写作要瞄准它们
- Negative signals (`not_interested`, `mute`, `block`, `report`) are real point losses — avoid engagement bait · 负向信号是实打实减分，远离诱导互动
- Breaking out of your network = winning the **Out-of-Network (OON)** path · 破圈本质是赢得网外召回与打分

---

## Honest boundaries · 诚实边界

This isn't a magic exposure machine — and the skill says so every time.

它不是涨曝光神器，每次分析都会讲清楚这点。

- X open-sourced the **code and architecture**, not the trained weights or live model · 开源的是代码与架构，不是线上模型与权重
- **No fabricated scores or view predictions** — only high / mid / low fit with reasons · 不编分数、不编浏览量，只给契合度档位与理由
- Cold-start luck is real; the skill improves your odds, it doesn't guarantee reach · 冷启动有运气成分，工具提高概率而非保证曝光
- For **quality original content only** — no spam, no bait, no automation · 只服务优质原创，不做 spam / 诱饵 / 自动化

---

## How to use · 怎么用

Drop `回帖SKILL.md` into any capable LLM (Claude / Grok / GPT) as a skill or system prompt, then paste a post and ask for analysis.

把 `回帖SKILL.md` 作为 skill 或系统提示喂给任意 LLM（Claude / Grok / GPT），粘一条帖子让它分析即可。

---

## License · 许可

MIT — use it, fork it, make your replies better.

MIT —— 随便用、随便改，把回复写得更好。

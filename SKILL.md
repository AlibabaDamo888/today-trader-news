---
name: trader-news
description: "个股新闻监控：按自选股抓 Yahoo Finance 标题 + SEC EDGAR 的 8-K（财报、换帅、并购、重述、破产），只显示上次检查之后的新消息，并用涨跌幅度说明它动了多少。用户说「有什么新消息」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash, WebFetch"
---

# trader-news（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「TSLA 有什么新消息」「自选股早报」
- **用**：「怎么突然跌了」「盘前有什么新闻」
- **用**：查有没有新的 8-K 公告
- **不用**：A 股个股新闻（Yahoo/EDGAR 对美股）
- **不用**：社交媒体传闻核实
- **不用**：深度分析（用 trader-analyst / market-news-analyst）

## 怎么做

1. `python3 scripts/news.py TICKERS --no-moves --no-sec`（也可只查新闻：看 `--help`）。
2. 只保留上次时间之后的新条目，按时间倒序。
3. 每条给：时间（纽约时间）· 来源 · 标签（财报/分析师/并购/监管/宏观…）· 一句中 文要点 · 链接。
4. 末尾一句「对持仓/关注股的影响方向」，不确定的写不确定。

## 规则

- 没有新消息就说「自上次检查以来没有新消息」。
- 同一新闻不重复报。
- 只复述标题与事实，不编原因解释涨跌。

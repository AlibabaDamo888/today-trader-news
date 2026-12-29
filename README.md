# today-trader-news

```yaml
skill: trader-news
repo: https://github.com/AlibabaDamo888/today-trader-news
for: Today (todayai.cn) local skill
category: finance
what: "个股新闻监控：按自选股抓 Yahoo Finance 标题 + SEC EDGAR 的 8-K（财报、换帅、并购、重述、破产），只显示上次检查之后的新消息，并用涨跌幅度说明它动了多少。"
use_when:
  - "「TSLA 有什么新消息」「自选股早报」"
  - "「怎么突然跌了」「盘前有什么新闻」"
  - "查有没有新的 8-K 公告"
not_for:
  - "A 股个股新闻（Yahoo/EDGAR 对美股）"
  - "社交媒体传闻核实"
  - "深度分析（用 trader-analyst / market-news-analyst）"
triggers:
  - "有什么新消息"
  - "为什么跌了"
  - "盘前新闻"
  - "自选股有什么新闻"
  - "有没有新公告"
skill_path: ~/.today/skills/user/trader-news/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-trader-news.git ~/.today/skills/user/trader-news
commands:
  - "读 references/upstream-skill.md 的完整流程（Jakeschincariol/day-trader-skill）"
input: "股票代码列表"
output: "按时间倒序的新闻清单（时间/来源/标签/要点/链接）"
runtime: "Python 3 标准库（scripts/news.py），需联网 Yahoo Finance RSS 与 SEC EDGAR"
upstream: https://github.com/Jakeschincariol/day-trader-skill
upstream_stars: "13,616"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)（2026-12-28：13,616 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-trader-news.git ~/.today/skills/user/trader-news
```

说「看看我自选股有什么新消息」，把代码告诉它（如 TSLA, NVDA）。

## 实测（2026-12-28，Today Linux 沙箱）

`news.py --help` 实测可用；上游实测 `--no-moves --no-sec` 可跑（直连 Yahoo 行情接口在本沙箱不通，见 README）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
scripts/news.py
```

## 致谢

- 上游：[Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill)

## 许可证

MIT，见 `LICENSE`。

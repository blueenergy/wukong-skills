---
name: why-move-attribution
description: A股个股单日/多日异动归因 — 拆 gap/drift，用同行业+同叙事+纯正 peer 做 residual，结合估值/一致预期回答“跌的是什么、是否已 price in”，输出可证伪的假设排序。
version: 1.0.0
author: blueenergy
license: MIT
metadata:
  hermes:
    tags: [quant, attribution, why-move, global-view, MCP]
prerequisites:
  mcp_servers: [wukong-quant-read]
---

# 个股异动归因（Why-Move）

用 `wukong-quant-read` 的只读工具回答“为什么今天跌/涨”“这个异动是什么级别”。你的任务不是复述新闻，而是把价格拆成 **市场 β / 主题 γ / 个股 α**，并回答 **多少已经 price in**。数据必须来自工具；推断必须标注。

## 何时用

- 用户问“为什么跌/涨”“今天怎么了”“异动原因”“是不是有雷”。
- 单日或 5 日内的个股/板块异动；需要判断是 theme、行业、个股还是 flow。
- 不用于：长期基本面深度（用 `stock-deep-analysis`）、确定性筛股（用 `stock-screening`）、组合复盘（用 `portfolio-sweep-review`）。

## 核心原则

1. **先假设集，后叙事**：先列 global / domestic policy / sector / company / flow 五类假设，再找证据；不要一上来认定“隔夜美股”。
2. **Gap ≠ Drift**：开盘缺口是盘外信息，盘中漂移是场内买卖；两者必须分开算、分别解释。
3. **Peer 三组**：同行业、同叙事、纯正主题标的；只做同行业 = 只能排除行业，不能定位溢价层级。
4. **多周期**：1d / 5d / 20d / 60d；今天的 residual 可能只是 20d 相对强弱的均值回归。
5. **What's priced**：必须看估值/一致预期；不知道“已经跌了多少预期”，就不能说“跌的是溢价”。
6. **缺口要明说**：分部收入、分钟线、资金流拿不到就写“未取到/不可用”，不要用常识补。
7. **可证伪**：每个结论至少给一条“什么情况下这个解释是错的”，以及 1–3 个先行指标。

## 工作流

### 0. 定义“它在交易什么叙事”

先写下来：行业周期股 / 主题叙事股 / 高股息 / 重组 / 其他。不同身份选不同对照组。例：000338 既是重卡周期，也是 AIDC 柴发主题；两组都要有。

### 1. 价格指纹

- `stock_kline`（`symbol`、`days=60/120`、`adjust=qfq`）：昨收、开盘、最新、20d/60d 收益、区间高低、量比。
- 实时 quote（如可用）：10:18/收盘快照；算 `gap = open/prev_close - 1`、`drift = latest/open - 1`。
- 量能：今日成交额 vs 昨日全天、vs 20 日均量；peer 的量能进度也要对比。
- A/H 或跨市场：A/H 同跌同幅 → 公司/叙事；A 跌 H 平 → A 股资金；H 先动 A 后动 → 全球投资者先定价。

### 2. 全局 regime（输入，不是答案）

- `global_market`：美股/VIX/费半/亚洲/A50；`macro_fear`：VIX/OVX/GVZ/US10Y 分位。
- 只用来判断“外部冲击是否足够大、是否与今日 gap 匹配”；不要把它当唯一答案。
- 若是国内政策/行业事件驱动，global_market 可能完全不相关；先看 hypothesis set。

### 3. Peer matrix 与 residual

- 同行业：`stock_kline` 拉 2–4 只同行（如 000951、600166、000800）。
- 同叙事：`pairs`/自建 basket（如 AIDC 柴发：000338、000880；数据中心：相关概念）。
- 纯正主题：越小越纯越好（000880 对 000338）。
- 算 `residual = 个股当日 - 最像 peer 当日`；同时看 5d/20d/60d 相对。
- 若同叙事 peer 只跌 -2%、个股跌 -4.6%，多跌的 2.5pp 是个股/仓位/客户结构，不是“板块溢价”四个字。

### 4. What's priced

- `stock_valuation_metrics`：PE/PB/PS、自身分位、股息、forward PE。
- `stock_earnings_consensus`：2026E/2027E 净利、增速、覆盖机构；看一致预期是否最近下修。
- 若 `financial_mainbz` 缺失，不能量化分部占比；只能给 scenario，并标注假设。
- 回答：当前估值隐含了什么？今天跌的幅度相当于下修多少 2027E / 多少 AIDC 台数？

### 5. 公司事件与资金（放最后）

- `corporate_events`：最近 90 天；注意只覆盖 A 股公告，“无记录” ≠ “无消息”。
- 时序校验：消息 T-2 发布、T-1 股票还涨，今天就不是首因。
- 资金：主力/超大单、5d/20d、大宗、融资、龙虎榜；接口失败就写“未取到”，不要用“资金面正常”糊过去。
- 放量/缩量：放量下跌与缩量漂移含义不同；peer 量能也要对比。

### 6. 输出

先给一句话结论，再给：

```
总跌幅 -X% ≈ 市场 β(-a) + 主题 γ(-b) + 个股 α(-c)
```

- 每个数字带工具 + as_of；三项加总与总跌幅在 ±0.5pp 内，不能加总就写“口径重叠，不做伪分解”。
- 假设排序：H1/H2/H3，每条给 confidence、证据、证伪条件。
- 先行指标：1–3 个，不看股价也能跟踪。
- 数据缺口：缺什么、为什么缺、影响哪个结论。

## 工具路由

| 维度 | 工具 |
|---|---|
| 价格/量能/多周期 | `stock_kline` |
| 实时 quote / A/H | 运行时 quote 工具；无则用 `stock_kline` 最新 + 明确 as_of |
| 全球 regime | `global_market`、`macro_fear` |
| 市场结构 | `index_kline`、`market_spectrum`、`market_summary` |
| 同业/估值 | `stock_industry_comparison`、`stock_valuation_metrics` |
| 一致预期 | `stock_earnings_consensus` |
| 公司事件 | `corporate_events` |
| 板块/题材 | `sector_latest`、`sector_concept_tree`（检查 stale） |
| 筹码 | `chip_monitor_latest`（`source=cyq_perf` 时只有聚合指标；`count=0` 才写“无数据”） |

## 输出契约（JSON memo）

运行时若提供 memo 目录，按 `references/<runtime>.md` 落盘；否则把 JSON 放在回复末尾。

```json
{
  "event_id": "000338-20261211",
  "symbol": "000338.SZ",
  "as_of": "20261211T1018+08:00",
  "total_move_pct": -4.56,
  "gap_pct": -2.97,
  "drift_pct": -1.59,
  "peer_set": ["000880.SZ", "000951.SZ", "600166.SH", "000800.SZ"],
  "beta_market_pct": -2.07,
  "gamma_theme_pct": -2.07,
  "alpha_pct": -2.49,
  "hypotheses": [
    {"rank": 1, "text": "global AI-infra/Fed shock -> gap", "confidence": "high",
     "evidence": ["000880 gap -2.84%", "H gap -4.15%"], "falsifier": "000880/H no gap"}
  ],
  "whats_priced": {"pe_ttm": 12.83, "pe_2027e": 8.4, "note": "core cheap; AIDC premium de-rated"},
  "data_gaps": ["financial_mainbz missing", "no minute kline"],
  "next_check": "close vs 18.00; 000880 relative; 2027E consensus",
  "outcome_1d": null, "outcome_5d": null, "outcome_20d": null
}
```

## 数据口径

- 每个数字带 `as_of`；盘中快照与收盘价不能混用。
- `stock_kline` 价格是复权口径，`volume/amount` 是原始口径；`adj_degraded=true` 要标注。
- `stock_valuation_metrics.market.close` 可能为 null；价格用 `stock_kline.summary.latest_close`。
- `stock_earnings_consensus` 是卖方中位数，不是公司指引；覆盖少时标注样本不足。
- `corporate_events` 的 `importance/direction` 是规则引擎线索，不是投资结论。
- `sector_latest`/`market_summary` 可能是缓存；检查 `stale`/`age_days`。
- `chip_monitor_latest`：`source=cyq_chips` 为逐价位明细；`source=cyq_perf` 仅有全市场聚合指标（获利盘/成本分位/集中度，`dispersion`/`peak_dev`/`s_chip` 为 null），不要推断分布形态；`count=0` 写“无数据”。

## 反模式

- 先读 `stock_kline`，最后才想起隔夜外盘；或把 `global_market` 当唯一答案。
- 只选同行业 peer，然后说“不是行业问题，所以是个股消息”。
- 把市场 β、行业 β、主题 γ 重复相加，做“伪分解”。
- 把破位/放量当原因；它们只是结果与共振。
- 用“未验证/无法解释”收尾；要给假设排序 + 验证路径。
- 引用数字不标 as_of；盘中 -4.56% 与收盘 -4.29% 混用。
- 没有分部数据却量化 AIDC/新业务占比；只能说 scenario。

## 运行时适配

- 若当前目录有 `references/dsh.md`（DSH 租户），按其中的 memo 路径、spill 限制、缓存时点执行。
- 其他运行时：默认不写文件；把 JSON memo 附在回复里，除非用户明确要求落盘。

## 相关 skill

- `stock-deep-analysis`：多空逻辑、估值、情景、反证。
- `stock-screening`：确定性筛股。
- `portfolio-sweep-review`：组合层面扫描与复盘。

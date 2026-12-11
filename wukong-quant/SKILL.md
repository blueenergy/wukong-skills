---
name: wukong-quant
description: 通过悟空量化 MCP 接口调用 A 股深度分析、连板天梯等功能。需配置 wukong-quant-read 和 wukong-quant-actions MCP 服务器。
version: 1.1.0
author: blueenergy
license: MIT
metadata:
  hermes:
    tags: [quant, stock, A-share, MCP, wukong]
prerequisites:
  mcp_servers: [wukong-quant-read, wukong-quant-actions]
---

# 悟空量化

通过 wukong-quant MCP 工具访问 A 股量化数据。

## 工具调用约束

- 不要用 `execute_code` / `terminal` / `curl` 直连 quant API，也不要猜测 REST endpoint（例如 `/api/v1/...`）。
- 所有量化查询必须优先并仅通过对应的 wukong-quant MCP 工具调用。
- 如果 MCP 工具失败，报告失败的 MCP 工具名、参数和错误信息；不要 fallback 到未声明的 REST 路径。

## 触发词

| 说法 | 动作 |
|------|------|
| 悟空，深度分析 {股票代码} | 提交深度分析任务并等待结果 |
| 悟空，今日天梯 | 拉取连板天梯数据 |
| 悟空，今日涨停分析 / 悟空，涨停全景 | 获取涨停全景叙事（LLM 生成，盘后 19:00 后可用） |
| 悟空，今日市场总结 / 悟空，大盘分析 | 获取 AI 大盘分析（情绪/板块/资金/风险，交易日三次自动更新） |
| 悟空，全球市场 / 悟空，外盘简报 | 获取全球市场简报（美股/港股/外汇/大宗/宏观联动） |
| 悟空，热股分析 / 悟空，今日热股 | 获取当日最新热股榜 AI 分析（同花顺/东方财富） |
| 悟空，宏观分析 / 悟空，中国宏观 | 获取中国宏观 AI 深度分析（PMI/CPI/PPI/M2/GDP/LPR） |
| 悟空，美国宏观 / 悟空，美联储 | 获取美国利率市场深度分析 |
| 悟空，板块分析 / 悟空，今日概念 | 获取最新板块/概念 AI 分析（盘中热门方向点评） |
| 悟空，财报信号 / 悟空，业绩异动 | 扫描近期业绩预告/快报/券商评级上调信号 |
| 悟空，评分排行 / 悟空，{hs300/a500} 评分 | 查询指定指数评分排行榜 Top N |
| 悟空，查 {股票代码} 的评分 | 查询单股六维量化评分详情 |
| 悟空，查 {股票代码} 的科技估值指标 | 查询单股 PS、研发强度、FCFF margin、收入增速等科技估值结构化指标 |
| 悟空，强势超跌选股 / 悟空，区间振幅选股 | 加载 `stock-screening` skill，先 `stock_screen_schema` 再 `run_stock_screen` |
| 悟空，智能选股 / 财务筛选 {条件} | 多条件财务筛选：`mcp_wukong_quant_read_stock_screen` 或 `run_stock_screen`（财务 ScreenSpec） |
| 悟空，2026Q1 外资投行进入前十大流通股东 | 查询指定报告期高盛/摩根士丹利/瑞银/Barclays 等进入前十大流通股东的股票 |
| 悟空，外资投行进入前十大流通股东但 2026 年涨幅没超过 30% | 在外资投行股东筛选基础上叠加区间涨幅过滤 |
| 悟空，2026Q3 险资/社保/外资持仓总览 | 按报告期汇总社保/养老金/险资/外资前十大流通股东，含 Top 股票/机构和环比变化 |
| 悟空，查 {股票代码} 的历史分析 | 查最近历史分析 |
| 悟空，登录 / 悟空，我要登录 | 用户登录，获取 JWT token 并提示如何配置 |
| 悟空，我的账户 / 悟空，我的信息 | 查看当前登录用户账户信息 |
| 悟空，我的自选股 / 悟空，自选股评分 | 获取自选股列表 + 最新量化评分排行 |
| 悟空，自选股加 {代码} / 添加到自选 | 将指定股票添加到自选股 |
| 悟空，自选股删 {代码} / 移除自选 | 从自选股中删除指定股票 |
| 悟空，自选股历史 / 我的分析记录 | 查询自选股历史深度分析记录 |
| 悟空，策略对比 / 悟空，回测扫参 | 提交多策略×参数网格对比回测（MCP：`submit_backtest_sweep`） |

## 策略对比回测（MCP）

通过 `wukong-quant-actions` 中的回测扫参工具，一次提交「多策略 × 多预设 ×
参数网格」对比实验，替代反复单点回测。

### 工具

| 工具 | 用途 |
|------|------|
| `backtest_strategies`（read） | 列出策略、预设、参数名与默认值，规划下一组组合前必须先查 |
| `submit_backtest_sweep` | 提交 compare 批次，立即返回 `batch_id` |
| `backtest_sweep_status` | 按 `batch_id` 轮询进度并拉取已完成指标行 |
| `backtest_sweep_wait` | 小网格可一次等待完成（默认 180s，上限 300s）；大网格用 submit + status |

### 鉴权与权限边界

- **必须**配置 `X-User-Token`（用户 JWT）；不允许回退 `hermes-system` 或 body 里的任意 username。
- `X-Hermes-Quant-Key` 仍作为服务间认证。
- 工具止步于「创建实验、读结果」：**不提供**部署到实盘、改自选股策略等写入能力。

### 评分与选优口径（Hermes 必读）

首版**没有**后端统一综合分。挑选候选时必须同时看：

- `total_return`（总收益）
- `max_drawdown`（最大回撤）
- `sharpe_ratio`（夏普）
- `total_trades`（平仓回合数：买入→卖出算 1 次；**&lt; 10 视为样本过少**，不可单凭收益定冠军。详情买卖明细按委托笔数，通常大于该值）
- `invested_return`、`capital_utilization` 作参考，但资金占用低不等于更差

不要只按单一收益排序宣布「最优策略」。

### 典型工作流

1. 调用 `backtest_strategies` 获取 `turtle` 等策略的参数 schema。
2. 构造 `combos` 列表（每个 combo 含完整物化后的 `strategy_params`）。
3. `submit_backtest_sweep`：`symbols × combos ≤ 500`。
4. 大网格：`backtest_sweep_status` 分页拉全量 `rows`（仅 metrics，无 trades/净值曲线）。
5. 小网格（≤ 约 10 任务）：可用 `backtest_sweep_wait`。

## 深度分析工作流

当用户说 **"悟空，深度分析 {symbol}"**：

1. 调用 `mcp_wukong_quant_actions_deep_analysis`，参数 `symbol={symbol}`（服务端自动等待完成，通常 60-180 秒）
2. `success=true` 时，**原文完整输出**以下字段，不得摘要压缩：

   **核心结论**
   - `analysis.investment_advice` — 投资建议（buy/hold/sell）
   - `analysis.risk_level` — 风险等级
   - `analysis.confidence_score` — 信心评分
   - `analysis.key_points` — 关键结论列表

   **价格与技术面**
   - `analysis.technical_analysis` — 技术面分析
   - `analysis.support_level` — 支撑位
   - `analysis.resistance_level` — 阻力位
   - `analysis.risk_price_levels` — 风险价位详情（止损/止盈参考价）

   **筹码与量化**
   - `analysis.chip_analysis` — 筹码分析
   - `analysis.quant_score_cross_check` — 量化评分交叉验证

   **展望**
   - `analysis.short_term_forecast` — 短期预测
   - `analysis.mid_term_forecast` — 中期预测
   - `analysis.long_term_forecast` — 长期预测

   **股权与风控**
   - `analysis.equity_risk_user_visible` — 股权质押与股东结构风控摘要

   **修订信息**（若有）
   - `analysis.revision_log` — 评审修订记录

   若某字段不存在或为空，跳过该字段；若所有字段均不存在，将 `analysis` 完整 JSON 原样展示
3. `success=false` 时，输出 `error` 字段；若 `status=timeout`，告知用户可用 `task_id` 继续查询

## 登录与个人化功能

### 登录流程

当用户说 **"悟空，登录"** 或 **"悟空，我要登录"**：

1. 询问用户用户名和密码
2. 调用 `mcp_wukong_quant_actions_user_login`，参数 `username={用户名}` `password={密码}`
3. 成功后展示 `token` 字段，并输出以下提示：

   > 登录成功！请将以下 token 填入 `.vscode/mcp.json` 的 `wukong-quant-read`
   > 和 `wukong-quant-actions` 服务器 headers 中：
   > ```
   > "X-User-Token": "<token>"
   > ```
   > 保存后执行 **Ctrl+Shift+P → Developer: Reload Window** 使配置生效。
   > token 有效期 8 小时，到期后重新登录即可。

4. token 配置生效后，即可使用 `user_profile`、`user_watchlist_stocks`、`user_watchlist_add`、`user_watchlist_history` 等个人化工具

### 个人化工具

- **我的账户**：调用 `mcp_wukong_quant_read_user_profile`（需 X-User-Token）
  - 返回：`username`、`email`、`full_name`、`service_level`、`created_at`、`last_login`

- **我的自选股评分**：调用 `mcp_wukong_quant_read_user_watchlist_stocks`（可选参数 `strategy`）
  - 返回自选股列表 + 每只股票最新六维量化评分，按综合分降序排列
  - 若自选股为空，提示用户可使用 `user_watchlist_add` 工具添加

- **添加自选股**：调用 `mcp_wukong_quant_actions_user_watchlist_add`，参数 `symbol={股票代码}`

- **删除自选股**：调用 `mcp_wukong_quant_actions_user_watchlist_remove`，参数 `symbol={股票代码}`

- **自选股历史分析**：调用 `mcp_wukong_quant_read_user_watchlist_history`（可选参数 `symbol`、`limit`）
  - 不指定 symbol 则返回所有自选股最近分析记录，指定则筛选单只

> **注意**：以上个人化工具均需在 MCP headers 中设置 `X-User-Token`。若未设置或 token 已过期，工具会返回 401 错误并提示重新登录。

- **数据目录**：用户问「系统里有哪些数据 / 这个集合是做什么的 / 字段含义 / 谁在用 / 能不能删」时，先调用 `mcp_wukong_quant_read_data_catalog_search`（参数 `q`、`database`、`status`、`limit`）或 `mcp_wukong_quant_read_data_catalog_entry`（参数 `key`，完整 `db.collection` 或唯一集合名）；不要凭记忆回答。
  - `data_catalog_entry` 默认隐藏 `admin_only` 集合；确需查看时显式传 `include_admin_only=true`。
  - 运行态（文档数/大小/最新日期）来自夜间快照，不承诺实时；回答时带上 `captured_at`。
- **查历史**：调用 `mcp_wukong_quant_read_analysis_history`，参数 `symbol`
- **连板天梯**：调用 `mcp_wukong_quant_read_ladder_daily`
- **涨停分析**：调用 `mcp_wukong_quant_read_ladder_narrative`（可选参数 `date=YYYYMMDD`，默认最新）
  - 返回字段：`headline`（标题）、`sentiment_signal`（情绪信号）、`narrative_markdown`（完整 Markdown 叙事，原文输出）
- **AI 大盘分析**：调用 `mcp_wukong_quant_read_market_summary`（可选参数 `date=YYYY-MM-DD`，默认最新交易日）
  - 交易日 10:00 / 11:30 / 15:30 自动更新；读缓存，不触发 LLM
- **全球市场简报**：调用 `mcp_wukong_quant_read_global_market`（无需参数，自动取最新）
  - 包含：美股、港股、外汇、大宗商品、宏观联动分析、A 股启示；原文完整输出 `analysis` 字段
- **热股分析**：调用 `mcp_wukong_quant_read_hot_stock`（可选参数 `source=ths`（默认）或 `source=dc`）
  - 返回：`analysis`（AI 全文点评）、`rank_time`（榜单时刻）、`stock_count`、`trade_date`
  - 原文完整输出 `analysis` 内容，不得压缩
- **宏观 AI 分析**：调用 `mcp_wukong_quant_read_macro_analysis`（可选参数 `scope=china_macro`（默认）或 `scope=us_macro`）
  - 返回最新宏观分析结果，读缓存，不触发 LLM
  - 原文完整输出分析正文，不得压缩
- **板块/概念 AI 分析**：调用 `mcp_wukong_quant_read_sector_latest`（可选参数 `source=dc`（默认）或 `source=ths`）
  - 返回当日热门板块/概念消内容要和 AI 点评，读缓存，不触发 LLM
  - 原文完整输出 `analysis` 内容，不得压缩
- **财报异动信号**：调用 `mcp_wukong_quant_read_earnings_signals`（可选参数 `days=7`，默认扫描最近7天）
  - 返回 `signals` 列表，每条包含：`ts_code`、`signal_type`（业绩预告/快报/卖方研报）、`core_metric`、`date`、`reason`
  - 按日期倒序输出，如有多条可选择重点展示
- **股票评分排行榜**：调用 `mcp_wukong_quant_read_stock_ranking`
  - 参数：`index_code`（hs300/a500/csi500/csi1000/star50，默认 hs300）、`top`（取前 N 名，默认 20）、`strategy`（balanced/aggressive/conservative）
  - 返回 `ranking` 列表，每条包含：`rank`、`symbol`、`name`、`industry`、`score`、六维子评分
  - 原文完整输出前 20 名，包含六维评分
- **单股科技估值结构化指标**：调用 `mcp_wukong_quant_read_stock_valuation_metrics`，参数 `symbol`
  - 返回：`market.ps_ttm/pe_ttm/pb/total_mv_wan`、`financial.revenue_growth_pct/rd_exp_yuan/gross_margin_pct/net_margin_pct/fcff_yuan`、`derived.rd_intensity_pct/fcff_margin_pct/rule_of_40_net_margin/rule_of_40_fcff_margin`
  - 缺失字段统一在 `missing` 中列出；输出时不要让 LLM 补数字
- **外资投行前十大流通股东筛选**：调用 `mcp_wukong_quant_read_foreign_top10_floatholders`
  - 参数：`period`（报告期 YYYYMMDD；2026Q1 → `20260331`）、`holders`（可选，逗号分隔；默认高盛/摩根士丹利/瑞银/Barclays）、`new_only`（可选，是否仅看较上一期新进）、`previous_period`（可选）
  - 涨幅过滤参数：`return_start`（区间起始交易日，如 2026 年涨幅 → `20260101`）、`return_end`（可选，默认最新可用交易日）、`max_return_pct`（最大区间涨幅百分比，如“不超过 30%” → `30`）
  - 用户说“进入前十大流通股东”时默认 `new_only=false`；用户明确说“新进”时传 `new_only=true`
  - 用户说“2026 年涨幅没超过 30% / 未超过 30%”时传 `return_start="20260101"`、`max_return_pct=30`
  - 返回 `results`，每条包含：`ts_code`、`name`、`industry`、`holder_name`、`norm_label`、`holder_rank`、`hold_amount`、`hold_ratio`、`hold_ratio_pct`、`hold_ratio_display`、`ann_date`、`end_date`；若使用涨幅过滤，还包含顶层 `return_pct`、`return_pct_display`、`max_return_pct`、`return_start_trade_date`、`return_end_trade_date`，以及详细结构 `range_return`
  - **重要**：`results[]` 才有 `return_pct`（涨幅数据）；`changes[]` 不含 `return_pct`，只有持仓变化。若要展示涨幅，必须用 `results[]` 而非 `changes[]`
  - 返回 `changes` 与 `change_summary`，对比 `period` 和 `previous_period`（未传则自动取上一报告期），`change_type` 包含 `increased`（增持）、`decreased`（减持）、`unchanged`（不变）、`new`（新进）、`exited`（退出）
  - 当 `returned_count < matched_count` 时表示有分页限制，需要增大 `limit` 参数获取更多结果（最大 1000）
  - 展示变化时同时列出 `current` 和 `previous`，优先使用 `hold_ratio_chg_display` 表示持股比例百分点变化；例如“高盛较 2025 年报增持 0.20pct”，“摩根士丹利退出前十大流通股东”
  - `hold_ratio` / `hold_ratio_pct` 已经是百分点数值（例如 `0.199` 表示 `0.199%`），不是 0-1 小数；展示时优先使用 `hold_ratio_display`，不要再乘以 100
  - 展示 2026 年涨幅时优先使用 `return_pct_display`；若使用 `return_pct`，它也已经是百分点数值，不要再乘以 100
  - 输出时先按 `by_holder` 总结各机构命中数量，再列出股票；结果很多时展示前 30 条并说明 `matched_count`
- **险资/社保/外资前十大流通股东汇总**：调用 `mcp_wukong_quant_read_institutional_holdings_summary`
  - 参数：`period`（报告期 YYYYMMDD，如 2026Q3 → `20260930`）、`categories`（逗号分隔；默认 all；可选 `social_security` / `pension` / `insurance` / `foreign_bank` / `foreign_asset_manager` / `hksc`，或中文「社保 / 养老金 / 险资 / 外资 / 北向」）、`previous_period`（可选，默认该期之前最近一期）、`industry`（可选，按 `stock_info.industry` 过滤）、`new_only`（可选，仅 top_stocks 展示较上期新进）、`top_n`（每类 Top 数量，默认 20，最大 100）
  - 返回：`summary.by_category`（`stocks` / `holders` / `hold_shares_yi` / `hold_amount_yi` / `net_change_shares_yi` / `net_change_amount_yi` / `priced_stocks` / `missing_price_stocks` / `new_stocks` / `exited_stocks` / `increased_stocks` / `decreased_stocks`）、`comparison`（`current_stocks` / `previous_stocks` / `previous_coverage_ratio` / `reliable`）、`top_stocks` / `top_exited_stocks` / `top_holders`（按类别分组）、`caveats`
  - **先看 `comparison.reliable`**：`false` 表示上一期 `top10_floatholders` 覆盖不足，`new_stocks` / `exited_stocks` / `increased_stocks` / `decreased_stocks` 不能当结论。此时只展示当期持仓、Top 机构/股票，并明确提示“上一期覆盖不足，需先回补上一期 top10_floatholders”。
  - `true` 时才展示环比；`hold_shares_yi` 是亿股，`hold_amount_yi` 是股数 × 报告期收盘价估算的亿元市值；`hold_ratio_sum` / `hold_float_ratio_sum` 是百分点，不要乘 100。
  - `top_stocks` / `top_holders` 的 `hold_amount_yi` 为 `null` 时看 `price_missing=true`；退出股票看 `previous_hold_shares_yi` / `previous_hold_amount_yi`。金额变化含股价影响，增减持仍以 `change_ratio_pp` 为准。
  - `exited` / `top_exited_stocks` 只表示退出前十大流通股东，不等于清仓；可能是掉出前十，实际持仓可能仍低于阈值。
  - 口径必须写清：前十大流通股东、金额是下界、季报披露滞后；市值变化含股价影响，不能直接说成增减持金额。
  - **社保含理事会战略持股，不能当成主动投资**：`全国社会保障基金理事会`（含「转持一户」）持有的农行/工行/交行/人保/京沪高铁等 8 只（2026Q3 合计 4,267 亿元）是财政部划转的战略股权，不是投资决策。它会让 `social_security` 的 `top_stocks` 排序失真；回答“社保在买什么 / 调仓方向”时只看 `new_stocks` / `exited_stocks` / `increased_stocks` / `decreased_stocks`，并注明主动组合口径（2026Q3 约 1,958 亿元 / 598 只，不含理事会）。
  - `hksc` 是北向通道，不是单一机构；`foreign` 等于 `foreign_bank + foreign_asset_manager`。
- **智能选股（多条件财务筛选）**：调用 `mcp_wukong_quant_read_stock_screen`（底层已接入通用 ScreeningService；与 `run_stock_screen` 财务 ScreenSpec 等价）
  - 参数：`period`（YYYYMMDD 或 `latest`）、`filters`（JSON 字符串）、`report_type`（1累计/2单季，默认1）、`include_sw_industry`、`exclude_st`、`exclude_negative_base`、`sort_by`、`top_n`
  - 字段白名单：`operate_profit`（营业利润）、`revenue`（主营业务收入，默认）、`total_revenue`（营业总收入）、`n_income`（净利润）、`n_income_attr_p`（归母净利润）、`total_profit`（利润总额）、`oper_cost`（营业成本）
  - 返回：`matched`（命中总数）、`summary.industries_distribution`（申万 L1 分布）、`results[]`（`ts_code`/`name`/`sw_l1`/`sw_l2`/`sw_l3` + 每个 filter 字段的当期值与 YoY）
  - 输出时先报行业分布总结，再列出名单，名单超过 20 只可截断并说明

### 外资投行前十大流通股东——Q1/Q2 报告期区分

| 报告期 | period 参数 |
|--------|------------|
| 2026Q1（一季报） | `20260331` |
| 2026Q2（中报/H1） | `20260630` |
| 2026Q3（三季报） | `20260930` |
| 2026 年报 | `20261231` |

用户说"2026Q2 外资退出" → `period=20260630`，自动对比 `20260331`。

**数据局限性**：报告期要等披露完成才有数据（Q2 通常 8 月后才完整）。数据未就绪时工具会返回空结果或缺该期，
此时退回已披露的最近一期并说明。注意区分：`not connected` 是 transport 层故障，与该期数据是否披露无关，
不要把连接错误当成「数据还没出」，按下方「MCP 断连自愈」处理。

### 响应格式规范——外资股东筛选类查询

当 `matched_count` 很大时：
- 先按 `by_holder` 总结各机构命中数量
- 结果表只展示前 30-50 条（涨幅从低到高排序）
- 直接列出数据表，不加"以下是分析结果"之类的废话
- `matched_count` 要告知用户，如"共 1875 条，显示前 50 条"

**错误示范**：大段解释、数据来源说明、过程叙述。
**正确示范**：标题 → 数据表 → 统计摘要。

### MCP 循环警告处理

当工具返回 `"This looks like a loop"` 警告时：
- **不要**用完全相同的参数重试同一工具
- 做法：换用其他 wukong 工具探连通性（如 `mcp_wukong_quant_read_ladder_daily`），或等 60s 再试原工具
- 相同参数第 2+ 次重试会触发 Hermes 内置的 loop 拦截

### MCP 断连自愈——重试策略

> 经验规则：等待 30-60s 可解决瞬时抖动；若超过 3 分钟仍失败，则不是普通断连，需检查服务端进程。

**已验证的失败模式**：

| 错误信息 | 含义 | 处理方式 |
|----------|------|----------|
| `"is not connected"` | MCP 进程存在但 transport 故障 | 等 30-60s 再试 |
| `"unreachable after N consecutive failures"` + `"Auto-retry available in ~Xs"` | 连续失败触发退避，Xs 后可重试 | 等待 Xs+5s 后重试 |
| 等了 120s+ 仍然 `not connected` | 服务端进程崩溃或端口未监听 | 不要继续重试，告知用户检查服务端 |

**等待上限**：连续等 3 轮（每轮 45-65s）仍未恢复，就不再是瞬时抖动，判定服务端已崩溃。此时停止轮询，直接告知用户需要检查或重启服务端。

### LLM 参数翻译指南（stock_screen）

自然语言 → `filters` JSON 时必须遵守：

- **百分数 → 小数**：“同比超 35%” → `value: 0.35`，不是 `35`
- **期次**：2026Q1 → `20260331`；H1/中报 → `20260630`；Q3 → `20260930`；年报 → `20261231`；“最新业绩” → `period="latest"`
- **累计 vs 单季**：默认 `report_type=1`（行业惯例累计同比）；用户明说“单季”才传 `2`
- **营收字段**：默认 `revenue`；用户明说“营业总收入”才用 `total_revenue`
- **比较符**：“超过”/“大于” → `gt`；“不低于”/“至少” → `gte`；“小于” → `lt`；“不高于” → `lte`
- **主要金额单位**：营收/利润中“一亿”=`100000000`，“五千万”=`50000000`；不要输入带单位的字符串

#### Few-shot 示例

**例 1**：“找 2026 一季报 营业利润同比 超 35%、营收同比 超 30%，同时 2024 一季报 营业利润 大于 1 亿 的股票”
```
period=20260331
report_type=1
filters=[
  {"field":"operate_profit","metric_type":"yoy","op":"gt","value":0.35},
  {"field":"revenue","metric_type":"yoy","op":"gt","value":0.30},
  {"field":"operate_profit","metric_type":"abs","op":"gt","value":100000000,"base_period":"20240331"}
]
```

**例 2**：“最新一期 归母净利润同比 不低于 50% 的 A 股”
```
period=latest
filters=[
  {"field":"n_income_attr_p","metric_type":"yoy","op":"gte","value":0.50}
]
```

**例 3**：“2025 年报 营业总收入 超 100 亿、净利润同比 大于 20% 的股票”
```
period=20251231
report_type=1
filters=[
  {"field":"total_revenue","metric_type":"abs","op":"gt","value":10000000000},
  {"field":"n_income","metric_type":"yoy","op":"gt","value":0.20}
]
```

## MCP 服务器要求

> **MCP 断连自愈**：MCP server 若出现 `"is not connected"` 或 `"unreachable after N consecutive failures"` 错误，等待约 30-60 秒后自动恢复，不要立即重试同一工具。切换其他 wukong 工具或继续其他工作，稍后再试。

本技能依赖两个 MCP 服务器：

- `wukong-quant-read`：只读工具，查询行情、天梯、市场分析、评分、自选股信息等。
- `wukong-quant-actions`：动作工具，提交深度分析、登录、添加/删除自选股等有副作用操作。

拆分 read/actions 后，工具名前缀也随 server name 区分：

- 只读工具：`mcp_wukong_quant_read_*`
- 动作工具：`mcp_wukong_quant_actions_*`

### 公网服务

| MCP server | transport | url |
|------------|-----------|-----|
| wukong-quant-read | http | `https://www.wukongquant.top/api/mcp/read` |
| wukong-quant-actions | http | `https://www.wukongquant.top/api/mcp/actions` |

### 本地部署：host Hermes CLI

当 Hermes 直接运行在宿主机上（例如终端执行 `hermes`）时，`localhost` 指向宿主机。
如果 `quant-infrastructure/apps/docker-compose.yml` 已将 MCP 服务端口映射到宿主机，使用：

| MCP server | transport | url |
|------------|-----------|-----|
| wukong-quant-read | http | `http://localhost:3002/api/mcp` |
| wukong-quant-actions | http | `http://localhost:3003/api/mcp` |

不要在 host Hermes CLI 配置里使用 `quant-mcp-read` / `quant-mcp-actions`，这些是 Docker
网络内服务名，宿主机上通常无法解析。

### 本地部署：Docker 内 Hermes

当 Hermes 自己也运行在 Docker 容器中，并且与 `quant-api` / `quant-mcp-*` 同在 `quant-network` 时，
直接连接两个 MCP 容器：

| MCP server | transport | url |
|------------|-----------|-----|
| wukong-quant-read | http | `http://quant-mcp-read:3002/api/mcp` |
| wukong-quant-actions | http | `http://quant-mcp-actions:3003/api/mcp` |

容器名带 `-read` / `-actions` 后缀，没有裸的 `quant-mcp`。宿主机端口 3002/3003 与容器内端口一一对应。

### 请求头

两个 MCP server 都需要配置：

| 请求头名称 | 值 |
|------------|----|
| `X-Hermes-Quant-Key` | 内部密钥。公网服务使用服务端配置的密钥；本地部署取 `quant-infrastructure/apps/env/quant-api.env` 的 `HERMES_QUANT_INTERNAL_KEY` |
| `X-User-Token` | 通过 `user_login` 工具获取的 JWT token。**个人化端点与组合研究（portfolio-research）端点必填**；不配置时其余只读工具不受影响 |

自签名证书场景可按 Hermes MCP 配置支持情况设置 `ssl_verify=false`。

`X-Hermes-Quant-Key` 必须与 `quant-api` / `quant-mcp-*` 服务**实际生效的值**一致。本地部署下这三个服务的
`env_file` 是 `quant-infrastructure/apps/env/common.env` + `env/quant-api.env`（在 `apps/` 目录下，
被 `.gitignore` 的 `apps/env/*.env` 覆盖，不入库）—— **注意不是 `quantFinance/.env`**。
密钥只从该处读取，不要把明文密钥写进 skill、示例代码或对话记录里。

### 工具未注入时的排查顺序

session 里没有 `mcp_wukong_quant_*` 工具时，按顺序排查：

1. **容器状态**：`docker ps --format "table {{.Names}}\t{{.Status}}" | grep mcp`。
   未运行就起 compose；`Restarting` 则看 `docker logs quant-mcp-read` / `quant-mcp-actions`
   —— 常见原因是依赖版本漂移导致 import 期崩溃。
2. **宿主机连通性**：`curl -s --max-time 5 -o /dev/null -w "%{http_code}" http://localhost:3002/api/mcp`。
   401/404/200 说明服务本身正常；超时则查 `docker port quant-mcp-read` 确认端口映射。
3. **容器内连通性**：Hermes 在容器里时，config 的 URL 必须是服务名
   `http://quant-mcp-read:3002/api/mcp`，写 `localhost` 在容器内解析不到。
4. **重新注入**：重载 Hermes window（Ctrl+Shift+P → Developer: Reload Window）或重启 hermes 容器。

### MCP 会话协议

MCP/1.0 是有状态协议，session ID 必须逐请求传递：

1. `POST /api/mcp` 发 `initialize`，响应 header 返回 `mcp-session-id`
2. 之后所有请求都要带 `mcp-session-id: <id>`
3. 不带就是 `400 Bad Request: Missing session ID`

典型症状是 `initialize` 返回 200、紧接着 `tools/list` 返回 400 —— 这是 session 没有透传，
不是服务故障。手写 HTTP 客户端调试时尤其容易踩。

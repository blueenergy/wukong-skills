---
name: portfolio-paper-review
description: 分析 paper trading / 实盘组合（portfolio lineage，params_hash 或 plan_id）为什么亏损、回撤或跑输：读取组合净值曲线、持仓、成交与调仓计划，做建仓成本、持仓贡献、行业/板块集中度与基准对比归因。需 wukong-quant-read MCP。
version: 1.0.0
author: blueenergy
license: MIT
metadata:
  hermes:
    tags: [quant, portfolio, paper, lineage, review, A-share, MCP, wukong]
prerequisites:
  mcp_servers: [wukong-quant-read]
---

# Paper / 实盘组合复盘

用于**组合 lineage**（`strategy_template_id + params_hash`，如 `ba63f7d7df87`）的账本复盘：
一个组合从建仓到当前的真实 paper/live 账本，不是参数扫描网格。

## 先分清对象

| 用户给的标识 | 是什么 | 用什么 |
|---|---|---|
| `params_hash`（常见 12 位 hex，如 `ba63f7d7df87`） | paper/live 组合 lineage | `portfolio_lineages` → `portfolio_lineage_detail` |
| `plan_id`（含 `_<params_hash前8位>_`） | 某 lineage 下的计划 | `portfolio_lineage_detail(plan_id=...)` |
| UUID 的 `job_id` / "组合研究" / "参数扫描" | `portfolio_research_jobs` | 转 `portfolio-sweep-review` |

**不要**把 `params_hash` 传给 `portfolio_research_result` / `portfolio_research_status`；
它们只认研究任务 `job_id`，会返回 404。不要用 `portfolio_snapshot` 代替——它只读券商
实盘账户，不是 paper 组合账本。也不要用 `curl` 直连 REST，GUI 不开放该通道。

## 工具

仅用以下只读 MCP 工具：

| 工具 | 用途 |
|---|---|
| `portfolio_lineages` | 列出当前用户全部 live/paper lineage（`params_hash`、名称/narrative、策略模板、venue、`latest_plan_id`、调仓周期、模型） |
| `portfolio_lineage_detail` | 按 `params_hash` 或 `plan_id` 取账本：lineage/params、权益曲线、最新持仓+行业权重、成交记录、计划历史 |
| `index_kline` / `stock_kline` | 取基准/个股日线（补建仓日开收盘、区间涨跌、日度贡献） |
| `market_summary` / `sector_latest` | 需要时核对同期市场/风格环境 |

流程：

1. 只有 `params_hash` 或名称时，先 `portfolio_lineages` 定位；多个同 hash 时用
   `strategy_template_id` 或 `plan_id` 消歧。
2. 调 `portfolio_lineage_detail(params_hash=..., start_date=..., end_date=...)`。
   若权益曲线被截断，按日期分段或减小 `start_date` 重取；成交只看最近时用 `execution_limit`。
3. 若 `portfolio.execution_venue=paper`，所有数字是模拟账本，不是真实资金损失；要明说。

## 归因顺序

按这个顺序拆，每一步都可能解释大部分亏损：

1. **看全貌**：初始资金、起始/最新权益、峰值与回撤、区间收益 vs 基准
   （`index_benchmark_symbol` 用 `index_kline` 取同区间）。先确认是"从峰值回撤"还是
   "相对初始资金/基准跑输"。
2. **建仓成本**：用 `executions` 首个调仓日成交价 vs 当日/信号日开收盘、基准开收盘。
   若买在跳空高开顶（成交价 ≈ 当日开盘且当日 open→close 为负），单独列出这段损耗。
3. **持有期贡献**：`latest_positions` 有 symbol/name/industry/shares/cost_basis/mark_price。
   成交显示某区间内未调仓时，股数不变，可用 `stock_kline` 逐股算
   `shares × (close_end − close_start)`；按亏损额排序，列出 Top 亏损股及其占比。
4. **结构与风格**：`industry_weights_pct` 与持仓代码前缀（688 科创板 / 300、301 创业板）
   看是否过度集中；结合同期指数/市场风格解释为何组合波动大于基准。
5. **调仓机制**：看 `params.rebalance_days`、`current_plan.next_rebalance_date`、
   `plans` 与 `executions` 是否显示区间内无再平衡、`trailing_stop_pct` 是否为 null。
   长周期（如 40 日）在风格反转时会把前期收益全部回吐。
6. **结论格式**：先给一句话归因，再给 3–4 条带数字的证据（权益/基准/亏损贡献），
   最后区分"执行/建仓损耗"与"策略/风格回撤"；说明数据口径与 stale 风险。

## 纪律

- 不把 paper 亏损说成实盘亏损；不把 `params_hash` 当研究 job_id。
- 不做交易建议/不下单；若用户问"怎么修"，先区分：改当前实验（会破坏对照）还是开 sibling
  paper 变体（如 trailing stop / regime cash）。
- `portfolio_lineage_detail` 返回 `data_quality.notes`：有截断、无 paper 权益或 live venue
  提示时必须在结论里声明。
- 归一化/代码前缀/行业权重均以工具返回为准；不要凭空补持仓或成交。

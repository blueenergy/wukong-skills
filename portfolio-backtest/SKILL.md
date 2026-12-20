---
name: portfolio-backtest
description: 用自然语言提交组合回测（组合研究参数扫描）：可选用规则评分或模型评分（model_id + prediction set），解析股票池/评分/调仓/成本/regime 轴，生成网格，两段式确认后提交异步任务，再轮询进度并转复盘。需 wukong-quant-read + wukong-quant-research-actions MCP。
version: 1.1.0
author: blueenergy
license: MIT
metadata:
  hermes:
    tags: [quant, portfolio, backtest, research, A-share, MCP, wukong]
prerequisites:
  mcp_servers: [wukong-quant-read, wukong-quant-research-actions]
---

# 组合回测

把「用中证1000、2020 年到现在、Top10/20/50、月度调仓、看看成本和止盈」这类自然语言，
落成一次 `portfolio_research_jobs` 参数扫描。**先 prepare，再让用户确认，最后 submit。**

这是**组合级回测**：共享资金、按评分选 Top-N、按调仓日换仓；不是单股策略回测，
也不是因子 IC 回测。结果全部是**样本内**参数网格，不是实盘预期。

## 触发词

| 说法 | 动作 |
|------|------|
| 跑个组合回测 / 组合研究 / 参数扫描 | 走下面的完整流程 |
| 帮我看看 Top10/20/50 哪个好 | 同上，`top_n_values` 取这几档 |
| 加成本/止盈/熊市空仓再跑一遍 | 同上，映射到 `transaction_cost` / `trailing_stop_pcts` / `regime_modes` |
| 上次那个组合任务跑完没 | 用 `portfolio_research_status`；复盘用 `portfolio-sweep-review` |
| 直接帮我提交 / 不用确认 | **拒绝**；必须展示 spec 并拿到明确确认 |

## 工具

| 工具 | 端口 | 用途 |
|------|------|------|
| `portfolio_research_options` | read 3002 | 可选股票池、score columns、可见模型与 active 预测集、regime rules、默认值、周额度 |
| `prepare_portfolio_research` | research 3004 | 校验并返回 `prepare_id`、spec、估算行数、warnings；不建任务 |
| `submit_portfolio_research` | research 3004 | `{prepare_id, confirmed: true}`；消费 prepare_id 并建任务 |
| `portfolio_research_status` | read 3002 | 按 `job_id` 查排队/运行/完成状态 |
| `portfolio_research_result` | read 3002 | 完成后取结果 + 按轴归因 |

不要用 `execute_code` / `terminal` / `curl` 直连 quant API，也不要调用 3003 的全量
actions MCP。不要调用 `activate` / live preview / 下单相关工具。

## 强制流程

### 1. 先取 options

用户没给全参数时，先调 `portfolio_research_options`，确认：

- `universe_index`：`csi1000`（默认）/ `csi2000` / `hs300` / `a500`
- `score_column`：默认 `composite_growth_cycle_score`；模型评分用 `model_score`
- `models`：你有权使用的模型（自己的私有 + 平台公开）及其 `prediction_sets`
  （只列 active；`kind=research` 用于历史研究，`kind=shadow` 用于日频预测流）
- `quota.remaining`：本周还剩几次；为 0 就直接告知，不要 prepare
- `limits`：单次 ≤ 200 行、≤ 10 年、单用户同时 1 个任务

### 2. 解析并补问

把用户的话映射到这些字段；**缺什么问什么，不要猜**：

| 用户说法 | 字段 |
|---|---|
| 中证1000 / 中证2000 / 沪深300 / A500 | `universe_index` |
| 2020 年到现在 / 近三年 | `start_date` / `end_date`（YYYYMMDD） |
| Top10、20、50 都试试 | `top_n_values` |
| 月度 / 20 日调仓 | `rebalance_interval_days`（默认 `[horizon]`） |
| 单票上限 20%/30% | `active_caps` |
| 千一成本 / 万三 | `transaction_cost`（小数，如 0.001） |
| 回撤 8% 止盈/止损 | `trailing_stop_pcts`（如 `[0.08]`） |
| 熊市空仓 | `regime_modes=["bull_g60_else_cash"]` |
| 用哪个 regime 规则 | `regime_rules`（默认 `k_slow_anchor`） |
| 最多持 20 只 | `max_positions` |
| 申万一级行业过滤 | `industry_l1` |
| 用某个模型评分 / 用 chip7 模型 | `model_id` + `score_column="model_score"` |
| 指定预测集 / research 还是 shadow | `prediction_kind` / `prediction_set_id` |

必须问清楚的三件事：**股票池、起止日期、评分列**（规则列或 `model_id`）。其余可用默认值。
如果用户说「你看着办」，用 options 里的默认值，并在 prepare 结果里明确列出。

### 2.1 模型评分（v1.1）

用户指定模型时：

1. 从 options 的 `models` 选 `model_id`；非 owner 的私有模型不会出现（直接指定会 404）。
2. 看该模型的 `prediction_sets`：优先 `kind=research,status=active`，日期范围要覆盖回测窗口。
3. 只有一个 active research set 时可以省略 `prediction_set_id`；多个时必须显式指定。
4. 研究态（`state=research`）模型只要带 active research set 就可用于研究回测，展示时标注「研究态」。
5. 用户没指定模型、或想要的模型不在 options 里：不要猜，告知可用模型并让用户选择。

模型评分的 prepare spec 里 `score_column` 会是 `model_score`，并回填解析出的
`prediction_set_id`。仍然禁止 `score_specs` / `force` / activation。

### 3. prepare

调 `prepare_portfolio_research`，把返回内容**原样展示**给用户：

- `spec`：股票池、日期、score_column、各轴取值
- `estimated_rows` 与 `estimated_runtime_class`
- `warnings`（长窗口、大网格、regime_rules 不生效等）
- `quota.remaining`
- `expires_at`（prepare_id 10 分钟有效）

然后明确问一句：**「确认按这个 spec 跑吗？」**

### 4. 等确认，再 submit

只有用户明确说「确认 / 跑 / 可以 / 提交」才调用：

```
submit_portfolio_research(prepare_id=<上一步的 id>, confirmed=true)
```

- 用户改了口径：**重新 prepare**，不要复用旧 prepare_id。
- 用户没确认：停在第 3 步，不要 submit。
- submit 返回 `job_id` 后告诉用户任务已排队；不要假装已经跑完。

### 5. 轮询

用 `portfolio_research_status(job_id)` 查：

- `pending`：排队中
- `running`：看 `progress_stage` / `progress_message`
- `completed`：有 `result_id`，转第 6 步
- `failed`：把 `error_message` 原样告诉用户；不要自动重跑

组合研究可能跑几分钟到数小时。不要连续高频轮询；每次查完告诉用户当前阶段。

### 6. 完成后转复盘

调 `portfolio_research_result(job_id)`，然后按 `portfolio-sweep-review` 的纪律解读：

- 先看 `coverage.truncated`，截断时边际均值有偏
- 结论以 `axis_effects` 配对比较为准
- 推荐**参数簇**，不要推荐单行 argmax
- 明确写「样本内」，不要承诺实盘效果

## 解读纪律（硬约束）

1. **样本内**：组合研究全是历史参数扫描，不是预期收益。
2. **网格越大 max 越乐观**：`global_best_row` 只用于定位，不是推荐。
3. **不要跨平均仓位直接比累计收益**：regime 空仓组暴露低，跨组用
   `index_excess_cumulative_return`，并同时看 `sharpe` / `max_drawdown`。
4. **`coverage.truncated` 为真**时，边际均值只作参考，结论以配对为准。
5. **`unpaired_reason` 是「不可归因」，不是「无影响」**。
6. **不编造数字**：所有结论必须引用工具返回的字段。

## 禁止

- 未拿到用户明确确认就 submit。
- 把 `confirmed` 默认成 true，或替用户说「他同意了」。
- 调用 `force`、activation、live preview、下单、删除任务。
- 使用 `score_specs`（自定义权重未开放）；`model_id` 只能走 v1.1 的模型评分流程。
- 把组合回测说成「单股策略回测」或「因子回测」。
- 把样本内结果说成「已验证 / 可以直接实盘」。

## 失败处理

| 返回 | 处理 |
|---|---|
| 403 模块未开通 | 告知去「服务目录」申请 `组合研究` |
| 429 周额度用完 / 已有运行中任务 | 告知剩余额度或等待；不要换账号绕过 |
| 409 prepare 过期/已使用 | 重新 prepare，重新确认 |
| 422 估算网格超限 | 减少 `top_n_values` / `active_caps` / regime 档位，重新 prepare |
| 422 日期/字段错误 | 按错误信息修正，不要猜 |
| 404 model/prediction_set not found | 私有模型/预测集不属于当前用户或不存在；不要换 id 猜，回到 options 让用户选 |
| 422 无 active prediction set / 窗口无覆盖 | 告知模型当前没有可用预测流或日期不覆盖，建议换 set/窗口或先跑训练 |

---
name: factor-research
description: 在 DSH 中做因子研究：查询因子目录/注册表和测试证据，提交单因子 IC/ICIR/MDE 健康检查回测，或提交配对 walk-forward 因子增量 A/B；全部两段式确认，异步任务轮询结果。需 wukong-quant-read + wukong-quant-research-actions MCP。
version: 1.0.0
author: blueenergy
license: MIT
metadata:
  hermes:
    tags: [quant, factor, research, IC, ICIR, backtest, A-share, MCP, wukong]
prerequisites:
  mcp_servers: [wukong-quant-read, wukong-quant-research-actions]
---

# 因子研究

把「这个因子 IC 怎么样」「Alpha8 这组因子哪几个有效」「把 cyq_conc 加进 baseline 模型有没有增量」
这类问题，落到已有的 factor backtest worker 或 model-trainer 增量 A/B 队列。
**先 prepare，展示结果并让用户确认，再 submit。**

因子计算和模型训练都不在 DSH 内联完成：单因子健康检查由 `quant-factor-researcher` 消费，
增量 A/B 由 `quant-model-trainer` 消费。

## 触发词

| 说法 | 动作 |
|------|------|
| 这个因子有没有效 / 看 IC、ICIR、t 值 | 先查目录/注册表，再走单因子健康检查 |
| Alpha8 / Alpha158 / Alpha101 哪几个因子好 | 走因子回测，按 `screen.ranked` 和 `factor_health` 解读 |
| 以前测过没 / 这个因子的历史证据 | 读 `factor_registry_summary` / `factor_registry_list` / `factor_registry_detail` |
| 把某因子加进模型有没有增量 / 增量 A/B | 走因子增量 A/B 流程 |
| 上次那个因子任务跑完没 | 用 `factor_backtest_status` / `factor_incremental_status` |
| 直接帮我提交 / 不用确认 | **拒绝**；必须展示 spec 并拿到明确确认 |

## 工具

| 工具 | 端口 | 用途 |
|------|------|------|
| `factor_research_options` | read 3002 | 单因子回测的股票池、factor_sets、默认参数、限制、周额度 |
| `factor_catalog` | read 3002 | 因子的表达式、家族、窗口与说明；先在这里核对因子名 |
| `factor_registry_summary` | read 3002 | 注册表总数、状态分布、已测试数量 |
| `factor_registry_list` | read 3002 | 按 status/source/family/q/tested 筛选因子及其最新测试结论 |
| `factor_registry_detail` | read 3002 | 单个因子的定义、证据账本、关联 job 与引用模型 |
| `prepare_factor_backtest` | research 3004 | 校验单因子健康检查并返回 `prepare_id`、spec、factor_count、warnings；不建任务 |
| `submit_factor_backtest` | research 3004 | `{prepare_id, confirmed: true}`；消费 prepare_id 并创建任务 |
| `factor_backtest_jobs` | read 3002 | 列出当前用户的因子回测任务 |
| `factor_backtest_status` | read 3002 | 按 `job_id` 查排队/运行/完成状态与结果摘要 |
| `factor_backtest_result` | read 3002 | 默认返回 compact `factor_health`、`screen.ranked`、分层收益与净收益 |
| `factor_incremental_options` | read 3002 | 增量 A/B 可用股票池、raw 特征、默认 baseline、限制、周额度 |
| `prepare_factor_incremental` | research 3004 | 校验 baseline/candidate、日期、折数并返回 `prepare_id`、estimated_folds、warnings；不建任务 |
| `submit_factor_incremental` | research 3004 | `{prepare_id, confirmed: true}`；消费 prepare_id 并创建增量任务 |
| `factor_incremental_jobs` | read 3002 | 列出当前用户的增量 A/B 任务 |
| `factor_incremental_status` | read 3002 | 按 `job_id` 查状态与结果摘要 |
| `factor_incremental_result` | read 3002 | 完成后取 `aggregate`、`verdicts`；需要逐折明细时传 `include_per_fold=true` |

不要用 `execute_code` / `terminal` / `curl` 直连 quant API，也不要调用 3003 的全量
actions MCP。不要调用 activation、live preview、下单或删除任务相关工具。

## 强制流程

### 1. 先确认问题类型

- **「这个因子测过吗 / 历史结论」** → 只读注册表：
  `factor_registry_summary` → `factor_registry_list`（按名称或 family 搜索）→ 必要时
  `factor_registry_detail`。没有测试记录时再问用户是否要跑健康检查。
- **「单因子 / 一组因子的 IC、ICIR、分层收益」** → 走单因子健康检查（第 2 节）。
- **「某特征加入 baseline 有没有模型级增量」** → 走因子增量 A/B（第 3 节）。

不要猜因子名或特征名：因子名从 `factor_catalog` 取，raw 特征名从
`factor_incremental_options` 取。

### 2. 单因子健康检查（factor backtest）

#### 2.1 取 options 与目录

先调 `factor_research_options`，再按需调 `factor_catalog(factor_set=...)`，确认：

- `universes`：`hs300` / `a500` / `csi1000`（默认）/ `csi2000`
- `factor_sets`：`alpha8` / `alpha158` / `alpha101`，以及各集合的 `factor_count`
- `defaults`：默认 `horizons=[1, 5, 10, 20]`、`top_k=[20, 50]`、`slippage_bps=10`
- `quota.remaining`：本周剩余额度；为 0 就直接告知，不要 prepare
- `limits`：单次 ≤ 10 年、≤ 200 个因子、单用户同时 1 个任务

用户点名因子时，用 `factor_catalog` 返回的因子名精确匹配；不要根据英文记忆编造。

#### 2.2 解析并补问

| 用户说法 | 字段 |
|---|---|
| 中证1000 / 沪深300 / A500 / 中证2000 | `index_code` |
| Alpha8 / Alpha158 / Alpha101 | `factor_set` |
| 只看某几个因子 | `factors`（数组，用 catalog 里的名字） |
| 2020 年到现在 / 近三年 | `start_date` / `end_date`（YYYYMMDD） |
| 看 1/5/10/20 日 IC | `horizons` |
| Top20 / Top50 / 多空分层 | `top_k` / `quantiles` |
| 千一成本 / 双边万五 | `slippage_bps`（基点）与 `turnover` |

必须确认的是**股票池、因子范围（factor_set 或 factors）、起止日期**。其余可用
options 默认值；如果用户说「你看着办」，用默认值并在 prepare 结果里列出。

#### 2.3 prepare

调 `prepare_factor_backtest`，把返回内容**原样展示**给用户：

- `spec`：股票池、factor_set、因子列表、日期、horizons、top_k 等
- `selected_factors` / `factor_count`：本次实际会回测哪些因子
- `estimated_span_years`
- `warnings`（全量因子集、长窗口、大因子数、end_date 越界等）
- `quota.remaining`
- `expires_at`（prepare_id 10 分钟有效）

然后明确问一句：**「确认按这个 spec 跑吗？」**

未指定 `factors` 时会回测整个 factor_set；如果 `factor_count` 很大（尤其 Alpha158
全量），先提醒运行时间与内存成本，让用户确认或缩小范围。

#### 2.4 等确认，再 submit

只有用户明确说「确认 / 跑 / 可以 / 提交」才调用：

```
submit_factor_backtest(prepare_id=<上一步的 id>, confirmed=true)
```

- 用户改了口径：**重新 prepare**，不要复用旧 prepare_id。
- 用户没确认：停在第 3 步，不要 submit。
- submit 返回 `job_id` 后告诉用户任务已排队；不要假装已经跑完。

#### 2.5 轮询与读取结果

用 `factor_backtest_status(job_id)` 查：

- `pending`：排队中
- `running`：看 `progress_stage` / `progress_message`
- `completed`：有 `result_id`，调用 `factor_backtest_result(job_id)`
- `failed`：把 `error_message` 原样告诉用户；不要自动重跑

`factor_backtest_result` 默认是 compact 输出：

- `factor_health`：每个因子 × 每个 horizon 的 `ic`（`ic_mean`、`ic_ir`、`t_stat`、
  `positive_ratio` 等）、`nonoverlap`（含 MDE80）、`quantiles`
- `screen.ranked`：按本次 screen 规则排序的因子
- `skipped_factors` / `empty_factors` / `unknown_factors`：必须如实告知
- `factor_meta` 与 `net_returns`

`factors` 参数可传逗号分隔的因子名只看子集；需要逐年 IC 或 worker 原始 report 时
才传 `include_full_report=true`（输出较大）。

### 3. 因子增量 A/B（factor incremental）

这是**模型级配对 walk-forward**：baseline 特征集与 treatment（baseline + 候选特征）
其余 panel、折、标签和 LightGBM 超参完全一致，比较 ΔIC、t 值和 top-K 超额。
当前队列 v1 只支持生产面板已填充的 `feature_set="raw"`（10 个特征）；
**外部 factor snapshot / 自定义 parquet 仍只能走 CLI，不要在 DSH 里假装支持。**

#### 3.1 取 options

调 `factor_incremental_options`，确认：

- `feature_sets[0].features`：可用 raw 特征（如 `momentum_20d`、`momentum_60d`、
  `volatility_20d`、`turnover_20d`、`log_market_cap`、`analyst_rev_60d`、
  `analyst_rev_fy2_60d` 等；以工具实际返回为准）
- `defaults`：默认 `index_code="csi1000"`、`baseline_features`（raw5）、
  `train_days=500`、`test_days=20`、`purge_days=60`、`top_k=[20, 50]`
- `limits`：单次 ≤ 8 年、候选 ≤ 20、baseline ≤ 30、至少 3 折、单用户同时 1 个任务
- `quota.remaining`：`factor-incremental` 独立额度；为 0 就直接告知

#### 3.2 规划与补问

必须确认三件事：**股票池、起止日期、baseline 与候选特征**。候选特征必须来自
raw 特征列表，且不能与 baseline 重叠。

- 用户说「把 cyq_conc 加进默认模型」→ baseline 用 options 里的默认 raw5，
  `candidate_features=["cyq_conc"]`。
- 用户要给多个候选 → 说明一次加入多个相关因子时 LightGBM 可能把增量归因到多个
  因子，建议逐个验证；不超过 20 个。
- 用户想测外部自定义因子或 legacy 特征集 → 明确说明当前 DSH 队列不支持，需走
  命令行实验，不要尝试用 raw 特征名冒充。
- `purge_days` 至少 21（默认 60），因为标签含未来窗口；不要为了凑窗口把 purge 调到 21 以下。
- 日期跨度必须容纳至少 3 个 walk-forward fold；prepare 会按 SSE `trade_calendar`
  校验可用交易日数。

#### 3.3 prepare

调 `prepare_factor_incremental`，把返回内容**原样展示**给用户：

- `spec`：index_code、日期、feature_set、baseline_features、candidate_features、
  train/test/purge、expanding、top_k、num_boost_round、seed
- `estimated_open_days` / `estimated_folds` / `required_trade_days`
- `warnings`（候选 >5 个、top_k 不含 20、跨度 >5 年、日历不可用等）
- `quota.remaining`
- `expires_at`（10 分钟有效）

然后明确问：**「确认按这个 baseline + candidate 跑配对 A/B 吗？」**

#### 3.4 等确认，再 submit

只有用户明确确认后调用：

```
submit_factor_incremental(prepare_id=<上一步的 id>, confirmed=true)
```

返回 `job_id` 后说明已进入 `quant-model-trainer` 队列，轮询
`factor_incremental_status(job_id)`；不要假装已经完成。

#### 3.5 轮询与读取结果

`factor_incremental_status(job_id)`：

- `pending` / `running`：看 `progress_stage` / `progress_message`
- `completed`：调 `factor_incremental_result(job_id)`（默认省略 `per_fold`）
- `failed`：把 `error_message` 原样告诉用户；不要自动重跑

重点看：

- `verdicts`：每条 `{set_name, verdict, delta_ic_mean, t_ic_mean, mde80_ic_mean}`
- `aggregate`：配对差值、top20/top50 超额、t 值、MDE80 等
- `params` / `meta`：确认实际用的特征、feature_fill、折数
- 需要核对逐折稳定性时传 `include_per_fold=true`

verdict 口径：

| verdict | 含义 |
|---|---|
| `PROMISING` | 增量方向为正，且超过统计/经济显著性门槛（以工具输出为准） |
| `INCONCLUSIVE` | `|delta_ic_mean| < mde80_ic_mean`，当前折数下分辨不出增量 |
| `NOT_CONFIRMED` | 未达到确认条件（方向、t 值或超额不足） |
| `NO_DATA` | 没有可用的配对结果 |

## 解读纪律（硬约束）

1. **先单因子，后增量**：候选因子先看 IC/ICIR/分层是否健康，再做模型级增量 A/B。
2. **不把 MDE 以下的差异说成提升**：`INCONCLUSIVE` 就是「分不清」，不是「有效」或「无效」。
3. **walk-forward 不是实盘承诺**：结果只说明历史滚动窗口的统计证据；写入实盘还要过模型
   晋升和 shadow 流程。
4. **多个候选一起加**时，增量可能来自任一相关因子；没有单因子验证不要归因给某一个。
5. **不编造数字**：所有结论必须引用工具返回字段；`skipped_factors` / `empty_factors` /
   `unknown_factors` 要如实说明。
6. **样本内 vs 样本外**：单因子健康检查按工具返回的区间和覆盖解读；增量 A/B 是
   purge 后的 walk-forward 配对实验，不要把它等同于未来收益。

## 禁止

- 未拿到用户明确确认就 submit。
- 把 `confirmed` 默认成 true，或替用户说「他同意了」。
- 用 `factor_incremental` 假装支持外部 factor snapshot / legacy 特征集。
- 调用 `force`、activation、live preview、下单、删除任务。
- 把单因子回测结果说成「完整组合回测」或「可以直接实盘」。

## 失败处理

| 返回 | 处理 |
|---|---|
| 403 模块未开通 | 告知去「服务目录」申请 `因子回测` 或 `因子增量 A/B` |
| 429 周额度用完 / 已有运行中任务 | 告知剩余额度或等待；不要换账号绕过 |
| 409 prepare 过期/已使用 | 重新 prepare，重新确认 |
| 422 日期跨度/因子数/折数超限 | 按错误信息缩短窗口、减少因子或候选特征，重新 prepare |
| 422 可用交易日数不足 / 少于 3 折 | 放宽日期范围、减少 train_days 或 test_days；不要降低 purge_days 到 21 以下 |
| 422 未知/重复/重叠特征或因子 | 回到 catalog/options 选可用名称；不要猜 |
| 404 job/factor not found | 任务不属于当前用户或不存在；不要换 id 猜 |
| 503 factor catalog 为空 | worker 尚未发布目录；稍后重试或告知用户 |

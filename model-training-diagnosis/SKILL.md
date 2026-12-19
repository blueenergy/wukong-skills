---
name: model-training-diagnosis
description: 诊断模型工厂训练任务并协助创建/重训训练计划：读取 walk-forward 每折结果、晋升门禁、跨池上下文与模型注册表，归因未过线原因；根据额度/数据覆盖/已有任务智能选择参数，经 prepare/submit 两段式显式确认后创建训练任务；管理员还可登记 shadow profile 并进入 Shadow。需 wukong-quant-read 与 wukong-quant-research-actions MCP。
version: 1.3.0
author: blueenergy
license: MIT
metadata:
  hermes:
    tags: [quant, ml, model-training, diagnosis, creation, walk-forward, A-share, MCP, wukong]
prerequisites:
  mcp_servers: [wukong-quant-read, wukong-quant-research-actions]
---

# 模型训练诊断与创建（Model Factory Coach）

用户不会看 `fold_reports` / 门禁阈值 / 跨池规则，也不知道怎么选训练参数时，用这个 skill：
**把一次训练任务讲清楚为什么没过线、下一步只改哪一个变量**；或在用户明确要跑新任务时，
**根据数据覆盖、额度与历史结果选出一组合理参数，两段式确认后创建训练任务**。

## 触发词

| 说法 | 动作 |
|------|------|
| 模型工厂诊断 / 帮我看看这个训练任务 | 走下面的诊断流程 |
| 为什么没过线 / IC 怎么这么低 / 过拟合了吗 | 诊断流程，重点看 gate reason + 逐折对比 |
| 怎么调参 / 下一步试什么 / 换个池子行不行 | 诊断流程，输出参数 diff 与实验顺序 |
| 训练失败了 / 卡在 running | 先看 `model_training_result` 的 status / error_message，再决定是否需要诊断 |
| 帮我训练一个模型 / 帮我选参数创建任务 / 直接跑一个新任务 | 走“创建训练任务”流程（prepare → 用户确认 → submit） |
| 帮我换新版本/重训 | 先诊断来源任务，再走创建流程（新 model_id） |
| 登记 shadow / 挂入 Shadow 运行 / 开启影子 | 管理员才可走“Shadow 登记与晋升”流程（prepare → 用户确认 → submit） |

## 工具

### 只读（wukong-quant-read）

只用下面 5 个只读 MCP 工具，**不要**用 `execute_code` / `terminal` / `curl` 直连 API，也不要访问 Mongo / S3：

| 工具 | 用途 |
|------|------|
| `model_training_options` | 可用指数池/模型类型/数据源/默认窗口/门禁阈值/特征集/本周额度；含 `dsh_creation`（默认值、并发上限、最少交易日公式）、`production_data_availability`（最新/可用交易日）、`active_jobs` |
| `model_training_jobs` | 当前用户训练任务列表，定位 `job_id`、检查是否重复/在跑 |
| `model_training_result` | 单个任务的 params、每折结果、promotion context（含权威 `effective`）、关联注册表 |
| `model_training_snapshots` | 已登记数据快照（指数、日期范围、行数） |
| `model_registry_entry` | 当前用户任务关联模型的注册表状态/验证/健康，含 `effective_promotion` 与 `promotion_context` |

### 写入（wukong-quant-research-actions，仅创建/晋升流程使用）

| 工具 | 用途 |
|------|------|
| `prepare_model_training_job` | 校验计划并返回 `prepare_id`、规范化 `spec`、`feasibility`、`warnings`、`quota`；**不创建任务、不扣额度** |
| `submit_model_training_job` | 消费 `prepare_id` 并创建任务；必须用户明确确认后才传 `confirmed=true`；单次使用、绑定当前用户、消耗一次 `model-training` 周额度 |
| `prepare_model_shadow_profile` | **仅管理员**。校验 `effective_promotion.passed=true`（group 级）、来源训练任务的 artifact、profile/prediction_set 冲突与 canonical 快照；返回 `prepare_id`、`spec`、`preview`、`warnings`；**不写库** |
| `submit_model_shadow_profile` | **仅管理员**。消费 `prepare_id`，创建 active shadow `prediction_sets` 与 `model_shadow_profiles`，并走审计生命周期 `research → validated → shadow`（或 `validated → shadow`）；必须用户明确确认后才传 `confirmed=true` |

先读只读知识：
- 训练协议与门禁：`/workspace/system/knowledge/curated/model-training-protocol.md`
- 已关闭的线：`/workspace/system/knowledge/generated/core/closed-lines.md`
- 统计纪律：`/workspace/system/knowledge/generated/methodology/statistical-evidence-of-edge.md`

## 通用第一步：读 options 与知识

每次会话先调 `model_training_options`，记住：
- 门禁阈值：`min_walk_forward_folds=3`、`min_universes=2`、`permutation_p_max=0.05`；
- `min_effective_purge_days=21`（label horizon 20 + 1），`purge_days` 即使填 0 也会被 worker 抬到 21；
- `quota.remaining` 与 `active_jobs`（创建会消耗额度，并发上限 `dsh_creation.max_running_jobs`=2）；
- `production_data_availability.latest_trade_date`（选 `end_date` 的依据）；
- `dsh_creation.min_dates_formula = train_days + max(purge_days, 21) + 3 * test_days`；
- `promotion_contract`：明确唯一权威门禁字段是 `promotion_context.effective`。

### 晋升门禁权威字段（2026-12-19 起）

- **唯一权威**：`promotion_context.effective`（`model_training_result`）与
  `effective_promotion`（`model_registry_entry`）。
  - `passed=true, reason=passed, scope=group`：双池晋升通过，可进入 Shadow/晋升流程；
  - `passed=false, reason=insufficient_universes, scope=group`：本池 `single_pool` 已过，
    还缺另一个指数池同 recipe 通过；
  - `passed=false, reason=<单池 reason>, scope=single_pool`：单池诊断未过。
- `promotion_context.single_pool` 用于单池诊断（折数、IC vs 基线、置换检验、`mean_ic`）。
- `promotion_context.group` 是同 recipe 跨指数池聚合明细。
- `result.promotion` 是历史训练时快照，**不再作为晋升结论**（旧任务可能仍写着
  `insufficient_universes`，不要据此说单池失败或不能晋升）；不要建议用户改历史 result。
- 模型注册表的 `operational_gate` 是 worker 写入的单池诊断（旧文档可能仍是 legacy 快照）；
  有 `effective_promotion` 时以它为准。

## 诊断流程

### 1. 定位任务

- 用户给了 `job_id` 就直接用；只给了名字或“最近那个”就先调 `model_training_jobs` 列出再确认。
- `job_id` 在界面可能只显示前 8 位；前缀不匹配就列出来让用户确认，不要猜。
- **自己查 `model_id`，不要先问用户**（用户说“训练跑完了 / 看下新模型 / 查注册表 / 下一步做什么”时）：
  1. 调 `model_training_jobs(limit=20)` 找最近一条 `completed` 且属于当前用户的任务；
     从 `params.model_id`（或返回里的 `model_id`）读取模型 id；任务列表有歧义（多条新完成）时
     优先用户点名的任务/名字，其次最新的。
  2. 调 `model_training_result(job_id, include_folds=false)` 确认 `status=completed`、
     `params.model_id` 与 `registry` 是否非空，并读取 `promotion_context.effective`。
  3. 若 `model_id` 非空，再调 `model_registry_entry(model_id)` 查 `state`、`latest_validation`、
     `effective_promotion`、`health`。
  - **只有以下情况才问用户**：`params.model_id` 为空（该任务未注册，告知需要带 `model_id` 重训新版本，
    不要让用户去 UI“补注册”，也不要建议改库/改历史结果）；用户给的 `model_id` 不存在或含糊；
    多个候选无法判断；任务不是当前账号创建的（用户隔离查不到，请用户给 `job_id` 或 `model_id`）。
  - 如果 `params.model_id` 为空，明确说：worker 不会为该任务创建注册表条目，界面也没有“补注册”按钮；
    要进入注册表/Shadow 需用带指数前缀的新 `model_id` 重训新版本。
- 未完成的任务（`pending` / `running`）：只说明当前状态，不要分析不存在的指标。
- `failed`：原样转述 `error_message`，判断是参数/数据/环境错误；不要建议自动重跑。

### 2. 取完整证据

调 `model_training_result(job_id)`（默认含 `fold_reports`）。先确认这四块都存在：

1. `job.params`：`index_code`、`model_kind`、`data_source`、`start_date` / `end_date`、`snapshot_id`、`train_days` / `test_days` / `purge_days`、`feature_names`、`model_params`、`label_col`、`model_id` / `family_id`。
2. `result`：`fold_reports`（每折 baseline 与 model 的 `mean_ic` / `ic_ir` / `n_days` / `avg_turnover` / `slippage_cost`）、`promotion`、`permutation_p`、`baseline_ic`。
3. `promotion_context.effective`（权威结论）、`single_pool`（单池诊断）与 `group`（同配方跨池晋升）。
4. `registry`：若 `params.model_id` 已注册，看 `state`、`latest_validation`、`effective_promotion`、
   `operational_gate`（单池诊断）、`health`。

### 3. 归因：先看 gate reason，再看逐折

先读 `promotion_context.effective.reason`；若 `scope=single_pool` 或需要解释单池指标，
再下钻 `promotion_context.single_pool.reason` 与逐折明细。**不要**用 `result.promotion` 作结论：

| reason | 含义 | 优先排查 | 可行下一步（每次只动一个变量） |
|---|---|---|---|
| `insufficient_walk_forward_folds` | 有效折数 < 3 | `fold_reports` 数量、日期跨度 vs `train_days + test_days + purge`、快照覆盖范围；`synthetic` 只有约 30 个交易日，必然 0 折 | 改用 `production_scores` 或覆盖更长的 `snapshot_id`，并确保交易日 ≥ `train + 有效 purge + 3*test`；不要降 `purge` 到 21 以下 |
| `no_ic` | 没有折产出有效 `mean_ic` | 是否所有折都被跳过；标签/特征是否全缺；`start_date`/`end_date`/快照是否错配 | 换有覆盖的 `snapshot_id` 或日期；确认 `data_source` 与 `feature_names`；先修数据再谈模型 |
| `ic_below_baseline` | 模型 `mean_ic ≤ 0` 或低于规则基线 | 逐折 model vs baseline；是否少数折拉高均值；`n_days` 是否太少；`model_kind`/正则/特征集 | 见下方“IC 诊断树” |
| `insufficient_universes` | `effective` 显示单池已过，但双池晋升需要 ≥2 个指数池同 recipe 通过 | `promotion_context.group.members` 是否只有本池；其它池是否跑过同 recipe | 保持 recipe 不变（含 `feature_names` / `label_col`），换第二个指数池再训一次；先查 group 已有成员避免重复 |
| `permutation_failed` | OOS 置换检验 `p > 0.05` | `permutation_p`、折数、OOS 样本天数；均值是否被单折驱动 | 增加有效折数/日期跨度再检验；不要在同一数据上反复调参直到 p 过线（p-hacking） |
| `passed` | `effective.scope=group` 且 `passed=true`：双池晋升已通过 | 折一致性、换手成本、样本量；group 成员是否齐全 | 可进入 Shadow / 晋升流程；不要继续微调追高 |

**IC 诊断树（`ic_below_baseline` / 低 IC 时按顺序看）：**

1. **逐折对比**：有几折 `model.mean_ic > baseline.mean_ic`？有符号翻转吗？若只有 1 折极值拉高均值 → 先标记不稳定，不要调参。
2. **样本量**：每折 `n_days` 是否偏小（如 < 10）？`test_days` 太小或日期太短会让 IC 噪声大。
3. **过拟合信号**：训练窗太长/特征太多/树太深 → 试更简单的 `model_kind`（`lightgbm` → `ridge`/`elasticnet`），或加强正则（Ridge `alpha` 1 → 10；LightGBM 降 `num_leaves` / `learning_rate`）。
4. **特征是否真的有数据**：`feature_names` 里的列在快照中可能缺失或为空（worker 会丢弃空列）；若用了 `raw` 之外的自定义特征，先用 `model_training_snapshots` 与 params 对照，不要假设它生效。
5. **基线太强**：`baseline_ic` 本身高时，模型要超过它很难；先确认用户目标是“超过规则基线”还是“研究增量”。若只想看增量，可讨论单独看相对 IC，但门禁仍以协议为准。
6. **数据源**：`data_source=synthetic` 只能验证管道，不能作为研究结论；真实评估应使用 `production_scores` 或已登记快照。
7. **不要重开已关闭的线**：先查 `closed-lines.md`；已关闭的假设不要换窗口/换池/换参数再救。

**双池晋升提醒：** `recipe_fingerprint` 覆盖 `model_kind` / `train_days` / `test_days` /
`purge_days` / `code_version` / `label_col` / `feature_names`（顺序无关），**不包含**原始
`model_params`（等价参数可能带不同的默认键）或日期/数据源。看 `members` 时仍要核对
关键 `model_params` 是否等价；如果 members 里已有别的池，直接复用其成功配方与特征集，
而不是再造一个新配方。

### 4. 需要时再问（最多 2 个问题）

只有信息不足才问，不要审问用户。常见需要确认的：
- 目标是“尽快过线”还是“做研究验证/判断这条线是否值得继续”？
- 是否允许改指数池、日期范围、特征集？本周额度是否紧张？
- 用户是否已经跑过某个变体（先查 `model_training_jobs`，能查到就别问）。

### 5. 输出模板

按这个顺序，先结论后展开：

1. **一句话结论**：过/没过 + 直接原因（引用 gate reason）。
2. **证据**：列出关键数字（折数、model/baseline mean_ic、permutation_p、日期跨度、params 关键字段），每个数字必须来自工具结果。
3. **归因**：2–3 条按概率排序的假设，每条写“支持证据 / 反证 / 如何验证”；不要把推断写成事实。
4. **下一步实验（1–3 个，按优先级）**：每个给具体参数 diff（只改一个变量）、预期通过信号、如果失败说明什么。
   - 涉及 UI 可改字段：告诉用户在模型工厂「新建训练 / 重训新版本 / 加载原参数」里怎么填。
   - 涉及 `feature_names` / `model_params` / `label_col`：新建 API 与抽屉「高级」区已支持，给出可直接填写的值。
   - 用户若想直接执行，转到“创建训练任务”流程：先 `prepare` 展示 spec，等用户明确确认后再 `submit`；**不要**在诊断过程中自动创建任务。
5. **写 memo**（如果用户希望后续追问）：保存到
   `/workspace/knowledge/research/model-training/<job_id>-<YYYYMMDD>.md`，
   内容含 job_id、结论、证据数字、建议实验与失效条件。不要覆盖无关文件。

## 创建训练任务流程（两段式确认）

用户说“帮我训练/跑一个/选参数创建”时使用。**只能**通过 `prepare_model_training_job` → 用户确认 → `submit_model_training_job` 创建。

### 1. 先收集上下文（只读）

- `model_training_options`：额度、并发、`production_data_availability`、`dsh_creation`、`feature_sets`、`model_param_rules`。
- `model_training_jobs`（最近 20 条）：避免重复任务；优先复用已过线或最接近过线的 recipe。
- `model_training_snapshots`（按目标 `index_code`）：若已有覆盖充分的快照，优先用 `snapshot_id`，避免每次现场重建面板。
- `closed-lines.md`：不要创建已关闭的研究线。

### 2. 智能选择参数

1. **数据源**：
   - 默认 `data_source=production_scores` + `start_date` / `end_date`；或 `snapshot_id`（服务端自动解析 `parquet_path`、指数与日期覆盖）。
   - **不要传 `synthetic`**：DSH 创建会直接拒绝（合成面板只有约 30 个交易日，结构上不可能产出 3 折）；如果用户坚持只做管道 smoke test，请其到模型工厂 UI/API 手动创建。
2. **日期与窗口**：
   - 必须满足交易日数量 ≥ `train_days + max(purge_days, 21) + 3 * test_days`，才可能产出 3 折（默认 60/20/60 → ≥180 个交易日，约 9 个月；建议给 2–3 年数据以提高折数与稳定性）。
   - `end_date` 优先取 `production_data_availability.latest_trade_date` 或更早；不要超过最新可用交易日。
   - 若用户要求很短的区间，调整 `start_date`/窗口，使 prepare 的 `feasibility.structurally_feasible=true`；不要靠反复 `prepare` 碰运气。
3. **模型与特征**：
   - 先选 `ridge`（或 `rule_baseline` 作为基线）建立可解释基线；只有用户明确要非线性/已有证据时才用 `lightgbm`，并给保守参数（如 `num_leaves` 15–31、`learning_rate` 0.03–0.05、`num_boost_round` 50–100）。
   - `feature_names` 优先从 `feature_sets.raw`（10 个量价/筹码）或 `legacy`（19 个）选取；研发增量时一次只加/减一个特征并在说明里写清假设。
   - `model_params` 必须符合 `model_param_rules`；不要为了过线堆参数；`label_col` 固定 `label_fwd_20d`。
4. **注册表字段（主动建议，不要留空）**：
   - 只要用户要跑的是可注册/可晋升的模型版本，就**主动提出** `model_id` 与 `family_id`，不要等用户想名字。
   - 命名必须带指数前缀；一个 `model_id` 只对应一个指数池的产物，**禁止跨池共用一个 `model_id`**：
     - hs300：`model_id=research-hs300-<recipe>-<YYYYMMDD>`，`family_id=hs300-<recipe>`；
     - csi1000：`model_id=research-csi1000-<recipe>-<YYYYMMDD>`，`family_id=csi1000-<recipe>`；
     - 例：hs300 raw5 → `research-hs300-clean-raw5-20261219` / `hs300-clean-raw5`；
       csi1000 如需新版本 → `research-csi1000-clean-raw5-20261219` / `csi1000-clean-raw5`。
   - `model_id` 必须是**未使用过的新版本 id**（已注册或历史任务用过会被 409 拒绝）；
     `family_id` 按指数分族，把同一研究线的版本归族。
   - 若用户坚持不设 `model_id`，明确告知 worker 不会为该任务创建模型注册表条目
     （无法走注册表/Shadow 流程）。prepare 的 warnings 会提示未带指数的 `model_id` / `family_id`，
     看到后先改成带指数的命名再让用户确认。
   - 想跑双池晋升时，说明需要同一 recipe（`model_kind` / `train_days` / `test_days` /
     `purge_days` / `label_col` / `feature_names` 一致）在 ≥2 个指数池各跑一个任务；当前一次
     prepare 只创建一个池，第二池可在用户同意后再走一遍流程（用另一个带指数的 `model_id`）。
5. **并发与额度**：`active_jobs >= 2` 会被 429 拒绝；本周额度不足会被 429 拒绝。prepare 只检查不扣额度，submit 才扣一次。

### 3. prepare → 展示 → 确认 → submit

1. 调用 `prepare_model_training_job(plan)`；它返回 `prepare_id`、`spec`、`feasibility`、`warnings`、`quota`，**此时没有创建任务**。
2. 用用户能看懂的话展示：
   - 做什么（指数池/模型/数据源或快照/日期范围/窗口/特征/关键参数/model_id）；
   - `feasibility`：可用交易日、预估折数、是否满足 ≥3 折；
   - `warnings`（如 end_date 超过最新数据、未知特征、purge 被抬高）；
   - 会消耗 1 次 `model-training` 周额度、当前剩余额度。
3. 如果 `warnings` 暴露了明显问题（如日期覆盖不够、未知特征），先调整计划重新 prepare，不要带警告硬提交。
4. **等待用户明确说“确认/提交/可以跑”**。只有用户确认后才调用 `submit_model_training_job(prepare_id, confirmed=true)`。不得在用户未确认时调用，也不得用 `confirmed=true` 试探。
5. submit 成功后向用户报告 `job_id`、任务名、关键参数、`spec.model_id` 与剩余额度；告诉用户可以用 `model_training_result(job_id, include_folds=false)` 轮询，完成后让我继续诊断——**后续不要让用户回报 `model_id`**：用户回来说“跑完了/看结果”时，按诊断流程第 1 步用 `model_training_jobs` 自己找到该任务及其 `params.model_id`，再查 `model_training_result` 与 `model_registry_entry(model_id)`。若 submit 报 prepare 过期/已用，重新 prepare 并再次确认，不要重放旧 prepare。

## Shadow 登记与晋升流程（admin only）

用户要求“登记 shadow profile / 挂入 Shadow 运行 / 开启影子”时使用。**必须先检查当前用户权限**：
服务端会拒绝非管理员（403 `admin access required`）；若被拒，明确告诉用户需要管理员账号
（管理员在模型工厂或由管理员账号登录 DSH 操作），不要绕过或建议改库。

当用户只说“模型训练完了，下一步呢”且模型已通过 `effective_promotion` 但还没有 shadow profile 时，
可先说明下一步需要管理员登记；若当前是管理员且用户确认要推进，再走本流程。

### 1. 先只读确认

- 用 `model_training_jobs` / `model_registry_entry(model_id)` 确认：
  - `effective_promotion.passed=true` 且 `scope=group`（未通过不能进 Shadow；缺另一池先补池）；
  - `state` 为 `research` 或 `validated`（`retired`/`rejected`/`live` 不适用）；
  - `shadow_profiles` 为空，且没有已启用的同模型 profile；`prediction_sets` 无多个 active shadow set；
  - 来源训练任务已完成且有 `artifact_uri`。
- 不要先问用户 `model_id`；按诊断流程第 1 步自查。

### 2. prepare → 展示 → 确认 → submit

1. 调 `prepare_model_shadow_profile({model_id, profile_id?, prediction_set_id?, source_job_id?, use_saved_artifact?, reason?})`：
   - `profile_id` 可省略：默认由 `model_id` 去掉 `research-`/`promo-` 前缀生成（应包含指数，如
     `hs300-clean-raw5-20261219`）；`prediction_set_id` 默认 `ps-shadow-<model_id>`。
   - `source_job_id` 可省略：自动选 linked 的最新 completed 且有 artifact 的任务。
   - 返回 `prepare_id`、`spec`、`preview`（`profile`、`prediction_set`、`shadow_params`、
     `effective_promotion`、`transitions`、`warnings`），**此时不写库**。
2. 用用户能看懂的话展示 preview：
   - 模型、`effective_promotion`（group passed）、来源任务与 artifact；
   - 将创建/复用的 `profile_id`、`prediction_set_id`；
   - 状态转换（`research → validated → shadow`，或 `validated → shadow`）与审计 actor `dsh:<用户名>`；
   - `warnings`（如 profile_id 未带指数、canonical 快照落后 1–3 天）。
3. **等待用户明确说“确认/登记/提交/可以挂 Shadow”**。只有用户确认后才调用
   `submit_model_shadow_profile(prepare_id, confirmed=true)`；不得在未确认时调用。
4. submit 成功后报告 `model_id`、`state=shadow`、`profile_id`、`prediction_set_id`、`actions`
   与 `effective_promotion`。提醒：预测由工作日 20:00 `shadow_loop` 生成，届时
   `prediction_sets` / `health` 才会出现实际预测与健康状态；可再用 `model_registry_entry(model_id)` 复核。
5. 若 submit 报 prepare 过期/已用或冲突（例如已有 enabled profile / 模型状态已变），
   重新只读核对后重新 prepare 并再次确认，不要重放旧 prepare。

## 硬约束

- 诊断只读：诊断时不创建/重训/删除任务，不改注册表状态。
- Shadow 登记/晋升工具仅管理员可用；非管理员 403 时如实告知，不要建议改库、手工补历史
  result 或绕过权限。
- Shadow 登记只能用于 `effective_promotion.passed=true`（group 级）且来源任务有 artifact 的模型；
  不能把未过门禁的模型挂入 Shadow。
- 能通过 `model_training_jobs` / `model_training_result` / `model_registry_entry` 查到的
  `job_id`、`model_id` 自己查，不要先让用户提供；查不到或确有不唯一时再问。
- 晋升结论只读 `promotion_context.effective` / `effective_promotion`；不要把旧
  `result.promotion` 当成单池失败或晋升结论。
- 创建只走 `prepare_model_training_job` → 用户显式确认 → `submit_model_training_job(confirmed=true)`；服务端会拒绝未确认提交。
- DSH 创建不接受 `synthetic`；不要建议用它作为研究结论。
- 不编造数字、字段或工具返回；工具失败就报告工具名、参数和错误。
- 输出是 **candidate 诊断与假设**，不是已验证 alpha；不要承诺实盘收益。
- 重开任何假设前先读 `closed-lines.md`；不要用调参把不显著的结果“救”到显著（p-hacking）。
- 不暴露 token、密钥、数据库连接信息；不绕过 MCP 直连内部 API，不访问 Mongo/S3。

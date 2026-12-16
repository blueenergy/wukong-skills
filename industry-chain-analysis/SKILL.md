---
name: industry-chain-analysis
description: A股产业链图谱分析 — 用只读 MCP 工具查询产业链节点/边/公司映射与历史事件，模拟供给/成本冲击的链路传导；输出区分图谱事实、模拟推演与模型推断。
version: 1.0.0
author: blueenergy
license: MIT
metadata:
  hermes:
    tags: [quant, industry-chain, supply-chain, MCP]
prerequisites:
  mcp_servers: [wukong-quant-read]
---

# 产业链图谱分析

用 `wukong-quant-read` 的只读工具读取系统产业链图谱（quant_data `chain_node` / `chain_edge` / `company_product` / `chain_event`），回答上下游结构、冲击传导、环节公司映射类问题。**不要**直连数据库或调用 action 工具；数字与节点必须来自工具返回。

## 工具

| 工具（operation_id） | 参数 | 返回 |
|---|---|---|
| `industry_chain_list` | 无 | 可用 chain（copper / aluminum / steel / lithium_battery / semiconductor / petrochemical）、版本、节点/边/公司/事件数 |
| `industry_chain_get` | `chain`，可选 `version`、`include_events=true` | 节点（层级/环节 stage/别名/公司映射）、边（权重/confidence/io 系数）、历史事件（实测 by_stage DiD）、summary、notes |
| `industry_chain_simulate` | `chain`、`node_id`、`shock`（默认 0.05）、`shock_type`（supply/cost/price）、`pass_through`（默认 0.6）、`max_depth`（默认 6），可选 `version` | 每节点 impact/depth/path、按 stage 汇总 by_stage、notes |

## 硬性口径（每次回答都要遵守）

1. **先调 `industry_chain_list`**，确认链条存在与版本；用户说的行业不在图谱里就明说「图谱未覆盖」，不要用常识假装图谱数据。
2. **图谱是人工 v0**：节点、边权重（`weight_source=manual_v0`）和公司映射（`companies[].confidence`）都是人工维护；引用公司映射时保留 confidence，低置信度（≤0.7）要标注「候选映射，置信度低」。
3. **`io`（io_coefficient）不是每条边都有**：只有部分边带 2020 年 153 部门投入产出表的 sector 级先验；没有就写「无 IO 系数」，不要编。
4. **模拟不是预测**：`industry_chain_simulate` 只是 `impact(child) = impact(parent) × edge.weight × pass_through` 逐跳衰减。事件传导模型 v0 **未通过事件级验证（历史事件节点 IC≈0）**，结论只能表述为「按图谱权重的方向与相对量级」，不得写成涨跌幅预测或交易信号。
5. **公司映射 ≠ 业绩弹性**：`revenue_share` / `profit_share` 多数为空；涉及个股结论要补基本面核验（可交叉 `stock_industry_comparison` / `stock_kline` / `corporate_events`），并明确标注哪些是图谱事实、哪些是推断。
6. 保留工具返回 `notes` 中的 caveats（至少在「数据限制」一节点名模型未验证与人工 v0）。

## 典型问题与流程

### A. 这条链长什么样 / 上下游有哪些环节

1. `industry_chain_list` → 定位 `chain` 与版本。
2. `industry_chain_get(chain)` → 按 `layer` 列出环节（layer 0 原材料 → 下游应用），每个环节的 `stage`（upstream/miner/smelter/supplier/fabricator）与公司。
3. 输出：自上而下的结构化链路（用文本层级或箭头 `A → B → C`），带节点数/边数/空节点（`summary.empty_nodes`）和公司覆盖情况。

### B. 某原料涨价 / 供给收缩 / 成本冲击影响哪些环节

1. `industry_chain_get` 找到冲击锚点节点的 `node_id`（必要时按 `name`/`aliases` 匹配）。
2. `industry_chain_simulate(chain, node_id, shock, shock_type)`：
   - `supply`：供给收缩，冲击节点所在同 `stage` 受益（正），下游环节承压（负）；
   - `cost`：成本冲击，冲击节点及全部下游为负；
   - `price`：旧版全下游同号价格传导，只在明确做价格联动时用。
3. 输出：先一句话结论 → `by_stage` 方向表（环节 / 合计 impact / 节点数）→ 受影响最大的 5–10 个节点（带 `impact`、`depth`、`path`）→ 各节点映射公司（标注 confidence）。
4. 必须写明参数（shock、shock_type、pass_through、max_depth）与「模型未验证、非收益预测」。

### C. 某个产品或某家公司属于链上哪个环节

1. 在 `industry_chain_get` 的 nodes（`name`/`aliases`/`companies[].name`/`ts_code`）里检索。
2. 给出：所属链/版本、节点 id 与名称、layer/stage、上下游相邻边（`from`/`to`/`weight`/`io`）、公司映射与 confidence。
3. 找到多家/多条链命中时列出全部并说明差异。

### D. 历史事件回看（图谱自带的实测对照）

- `industry_chain_get(include_events=true)` 返回 `events[]`：`shocked_node`、`shock_type`、`shock`、`realized_by_stage`（实测毛利率变化 pp）、`realized_n`、`realized_source`。
- 可用同一锚点跑 `industry_chain_simulate`，把**模型方向/by_stage** 与 **实测 by_stage** 并排列出方向是否一致；样本量小或只有少数链有事件时明说。

## 输出骨架

```
结论：<一句话，说明方向而不是具体收益>
图谱版本：<chain> <version>（人工 v0；节点 N / 边 M / 公司 K）
传导参数：shock=x, shock_type=supply, pass_through=0.6, max_depth=6

按环节（by_stage）：
| stage | 模型 impact 合计 | 方向 | 代表节点 | 映射公司（confidence） |

关键节点：
- <节点名>（<id>，depth d）：impact=…，路径 A → B → C

交叉核验：<可选：相关个股/行业数据，标明工具与 as_of>
数据限制：人工 v0 权重与公司映射；IO 系数覆盖部分边；事件传导 v0 未通过验证；非投资建议。
```

## 禁止事项

- 不要调用 action/write 工具（`submit_deep`、backtest、watchlist 写操作等）。
- 不要把 `industry_chain_simulate` 的 `impact` 当作预期收益率，也不要对个股给出目标价/买卖建议。
- 不要猜测未布局的链（如军工、医药、消费电子）的节点或权重；只基于工具返回。
- 不要用模型记忆补全缺失的边、IO 系数或公司收入占比；缺失就写「[图谱无此数据]」。

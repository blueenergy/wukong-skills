---
created: 2026-12-11
updated: 2026-12-11
tags: [dsh, runtime-adapter, attribution]
confidence: high
source: DSH tenant runtime; wukong-quant-read MCP; dsh-platform pack v6
---

# DSH 运行时适配（why-move-attribution）

本文件是 `why-move-attribution` 在 DSH 租户内的适配层；通用方法论在 `../SKILL.md`。不要把自己的副本放到 `/dsh-home/skills/why-move-attribution`，那会 shadow 系统版。

## 工具与数据

- MCP 只有 `wukong-quant-read`（只读）；不要调用 actions / 写操作。
- `global_market`：08:30 生成的中文 AI 摘要，不是 raw quote；引用时标 `analyzed_at`。它只是输入，不是答案。
- `market_summary`：交易日 11:30 / 16:30 生成；早盘查会报“尚未生成”，不要重试。
- `sector_latest`：可能 stale；先看 `stale` / `age_days`，stale 不当当日证据。
- `stock_kline`：`days=60` 默认；120 足够；250 可能触发 spill。结果被截断时读 spill 文件，不要重复调用同一工具。
- 东财资金流/大宗接口不稳定；`web_fetch` 同域名时通时不通。取不到就写“未取到”，不要推断。
- `chip_monitor_latest`：显式传 `symbols` 可查任意 A 股；优先 `cyq_chips` 明细（`source=cyq_chips`），缺失时回退全市场 `cyq_perf` 聚合（`source=cyq_perf`，无 distribution/peak/熵）；`count=0` 才写“无数据”。
- `analysis_history` / `portfolio_snapshot` 可能因 token 过期返回 401；不要因此重试多次，改用其他数据或写缺口。

## 落盘

- attribution memo：`/workspace/analysis-memos/attribution-<symbol>-<YYYYMMDD-HHMMSS>.json`。
- 字段按 `../SKILL.md` 的 JSON 契约；没有的分部/分钟线写进 `data_gaps`。
- 不写持仓、账户、密钥、手机号；memo 只放分析结论与工具来源。
- 目录不存在就先建；写失败要在回复里明说“memo 写回失败”并给路径，不要静默跳过。

## 运行

- 系统 skill 在 `/opt/dsh-system/skills/`；系统版由 `dsh-platform/scripts/sync-system-knowledge.py` 从 `wukong-skills` 生成。
- MCP 工具列表在进程启动时缓存；新增/删除 MCP 工具后需要重启租户容器，不能只开新会话。
- 输出中文；数字带 `as_of`；盘中快照标注“盘中”。
- 问答模式不写长报告；只有用户明确要“归因/复盘/报告”时才写 memo。

## 不要

- 不要把 `global_market` 当唯一答案；先列 hypothesis set（global / domestic policy / sector / company / flow）。
- 不要用 DSH 的 `bash` 去 `curl` 外网（租户出站受限）；走 MCP 或运行时 quote 工具。
- 不要引用宿主路径、账户 ID、持仓明细；本 skill 的产物可能被 collector 写入 Mongo。

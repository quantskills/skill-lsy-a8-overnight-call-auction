---
name: skill-lsy-a8-overnight-call-auction
description: Develop, compute, validate, and backtest an A-share overnight call-auction short-term reversal alpha factor (H=5) with close-decision alignment and lookahead checks. Use when researching A-share overnight gap and call-auction mean-reversion factors.
quantSkills:
  schema_version: "2.0.0"
  organization: quantskills
  organization_url: https://github.com/quantskills
  repository: skill-lsy-a8-overnight-call-auction
  repository_url: https://github.com/quantskills/skill-lsy-a8-overnight-call-auction
  project_type: skill
  license: GPL-3.0-only
  maintainer: LiangShuYuan / ELVES郭建林
  catalog:
    category: "02"
    subcategory: 02.factor-generation
  workflow:
    primary_stage: factor-generation
    workflow_stages:
    - data-ingestion
    - factor-generation
    - backtesting
    - evaluation
  tags:
  - a-share
  - call-auction
  - overnight-gap
  - short-term-reversal
  - alpha-factor
  requires: []
  summary_zh: 构建并验证 A 股隔夜集合竞价短期反转（H=5）Alpha 因子，包含收盘决策对齐、未来函数检测与回测评估。
  summary_en: Develops and validates an A-share overnight call-auction short-term reversal alpha factor (H=5) with lookahead checks.
  status: active
  validation_level: listed
  maintainer_type: community
  platforms:
  - cursor
  - claude-code
  - codex
  - hermes
  - openclaw
  interface:
    mode: natural-language
---

# 隔夜集合竞价 (`skill-lsy-a8-overnight-call-auction`)

> **量枢院（LiangShuYuan）社区共创项目** · 期次：`LEGACY-2026-01` · 任务编号：`A8` · 成员作者：**ELVES郭建林**

## 定位与适用场景

- **中文简介**：构建并验证 A 股隔夜集合竞价短期反转（H=5）Alpha 因子，包含收盘决策对齐、未来函数检测与回测评估。
- **English Summary**: Develops and validates an A-share overnight call-auction short-term reversal alpha factor (H=5) with lookahead checks.
- **触发与适用场景**：Develop, compute, validate, and backtest an A-share overnight call-auction short-term reversal alpha factor (H=5) with close-decision alignment and lookahead checks. Use when researching A-share overnight gap and call-auction mean-reversion factors.

## 仓库入口与结构

本仓库包含以下子模块/执行说明，运行时请以本根目录声明为统一入口并按需加载对应子说明：

- [`开发产物/SKILL.md`](开发产物/SKILL.md)
- [`生产产物/SKILL.md`](生产产物/SKILL.md)

核心文档与证据入口：

- [`README.md`](README.md)
- [`README.en.md`](README.en.md)

主要目录：`开发产物/`、`生产产物/`

## 多端运行时兼容（5 Runtimes）

| 运行时 | 加载入口 | 说明 |
|---|---|---|
| Claude Code | 根目录 `SKILL.md` | 直接读取声明、仓库文档与脚本目录 |
| Codex | 根目录 `SKILL.md` | 作为规范入口指导任务执行与复现 |
| Cursor | 根目录 `SKILL.md` | 结合仓库规则与脚本运行研究流程 |
| Hermes | 根目录 `SKILL.md` | 便携加载并遵守下方风险边界约束 |
| OpenClaw | 根目录 `SKILL.md` | 按声明的分类与工作流阶段调用 |

## 风险边界、社区声明与开源协议

- **数据来源（Data Source）**：A-share daily open/close and call-auction market series accessed via PandaData (`开发产物/references/data_guide.md`).
- **核心假设（Assumptions）**：Short-term overnight gap moves partially reflect temporary liquidity or sentiment shocks that mean-revert within H=5 trading days.
- **关键参数（Parameters）**：Reversal horizon (H=5), gap/auction return definitions, outlier winsorization, universe liquidity screens, and fee assumptions.
- **适用限制（Limitations）**：High-turnover reversal factors are highly sensitive to A-share stamp duty, bid-ask spreads, and limit-up/limit-down execution barriers.
- **风险边界（Risk Boundary）**：Short-term reversal signals can suffer sharp losses during news-driven repricing or momentum regimes; strictly for research use.
- **研究与教育用途 / 非投资建议**：本项目仅用于量化研究与教育学习，**不构成任何投资建议**、交易推荐或收益承诺；历史回测与样本分析不代表未来表现。
- **社区项目声明**：本项目为量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **ELVES郭建林** 贡献的 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：[GNU GPL-3.0-only](LICENSE)

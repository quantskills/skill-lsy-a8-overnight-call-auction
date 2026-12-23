[简体中文](README.md) | English

> **LiangShuYuan (量枢院) Community Contribution** · Contributor: **ELVES郭建林** · Program: Cohort 1 (Legacy 2026-01) (`A8`)  
> [LiangShuYuan](https://lsy.quant789.com/) is an AI quantitative research co-creation community in the PandaAI ecosystem (independent of and not subordinate to QuantSkills). Full community showcase: [quantskills/LiangShuYuan](https://github.com/quantskills/LiangShuYuan).

# A-Share Overnight Call-Auction Short-Term Reversal Skill (A8)

An A-share quantitative factor package (`开发产物/` and `生产产物/`) evaluating short-term mean-reversion signals derived from overnight gaps and call-auction price behavior (horizon H=5, close-time decision discipline). Includes data ingestion, factor computation, lookahead checks, and backtesting.

## Key Highlights

- Captures overnight/call-auction overreaction and tests 5-day short-term reversal signals (`开发产物/scripts/factor.py`).
- Enforces strict close-decision timing and lookahead validation (`开发产物/scripts/validate.py`).
- Provides full backtest harness (`backtest.py`) and decoupled production read-only entrypoint (`生产产物/SKILL.md`).

## Entrypoint & Repository Layout

- **Canonical Declaration**: [`SKILL.md`](SKILL.md)
- **Primary Chinese Documentation**: [`README.md`](README.md)

### Sub-module Entrypoints

- [`开发产物/SKILL.md`](开发产物/SKILL.md)
- [`生产产物/SKILL.md`](生产产物/SKILL.md)

### Top-Level Files & Directories

- `开发产物/`
- `生产产物/`
- `.gitignore`
- `LICENSE`
- `README.en.md`
- `README.md`
- `SKILL.md`

## Multi-Runtime Compatibility

| Runtime | Entrypoint | Notes |
|---|---|---|
| Claude Code | `SKILL.md` | Load the root declaration and inspect local docs/scripts |
| Codex | `SKILL.md` | Use root declaration and scripts for reproducible execution |
| Cursor | `SKILL.md` | Reference root declaration alongside repository workflows |
| Hermes | `SKILL.md` | Portable root declaration with explicit risk boundaries |
| OpenClaw | `SKILL.md` | Invoked by declared catalog category and workflow stage |

## Quant Risk & Methodological Boundaries

- **Data Source**: A-share daily open/close and call-auction market series accessed via PandaData (`开发产物/references/data_guide.md`).
- **Assumptions**: Short-term overnight gap moves partially reflect temporary liquidity or sentiment shocks that mean-revert within H=5 trading days.
- **Parameters**: Reversal horizon (H=5), gap/auction return definitions, outlier winsorization, universe liquidity screens, and fee assumptions.
- **Limitations**: High-turnover reversal factors are highly sensitive to A-share stamp duty, bid-ask spreads, and limit-up/limit-down execution barriers.
- **Risk Boundary**: Short-term reversal signals can suffer sharp losses during news-driven repricing or momentum regimes; strictly for research use.

## Community Project Status & Disclaimer

- **Research & Education Only**: This repository is published strictly for quantitative research and education. It **does not constitute investment advice**, a solicitation, or a guarantee of future returns.
- **Community Project**: This is an independent community contribution from LiangShuYuan member **ELVES郭建林** to the QuantSkills catalog (`maintainer_type: community`, `validation_level: listed`). It does not claim official QuantSkills verification or endorsement.
- **Third-Party Data**: Any external data accessed via PandaData or public sources remains subject to the respective provider's terms of use.

## License

This repository is licensed under the [GNU General Public License v3.0 only (GPL-3.0-only)](LICENSE).

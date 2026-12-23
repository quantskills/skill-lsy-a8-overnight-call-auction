<!-- LIANGSHUYUAN:BADGE:START -->
<div align="center">

[![量枢院](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2&message=Quant+Pivot+Academy&color=0f172a&style=for-the-badge)](https://lsy.quant789.com/)
[![期次](https://img.shields.io/static/v1?label=%E6%9C%9F%E6%AC%A1&message=%E9%87%8F%E6%9E%A2%E9%99%A2%E4%B8%80%E6%9C%9F&color=0e6ba8&style=for-the-badge)](https://github.com/quantskills/LiangShuYuan)
[![成员](https://img.shields.io/static/v1?label=%E9%87%8F%E6%9E%A2%E9%99%A2%E6%88%90%E5%91%98&message=ELVES%E9%83%AD%E5%BB%BA%E6%9E%97&color=d97706&style=for-the-badge)](https://lsy.quant789.com/honors)

**🏛️ 量枢院（Quant Pivot Academy）共创成果** · **量枢院一期（2026年5月）** · 编号 `A8` · 作者：**ELVES郭建林**

量枢院是 PandaAI 生态中的 AI 量化研究共建社区 · [🏛️ 量枢院官网](https://lsy.quant789.com/) · [🏆 公开荣誉榜](https://lsy.quant789.com/honors) · [📚 全部往期成果](https://github.com/quantskills/LiangShuYuan) · [🌐 三平台策略展厅](https://quantskills.github.io/LiangShuYuan/)

</div>

---
<!-- LIANGSHUYUAN:BADGE:END -->

简体中文 | [English](README.en.md)

# 隔夜集合竞价

> 量枢院共创成果（编号：`A8` · 作者：**ELVES郭建林**）。

## 入口与说明

- [`开发产物/SKILL.md`](./开发产物/SKILL.md)
- [`生产产物/SKILL.md`](./生产产物/SKILL.md)

## 免责声明

仅用于量化研究与方法验证，不构成任何投资建议。

## 风险边界、社区声明与开源协议

- **数据来源**：A-share daily open/close and call-auction market series accessed via PandaData (`开发产物/references/data_guide.md`).
- **核心假设**：Short-term overnight gap moves partially reflect temporary liquidity or sentiment shocks that mean-revert within H=5 trading days.
- **关键参数**：Reversal horizon (H=5), gap/auction return definitions, outlier winsorization, universe liquidity screens, and fee assumptions.
- **适用限制**：High-turnover reversal factors are highly sensitive to A-share stamp duty, bid-ask spreads, and limit-up/limit-down execution barriers.
- **风险边界**：Short-term reversal signals can suffer sharp losses during news-driven repricing or momentum regimes; strictly for research use.
- **非投资建议声明**：本仓库内容仅用于量化研究与教育学习，**不构成任何投资建议**、交易要约或收益承诺；历史回测与样本研究不代表未来表现。
- **社区项目状态**：本项目由量枢院（PandaAI 生态下的 AI 量化研究共创社区，非 QuantSkills 下属机构）成员 **ELVES郭建林** 共创贡献，属于 QuantSkills 社区项目（Community Project），未宣称获得 QuantSkills 官方认证或背书。
- **开源协议**：本项目采用 [GNU GPL-3.0-only](LICENSE) 开源协议。

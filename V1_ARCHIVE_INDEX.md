# V1 固定成果与恢复索引

本索引记录 2026-12-01（北京时间）核验所用的公开引用。V1 归档中的论文、代码、模型和预测按其原提交保留。V2 有独立模型及交付路径。[V2 仓库](https://github.com/w4487997-a11y/APMCM-2026-Problem-D-V2)

| 用途 | Git 提交 | 入口 |
| --- | --- | --- |
| V1 科学基线与历史说明 | `5e7fe9c3fe5febdffe357fdf1b330dc269e17204` | [冻结交付](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/5e7fe9c3fe5febdffe357fdf1b330dc269e17204/handoff) · [原 README](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/blob/5e7fe9c3fe5febdffe357fdf1b330dc269e17204/README.md) |
| V1 论文及完整 LaTeX | `7975548d5a8b66ecacac57875dc0b987dcd8472e` | [最终论文](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/blob/7975548d5a8b66ecacac57875dc0b987dcd8472e/submission/final/Dapmcm26312030.pdf) · [论文工程](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/7975548d5a8b66ecacac57875dc0b987dcd8472e/paper) |
| 历史 LaTeX 环境审计 | `933342ec340f00c311966c0886483781d11e4a1d` | [远程 LaTeX 审计历史](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/933342ec340f00c311966c0886483781d11e4a1d) |
| V1.2 源码 Bundle 中的提交 | `402e7a8b86d154a7c32eb351a0ba49683b158d22` | [源码 Bundle](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/blob/5e7fe9c3fe5febdffe357fdf1b330dc269e17204/handoff/v1_2/q1_source.bundle) |
| 计划、模板和写作参考 | 科学基线同上 | [V1.2 执行书](APMCM_D_final_execution_V1.2.md) · [官方模板](official_template/) · [文献笔记](paper/literature/) · [参考与提示词](paper/reference_materials/) |

## 核心文件 SHA-256

| 基线 | 文件 | SHA-256 |
| --- | --- | --- |
| 论文提交 | `submission/final/Dapmcm26312030.pdf` | `0eb9d87e75774a3451643ce0ea633d2c94ff8ad2eacf96954eb50208c3ec0630` |
| 论文提交 | `paper/main.tex` | `9d7314cc853ce8bc83d7f1860c1552a36a919f59b0d26e7335c2766c9f546369` |
| 科学基线 | `handoff/v1_2/q1_source.bundle` | `d183ee397664ba9fa731528b7b360202fc626981aa5c4e841e7ded9f419f04fb` |
| 科学基线 | `handoff/v1_2/q1_holdout_predictions.csv` | `6732d73856f6ec01b3ef51118faa457c8ed005ad6a96a04b3c0e51e1a896cad7` |
| 科学基线 | `handoff/v1/models/q1_final.joblib` | `f32dcb430aad07ce68c59a46ecf383bc1e52602bfda7bf75326ba28f1ae2e742` |
| 科学基线 | `handoff/v1/models/q23_final.joblib` | `07f8bdd5e9aba2a723c7bd3bee11cd8d18b972cd57917f0adf1d4eb3075f2805` |

恢复单个文件时使用 `git show <固定提交>:<路径>` 写入新的位置并核对 SHA-256。恢复 V1.2 源码可先运行 `git bundle verify handoff/v1_2/q1_source.bundle`，再运行 `git clone -b q1-v1-2 handoff/v1_2/q1_source.bundle v1_2_restore`。Bundle 中的历史是 V1.2 源码快照，完整 V1 Git 历史和论文工程由上表的独立提交定位。

历次整理保留所有原始路径与文件。编译目录、论文原件、实验原件和审计文件均可按原路径恢复。[阶段成果和历史资料导航](Archive/README.md)

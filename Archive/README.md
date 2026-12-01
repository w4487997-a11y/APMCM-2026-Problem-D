# V1 历史资料导航

归档导航以原目录和固定提交定位材料。成果、脚本、证据及历史路径均予保留。

| 内容 | 入口 |
| --- | --- |
| 34 页论文与构建 | [正式 PDF](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/blob/7975548d5a8b66ecacac57875dc0b987dcd8472e/submission/final/Dapmcm26312030.pdf) · [完整工程和字体说明](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/7975548d5a8b66ecacac57875dc0b987dcd8472e/paper) · [原始模板文件](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/7975548d5a8b66ecacac57875dc0b987dcd8472e/official_template) |
| 早期研究与 V1.2 | [初版执行书](../APMCM_D_final_execution.md) · [V1.2 执行书](../APMCM_D_final_execution_V1.2.md) · [预检结论](../Kaiwu_Precheck_Phase1_Summary.md) · [研究决策](../DECISIONS.md) · [实验和 AI 辅助记录](../EXPERIMENT_LOG.md) |
| 文献和写作 | [文献笔记与书目](../paper/literature/) · [优秀论文分析与复核提示](../paper/reference_materials/) · [论文构建与格式审计历史](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/933342ec340f00c311966c0886483781d11e4a1d/paper/compliance) |
| Q1 实验和交付 | [基线、消融、低尾和 V1.2 实验](../experiments/) · [冻结模型与预测](../handoff/v1/) · [V1.2 独立验收](../handoff/v1_2/ACCEPTANCE.md) · [数据契约](../DATA_CONTRACT.md) |
| Q2/Q3 的科学及硬件边界 | [修订交付](../handoff/q23_fix/ONE_PAGE.md) · [补充实验及历史疑点](../handoff/q23_supplement/RECONCILIATION/README.md) · [O13 真机回执](../handoff/q23_supplement/O13/README.md) · [前置工程](../deliverable/) |
| 核验与恢复 | [审计目录](../audit/) · [交付清单](../handoff/manifest.json) · [提交、哈希及源码 Bundle](../V1_ARCHIVE_INDEX.md) |

34 页论文的固定工程使用 PDFLaTeX、latexmk、BibTeX 和 `newtxtext`、`newtxmath`。从固定提交检出后在 `paper/` 下执行 `bash scripts/build.sh`，PDF 核验依赖含 `pypdf` 的 Python。Q1 运行环境与 Kaiwu SDK 的许可要求分别见主入口和修订记录。

公开仓库整理不移入本地提交附件、原本仅在本地保存的参考原件或备份。优秀论文分析与提示词各自记录来源，使用原始出版物时以其授权条款为准。

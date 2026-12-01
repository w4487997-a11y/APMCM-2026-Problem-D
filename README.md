# 2026 APMCM D 题 V1 研究与论文档案

V1 用组分 A、B、X 预测钙钛矿的筛选违背度，并把预测交付给 Q2、Q3 构造优化问题。V1.2 补充了固定模型的候选预测、低尾指标及复验证据。本文档索引 V1 历史成果。正式赛后 V2 成果在独立仓库保存。[V2 正式成果](https://github.com/w4487997-a11y/APMCM-2026-Problem-D-V2)

## 成果入口

| 成果 | 固定版本 |
| --- | --- |
| V1 论文和 LaTeX | 34 页历史论文与完整 LaTeX 工程，固定在 `7975548d5a8b66ecacac57875dc0b987dcd8472e`。[下载论文 PDF](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/raw/7975548d5a8b66ecacac57875dc0b987dcd8472e/submission/final/Dapmcm26312030.pdf) · [LaTeX 工程](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/7975548d5a8b66ecacac57875dc0b987dcd8472e/paper) |
| 写作与参考 | 官方模板、V1.2 写作计划、文献笔记、优秀论文和审核提示词。[完整官方模板](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/tree/7975548d5a8b66ecacac57875dc0b987dcd8472e/official_template) · [原发布附件](2026%20APMCM%20%E8%AE%BA%E6%96%87%E6%8F%90%E4%BA%A4%E8%A7%84%E8%8C%83%E3%80%81%E8%AE%BA%E6%96%87%E6%A8%A1%E6%9D%BF%E3%80%81%E6%89%BF%E8%AF%BA%E4%B9%A6.zip) · [写作计划](APMCM_D_%E8%AE%BA%E6%96%87%E5%86%99%E4%BD%9C%E9%A1%B9%E7%9B%AE%E6%89%A7%E8%A1%8C%E4%B9%A6_V1.2.md) · [文献笔记](paper/literature/) · [写作参考](paper/reference_materials/) |
| Q1 与 Q2/Q3 科学交付 | Q1 用 02 拟合，Q2/Q3 用 02+03 拟合。V1.2 保留 3,703 条 04 预测，Q2/Q3 四个候选池另有 12,932 条预测。[交付清单](handoff/manifest.json) · [数据契约](DATA_CONTRACT.md) · [模型](handoff/v1/models/) · [V1.2 预测](handoff/v1_2/) |
| QUBO、Kaiwu SDK 和真机 | 保留矩阵、候选枚举、本地退火、历史 SDK 及 SPQC 回执，分别参照各组的证据口径。[Q2/Q3 修订结果](handoff/q23_fix/ONE_PAGE.md) · [真机任务记录](handoff/q23_supplement/O13/README.md) · [早期可行性](deliverable/) |
| 程序、复现与审计 | 原始输入取自保存的题面资料，按清单核对后运行。在新目录生成复验输出。[官方题面及输入](2026%20APMCM%20Problem%20D/) · [Q1 源码](q1/) · [测试](tests/) · [审计](audit/) · [归档和 SHA-256](V1_ARCHIVE_INDEX.md) |

论文 PDF 的 SHA-256 为 `0eb9d87e75774a3451643ce0ea633d2c94ff8ad2eacf96954eb50208c3ec0630`。论文分支保留的早期说明中有 V2 字样，本页索引的这份 34 页 PDF 及对应工程属于 V1。阶段过程、未解决的历史疑点及复现依赖可从一个入口查阅。[历史资料导航](Archive/README.md)

## 关键结果

- Q1 的组分代理从 A、B、X 预测物性，并对零带隙和正带隙的罚值作概率混合。在有标签的 03 验证集，MAE 为 2.4715，RMSE 为 4.5827，Spearman 为 0.9383，Top-25 和 Top-50 重合为 8/25 和 20/50。04 为无公开真实标签的预测集。[选模记录](experiments/q1_v12/model_selection.md) · [验证指标](experiments/q1_v12/model_comparison.csv)
- V1 浮点候选枚举给出 Q2 固定 NO2 的 Y–Ti–NO2（预测违背度 1.491928），以及 Q3 按分组原尺度比较的 Na–Nb–O3（0.540023）。结果基于 V1 代理分数。[Q2/Q3 修订报告](handoff/q23_fix/ONE_PAGE.md)
- O13 的四个 SPQC-550 任务中有三个收到组内枚举最优候选。Q3 NO2 的七个返回样本均不合法。单次演化时长和整任务创建至结束时长分别归档。此批小样本用于验证编码与解码链路，未建立计算加速或物理最优结论。[O13 原始证据和限制](handoff/q23_supplement/O13/README.md)

## 复现入口

已验收的 Q1 环境为 Windows、Python 3.10.11 和仓库依赖清单。以下 PowerShell 命令验收冻结数据、模型和预测，输出保存在独立目录。[依赖清单](requirements-baseline.txt) · [V1.2 验收](handoff/v1_2/ACCEPTANCE.md)

```powershell
uv venv --python 3.10 .venv-q1
uv pip install --python .venv-q1/Scripts/python.exe -r requirements-baseline.txt
$env:LOKY_MAX_CPU_COUNT = '1'
$q1Python = '.\.venv-q1\Scripts\python.exe'
& $q1Python -B -m unittest discover -s tests -v
New-Item -ItemType Directory -Force .local | Out-Null
& $q1Python -B -m audit.v12_acceptance --out .local/v12_acceptance.json
```

模型、候选池和复验工具统一由版本清单定位。按字符串读取 `pool`，用 `(pool,id)` 对账，保留有序 A/B 及合法的 A=B。旧版完整复现步骤和历史实验原文仍可按科学基线查看。[归档与恢复索引](V1_ARCHIVE_INDEX.md) · [科学基线 README](https://github.com/w4487997-a11y/APMCM-2026-Problem-D/blob/5e7fe9c3fe5febdffe357fdf1b330dc269e17204/README.md)

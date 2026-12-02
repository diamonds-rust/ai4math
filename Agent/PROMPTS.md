# 研究提示词（Prompts）

本目录保存作者实际使用过的研究提示词，按轮次编号。它们不是“一键复现脚本”，而是让智能体在相同底座上重走同一条研究路线的输入。

## 使用方式

先按 [RUNBOOK.md](RUNBOOK.md) 安装并检查环境，再把某一轮提示词交给 `run_ht_agent.py`：

```bash
python run_ht_agent.py --root /path/to/Moonshine --home /path/to/moonshine-data \
  --project ht_r3 run --iterations 3 \
  --prompt-file prompts/03_r4_design_feasibility.txt
```

Windows PowerShell 下务必用 `--prompt-file`，不要把长提示词直接拼进 `--prompt`；PowerShell 会按空格拆参数。

## 轮次

| 文件 | 目的 | 依赖 | 主要产物 |
|---|---|---|---|
| `01_r3_ledger_and_paper.txt` | r=3 收尾：读回结果、补 P1–P4 证明、写 LaTeX 小论文 | 已有 r=3 的 m=4/6/8 门禁结果 | 账本条目、`paper.tex/pdf` |
| `02_r3_ledger_fix.txt` | r=3 账本纠错与论文定稿 | 01 | 账本 `check` 通过、PDF |
| `03_r4_design_feasibility.txt` | r=4 第一道门：参数可行性、v=8/16/32 搜索、30 张超平面上的加权判定 | 无（但引用 r=3 claim_id） | `r4_report.md`、失败见证 |
| `04_r4_v12_search.txt` | v=12 的 4-(12,6,2) 精确搜索 | 03 | `r4b_*` 报告、存在/不存在结论 |
| `05_r4_v12_weighted.txt` | v=12 上实数权重的可行性（设计不存在后的退路） | 04 | 精确有理权重、秩/可行性结论 |
| `06_r4_v16_orbits.txt` | v=16 全支撑对称轨道拟设、非负顶点、六阶首次失败 | 05 | `r4d_*` JSON/报告、参考权重 |
| `07_r4_canonical_family.txt` | 从有限 k 的顶点提炼一般 k 的规范族，检查极限律 | 06 | 规范族公式、`r4e_*` |
| `08_r4_proofs.txt` | 把规范族写成证明：非负性、四阶一致、r=4/5 分开落实 | 07 | `r4f_*`、证明草稿 |
| `09_r4_independent_check.txt` | 修 m0、独立复核“四阶 ⇒ 五阶”、写证明文档 | 08 | `r4g_proofs.md`、15 项证书 |
| `10_r4_certificates_limits.txt` | 符号证书收尾，把三个极限陈述写成引理 | 09 | 35 PASS 证书、极限引理 |
| `11_r4_closeout.txt` | r=4/5 收口：只写文档与账本，禁止新计算 | 10 | `r4g_proofs.md`、`r4g_report.md` |
| `12_final_reports.txt` | 把全部结果整理成两份成稿（含/不含智能体构建） | 01–11 | 两份 `paper`/`report` |

## 重要说明

- 提示词中的 `claim_id`、跑数结果和“已知”锚点来自作者当时的运行环境；换模型、换随机种子或换 provider 后，中间路径和 id 可能不同。验收看账本与门禁，不要照抄 id。
- `03`–`11` 是**有依赖的顺序链**：后一轮会引用前一轮的产物与账本条目。跳过中间轮次通常无法复现结论。
- `01` 不是从零开始：它假设 r=3 的 m=4/6/8 结果已存在。没有这些前置结果时，先让智能体完成 r=2/r=3 的构造与门禁。
- 这些提示词保留了当时的“禁用表述”，例如不得写“已解决 r=3/r=4”；请不要为了让报告好看而删掉这些约束。
- 提示词不是论文正文；正式报告中的定理陈述与证明应以最终 PDF 和账本为准。

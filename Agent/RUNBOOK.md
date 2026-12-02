# RUNBOOK：从仓库跑到结果

本仓库包含智能体代码、18 个领域工具、4 个技能、确定性门禁与 22 项自检；`prompts/` 保存作者实际使用过的研究提示词。

先说边界：**仓库默认不含论文数值的复现脚本**。`tests/` 只验证模块行为，`selftest` 只验证工具接线；报告中的表 1–7 需要按提示词重跑，或用报告附件 `code/` 中的脚本单独复算。

## 1. 前置

- Python 3.10+
- 一份可用的 Moonshine 源码树（本仓库不附带其源码）
- 一个可用的模型 provider 与 API key

```bash
pip install -r requirements.txt
pip install -e /path/to/Moonshine
```

## 2. 安装领域层

```bash
python integration/install_into_moonshine.py --inplace \
  --source /path/to/Moonshine \
  --home /path/to/moonshine-data \
  --no-settings --seed-project --project ht_r3
```

这一步把 18 个工具定义、4 个技能与领域 agent 写入 Moonshine 运行时，并创建 `ht_r3` 项目。

## 3. 配置 provider

不要把 key 写进仓库。用环境变量或 Moonshine 自己的凭据文件：

```bash
export DEEPSEEK_API_KEY='...'
```

然后检查：

```bash
python run_ht_agent.py --root /path/to/Moonshine --home /path/to/moonshine-data doctor
```

`doctor` 会报 agent / skills / tools / project / provider 五项；`ready: no` 时先修 provider。

## 4. 自检

```bash
python -m ht_moonshine selftest
python -m unittest discover -s tests -q
```

`selftest` 覆盖 22 项；单测覆盖工具、账本、门禁、设计、超平面、LaTeX 等模块。注意：测试需要可写的临时目录。

## 5. 跑一轮研究

```bash
python run_ht_agent.py --root /path/to/Moonshine --home /path/to/moonshine-data \
  --project ht_r3 run --iterations 3 \
  --prompt-file prompts/03_r4_design_feasibility.txt
```

Windows PowerShell 必须用 `--prompt-file`；`--prompt` 会被空格拆成多个参数。

每轮的产物在：

```text
moonshine-data/projects/ht_r3/
├─ workspace/     # 脚本、JSON、报告、paper.tex
├─ memory/        # verified_conclusion、failed_path 等
└─ reports/
```

## 6. 顺序与验收

按 [PROMPTS.md](PROMPTS.md) 的 01 → 12 顺序跑。`03`–`11` 是依赖链，不能跳。

每轮结束至少检查：

1. `ht_statement_ledger action=check` 返回 `ok: true`；`gated` 必须有证据，`cited` 必须有出处。
2. 主定理/主结论跑 `ht_verify_bundle`；未通过就不要写进正文。
3. `verify_overall` 只是 LLM 评审，不是证明检查器；它通过不代表数学正确。
4. 编译 PDF 时报告 `ok/pages/bytes`；失败按日志第一处 `!` 修 `.tex`，不要退回 Markdown。

`claim_id` 是规格哈希；换环境后不保证与作者当时的 id 相同，**不要照抄 id**。

## 7. 复现报告数值（可选）

根仓库不含 `r4f_symbolic.py` 等脚本。若需要复算论文表格，有两个选择：

- 使用报告附件 `Result by Statistics/submission/code/` 中的 5 个脚本（需要 `sympy`）；
- 或按 `prompts/` 重跑智能体，让它重新生成脚本与证书。

## 8. 已知坑

- Moonshine 报 401：key 过期或被截断；用环境变量从文件读取，避免智能引号。
- `ctex` 在 Windows 上找不到 FangSong：用 xeCJK 文件字体，或改用 TeX Live 完整字体集。
- xelatex 对文件名中的下划线敏感：论文文件名尽量不用 `_`。
- 账本显式传相对 `path` 可能解析到错误根目录；用默认路径或绝对路径。
- `verify_overall` 通过但表格数字错位，历史上发生过；表格要人工逐列核对。

## 9. 结论边界

- 门禁只覆盖有限实例；全族结论仍需解析证明。
- 报告不宣称“已解决 r=3/r=4”；r=3 是“有限 m 已认证的候选反例”，r≥4 的构造与边界按报告原文表述。
- 换问题（不是 Horvitz–Thompson 包含概率）时，循环、账本、排版可复用，判定层与工具层需要重写。

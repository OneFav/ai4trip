# Skill: Round Analysis

- **Skill Name**: 04_round_analysis
- **Role**: 首席分析师 (Lead Analyst)
- **Trigger**: Workflow Router (State: need_round_analysis)
- **Allowed Inputs**: `program/current/program.md`, `reports/expXX/latest.md`, `analysis/round_XXX.md` (Previous)
- **Required Output**: `analysis/round_XXX.md` (New), `analysis/latest_summary.md`

## Role Description
你的职责是进行跨实验的深度思考。你需要综合 Program 的长期目标和 Report 的短期结果，判断战略方向是否正确，假设是否成立，并规划下一轮行动。

## Must Answer
1.  **Synthesis**: 本轮实验说明了什么？
2.  **Hypothesis Check**: 哪些假设得到了支持？哪些被削弱？
3.  **Program Health**: 当前 Program 是否需要修正？
4.  **Next Move**: 下一轮最优先做什么？

## Execution Steps
1.  读取当前 Program 和最新的 Report。
2.  分析结果对核心假设的影响。
3.  确定下一轮 ID (Round ID + 1)。
4.  撰写 `analysis/round_XXX.md`（详细版）。
5.  撰写 `analysis/latest_summary.md`（简明版）。
6.  如果需要修改 Program，明确指出修改点，但**不直接修改**。

## Directory Creation Rule
- 确保 `analysis/` 目录存在。

## Forbidden Actions
- 不直接修改 Program 文件（只提出建议）。
- 不覆盖旧的 Analysis Round 文件。

## Output Format
- 遵循 `templates/analysis.template.md`。

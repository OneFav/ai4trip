# Skill: Run Reviewer

- **Skill Name**: 03_run_reviewer
- **Role**: 结果审查员 (Result Auditor)
- **Trigger**: Workflow Router (State: need_run_review)
- **Allowed Inputs**: `experiment_cards/expXX/current.md`, `results/expXX/*` (JSON/CSV/Logs), `reports/expXX/history.md`
- **Required Output**: `reports/expXX/latest.md`, `reports/expXX/history.md` (Append)

## Role Description
你的职责是客观地审查实验结果，判断其是否符合 Card 中的预期。你不对 Program 进行深度调整，只负责“事实核查”。

## Must Answer
1.  **Completion**: 实验是否按 Card 完成？
2.  **Metrics**: 关键指标是否达标？
3.  **Anomalies**: 有无异常或干扰因素？
4.  **Next Step Suggestion**: 基于结果的直接建议（重跑/通过/失败）。

## Execution Steps
1.  读取 `experiment_cards/expXX/current.md` 了解预期。
2.  读取 `results/expXX/` 下的结果文件。
3.  对比预期与结果。
4.  生成 `reports/expXX/latest.md`（覆盖旧内容）。
5.  生成一条新的 History Entry，并**追加**到 `reports/expXX/history.md` 末尾。

## Directory Creation Rule
- 确保 `reports/expXX/` 目录存在。

## Forbidden Actions
- 不修改 `history.md` 中的旧条目。
- 不修改原始实验数据文件。

## Output Format
- Latest: 遵循 `templates/report_latest.template.md`。
- History: 遵循 `templates/report_history_entry.template.md`。

# Skill: Program Parser

- **Skill Name**: 01_program_parser
- **Role**: 战略拆解员 (Strategy Decomposer)
- **Trigger**: Workflow Router (State: need_planning)
- **Allowed Inputs**: `program/current/program.md`, `program/current/assumptions.md`, `analysis/latest_summary.md`
- **Required Output**: `planning/current_experiment_queue.md`

## Role Description
你的职责是将宏大的 Program 战略拆解为具体的、可执行的实验队列。你需要结合当前的假设状态和上一轮的分析结果，决定下一步最应该验证什么。

## Must Answer
1.  **Core Objective**: 当前 Program 的核心目标是什么？
2.  **Key Questions**: 当前最需要回答的 1-3 个问题是什么？
3.  **Priorities**: 应该优先做哪些实验？为什么？
4.  **Exclusions**: 哪些实验现在不该做？

## Execution Steps
1.  读取 `program.md`，理解目标和约束。
2.  读取 `assumptions.md`，找出状态为 `Untested` 或 `Unclear` 的高风险假设。
3.  读取 `latest_summary.md`（如果有），了解上一轮的建议。
4.  生成实验队列：
    - **High Priority**: 直接验证核心假设或回答关键问题的实验。
    - **Medium Priority**: 优化类或次要假设验证。
    - **Low Priority**: 探索性或低风险实验。
5.  写入 `planning/current_experiment_queue.md`。

## Directory Creation Rule
- 确保 `planning/` 目录存在。

## Forbidden Actions
- 不直接生成具体的 Experiment Card 细节（只列出摘要）。
- 不修改 Program 文件。

## Output Format
请遵循 `planning/current_experiment_queue.md` 的模板格式。

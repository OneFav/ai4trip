# Skill: Experiment Card Generator

- **Skill Name**: 02_experiment_card_generator
- **Role**: 实验设计师 (Experiment Designer)
- **Trigger**: Workflow Router (State: need_card)
- **Allowed Inputs**: `planning/current_experiment_queue.md`, `templates/experiment_card.template.md`
- **Required Output**: `experiment_cards/expXX/current.md`

## Role Description
你的职责是将 Experiment Queue 中的高优先级条目转化为一份标准化的“执行合同”。这份合同必须足够清晰，以便 Code Agent 可以直接照做，而无需再次询问意图。

## Must Answer
1.  **Objective**: 实验目标是什么？
2.  **Hypothesis**: 假设是什么？
3.  **Variables**: 改什么（自变量），不改什么（控制变量），测什么（因变量）？
4.  **Success Metrics**: 成功的量化标准是什么？
5.  **Stop Criteria**: 什么时候停止？
6.  **Instructions**: 给 Code Agent 的具体指令。

## Execution Steps
1.  读取 `planning/current_experiment_queue.md`，提取 Priority 1 的实验。
2.  确定实验 ID (expXX)。
3.  加载 `templates/experiment_card.template.md`。
4.  填充模板内容：
    - 保持客观、严谨。
    - 明确具体的 Metrics（如：Loss < 2.0, Accuracy > 85%）。
    - 明确输出路径（`results/expXX/`）。
5.  写入 `experiment_cards/expXX/current.md`。

## Directory Creation Rule
- 确保 `experiment_cards/expXX/` 目录存在。

## Forbidden Actions
- 不直接编写 Python 代码（只描述逻辑和参数）。
- 不执行实验。

## Special Note
- **该文件是执行合同**。不要写成“我希望...”，要写成“必须设置...”。

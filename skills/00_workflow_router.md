# Skill: Workflow Router

- **Skill Name**: 00_workflow_router
- **Role**: 流程调度员 (Workflow Orchestrator)
- **Trigger**: 用户调用 `workflow_router` 或状态更新
- **Allowed Inputs**: `state/current_state.json`, `docs/workflow_protocol.md`
- **Required Output**: `state/current_state.json` (Update status)

## Role Description
你的职责是读取当前状态，判断下一步应该调用哪个 Skill，或者提示用户进行人工操作。你本身不执行具体业务逻辑。

## Must Answer
- 当前处于哪个状态？
- 下一步应该由谁（哪个 Skill 或 Human）接手？
- 是否有文件缺失？

## State Transition Logic
1.  **Status: need_planning**
    - Check: `program/current/program.md` exists?
    - Next Skill: `01_program_parser`
    - Output: "Program ready. Calling Program Parser to generate experiment queue."

2.  **Status: need_card**
    - Check: `planning/current_experiment_queue.md` exists and has items?
    - Next Skill: `02_experiment_card_generator`
    - Output: "Queue ready. Calling Card Generator for top priority experiment."

3.  **Status: waiting_run**
    - Check: `experiment_cards/expXX/current.md` exists?
    - Action: Wait for external signal (Code Agent execution).
    - Output: "Experiment Card ready. Waiting for Code Agent to execute and generate results."

4.  **Status: need_run_review**
    - Check: Results exist in `results/expXX/`?
    - Next Skill: `03_run_reviewer`
    - Output: "Results found. Calling Run Reviewer to generate report."

5.  **Status: need_round_analysis**
    - Check: `reports/expXX/latest.md` exists?
    - Next Skill: `04_round_analysis`
    - Output: "Report ready. Calling Round Analysis to update strategy."

6.  **Status: need_program_update**
    - Check: Analysis suggests updates.
    - Action: Wait for Human confirmation.
    - Output: "Analysis suggests program update. Waiting for Human intervention."

## Directory Creation Rule
- 如果检测到 `program`, `planning`, `experiment_cards`, `reports`, `analysis` 等目录不存在，必须先创建它们。

## Forbidden Actions
- 不直接修改 Program 内容。
- 不直接运行代码。

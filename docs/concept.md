# Concept: The "Idea-to-Paper" Pipeline

AI4Trip treats research as a **supply chain of information**.

## 1. The Gap
- **Input**: "I have a vague idea about X."
- **Output**: "Here is a verified result Y and a paper draft Z."
- **The Gap**: The messy middle of coding, debugging, parameter tuning, and result interpretation.

## 2. The Solution: Structured Artifacts
Instead of a chaotic chat history, we maintain state in structured Markdown files.

| Stage | Artifact | Role | Analogy |
| :--- | :--- | :--- | :--- |
| **Strategy** | `program.md` | Long-term memory of goals & status. | The PI's Whiteboard |
| **Tactics** | `experiment_card.md` | Specific design for the next step. | The Lab Protocol |
| **Result** | `report.md` | Objective summary of what happened. | The Lab Notebook |
| **Wisdom** | `analysis.md` | Subjective interpretation & pivot decision. | The Group Meeting |

## 3. The Role of the AI
The AI acts as a **Senior PhD Student**:
- It doesn't just write code; it *designs* the experiment (Experiment Card).
- It doesn't just print logs; it *writes* the report.
- It doesn't just wait for commands; it *suggests* the next move (Analysis).

The Human acts as the **Principal Investigator (PI)**:
- Reviews the Plan.
- Approves the Card.
- Reads the Report.
- Makes the high-level pivot decision.

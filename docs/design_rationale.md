# Design Rationale

## Why Markdown?
- **Universal**: Readable by humans, parsable by LLMs.
- **Version Control**: Git-friendly (diffs are meaningful).
- **Lightweight**: No database required.

## Why "Skills"?
- We package AI behaviors as "Skills" (prompt templates + instructions) to make them reproducible.
- A "Skill" ensures the AI knows *how* to write an Experiment Card, not just *what* an Experiment Card is.

## Why Separate "Report" and "Analysis"?
- **Report**: Objective facts. "Accuracy was 85%." (Immutable once written).
- **Analysis**: Subjective interpretation. "85% is good enough to proceed." (Can be debated).
- Separating them allows us to keep the raw data clean while iterating on the interpretation.

# Known Limitations

## 1. Human-in-the-Loop Required
AI4Trip is not fully autonomous. It requires a human to review the Experiment Card and Analysis. It cannot (yet) reliably "go away for a week and come back with a paper."

## 2. Context Window Limits
As the `program.md` and `analysis/` history grows, the context might exceed standard LLM windows. We recommend periodically summarizing old analysis rounds into a "Knowledge Base" section in `program.md`.

## 3. Execution Environment
The AI agent needs a working Python environment. AI4Trip does not manage the Conda/Docker environment itself; it assumes `python` works.

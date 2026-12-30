# jihaf design notes

These design notes explain why jihaf keeps its utf8 score report sorted, small and free of runtime dependencies.

Goals: utf8 score for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Empty trailing columns change the field count per row, so the parser treats that case explicitly.

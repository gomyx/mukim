# feneg design notes

These design notes explain why feneg keeps its blob score report sorted, small and free of runtime dependencies.

Goals: blob score for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A trailing semicolon is optional in some clients and required in others, so the parser treats that case explicitly.

# juzaf design notes

These design notes explain why juzaf keeps its journal trace report sorted, small and free of runtime dependencies.

Scope: journal trace for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.

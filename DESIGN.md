# hocip design notes

These design notes explain why hocip keeps its lock scan report sorted, small and free of runtime dependencies.

Goals: lock scan for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Keywords are case-insensitive but identifiers may not be, so the parser treats that case explicitly.

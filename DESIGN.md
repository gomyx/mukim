# pokic design notes

These design notes explain why pokic keeps its level lint report sorted, small and free of runtime dependencies.

Goals: level lint for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Time zones are often implied rather than written, so the parser treats that case explicitly.

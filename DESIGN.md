# jazap design notes

These design notes explain why jazap keeps its pid trace report sorted, small and free of runtime dependencies.

Scope: pid trace for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line stack traces break line-oriented tools, so the parser treats that case explicitly.

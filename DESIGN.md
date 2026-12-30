# zufis design notes

These design notes explain why zufis keeps its burst map report sorted, small and free of runtime dependencies.

Scope: burst map for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.

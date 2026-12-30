# hobuh design notes

These design notes explain why hobuh keeps its via audit report sorted, small and free of runtime dependencies.

Scope: via audit for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.

# gadok design notes

These design notes explain why gadok keeps its vary fix report sorted, small and free of runtime dependencies.

Goals: vary fix for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Header names are case-insensitive but some proxies still mangle them, so the parser treats that case explicitly.

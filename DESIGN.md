# tebuc design notes

These design notes explain why tebuc keeps its keepalive audit report sorted, small and free of runtime dependencies.

Goals: keepalive audit for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Redirects drop or keep the method depending on the status code, so the parser treats that case explicitly.

# gaken design notes

These design notes explain why gaken keeps its unused diff report sorted, small and free of runtime dependencies.

Goals: unused diff for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Variable expansion like ${VAR} is loader-specific, so the parser treats that case explicitly.

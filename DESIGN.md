# koxuk design notes

These design notes explain why koxuk keeps its var lint report sorted, small and free of runtime dependencies.

Scope: var lint for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.

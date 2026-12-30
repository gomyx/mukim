# qaqet design notes

These design notes explain why qaqet keeps its b64url summary report sorted, small and free of runtime dependencies.

Scope: b64url summary for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.

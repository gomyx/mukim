# fapib design notes

These design notes explain why fapib keeps its nonce report report sorted, small and free of runtime dependencies.

Scope: nonce report for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.

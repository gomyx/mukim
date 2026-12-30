# gigaz design notes

These design notes explain why gigaz keeps its sha1 map report sorted, small and free of runtime dependencies.

Goals: sha1 map for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.

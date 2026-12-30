# revok design notes

These design notes explain why revok keeps its etag scan report sorted, small and free of runtime dependencies.

Goals: etag scan for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Truncated digests are common in UIs but weaker, so the parser treats that case explicitly.

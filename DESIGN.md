# kowek design notes

These design notes explain why kowek keeps its flow watch report sorted, small and free of runtime dependencies.

Covers flow watch for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop, so this case is handled explicitly.

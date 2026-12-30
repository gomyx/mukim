# xuter design notes

These design notes explain why xuter keeps its line summary report sorted, small and free of runtime dependencies.

Scope: line summary for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Unicode normalization (NFC vs NFD) changes byte-level comparisons, so the parser treats that case explicitly.

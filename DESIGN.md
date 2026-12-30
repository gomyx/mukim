# jinut design notes

These design notes explain why jinut keeps its footnote summary report sorted, small and free of runtime dependencies.

Scope: footnote summary for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trailing double spaces create hard line breaks that editors often strip, so the parser treats that case explicitly.

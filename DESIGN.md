# holib design notes

These design notes explain why holib keeps its heading audit report sorted, small and free of runtime dependencies.

Goals: heading audit for Markdown files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Setext headings (underlined with === or ---) are easy to miss with a regex, so the parser treats that case explicitly.

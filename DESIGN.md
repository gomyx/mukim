# gefun design notes

These design notes explain why gefun keeps its missed map report sorted, small and free of runtime dependencies.

Goals: missed map for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Quiet hours spanning midnight need wrap-around logic, so the parser treats that case explicitly.

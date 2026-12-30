# vuhoj design notes

These design notes explain why vuhoj keeps its minor summary report sorted, small and free of runtime dependencies.

Goal: minor summary for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Rounding rules (half-even vs half-up) change totals, so this case is handled explicitly.

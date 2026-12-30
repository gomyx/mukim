# jojig design notes

These design notes explain why jojig keeps its half sort report sorted, small and free of runtime dependencies.

Goal: half sort for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Rounding rules (half-even vs half-up) change totals, so this case is handled explicitly.

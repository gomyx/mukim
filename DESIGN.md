# wesof design notes

These design notes explain why wesof keeps its discount scan report sorted, small and free of runtime dependencies.

Goal: discount scan for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- ISO 4217 codes change when currencies are redenominated, so this case is handled explicitly.

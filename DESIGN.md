# rapuw design notes

These design notes explain why rapuw keeps its reserved scan report sorted, small and free of runtime dependencies.

Goal: reserved scan for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Case-insensitive file systems make Readme.md and README.md collide, so this case is handled explicitly.

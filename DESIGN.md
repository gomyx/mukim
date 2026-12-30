# gamef design notes

These design notes explain why gamef keeps its slash diff report sorted, small and free of runtime dependencies.

Goal: slash diff for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Case-insensitive file systems make Readme.md and README.md collide, so this case is handled explicitly.

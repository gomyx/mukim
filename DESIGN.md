# qucum design notes

These design notes explain why qucum keeps its sparse summary report sorted, small and free of runtime dependencies.

Goal: sparse summary for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- ZIP file names have no fixed encoding unless the UTF-8 flag is set, so this case is handled explicitly.

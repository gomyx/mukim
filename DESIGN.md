# wubeg design notes

These design notes explain why wubeg keeps its glob audit report sorted, small and free of runtime dependencies.

Goal: glob audit for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Windows accepts both slashes but some APIs only one, so this case is handled explicitly.

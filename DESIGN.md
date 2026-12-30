# juguj design notes

These design notes explain why juguj keeps its slash lint report sorted, small and free of runtime dependencies.

Goal: slash lint for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Windows accepts both slashes but some APIs only one, so this case is handled explicitly.

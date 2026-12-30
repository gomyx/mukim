# zawiw design notes

These design notes explain why zawiw keeps its hidden sort report sorted, small and free of runtime dependencies.

Goal: hidden sort for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Reserved names like CON and NUL cannot be files on Windows, so this case is handled explicitly.

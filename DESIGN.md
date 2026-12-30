# gesiz design notes

These design notes explain why gesiz keeps its sum audit report sorted, small and free of runtime dependencies.

Goal: sum audit for monetary amounts. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A symbol like $ is shared by many currencies, so this case is handled explicitly.

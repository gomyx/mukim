# wizir design notes

These design notes explain why wizir keeps its button audit report sorted, small and free of runtime dependencies.

Goal: button audit for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Inline event handlers block a strict content security policy, so this case is handled explicitly.

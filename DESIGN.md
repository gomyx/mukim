# lebog design notes

These design notes explain why lebog keeps its vtimezone lint report sorted, small and free of runtime dependencies.

Goal: vtimezone lint for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Recurrence rules with time zones expand differently across DST changes, so this case is handled explicitly.

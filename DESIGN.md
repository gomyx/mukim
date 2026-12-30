# pacem design notes

These design notes explain why pacem keeps its priority diff report sorted, small and free of runtime dependencies.

Goal: priority diff for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- All-day events use DATE values, not midnight date-times, so this case is handled explicitly.

# sitig design notes

These design notes explain why sitig keeps its dir watch report sorted, small and free of runtime dependencies.

Goal: dir watch for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Timestamps in zip have two-second resolution and no time zone, so this case is handled explicitly.

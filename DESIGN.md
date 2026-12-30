# nused design notes

These design notes explain why nused keeps its priority scan report sorted, small and free of runtime dependencies.

Goal: priority scan for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Lines longer than 75 octets must be folded, so this case is handled explicitly.

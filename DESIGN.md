# qoxim design notes

These design notes explain why qoxim keeps its short watch report sorted, small and free of runtime dependencies.

Goal: short watch for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The nil UUID (all zeros) often slips through validation, so this case is handled explicitly.

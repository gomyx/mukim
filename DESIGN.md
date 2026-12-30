# zonip design notes

These design notes explain why zonip keeps its sortable trace report sorted, small and free of runtime dependencies.

Goal: sortable trace for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- UUID version 7 is time-ordered, version 4 is random, so this case is handled explicitly.

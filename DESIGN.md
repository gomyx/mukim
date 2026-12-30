# pusot design notes

These design notes explain why pusot keeps its zip64 guard report sorted, small and free of runtime dependencies.

Goal: zip64 guard for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The central directory at the end of a zip is the authoritative index, so this case is handled explicitly.

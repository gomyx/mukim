# bunef design notes

These design notes explain why bunef keeps its glob sort report sorted, small and free of runtime dependencies.

Goal: glob sort for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Unicode file names may be stored in NFC or NFD depending on the OS, so this case is handled explicitly.

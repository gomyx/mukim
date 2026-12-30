# qulip design notes

These design notes explain why qulip keeps its password sort report sorted, small and free of runtime dependencies.

Goal: password sort for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- A small archive can expand to a huge size (decompression bombs), so this case is handled explicitly.

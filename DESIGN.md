# xozij design notes

These design notes explain why xozij keeps its multipart lint report sorted, small and free of runtime dependencies.

Goal: multipart lint for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers sniff content and may ignore a declared type unless nosniff is set, so this case is handled explicitly.

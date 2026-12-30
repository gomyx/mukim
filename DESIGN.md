# guxig design notes

These design notes explain why guxig keeps its boundary audit report sorted, small and free of runtime dependencies.

Goal: boundary audit for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Type and subtype are case-insensitive, parameter values may not be, so this case is handled explicitly.

# nakew design notes

These design notes explain why nakew keeps its gps sort report sorted, small and free of runtime dependencies.

Goal: gps sort for image metadata. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- XMP and IPTC can hold conflicting values for the same field, so this case is handled explicitly.

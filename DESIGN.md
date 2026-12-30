# naxok design notes

These design notes explain why naxok keeps its magic stats report sorted, small and free of runtime dependencies.

Goal: magic stats for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- File extensions map to types differently across operating systems, so this case is handled explicitly.

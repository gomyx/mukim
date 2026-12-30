# vomik design notes

These design notes explain why vomik keeps its empty diff report sorted, small and free of runtime dependencies.

Goal: empty diff for INI and config files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Keys outside any section are accepted by some parsers and rejected by others, so this case is handled explicitly.

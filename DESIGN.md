# zahug design notes

These design notes explain why zahug keeps its missing audit report sorted, small and free of runtime dependencies.

Goal: missing audit for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Script subtags like zh-Hant matter more than region for Chinese, so this case is handled explicitly.

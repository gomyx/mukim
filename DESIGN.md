# vatuv design notes

These design notes explain why vatuv keeps its int summary report sorted, small and free of runtime dependencies.

Covers int summary for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Local date-times carry no offset and are easy to misread as UTC, so this case is handled explicitly.

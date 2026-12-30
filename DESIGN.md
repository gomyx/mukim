# gofew design notes

These design notes explain why gofew keeps its multiline scan report sorted, small and free of runtime dependencies.

Covers multiline scan for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Local date-times carry no offset and are easy to misread as UTC, so this case is handled explicitly.

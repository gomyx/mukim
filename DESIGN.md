# cekox design notes

These design notes explain why cekox keeps its tilde audit report sorted, small and free of runtime dependencies.

Covers tilde audit for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A leading v is common in tags but not part of the semver grammar, so this case is handled explicitly.

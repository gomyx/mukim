# rogem design notes

These design notes explain why rogem keeps its array diff report sorted, small and free of runtime dependencies.

Covers array diff for TOML files. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Inline tables cannot span multiple lines in TOML 1.0, so this case is handled explicitly.

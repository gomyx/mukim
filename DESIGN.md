# bidof design notes

These design notes explain why bidof keeps its octal count report sorted, small and free of runtime dependencies.

Covers octal count for YAML documents. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A document can hold several streams separated by ---, so this case is handled explicitly.

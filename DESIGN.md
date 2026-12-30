# jenab design notes

These design notes explain why jenab keeps its query score report sorted, small and free of runtime dependencies.

Covers query score for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.

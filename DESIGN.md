# dofem design notes

These design notes explain why dofem keeps its default score report sorted, small and free of runtime dependencies.

Covers default score for URLs. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Internationalized domain names are compared in punycode form, so this case is handled explicitly.

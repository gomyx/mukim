# sunux design notes

These design notes explain why sunux keeps its address map report sorted, small and free of runtime dependencies.

Covers address map for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Plus addressing (user+tag) is supported by many providers but not all, so this case is handled explicitly.

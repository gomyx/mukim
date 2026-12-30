# nefip design notes

These design notes explain why nefip keeps its mime fix report sorted, small and free of runtime dependencies.

Covers mime fix for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Header lines must be folded under 998 characters, so this case is handled explicitly.

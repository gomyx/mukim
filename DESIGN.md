# rudip design notes

These design notes explain why rudip keeps its leap report report sorted, small and free of runtime dependencies.

Covers leap report for dates and durations. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Adding a month to January 31 has no single right answer, so this case is handled explicitly.

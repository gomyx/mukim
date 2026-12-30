# zoqum design notes

These design notes explain why zoqum keeps its build map report sorted, small and free of runtime dependencies.

Covers build map for version strings. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Caret ranges treat 0.x versions differently from 1.x and above, so this case is handled explicitly.

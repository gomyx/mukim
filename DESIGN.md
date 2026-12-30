# mehil design notes

These design notes explain why mehil keeps its colorblind trace report sorted, small and free of runtime dependencies.

Covers colorblind trace for color values. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- SRGB values are gamma-encoded, so averaging them darkens the result, so this case is handled explicitly.

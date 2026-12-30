# xujop design notes

These design notes explain why xujop keeps its sni count report sorted, small and free of runtime dependencies.

Covers sni count for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- PEM bundles can hold certificates in any order, but servers expect leaf first, so this case is handled explicitly.

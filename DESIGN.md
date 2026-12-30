# roxev design notes

These design notes explain why roxev keeps its ocsp guard report sorted, small and free of runtime dependencies.

Covers ocsp guard for TLS certificates. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Wildcards cover exactly one label, not sub-subdomains, so this case is handled explicitly.

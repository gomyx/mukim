# seqek design notes

These design notes explain why seqek keeps its arg audit report sorted, small and free of runtime dependencies.

Covers arg audit for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly, so this case is handled explicitly.

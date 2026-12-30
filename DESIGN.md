# kolex design notes

These design notes explain why kolex keeps its add stats report sorted, small and free of runtime dependencies.

Covers add stats for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- The latest tag is mutable and breaks reproducible builds, so this case is handled explicitly.

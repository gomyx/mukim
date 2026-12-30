# jefur design notes

These design notes explain why jefur keeps its layer score report sorted, small and free of runtime dependencies.

Covers layer score for Dockerfiles. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- A .dockerignore file controls what reaches the build context, so this case is handled explicitly.

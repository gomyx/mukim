# jibux design notes

These design notes explain why jibux keeps its srcset lint report sorted, small and free of runtime dependencies.

Goal: srcset lint for HTML pages. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Heading levels are often skipped, which hurts navigation for screen readers, so this case is handled explicitly.

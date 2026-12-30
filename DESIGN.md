# lapeg design notes

These design notes explain why lapeg keeps its xml stats report sorted, small and free of runtime dependencies.

Goal: xml stats for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.

# kixij design notes

These design notes explain why kixij keeps its sparse score report sorted, small and free of runtime dependencies.

Goal: sparse score for archives. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Entries with ../ in the name can write outside the target directory (zip slip), so this case is handled explicitly.

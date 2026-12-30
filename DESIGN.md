# tuhuj design notes

These design notes explain why tuhuj keeps its ulid fix report sorted, small and free of runtime dependencies.

Goal: ulid fix for UUIDs and IDs. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Some systems store UUIDs with braces or without hyphens, so this case is handled explicitly.

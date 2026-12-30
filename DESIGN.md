# katod design notes

These design notes explain why katod keeps its crit summary report sorted, small and free of runtime dependencies.

Goal: crit summary for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Base64url drops padding, so standard base64 decoders may fail, so this case is handled explicitly.

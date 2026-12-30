# fiwap design notes

These design notes explain why fiwap keeps its nbf summary report sorted, small and free of runtime dependencies.

Goal: nbf summary for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- The payload is only encoded, not encrypted, unless it is a JWE, so this case is handled explicitly.

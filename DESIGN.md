# qefud design notes

These design notes explain why qefud keeps its sub guard report sorted, small and free of runtime dependencies.

Goal: sub guard for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Exp, nbf and iat are seconds since the epoch, not milliseconds, so this case is handled explicitly.

# nonon design notes

These design notes explain why nonon keeps its sub audit report sorted, small and free of runtime dependencies.

Goal: sub audit for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Alg none must be rejected, or anyone can forge a token, so this case is handled explicitly.

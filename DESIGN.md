# gigav design notes

These design notes explain why gigav keeps its mac score report sorted, small and free of runtime dependencies.

Scope: mac score for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Leading zeros in dotted IPv4 are octal to some libraries, so the parser treats that case explicitly.

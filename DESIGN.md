# haqez design notes

These design notes explain why haqez keeps its asn diff report sorted, small and free of runtime dependencies.

Scope: asn diff for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.

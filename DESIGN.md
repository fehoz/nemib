# nemib design notes

These design notes explain why nemib keeps its unused trace report sorted, small and free of runtime dependencies.

Goals: unused trace for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Export prefixes are accepted by some loaders and not others, so the parser treats that case explicitly.

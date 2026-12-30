# behem design notes

These design notes explain why behem keeps its font score report sorted, small and free of runtime dependencies.

Goal: font score for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Browsers sniff content and may ignore a declared type unless nosniff is set, so this case is handled explicitly.

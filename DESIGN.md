# wazaf design notes

These design notes explain why wazaf keeps its first map report sorted, small and free of runtime dependencies.

Goal: first map for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- BCP 47 tags use hyphens while POSIX locales use underscores, so this case is handled explicitly.

# xikez design notes

These design notes explain why xikez keeps its region sort report sorted, small and free of runtime dependencies.

Goal: region sort for locale identifiers. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Script subtags like zh-Hant matter more than region for Chinese, so this case is handled explicitly.

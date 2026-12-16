---
"@shadcn/lint": patch
---

Raise the `readTheme` CSS import cap from 64 to 256 files, skip already-visited files before checking the limit, and warn once per entry stylesheet when truncation occurs.

---
"@workflow/core": patch
---

Keep the name and message of a `DOMException` that crosses a workflow boundary on the QuickJS engine. A step given a signal aborted with an `AbortError` now stops without retrying, as on the Node.js engine.

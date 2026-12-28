---
'@tanstack/ai-harness': patch
---

`cancel({ operationId: wait.runId })` and `view.cancel()` now stop a turn waiting for approval or a client tool. The server keeps the results it has received and cancels all remaining calls without calling the model again.

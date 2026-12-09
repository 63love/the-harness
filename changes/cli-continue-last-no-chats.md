---
core: patch
---
`the-harness --continue` now reports a clear usage error when the identity has no chats yet, instead of failing with an internal `max() arg is an empty sequence` traceback.
<!-- zh -->
当该身份尚无任何对话时，`the-harness --continue` 现在会给出清晰的用法错误提示，而不再以内部的 `max() arg is an empty sequence` 回溯报错。

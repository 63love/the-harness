---
qq: patch
---
Drop a malformed QQ message payload instead of raising out of the OneBot receive loop: a non-list `message`, a non-dict segment, or a segment whose `data` is missing or null is now ignored rather than crashing the channel.
<!-- zh -->
丢弃格式异常的 QQ 消息负载，而不是让异常抛出接收循环：非列表的 `message`、非字典的消息段，或 `data` 缺失/为空的段，现在会被忽略，而不会导致频道崩溃。

---
description: "记录持久化类型更改及其兼容性确认。"
kind: persistence-change
---

# 2026-11-29-recovery-message-source

[English](2026-11-29-recovery-message-source.md) | 中文

## 概述

为启动流程注入的续跑消息新增 `recovery` 消息来源变体，使聊天把它标注为恢复通知，而不是显示为人类输入。

## 目录

- [声明](#declaration)
- [兼容性](#compatibility)
- [验证](#verification)
- [开发备注](#dev-note)

<a id="declaration"></a>
## 声明

```yaml persistence-change
schemaVersion: 1
id: 2026-11-29-recovery-message-source
baseline: false
changes:
  - root: "event:agent/inbox/spliced"
    previous: "2026-11-19-cua-input-notices"
    after: "939d138801656359e4f294234dec5a4193f7f1205342facd0ac30a2be2e7408b"
    decision: same-version
  - root: "event:developer/message"
    previous: "2026-11-19-cua-input-notices"
    after: "24ce48f2727bc3b20950758f68e66c7d456b8333463f181d58155fbe36b18da6"
    decision: same-version
  - root: "event:session/title-llm-request"
    previous: "2026-11-19-cua-input-notices"
    after: "3723fbe05e5e9872ad22b24a4f832bbb7faaa6301f79dda0aefbcbd757da938e"
    decision: same-version
  - root: "event:user/message"
    previous: "2026-11-19-cua-input-notices"
    after: "a19b75453642c9b0b850ca8e409c5627f47cb2b012f40a69539ab2792117dfdf"
    decision: same-version
```

<a id="compatibility"></a>
## 兼容性

消息来源映射是可合并扩展的：每条已存储记录保留自己的 `kind`，现有变体含义不变；不认识 `recovery` 的读取方会走通用触发通知，而不是失败。该来源只由恢复流程写入；模型请求文本不变，因此提示重建不受影响。

<a id="verification"></a>
## 验证

pnpm exec vitest run packages/session/session-recovery/tests packages/llm/llm/tests：374 个测试通过。

<a id="dev-note"></a>
## 开发备注

无。

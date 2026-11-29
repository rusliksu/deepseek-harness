---
description: "Records a persistence type transition and its compatibility acknowledgement."
kind: persistence-change
---

# 2026-11-29-recovery-message-source

English | [中文](2026-11-29-recovery-message-source.zh.md)

## Summary

Adds a `recovery` message source variant for the continuation message the boot pass injects, so the chat attributes it instead of showing it as human input.

## Table of Contents

- [Declaration](#declaration)
- [Compatibility](#compatibility)
- [Verification](#verification)
- [Dev Note](#dev-note)

<a id="declaration"></a>
## Declaration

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
## Compatibility

The message source map is merge-extensible: every stored record keeps its own `kind`, no existing variant changes meaning, and a reader that does not know `recovery` falls through to the generic trigger notice instead of failing. Writers of this kind are the recovery pass only; model requests carry the same text either way, so prompt reconstruction is unchanged.

<a id="verification"></a>
## Verification

pnpm exec vitest run packages/session/session-recovery/tests packages/llm/llm/tests: 374 tests passed.

<a id="dev-note"></a>
## Dev Note

None.

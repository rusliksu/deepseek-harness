---
description: "每次中断的持久恢复记录，以及重启后继续被中断 Session 轮次的启动过程，供桌面组合与恢复策略的维护者使用。"
kind: "package-reference"
---

# @deepseek-ai/dsh-session-recovery

[English](README.md) | 中文

## 概述

`dsh-session-recovery` 把已存储 Session 日志中残留的未关闭轮次，在重启后变成最多一次续跑。按 Session 记录的账本为每次中断记录一个结果；一轮流程在继续任何内容之前先判定被中断的轮次，只有明确同意的 Session 或没有调用工具的轮次才会自动继续。续跑是一条来源为 `recovery` 的用户消息，被中断轮次自身的事件保持不变。读取日志、恢复 Session、注入消息与等待模型提供方注册都由宿主组合提供。

## 目录

- [职责](#what-it-owns)
- [执行顺序](#order-of-operations)
- [安全策略](#safety-policy)
- [状态机](#status-machine)
- [开发备注](#dev-note)
- [模型体验](#model-experience)
- [已知限制与后续工作](#known-limitations-and-deferred-work)

<a id="what-it-owns"></a>
## 职责

- `RecoveryLedger` — 恢复单元唯一的写入者。它按 (`sessionId`, `turnStartSeq`) 创建记录，执行状态机并统计重试次数。
- `FileRecoveryStore` — `LedgerStore` 端口的 JSON 文件实现。写入先写同目录临时文件再改名，崩溃后留下的总是旧文档或新文档。
- `selectCandidates` — 把 Session 日志中的候选与账本仍未终结的记录合并，应用归档、子智能体、同意与时效规则，并按最新优先排序。
- `RecoveryRuntime` — 对候选执行一轮：标记 `resuming`、等待模型提供方、恢复 Session（补写被中断轮次的收尾事件）、追加续跑批次，最后标记 `resumed`。
- 单元信封（`{ unit: { name: 'recovery', version: 1 }, tables: { sessions, interruptions } }`）与其他宿主服务使用的版本化存储单元一致，因此文件存储可替换为宿主存储服务而无需改变格式。
- `buildInjection` — 消息文本、`recovery` 来源类型，以及该批次同时开启轮次的标记。
- `classifyTurn` — 判定被中断轮次能否无人值守继续：任何修改型调用都会阻止继续；已完成的修改型调用因为没有可确认安全的实际效果，未完成的则因为结果未知。未声明的工具按修改型处理。

<a id="order-of-operations"></a>
## 执行顺序

一轮流程只有一种正确顺序。必须在恢复 Session 之前标记 `resuming`，因为恢复会补写收尾事件并抹掉日志中的未关闭标记。消息与轮次开始作为一个批次追加，因此不会出现没有轮次的消息。只有批次写入后才变为 `resumed`。被杀进程留在 `resuming` 的记录，在下一轮按一次尝试计数，而不是被覆盖。

<a id="safety-policy"></a>
## 安全策略

流程在继续之前判定被中断轮次。只有声明为只读的调用，以及没有调用工具的轮次，允许自动继续。修改型或未声明的调用会让记录停在 `awaiting-confirmation`：Session 收到通知，`continueConfirmed` 是唯一由人触发的继续路径。`requireConfirmationForWriteTools: false` 为接受该风险的部署移除这道门。

自动继续还需要同意。Session 通过自己的策略记录选择加入；没有调用工具的轮次是例外，除非设置 `continueWithoutTools: false`，否则自动继续。无法读取工具调用的中断仍然需要按 Session 选择加入。

<a id="status-machine"></a>
## 状态机

每条记录从 `resuming` 开始，可转为 `resumed`、`failed`、`awaiting-confirmation` 或 `skipped`。`failed` 回到 `resuming`（计一次尝试）或以 `skipped` 结束。`awaiting-confirmation` 只能由人的操作回到 `resuming`。`resumed` 与 `skipped` 是终态。

<a id="dev-note"></a>
## 开发备注

账本是 `ledgerPath` 下的单个 JSON 文档；单元信封携带版本，读取方遇到未知名称或版本会拒绝，而不是重新解释。一个宿主只挂载一个恢复所有者。除固定消息文本与单元名称这两个协议常量外，所有设置都是经过校验的 `Config`。

<a id="model-experience"></a>
## 模型体验

### 恢复后的会话历史

#### 模型看到的内容

该包不向模型贡献恢复之前可见的任何内容。当一轮流程注入续跑时，模型只会读到一条来源为 `recovery` 的用户消息，其文本固定为 `RECOVERY_MESSAGE_TEXT`；被中断轮次自身的事件在其后保持不变。

#### Token 影响

一次续跑向会话增加一条用户消息，因此其 token 按每次恢复的中断计费一次，受每轮配置上限约束。

#### KV 缓存影响

消息位于被中断轮次之后，所以上一轮已缓存的前缀保持不变。

<a id="known-limitations-and-deferred-work"></a>
## 已知限制与后续工作

- 读取设置并提供端口（日志扫描、恢复、注入、提供方就绪）的 Cordis 插件随桌面组合发布；基础 bundle 行保持关闭，直到部署显式启用。
- `FileRecoveryStore` 由调用方串行写入：账本读、改、写回，因此同一文件上的两个并发写入可能丢更新。宿主只挂载一个恢复所有者，这是当前约定；共享存储必须自行串行化。
- `mutating` 声明本身位于各工具包；本版本提供注册端口与失败即保守的默认值（未声明工具视为修改型）。
- 目前还没有任何一轮流程会从真实工具日志产生 `awaiting-confirmation`：组合提供 `classify` 与 `notifyAwaiting`，UI 动作调用 `continueConfirmed`。

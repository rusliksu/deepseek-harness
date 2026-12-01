# Agent Note: 只有在编辑器消费输入后才发布 shell 会话

Status: implemented

[English](2026-11-30-terminal-startup-input-readiness.md) | 中文

## Problem

2026-11-30，web 与 coverage 两条流水线在同一组 shell 用例上失败：headless UTF-8 快照捕获到的是 bootstrap 回显和 `dsh> `，而不是 `console=utf-8 out=utf-8`；persistent pwsh 组合用例报告前缀丢失，本应是命令输出的位置只留下 `dsh> `。两者都在 `spawn` 返回后立即向 shell 输入命令。

竞态出在启动就绪，而不是命令本身。shell 在提示符函数中先打印提示符，行编辑器随后才开始读取输入；写入这个窗口的文本会被 pty 行规程回显，却不会被执行，于是发送随后以早于写入的 `stdin_read` 或 `inferred_idle` 证据收敛。`acceptsStdinWait` 已经忽略它观察到的写入前等待，但正在渲染启动回显的 shell 在采样时并不处于 `inputWaiting`，而提示符渲染也可能在新发送开始后才到达。

Linux 复现（node 24.22.3、pwsh 7.4.6）重复“spawn 后立即发送”十二次；在四个并行 vitest 进程和三十个忙循环下，每个进程丢失四到七次发送，viewport 形如 `\ndsh> `，修复前每个周期四个进程全部失败。

## Decision

`LocalPtySession.initialize` 提交可选的启动 setup 文本，并等待受控提示符标记，而不是在任意启动帧上收敛。发布前还会运行 `confirmInputConsumed`：按下回车并要求连续两次对话框新渲染的提示符，从而证明行编辑器确实读取了输入。`startupSession` 让该握手与调用方的中止信号竞争。

发布后的第一次交互发送同时受回显门控与执行门控。在输出中观察到自身文本之前，提示符、静默和精确 stdin 等待证据都不能使其收敛；在出现子进程接管前台、连续四次采样显示 shell 不再等待输入、或发送开始后渲染出提示符之前，仍处于等待输入的 shell 被视为丢失了换行，此时只额外写入一次回车以执行已缓冲的行，而不重复命令；并且只在完整回显可见之后才写入，以免截断仍在传输的输入。退出与超时仍然可以收敛。门控在 `confirmInputConsumed` 之后启用，并随第一次收敛解除，后续发送保持原有行为。启动重试在 preamble 之后只按回车，因为再写入一个换行不会破坏已缓冲的 setup 行。

## Alternatives considered

**提高 `timeoutMs` 或加固定延迟。** 否决：这是顺序问题而不是预算问题；延迟只会移动窗口而不会关闭它，还会拖慢每次 spawn。

**只等待提示符标记。** 否决：标记在编辑器读取之前打印，而这正是失败用例进入的窗口。

**对第一次发送要求提示符渲染。** 否决：迟到的启动渲染会满足条件，而命令并未输入，丢失仍然存在。

**只以回显文本作为门控。** 否决：已回显的行仍可能在编辑器读取之前被丢弃，压力脚本持续出现只有回显的 viewport。回显只解除输入门控；执行证据才解除收敛门控。

**写入后依赖 `stdin_read`。** 否决：采样可能早于写入，且正在渲染启动回显的 shell 不会被报告为等待输入。

**重发 preamble 而不是按回车。** 否决：部分缓冲的命令会与副本拼接并以错误源码执行；裸换行不会破坏它。

## Consequences

spawn 延迟增加两次提示符往返（数十毫秒，仍受启动预算约束）。若第一条命令对应的提示符不回显输入，该发送会一直等待到发送截止时间而不是在没有输出的情况下收敛；该取舍是有意的，且只影响第一次发送。MOTD 保留结束启动那次提示符的 viewport，不包含握手的空行。启动失败仍以 `STARTUP_TIMEOUT` 与 `STARTUP_EXITED` 命名。

## Testing

`packages/terminal/terminal-bash/tests/local.spec.ts` 固定了复现、UTF-8 探针和两个方言对真实 shell 的行为。`packages/terminal/terminal-bash/tests/index.spec.ts` 覆盖发布握手、preamble 与信号转发、退出与超时失败、提示符标记等待以及 MOTD；`session.spec.ts` 固定了 preamble/回车启动重试、两次握手往返、握手截止时间、回显门控及其截止收敛。上面的压力脚本在修复后以四个并行进程连续五个周期全部通过，而修复前每个周期都失败。

## Related

- [Persistent PTY readiness design](../feature/2026-07-16-persistent-pty-sessions.zh.md) owns the readiness tiers this handshake extends.
- [A seen prompt marker keeps its own tail grace](2026-09-27-pwsh-prompt-tail-grace.zh.md) covers the tail tolerance that follows the same marker.

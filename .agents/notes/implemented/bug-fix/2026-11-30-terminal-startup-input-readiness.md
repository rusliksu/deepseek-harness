# Agent Note: Publish a shell session only after its editor consumes input

Status: implemented

English | [中文](2026-11-30-terminal-startup-input-readiness.zh.md)

## Problem

On 2026-11-30 the web and coverage lanes failed the same two shell cases: the headless UTF-8 snapshot captured the bootstrap echo and `dsh> ` instead of `console=utf-8 out=utf-8`, and the persistent pwsh composition reported a lost prefix with `dsh> ` where the command output belonged. Both start a shell and type a command immediately after `spawn` resolves.

The race is in startup readiness, not in the command. A shell prints its prompt from the prompt function before its line editor starts reading; input written into that window is echoed by the pty line discipline but never executed, so the send later settles on `stdin_read` or `inferred_idle` evidence that predates the write. `acceptsStdinWait` already ignores the pre-write wait it observed, but a shell that was busy rendering its startup echo is not `inputWaiting` at that sample, and a prompt render can arrive after a new send begins.

A reproducer on Linux (node 24.22.3, pwsh 7.4.6) repeats spawn-then-immediately-send twelve times; under four concurrent vitest processes and thirty-two busy loops it lost four to seven sends per process with viewports such as `\ndsh> `, and all four processes failed in every cycle before the fix.

## Decision

`LocalPtySession.initialize` submits an optional setup preamble and waits for the controlled prompt marker instead of settling on any startup frame. Publishing additionally runs `confirmInputConsumed`: it presses Enter and requires a newly rendered prompt for two consecutive round trips, so the line editor has demonstrably read input. `startupSession` races that handshake with the caller's abort signal.

The first interactive send after publication is echo-gated and execution-gated. Until its own text is observed in the output, prompt, silence, and exact stdin-wait evidence cannot settle it. Until a child owns the foreground, four consecutive samples show the shell no longer waiting for input, or a prompt renders after the send started, a still-waiting shell is treated as having lost the newline, and one extra Enter is written to execute the buffered line without duplicating the command, and only after the complete echoed line is visible so that a still-arriving write is never cut by that Enter. Exit and timeout still settle. The gate arms after `confirmInputConsumed` and clears with its first settlement, so later sends keep the previous behavior. Startup retries press only Enter after the preamble, because a buffered setup line cannot be corrupted by another newline.

## Alternatives considered

**Raise `timeoutMs` or add a fixed delay.** Rejected: the race is an ordering problem, not a budget problem; a delay moves the window instead of closing it and slows every spawn.

**Wait for the prompt marker only.** Rejected: the marker is printed before the editor reads, which is exactly the window the failing cases enter.

**Require a prompt render for the first send.** Rejected: a late startup render satisfies the condition without the command having been typed, so losses remained.

**Gate on the echoed text alone.** Rejected: an echoed line can still be discarded before the editor reads it, and the stress harness kept showing echo-only viewports. The echo lifts the input gate; execution evidence lifts the settle gate.

**Rely on `stdin_read` after the write.** Rejected: the sample can predate the write, and a shell rendering its startup echo is not reported as input-waiting.

**Resend the preamble instead of pressing Enter.** Rejected: a partially buffered command would be concatenated with its copy and executed as malformed source; a bare newline cannot corrupt it.

## Consequences

Spawn latency gains two prompt round trips (tens of milliseconds, bounded by the startup budget that already owned readiness). A first command whose prompt does not echo input stalls until the send deadline rather than settling without its output; that trade is deliberate and limited to the first send. MOTD keeps the viewport of the prompt that ended startup, so it does not include the handshake's blank lines. Startup failures stay named as `STARTUP_TIMEOUT` and `STARTUP_EXITED`.

## Testing

`packages/terminal/terminal-bash/tests/local.spec.ts` pins the reproducer, the UTF-8 probe, and both dialects against real shells. `packages/terminal/terminal-bash/tests/index.spec.ts` covers the published handshake, preamble forwarding, signal forwarding, exit and timeout failures, the prompt-marker wait, and MOTD; `session.spec.ts` pins the preamble/Enter startup retries, both handshake round trips, the handshake deadline, the echo gate, and its deadline settlement. The stress harness described above reports five clean cycles with four parallel processes after the fix, where every cycle failed before it.

## Related

- [Persistent PTY readiness design](../feature/2026-07-16-persistent-pty-sessions.md) owns the readiness tiers this handshake extends.
- [A seen prompt marker keeps its own tail grace](2026-09-27-pwsh-prompt-tail-grace.md) covers the tail tolerance that follows the same marker.

<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Swift input-waiter cancellation: try? Task.sleep timeouts and already-cancelled tasks [medium]

In DaemonTCPClient, `try? await Task.sleep` ends early on cancel. Guard on Task.isCancelled after it, and check cancellation before registering a pending-input continuation.

## What went wrong
DaemonTCPClient.sendInputAndAwait stores a checked continuation in pendingInputWaiters[id] and starts a timeout Task that does `try? await Task.sleep(...)` and then calls failPendingInput(id:, error: .inputTimeout). Because `try?` swallows the CancellationError, cancelling the timeout task did not stop it: the sleep returned at once and the code went on to fail the input with an inputTimeout. Before the fix there was also no `Task.checkCancellation()` at entry and no `Task.isCancelled` check inside the continuation closure. A caller that was already cancelled still registered a waiter and sent the command. The fix adds all three checks. In the same commit the Kotlin InputInjector now restores the thread's interrupt flag when it catches InterruptedException. It also times its cancel/up events from the last event sent (prevEventTime) instead of from downTime.

## Why it matters
MCP tool calls drive device input through this path. When a call is cancelled it should end with a CancellationError. Instead it could report a spurious input timeout, or a command could be sent to the device after the caller had given up. That makes the errors agents and users see misleading, and input injection harder to reason about.

## Evidence
- Commit message: "fix Swift cancellation & keycode parity".
- Diff adds `try Task.checkCancellation()` at the top of sendInputAndAwait, before the isStopped guard.
- Diff adds `if Task.isCancelled { continuation.resume(throwing: CancellationError()); return }` inside withCheckedThrowingContinuation, before storing pendingInputWaiters[id].
- Diff adds `guard !Task.isCancelled else { return }` after `try? await Task.sleep(for: .milliseconds(timeoutMs))` in the timeout task, before failPendingInput(... inputTimeout).
- Kotlin InputInjector: catch blocks now call Thread.currentThread().interrupt() for InterruptedException, and cancelTime changes from max(downTime, now) to max(prevEventTime, now).

## Applies when
- Adding or editing request/response waiters in DaemonTCPClient that use continuations plus a separate timeout Task
- Writing timeout tasks that use `try? await Task.sleep` and then take some action
- Wrapping continuations in withTaskCancellationHandler where the task may already be cancelled
- Editing InputInjector catch/finally paths that may catch InterruptedException or send cancel events

## Does not apply when
- Code that uses `try await Task.sleep` without `try?`, so cancellation already propagates
- Fire-and-forget sends with no pending waiter or timeout
- Waiters that resolve only through a single path with no separate timeout task

## Ways to fix
- After any `try?`-swallowed sleep in a timeout task, check Task.isCancelled before doing the timeout action, or let the cancellation error propagate.
- Check for cancellation before registering a continuation or sending a command, and resume the continuation with CancellationError straight away if the task is already cancelled.
- In the Kotlin daemon, restore the interrupt flag when catching InterruptedException. Keep event times monotonic by timing them from the last event sent, not from downTime.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does my diff check Task.isCancelled after any try? await Task.sleep before the timeout action, and check cancellation before registering a continuation or sending a command? (already-cancelled task → no waiter registered)

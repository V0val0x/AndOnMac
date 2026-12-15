<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Wait for tracked pkill to exit before unregistering from ProcessLifecycleManager [medium]

MirrorService's pkill cleanup is registered with ProcessLifecycleManager; always wait for it to exit inside the background work, or tracking ends early.

## What went wrong
In MirrorService, the pkill cleanup process is tracked through ProcessLifecycleManager and unregistered when the `work` closure finishes. Before the fix, `pkill.waitUntilExit()` was only called when the caller's `waitUntilExit` flag was true. When it was false, `work` returned right after `pkill.run()`, so the process was unregistered while pkill was still running. The watchdog and ProcessLifecycleManager therefore stopped tracking a live child process. The fix waits whenever `pkill.isRunning`. As the added comment notes, this is safe because `work` already runs on a background utility queue when `waitUntilExit == false`.

## Why it matters
A child process that is still alive but no longer registered is invisible to the watchdog and lifecycle cleanup. It can linger or race with later mirror sessions without the app knowing about it.

## Evidence
- Commit 5bed6da: "fix(lifecycle): keep pkill cleanup tracked until exit"
- Diff in MirrorService.swift: `ProcessLifecycleManager.shared.unregister(trackedId)` sits in the cleanup block, and `try? pkill.run()` is followed by a wait that was conditional on `waitUntilExit`.
- Fix replaces `if waitUntilExit {` with `if pkill.isRunning {` before `pkill.waitUntilExit()`.
- Added comment: "`work` already runs on a background utility queue when `waitUntilExit == false`, so waiting here keeps the watchdog & ProcessLifecycleManager tracking valid until pkill exits."

## Applies when
- Launching a helper Process (pkill, adb, etc.) that is registered with ProcessLifecycleManager and unregistered when the enclosing work block ends
- Adding a 'fire-and-forget' / non-blocking option to a process-launching code path in MirrorService or similar services

## Does not apply when
- The process is not registered with ProcessLifecycleManager or the watchdog
- The waiting would happen on the main thread or another latency-sensitive context; move the work to a background queue instead of skipping the wait

## Ways to fix
- Make 'don't block the caller' mean dispatching the whole work block to a background queue, not skipping waitUntilExit inside it.
- Keep unregistering from ProcessLifecycleManager tied to actual process exit, for example by waiting while the process is running before the unregister runs.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does every helper Process launched in the changed code get waited on (waitUntilExit or isRunning) before its ProcessLifecycleManager unregister runs, regardless of any fire-and-forget flag?

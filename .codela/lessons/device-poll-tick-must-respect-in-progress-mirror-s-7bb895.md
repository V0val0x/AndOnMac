<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Device poll tick must respect in-progress mirror startup and not repeat disruptive adb commands [high]

Mirror startup takes several seconds before isMirroring is true; poll-driven UI sync must honor isStarting, and `adb tcpip` (restarts adbd) runs once per device.

## What went wrong
AppState's device-poll handler set `isMirroring` from `MirrorService.shared.isMirroring` on every tick. Between `startMirroring` and the first ScrcpyClient session callback (server push plus socket handshake, 1-3s per the fix's comment), that value is still false. So the poll flipped the UI back to standby, and a second click on toggle spawned a duplicate session. The same poll path also ran `adb tcpip 5555` for USB devices on every tick, with no guard. Per the fix's comment, that restarts adbd on the phone and drops Wireless Debugging and any live session. Startup had more gaps: the previous session's `onSessionStateChanged` callback stayed attached during teardown, so it could fire a stale 'session ended' into the new session. A failed start also left a half-started server/forward behind. The fix adds a lock-protected `isStarting` flag, set at start and cleared on the first state callback, on errors and on stop. The poll sync and `toggleMirroring` both treat `isStarting` like mirroring. The old callback is detached before `stopMirroring()`, and a failed start is torn down. `enableTcpIp` is gated to once per device serial per app session and skipped while mirroring.

## Why it matters
Users saw the mirror screen jump back to standby while it was still connecting. Clicking again started a duplicate scrcpy session. The repeated `adb tcpip` call could kill a live wireless session.

## Evidence
- Commit message: 'fix(mirror): prevent startup race condition'
- Diff comment in AppState: 'Do not override the UI state while a session is still starting up (server push + socket handshake takes several seconds); otherwise the screen flips back to standby and a second click spawns a duplicate session.'
- `let mirrorActive = MirrorService.shared.isMirroring` changed to `isMirroring || MirrorService.shared.isStarting`
- Diff comment: '`adb tcpip` restarts adbd on the phone (drops Wireless Debugging and any live session), so it must run at most once per device per app session — never on every poll tick.' The fix adds the `tcpipPromotedSerials` guard and `!isMirroring`.
- MirrorService now sets `onSessionStateChanged = nil` before `stopMirroring()`, with the comment 'cannot fire a stale "session ended" into the new session'
- The catch block now calls `ScrcpyClient.shared.stop()` and `stopBackgroundAudio()` 'so the next attempt starts clean'

## Applies when
- Editing the periodic device-poll handler in AppState that syncs UI state or triggers ADB actions
- Changing MirrorService.startMirroring/stopMirroring or toggleMirroring
- Adding state derived from ScrcpyClient session callbacks
- Adding ADB commands that restart adbd or disrupt the transport (e.g. tcpip) to any repeated code path

## Does not apply when
- One-shot user-initiated actions not run from the poll loop
- State that does not depend on the async scrcpy handshake completing

## Ways to fix
- Model the startup phase explicitly: set a thread-safe 'starting' flag when the session starts. Clear it on the first session-state callback, on start failure and on stop.
- When polling reconciles UI state, treat 'starting' as active so it never overrides an in-flight connection. Have toggle logic treat 'starting' as active, so a second click stops the session instead of starting a duplicate.
- Detach the previous session's state callback before tearing that session down, so teardown events cannot reach the new session.
- On start failure, fully tear down any half-started server, forward or audio helper before reporting termination.
- Guard disruptive ADB commands like `adb tcpip` so they run at most once per device per app session, and never while mirroring is active.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does my diff keep the device-poll sync from overriding UI state while startup is in progress, and gate any repeated adb tcpip call to once per device? (poll during starting → still active)

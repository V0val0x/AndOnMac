<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Stop the existing scrcpy audio forwarder before spawning a new one [medium]

MirrorService.startBackgroundAudio must call stopBackgroundAudio() first; otherwise a repeated start leaves the previous scrcpy audio forwarder process running beside the new one.

## What went wrong
startBackgroundAudio(serial:) in MirrorService launched a new scrcpy audio forwarder process without first stopping any forwarder that was already running. Whenever the start path ran again, the earlier process was never stopped. The fix adds a stopBackgroundAudio() call as the first line of startBackgroundAudio, so a start always replaces the previous instance.

## Why it matters
A forwarder left running is a stray background process tied to the device. Users can end up with leftover audio forwarders that nothing in the app tracks any longer.

## Evidence
- Commit 66e2f3f: "fix(audio): ensure previous audio forwarder process is stopped before spawning a new instance"
- Diff in Sources/AndOnMac/Services/MirrorService.swift adds `stopBackgroundAudio()` as the first statement of `private func startBackgroundAudio(serial: String)`, before the scrcpyPath executable check and the spawn

## Applies when
- Editing or adding a start/spawn function in MirrorService that launches a long-running child process (scrcpy audio forwarder or similar)
- Adding new call sites or reconnect paths that may invoke startBackgroundAudio while a forwarder could already be running

## Does not apply when
- One-shot processes that run to completion and exit (e.g. short adb commands)
- Code paths that intentionally run multiple independent processes, such as one per distinct device

## Ways to fix
- Make start functions for background processes idempotent: stop and clear any existing instance at the very top, before any early returns or the new spawn.
- Keep one owned reference to the running forwarder so the stop routine can always find and terminate the previous instance.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does startBackgroundAudio call stopBackgroundAudio() as its first statement, before any early return or new process spawn? (a start called twice leaves one forwarder running)

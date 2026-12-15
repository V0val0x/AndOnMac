<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# scrcpy-audio-forwarder-start-after-video-connect [medium]

Start the scrcpy audio forwarder only after the video/control session connects, so two scrcpy-server pushes don't contend on one ADB transport.

## What went wrong
MirrorService.start launched the headless scrcpy audio forwarder (startBackgroundAudio) immediately, outside the async block that starts the ScrcpyClient video/control session. Both sessions then pushed and started scrcpy-server on the same device at the same time. The fix moves the audio start inside the success path, after ScrcpyClient.shared.start returns and only if ScrcpyClient.shared.isConnected. Its comment says this is 'so two concurrent scrcpy-server pushes/starts do not contend on the ADB transport.' The same fix stops blocking the main actor on helper processes. killOrphanAudioProcesses now runs pkill on a background queue unless the caller explicitly needs to wait. Helper processes also send stdout/stderr to FileHandle.nullDevice instead of an unread Pipe(); the new comment calls that 'leaking unread Pipe file descriptors'.

## Why it matters
Starting two scrcpy-server sessions on one device at once makes them fight over the ADB connection, which can break mirroring or audio at startup. Waiting synchronously on pkill from `@MainActor` code can freeze the UI. Unread pipes on long-lived helper processes leak file descriptors.

## Evidence
- Diff removes `if forwardAudio { startBackgroundAudio(serial: device.id) }` from after the async start block and adds it inside the block, guarded by `forwardAudio && ScrcpyClient.shared.isConnected`.
- Added comment: 'Launch background headless audio forwarder AFTER video/control session has connected so two concurrent scrcpy-server pushes/starts do not contend on the ADB transport.'
- killOrphanAudioProcesses gains `waitUntilExit: Bool = false` and dispatches to DispatchQueue.global(qos: .utility) by default. Its doc comment says 'without blocking `@MainActor`'.
- proc.standardOutput/standardError changed from Pipe() to FileHandle.nullDevice with comment 'without leaking unread Pipe file descriptors'.
- Commit message: 'fix(mirror): resolve serial queue deadlock, VideoToolbox lifecycle crash, window dragging, and wireless tls_port detection'.

## Applies when
- Adding or reordering any second scrcpy/scrcpy-server session (audio, control, file transfer) for a device that already has a mirroring session starting.
- Launching helper Processes (pkill, scrcpy, adb) from MirrorService or other `@MainActor-reachable` code.
- Redirecting output of helper processes whose output is never read.

## Does not apply when
- Only one scrcpy session runs per device, e.g. audio forwarding is disabled.
- The process output is actually consumed, in which case a Pipe read on a background handler is appropriate.
- The code already runs off the main thread and must wait for completion before proceeding, like startBackgroundAudio's pre-kill.

## Ways to fix
- Sequence dependent scrcpy sessions: start the secondary session (e.g. audio) only after the primary video/control session reports connected, and skip it if that connection failed.
- Run Process.waitUntilExit-style work on a background queue. Only wait synchronously when already off the main actor and the next step depends on it.
- Send unneeded stdout/stderr to FileHandle.nullDevice rather than creating Pipes that are never read.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does this change start any second scrcpy or scrcpy-server session only after the primary session reports connected, and avoid Pipes that are never read? (session connected → start audio)

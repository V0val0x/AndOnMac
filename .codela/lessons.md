<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Production lessons for this repo (from Codela)

Each line is a rule learned from a real production incident in this repo. Follow it whenever your change touches what it describes, and open the lesson's file for the evidence and ways to fix it before changing that code.

If a lesson changed what you wrote, add a line to the pull request description naming its file, e.g. `Codela: drain-process-pipes-concurrently-before-waituntile-858c7e`, so the team can see which lessons are working. Only for lessons that changed your code.

If Codela's `production_facts` tool is available to you, call it with the files you're about to change before you change a request handler, a database query or calls to another service, and keep busy, slow paths fast.

Before you change a file, run `python3 .codela/lessons_for.py <the files>`: it shows the lessons about those files and, where Codela has access, how that code behaves in production.

1. [high] When running adb via Process, read stdout/stderr pipes concurrently before waitUntilExit; reading only after exit can deadlock when the pipe buffer fills. → `.codela/lessons/drain-process-pipes-concurrently-before-waituntile-858c7e.md`
2. [high] Mirror startup takes 1-3s before isMirroring is true; poll-driven UI sync must honor isStarting, and `adb tcpip` (restarts adbd) runs once per device. → `.codela/lessons/device-poll-tick-must-respect-in-progress-mirror-s-7bb895.md`
3. [high] Decoded scrcpy frames arrive continuously: coalesce them to the latest image, observe frame-derived state only in leaf views, and never re-bind callbacks in updateNSView. → `.codela/lessons/keep-per-frame-video-work-out-of-swiftui-parents-a-7821b1.md`
4. [medium] Wireless ADB pairing (pairDevice with host, port and 6-digit code) can hang indefinitely; always bound it with a short timeout (the fix uses 6s). → `.codela/lessons/wireless-adb-pairing-needs-a-hard-timeout-fdd4d3.md`
5. [medium] Start the scrcpy audio forwarder only after the video/control session connects, so two scrcpy-server pushes don't contend on one ADB transport. → `.codela/lessons/scrcpy-audio-forwarder-start-after-video-connect-36cb35.md`

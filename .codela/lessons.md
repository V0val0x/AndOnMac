<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Production lessons for this repo (from Codela)

Each line is a rule learned from a real production incident in this repo. Follow it whenever your change touches what it describes, and open the lesson's file for the evidence and ways to fix it before changing that code.

If a lesson changed what you wrote, add a line to the pull request description naming its file, e.g. `Codela: drain-process-pipes-concurrently-before-waituntile-858c7e`, so the team can see which lessons are working. Only for lessons that changed your code.

Before you change a file, run `python3 .codela/lessons_for.py <the files>`: it shows the lessons about those files and, when Codela has measured it, how that code behaves in production (no key needed). Before you finish, `python3 .codela/lessons_for.py --diff` checks your change against them.

1. [high] When running adb via Process, read stdout/stderr pipes concurrently before waitUntilExit; reading only after exit can deadlock when the pipe buffer fills. → `.codela/lessons/drain-process-pipes-concurrently-before-waituntile-858c7e.md`
2. [high] Mirror startup takes several seconds before isMirroring is true; poll-driven UI sync must honor isStarting, and `adb tcpip` (restarts adbd) runs once per device. → `.codela/lessons/device-poll-tick-must-respect-in-progress-mirror-s-7bb895.md`
3. [high] Decoded scrcpy frames arrive continuously: coalesce them to the latest image, observe frame-derived state only in leaf views, and never re-bind callbacks in updateNSView. → `.codela/lessons/keep-per-frame-video-work-out-of-swiftui-parents-a-7821b1.md`
4. [medium] Don't auto-connect from mDNS discovery callbacks or promote USB devices to wireless by default; reconnect only opted-in known devices, throttled, preferring the mDNS port. → `.codela/lessons/unsolicited-wireless-adb-auto-connects-from-discov-8e5a4f.md`
5. [medium] turn_screen_off=true is not a valid scrcpy-server 5.0.1 option; turn the screen off with control message type 10 (mode 0) after connect. → `.codela/lessons/scrcpy-screen-off-must-use-the-type-set-screen-pow-da2912.md`
6. [medium] MirrorService.startBackgroundAudio must call stopBackgroundAudio() first; otherwise a repeated start leaves the previous scrcpy audio forwarder process running beside the new one. → `.codela/lessons/stop-the-existing-scrcpy-audio-forwarder-before-sp-62fdd0.md`
7. [medium] scrcpy TYPE_INJECT_TEXT drops non-ASCII (e.g. Cyrillic) text, so paste it via TYPE_SET_CLIPBOARD; match Cmd shortcuts by hardware keyCode, not characters. → `.codela/lessons/non-ascii-text-and-cmd-shortcuts-on-non-latin-layo-1fd874.md`
8. [medium] `cmd package list packages -3` omits pre-installed apps like YouTube; list launchable apps via `query-activities` MAIN/LAUNCHER, and give the menu bar ScrollView explicit height. → `.codela/lessons/app-launcher-list-packages-3-hides-system-apps-men-ae79ba.md`
9. [medium] MirrorService's pkill cleanup is registered with ProcessLifecycleManager; always wait for it to exit inside the background work, or tracking ends early. → `.codela/lessons/wait-for-tracked-pkill-to-exit-before-unregisterin-2478c5.md`
10. [medium] In PhoneMirrorFrameView, SwiftUI tap/drag gestures on the Home bar missed clicks and upward drags; an AppKit NSView fixed it (mouseDownCanMoveWindow false, acceptsFirstMouse true). → `.codela/lessons/home-bar-interaction-in-the-phone-mirror-frame-nee-263b39.md`
11. [medium] On gestural-nav Android, KEYCODE_APP_SWITCH (187) is ignored; check `settings get secure navigation_mode` and inject a bottom swipe-up-and-hold instead. → `.codela/lessons/injected-keycode-app-switch-is-ignored-on-gestural-d02ff6.md`
12. [medium] In DaemonTCPClient, `try? await Task.sleep` ends early on cancel. Guard on Task.isCancelled after it, and check cancellation before registering a pending-input continuation. → `.codela/lessons/swift-input-waiter-cancellation-try-task-sleep-tim-38465a.md`
13. [medium] ClientSession's outbound queue also holds control frames (hello/pong); when a snapshot supersedes stale data, remove only diffs/snapshots, never queue.clear(). → `.codela/lessons/snapshot-enqueue-in-clientsession-must-not-clear-q-7147c6.md`
14. [medium] In ClientSession, queue.offer(snapshot) can return false; clear needsResync/set broadcastReady only on success, else keep needsResync true so diffs stay blocked. → `.codela/lessons/only-clear-the-resync-flag-after-the-snapshot-fram-5cf1a5.md`
15. [medium] Wireless ADB pairing (pairDevice with host, port and 6-digit code) can hang indefinitely; always bound it with a short timeout (the fix uses 6s). → `.codela/lessons/wireless-adb-pairing-needs-a-hard-timeout-fdd4d3.md`
16. [medium] Start the scrcpy audio forwarder only after the video/control session connects, so two scrcpy-server pushes don't contend on one ADB transport. → `.codela/lessons/scrcpy-audio-forwarder-start-after-video-connect-36cb35.md`
17. [low] Two-finger trackpad gestures must be finalized, not discarded, when momentumPhase becomes non-empty (fingers lifted) or phase-less scroll events stop. → `.codela/lessons/trackpad-swipe-gestures-must-finalize-when-macos-m-1f40ab.md`

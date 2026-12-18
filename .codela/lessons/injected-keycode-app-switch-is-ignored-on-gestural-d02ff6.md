<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Injected KEYCODE_APP_SWITCH is ignored on gestural-navigation Android; use a swipe-up-and-hold touch gesture [medium]

On gestural-nav Android, KEYCODE_APP_SWITCH (187) is ignored; check `settings get secure navigation_mode` and inject a bottom swipe-up-and-hold instead.

## What went wrong
Every App Switcher path (Cmd shortcut via AppState, the edge-swipe gesture in ScrcpyVideoView, and the ADB fallback in ADBService) sent KEYCODE_APP_SWITCH / keycode 187. According to the fix's own comment, Android 14–17 Pixel devices in gestural navigation mode ignore an injected KEYCODE_APP_SWITCH, so Recents never opened. The fix reads `settings get secure navigation_mode` once at scrcpy session start (and per call on the ADB path, with a 1.5s timeout). Values "0" or "1" keep the keycode. Anything else, including a failed query, is treated as gestural and gets a synthesized touch gesture instead: pointer down at the bottom edge, a few move steps up to about 74% of screen height, a pause of hundreds of milliseconds so the launcher locks into Overview, then pointer up. On the scrcpy path this runs on a dedicated gesture queue, guarded by an in-flight flag and a session-generation check. The same fix also clamps injected touch and scroll coordinates to width-1/height-1, because normalized 1.0 multiplied by the device size produced an out-of-range pixel.

## Why it matters
Users on modern gestural-navigation phones pressed the App Switcher shortcut or swiped up from the home bar and nothing happened. Recents is a core navigation action, and the failure is silent because the keyevent is accepted and simply ignored.

## Evidence
- Commit message: "Fix gestural App Switcher via real touch swipe-and-hold".
- Code comment added in the fix: "Android 14–17 Pixel devices ignore injected KEYCODE_APP_SWITCH in gestural mode", falling back to keycode 187 only for 3-button nav.
- Before: `ScrcpyClient.shared.sendKeycode(187)` in AppState.triggerAppSwitch and performEdgeGesture; `input keyevent KEYCODE_APP_SWITCH` in ADBService.sendAppSwitch.
- After: navigation_mode is queried via adb with timeoutSeconds 1.5. `trimmed != "0" && trimmed != "1"` means gestural, and the default when the query fails is gestural.
- Scrcpy gesture: down at y=0.998, 8 move steps (tens of milliseconds apart) to y=0.74, usleep(340_000) hold, then up, using pointerId 99.
- ADB gesture: `input motionevent DOWN/MOVE/MOVE`, `sleep 0.34`, `UP`, using the size from `wm size`.
- Touch and scroll coordinates changed from `min(1.0, normalized) * deviceWidth` to clamping at `deviceWidth - 1` / `deviceHeight - 1`.

## Applies when
- Triggering Recents/App Switcher (or another system navigation action) on the Android device through scrcpy control messages or `adb shell input`.
- Adding new shortcuts or gestures that would rely on injected Android keyevents for system UI navigation.
- Converting normalized coordinates to device pixels for scrcpy touch or scroll injection.

## Does not apply when
- The device reports navigation_mode 0 or 1; the keycode path is kept there.
- Actions the evidence doesn't cover: Home and notifications still use keycode 3 and the expand-notification-panel control message in this fix.

## Ways to fix
- Detect navigation mode via `settings get secure navigation_mode` (bounded by a short timeout) and branch: keycode for 0/1, a synthesized touch gesture otherwise, defaulting to gestural when unknown.
- Synthesize Recents as a real bottom-edge swipe-up-and-hold: start at the very bottom, move up in several steps, pause at the hold point before lifting so the launcher commits to Overview.
- Serialize the injected gesture on its own queue with an in-flight guard, and abort if the scrcpy session generation changes or the client disconnects mid-gesture.
- Clamp injected pixel coordinates to width-1/height-1 rather than multiplying a normalized 1.0 by the full size.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does this change send Recents through a synthesized bottom-edge swipe-up-and-hold touch gesture, or keep KEYCODE_APP_SWITCH without checking navigation_mode, which gestural Pixels ignore?

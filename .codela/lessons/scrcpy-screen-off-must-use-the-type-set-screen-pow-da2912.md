<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# scrcpy screen-off must use the TYPE_SET_SCREEN_POWER_MODE control message, not a server launch option [medium]

turn_screen_off=true is not a valid scrcpy-server 5.0.1 option; turn the screen off with control message type 10 (mode 0) after connect.

## What went wrong
ScrcpyClient launched scrcpy-server 5.0.1 via `adb shell app_process` and, when turnScreenOff was set, appended `turn_screen_off=true` to the server arguments. The fix's commit message calls this an invalid server option. The fix removes that argument and adds setScreenPowerMode(_:). It sends a 2-byte control message over the control socket: type byte 10 (TYPE_SET_SCREEN_POWER_MODE), then 0 for POWER_MODE_OFF or 2 for POWER_MODE_NORMAL. The fix sends it about 0.3s after session setup, once the control channel exists.

## Why it matters
The screen-off-while-mirroring feature depended on an option the server does not treat as valid, so users who enabled it did not get the behaviour the code was written for. Screen power has to go through the control protocol once the session is running.

## Evidence
- Commit 53b4520: "fix(scrcpy): use TYPE_SET_SCREEN_POWER_MODE control message instead of invalid server option"
- Removed: `if turnScreenOff { serverArgs.append("turn_screen_off=true") }` from the server args passed to `com.genymobile.scrcpy.Server 5.0.1`
- Added setScreenPowerMode: `msg.append(10) // TYPE_SET_SCREEN_POWER_MODE`, `msg.append(on ? 2 : 0) // 0 = POWER_MODE_OFF, 2 = POWER_MODE_NORMAL`, sent via sendControlMessage
- After startup the fix calls setScreenPowerMode(false) on DispatchQueue.global().asyncAfter(.now() + 0.3) when turnScreenOff is true

## Applies when
- Adding or changing scrcpy-server launch arguments in ScrcpyClient
- Implementing device screen on/off behaviour during mirroring
- Sending runtime device-state changes that scrcpy exposes as control messages

## Does not apply when
- Options the server is already launched with and that the fix leaves in place, such as stay_awake or send_frame_meta
- Code that does not go through the scrcpy server, such as plain adb shell commands

## Ways to fix
- Turn the device screen off or on with the TYPE_SET_SCREEN_POWER_MODE control message (type 10; 0 = off, 2 = normal), not a server argument
- Send it only after the control socket is connected, as the fix does with a short delay after session start
- Before adding a new server argument, confirm the pinned server version (5.0.1) accepts it; otherwise look for an equivalent control message

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does this change pass turn_screen_off or any other new option to the scrcpy-server launch arguments instead of sending a TYPE_SET_SCREEN_POWER_MODE (type 10) control message after connect?

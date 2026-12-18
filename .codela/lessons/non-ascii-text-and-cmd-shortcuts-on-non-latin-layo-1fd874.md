<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Non-ASCII text and Cmd shortcuts on non-Latin layouts in mirror input [medium]

scrcpy TYPE_INJECT_TEXT drops non-ASCII (e.g. Cyrillic) text, so paste it via TYPE_SET_CLIPBOARD; match Cmd shortcuts by hardware keyCode, not characters.

## What went wrong
ScrcpyClient.sendText sent all typed text as TYPE_INJECT_TEXT. The fix's code comment says scrcpy's KeyCharacterMap drops non-ASCII characters in that path, so Cyrillic typing did not work. The fix routes any text with non-ASCII characters through setClipboardText(text, paste: true), which sends TYPE_SET_CLIPBOARD. It also stops sending a constant 0 as the clipboard sequence number and uses an incrementing big-endian counter instead. Separately, ScrcpyDisplayNSView matched Cmd+V/C/X/A/Return using charactersIgnoringModifiers. The fix's comment says those shortcuts did not work on Russian and other non-Latin layouts, so it now matches the hardware ANSI keyCodes (9, 8, 7, 0, 36/76). Cmd+A also now sends KEYCODE_A with metaState 0x3000 (Ctrl) instead of a bare KEYCODE_A.

## Why it matters
Users on Cyrillic or other non-Latin keyboards could not type their language into the mirrored phone. Copy, paste, select-all and send shortcuts also broke for them.

## Evidence
- Commit message: "fix(v2.0.12): Cyrillic keyboard input, ..."
- ScrcpyClient.swift adds shouldUseClipboardPaste (true when text has non-ASCII chars), commented as: scrcpy's TYPE_INJECT_TEXT KeyCharacterMap drops these and they must be injected via clipboard paste.
- sendText now calls setClipboardText(text, paste: true) for non-ASCII text before falling back to TYPE_INJECT_TEXT (type 1).
- setClipboardText: `var seq: UInt64 = 0` replaced by an incrementing clipboardSequence written big-endian.
- ScrcpyVideoView.swift: `switch event.charactersIgnoringModifiers?.lowercased()` replaced by `switch event.keyCode` with cases 9/8/7/0/36,76, commented 'matched by hardware ANSI keyCode so they work on Russian/non-Latin layouts'.
- Cmd+A changed from sendKeycode(29) to sendKeycode(29, metaState: 0x3000).

## Applies when
- Changing how typed text is sent to the device in ScrcpyClient (TYPE_INJECT_TEXT vs TYPE_SET_CLIPBOARD)
- Adding or editing Cmd/modifier keyboard shortcuts in the mirror view's key handling
- Building scrcpy control messages that carry a sequence number

## Does not apply when
- Sending plain Android keycodes (sendKeycode) for non-text keys
- ASCII-only text where TYPE_INJECT_TEXT works
- Shortcuts in ordinary SwiftUI menus/buttons outside the mirror view's raw key event handling

## Ways to fix
- Before sending text, check for non-ASCII characters. Send such text as a clipboard set with paste enabled, not as inject-text.
- Identify modifier shortcuts by the hardware keyCode rather than by the characters the key produces, so they work whatever keyboard layout is active.
- Give each clipboard control message an increasing sequence number rather than a constant zero.
- Test input changes with a Russian (non-Latin) macOS layout active.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does sendText route any text containing non-ASCII characters to TYPE_SET_CLIPBOARD with paste enabled instead of TYPE_INJECT_TEXT? ("привет" → clipboard, "abc" → inject)

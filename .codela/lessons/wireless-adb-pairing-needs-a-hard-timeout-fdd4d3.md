<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Wireless ADB pairing needs a hard timeout [medium]

Wireless ADB pairing (pairDevice with host, port and 6-digit code) can hang indefinitely; always bound it with a short timeout (the fix uses 6s).

## What went wrong
Wireless pairing went through appState.pairDevice(host:port:code:), and the UI awaited it while showing a spinner with isProcessing set. The commit message says pairing could hang forever. The fix added a 6-second timeout to pairing, and the UI now tells the user 'таймаут 6 сек, без зависаний' (6s timeout, no hangs). The timeout itself lives in ADBService/AppState, which are not shown, so the exact mechanism is not visible. What is visible is that an un-timed pairing call could leave the dialog stuck.

## Why it matters
If the phone's wireless-debugging endpoint is unreachable, stale or never answers, the pairing dialog stays in its processing state forever. The user cannot tell whether to wait or retry.

## Evidence
- Commit message: 'fix: eliminate infinite pairing hangs with 6s timeout'
- WirelessPairingView awaits appState.pairDevice(host:port:code:) with isProcessing = true and a ProgressView until it returns
- New UI text: 'введите 6-значный код (таймаут 6 сек, без зависаний)'
- ADBService.swift and AppState.swift were changed but are not shown

## Applies when
- Adding or changing code that runs adb pair/connect against a phone over Wi-Fi
- Any UI flow that awaits a network ADB operation while showing a spinner or disabling controls

## Does not apply when
- Local, quick adb commands over USB that are already bounded
- Long-running streaming sessions (scrcpy mirroring) that are meant to stay open

## Ways to fix
- Wrap wireless pairing/connect calls in a short timeout and treat expiry as a failure with a clear status message
- Make sure the awaiting UI always leaves its processing state (reset isProcessing) on success, failure or timeout
- On timeout, terminate the underlying operation rather than leaving it running in the background

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does every wireless ADB pairing or connect call in my diff run under a short timeout that is treated as failure and always resets the processing state?

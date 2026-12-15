<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Trackpad swipe gestures must finalize when macOS momentum starts and when phase-less scroll events go idle [low]

Two-finger trackpad gestures must be finalized, not discarded, when momentumPhase becomes non-empty (fingers lifted) or phase-less scroll events stop.

## What went wrong
The old scrollWheel handler in ScrcpyDisplayNSView reset all bottom-edge Home tracking state (accumulated deltas, triggered flags) as soon as an event arrived with a non-empty momentumPhase, and never decided whether Home should fire. The fix adds BottomTrackpadSwipeTracker, whose comment states that the move into momentum means the fingers have lifted, so the gesture is finalized first (Home fires on lift if the threshold was met) and only then reset. The tracker also handles scroll events whose phase is empty: those never deliver .ended, so a short idle timer (0.14s) finalizes the gesture. A hold timer (0.21s) separates a quick flick (Home) from a pause or a tall swipe (App Switcher). Horizontal finger delta now also accounts for isDirectionInvertedFromDevice (Natural Scrolling), as the vertical delta already did. Edge intent (bottom Home/Switcher, side Back, top Notifications, or pan) is classified only after enough movement (hypot >= 5).

## Why it matters
If gesture state is thrown away when momentum begins, or when phase-less events simply stop, a swipe that should have triggered Home on lift does nothing, and the user gets unreliable navigation on the mirrored Android device.

## Evidence
- Old code: `guard event.momentumPhase == [] else { ... if isBottomScrollHomeTracking { isBottomScrollHomeTracking = false; bottomScrollAccumulatedUp = 0 ... } return }` reset state with no finalize.
- New tracker comment: "When macOS transitions into momentum, user fingers have lifted: finalize before discarding inertia", which calls finishIfNeeded() then reset().
- `if phase == [] { scheduleIdleFinalize() }` with a 0.14s DispatchWorkItem that calls finishIfNeeded().
- Hold timer of 0.21s fires App Switcher if the swipe is still past the Home threshold.
- horizontalTrackpadFingerDelta inverts scrollingDeltaX based on isDirectionInvertedFromDevice.
- shouldTriggerScrollHome threshold changed from 22 to 18.

## Applies when
- Editing scrollWheel or trackpad gesture handling in ScrcpyDisplayNSView or BottomTrackpadSwipeTracker
- Adding a gesture that decides its action when the fingers lift
- Interpreting scrollingDeltaX/Y from precise trackpad scroll events

## Does not apply when
- Mouse-wheel events without precise scrolling deltas
- Click-drag or pinch gesture handling that does not use scroll phases

## Ways to fix
- Treat the first event with a non-empty momentumPhase as the finger-lift moment: run the gesture's finalize logic before resetting state and ignoring the inertia.
- For scroll events whose phase is empty, which never send .ended, finalize after a short idle timeout, and cancel that timer on each new event.
- Convert both X and Y scrolling deltas to physical finger direction using isDirectionInvertedFromDevice before applying thresholds.
- Keep the bottom-edge Home/App Switcher decision in the shared tracker, not in duplicate per-view state, and cancel its timers on reset.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Before a trackpad gesture resets its state on the first non-empty momentumPhase, does my diff finalize the gesture (firing its action if the threshold was met) and cancel its idle and hold timers?

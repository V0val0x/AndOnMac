<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Home bar interaction in the phone mirror frame needs an AppKit NSView, not SwiftUI gestures [medium]

In PhoneMirrorFrameView, SwiftUI tap/drag gestures on the Home bar missed clicks and upward drags; an AppKit NSView fixed it (mouseDownCanMoveWindow false, acceptsFirstMouse true).

## What went wrong
The bottom Home bar in PhoneMirrorFrameView relied on SwiftUI input: `.onTapGesture`, a `.highPriorityGesture(DragGesture(minimumDistance: 4))`, `.onHover`, and a `NonDraggableAreaRepresentable` background. The fix commit, "handle bottom Home bar click and upward drag in AppKit control", removed all of that. Clicks and upward drags are now handled by a dedicated `HomeBarInteractiveNSView` that:
- overrides `mouseDownCanMoveWindow` to return false;
- returns true from `acceptsFirstMouse`;
- tracks hover with an `NSTrackingArea`;
- runs its own drag loop in `mouseDown` using `window?.trackEvents(matching: [.leftMouseDragged, .leftMouseUp])`;
- treats a release with under 5pt of movement as a Home tap.

The fix also changed the visual layers. The capsule drawing got `.allowsHitTesting(false)`, and a second, decorative copy of the Home bar was made non-interactive (`interactive: false` plus `.allowsHitTesting(false)`), so it can no longer compete for hits. Only the interactive copy carries the AppKit control.

## Why it matters
The Home bar is how users go Home or open the app switcher on the mirrored phone. When the click or drag isn't delivered, the control simply does nothing.

## Evidence
- Commit 33e87fa: "fix(gestures): handle bottom Home bar click and upward drag in AppKit control"
- Removed: `.contentShape(Rectangle())`, `.background(NonDraggableAreaRepresentable())`, `.onTapGesture { appState.triggerHome() }`, and `.highPriorityGesture(DragGesture(minimumDistance: 4, coordinateSpace: .local)...)` on bottomHomeBarView.
- Added: HomeBarInteractiveNSView with `override public var mouseDownCanMoveWindow: Bool { false }`, `acceptsFirstMouse(for:) -> true`, NSTrackingArea hover, and a `window?.trackEvents` drag loop in mouseDown.
- The second, decorative Home bar became `bottomHomeBarView(interactive: false).allowsHitTesting(false)`, and the capsule itself got `.allowsHitTesting(false)`.
- Thresholds were loosened: classifyHomeBarDrag from -60/-12 to -55/-10. In ScrcpyVideoView the bottom-edge start moved from 0.88 to 0.85 and the app-switcher swipe from 0.40 to 0.38.
- In ScrcpyVideoView the edge-gesture action (key/command) is now dispatched 0.025s after the ACTION_CANCEL touch event, where it used to run immediately.

## Applies when
- Adding or changing click, drag or hover controls drawn over the phone mirror frame in PhoneMirrorFrameView
- Changing the Home bar's input handling or swapping it back to SwiftUI gestures
- Overlaying several copies of a control where only one should take input

## Does not apply when
- Purely visual changes to the Home bar that don't touch hit testing or input
- Touch forwarding inside ScrcpyDisplayNSView's video area, which is already AppKit-based
- Ordinary SwiftUI buttons in settings or other windows without this mirror-frame setup

## Ways to fix
- Handle interactive mirror-frame controls in an NSViewRepresentable-backed NSView that refuses window moves (`mouseDownCanMoveWindow` false) and accepts the first mouse click.
- Run drags in mouseDown with a window event-tracking loop. Treat near-zero movement as a tap so click and drag share one handler.
- Mark decorative layers and duplicate copies of the control `.allowsHitTesting(false)` so only the single interactive view receives events.
- Keep thresholds in a shared classifier like classifyHomeBarDrag, so the AppKit control and any tests use the same values.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does this change keep Home bar clicks and drags in an AppKit NSView with mouseDownCanMoveWindow false and acceptsFirstMouse true, not SwiftUI gestures? (no SwiftUI tap/drag on the bar → yes)

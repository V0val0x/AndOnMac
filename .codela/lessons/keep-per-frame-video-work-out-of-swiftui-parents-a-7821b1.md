<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Keep per-frame video work out of SwiftUI parents and the main thread [high]

Decoded scrcpy frames arrive continuously: coalesce them to the latest image, observe frame-derived state only in leaf views, and never re-bind callbacks in updateNSView.

## What went wrong
Frame-rate data from ScrcpyClient was allowed to drive SwiftUI and the main thread. The Ambilight palette, which updates per frame, was passed down from parent views, so the parents and ScrcpyVideoView re-rendered on every frame. ScrcpyVideoView.updateNSView called bindFrameCallback() on every update, re-installing the frame callbacks each time. Each decoded frame did its own DispatchQueue.main.async render, so work could pile up on the main queue. stop() waited for and invalidated the VTDecompressionSession synchronously while holding decoderLock. The video reader loop only checked isRunning and the socket, so a reader from an earlier session could keep running or call stop() after a device switch. The fix (commit message: 'eliminate freeze, glitch, and broken clicks after device switch / pairing return') made several changes. AmbilightGlowView now observes AmbilightEngine.shared itself, documented as keeping parents and ScrcpyVideoView from re-rendering per frame. The callback is bound only once (hasBoundCallback). A FrameRenderCoalescer keeps just the newest CGImage and schedules a single main-queue flush. Session invalidation moved to a background queue after the lock is released. The reader loop and its final stop() are gated on a sessionGeneration captured at connect time. AppState also skips knownDevices and lastKnownWifiIP writes when nothing meaningful changed.

## Why it matters
Users saw the mirrored phone screen freeze or glitch and clicks stop working after switching devices or returning from pairing. Per-frame re-renders and main-queue floods starve UI event handling. Blocking teardown and stale readers interfere with the next session.

## Evidence
- Commit message: 'fix(ui,video): eliminate freeze, glitch, and broken clicks after device switch / pairing return'
- AmbilightGlowView changed from `public let palette` passed in by the parent to `@ObservedObject private var engine = AmbilightEngine.shared`, with the doc comment 'Isolates `@ObservedObject` subscription to this leaf view so parent views and ScrcpyVideoView never re-render per frame.'
- updateNSView changed from calling `nsView.bindFrameCallback()` unconditionally to `if !nsView.hasBoundCallback { ... }`
- Per-frame `DispatchQueue.main.async { self?.renderCGImage(cgImage) }` replaced by FrameRenderCoalescer.enqueue, which keeps only pendingImage and schedules a single flush
- stop(): VTDecompressionSessionWaitForAsynchronousFrames/Invalidate moved after decoderLock.unlock() onto DispatchQueue.global(qos: .utility)
- readRawVideoStream now takes a `generation` and loops `while isRunning && sessionGeneration == generation && videoSocket == socket`; the final main-queue stop() is also gated on the generation
- AppState now returns early unless port, name or IP changed or lastConnected is at least 60 seconds old, and only writes lastKnownWifiIP when it differs

## Applies when
- Handling ScrcpyClient frame callbacks (onFrameImageDecoded/onFrameDecoded) or anything derived from frames, such as AmbilightEngine
- Passing frequently-changing ObservableObject state into DeviceFrameRenderer, PhoneMirrorFrameView or other parents of ScrcpyVideoView
- Writing updateNSView/makeNSView for NSViewRepresentable views that install global callbacks
- Changing ScrcpyClient session start/stop, socket readers or VTDecompressionSession teardown
- Updating `@Published` AppState properties from connection or discovery paths that may fire repeatedly

## Does not apply when
- State that changes only on user actions or rare events (settings toggles, sheet visibility)
- One-shot UI rendering not tied to the video stream

## Ways to fix
- Subscribe to per-frame observable state only in the smallest leaf view that draws it, not in parents that host the video view
- Coalesce frame delivery to the main thread so only the newest image is pending and at most one main-queue flush is scheduled at a time
- Make callback binding in updateNSView idempotent, for example by tracking whether it is already bound, since updateNSView runs on every parent update
- Do not do blocking decoder waits or invalidation on the calling thread or while holding decoderLock; release the lock and tear down on a background queue
- Capture a session generation at connect time and have background readers and their deferred cleanup check it, so a stale session cannot act on a new one
- Guard `@Published` writes so they only fire when the value actually changes

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does my diff avoid re-binding frame callbacks in updateNSView on every update, and keep per-frame state observed only in leaf views rather than parents?

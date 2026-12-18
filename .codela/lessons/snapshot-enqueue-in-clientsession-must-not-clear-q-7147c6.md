<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Snapshot enqueue in ClientSession must not clear queued control frames [medium]

ClientSession's outbound queue also holds control frames (hello/pong, input_result, etc.). When a snapshot supersedes stale data, remove only diffs/snapshots/heartbeats; never call queue.clear().

## What went wrong
In the Android daemon's ClientSession, enqueuing a snapshot was meant to drop stale queued diffs and snapshots, since the new snapshot supersedes them. The code called queue.clear(), which also threw away control frames such as hello and pong that share the same outbound queue. The fix replaced it with queue.removeIf { it.isDiff || it.isSnapshot }, so only superseded data frames are discarded and pending control frames stay queued. Heartbeat frames were added to OutboundFrame later. The current filter is queue.removeIf { it.isDiff || it.isSnapshot || it.isHeartbeat }, and the overflow path and promotePendingSnapshotLocked use the same filter.

## Why it matters
Control frames like hello and pong are not superseded by a snapshot. Clearing the whole queue silently dropped them, so a client could miss them whenever a snapshot was enqueued while they were still pending.

## Evidence
- Commit 99504d3 message: "fix(daemon): preserve queued control frames (hello/pong) when enqueuing snapshot"
- Diff in ClientSession.kt, inside `if (frame.isSnapshot)`: `queue.clear()` replaced with `queue.removeIf { it.isDiff || it.isSnapshot }`
- The surrounding comment says the snapshot "supersedes any stale queued diffs/snapshots", which is narrower than what clear() did
- Current ClientSession.kt filters with `queue.removeIf { it.isDiff || it.isSnapshot || it.isHeartbeat }` in the snapshot branch, the diff-overflow path and promotePendingSnapshotLocked, and its comments name input_result, hello, pong, secure_screen and error as control frames that must survive

## Applies when
- Changing how ClientSession prunes or resets its outbound queue (snapshot handling, resync, backpressure)
- Adding new frame types to the daemon transport that share the same queue
- Writing any 'supersede stale data' logic on a queue that mixes data frames and control frames

## Does not apply when
- The queue being changed holds only diff/snapshot data frames
- Tearing down a session entirely (e.g. close()), where nothing queued will be sent anyway

## Ways to fix
- Remove only the frame kinds the new frame actually supersedes (diffs, snapshots and heartbeats), filtering by frame type instead of clearing the whole queue
- When adding a new frame type, decide explicitly whether a snapshot supersedes it and update the removal filters accordingly (snapshot branch, overflow path and promotePendingSnapshotLocked)

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does my diff avoid calling queue.clear() on ClientSession's outbound queue, removing only diff, snapshot and heartbeat frames by type instead? (queue [hello, diff, pong] → [hello, pong])

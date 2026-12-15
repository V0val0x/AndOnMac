<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Only clear the resync flag after the snapshot frame is actually enqueued [medium]

In ClientSession, queue.offer(snapshot) can return false; clear needsResync/set broadcastReady only on success, else keep needsResync true so diffs stay blocked.

## What went wrong
When a snapshot frame arrived, ClientSession removed queued diffs/snapshots, then unconditionally set needsResync to false and broadcastReady to true before calling queue.offer(frame), ignoring its return value. offer can fail, so the session could be marked ready for diffs even though the snapshot those diffs depend on was dropped. The fix sets the ready state only when offer returns true, and sets needsResync back to true when it returns false.

## Why it matters
Once needsResync is false, later diff frames are queued and sent. If the snapshot never made it into the queue, the client gets diffs with no base snapshot to apply them to. The session would also no longer be flagged as needing resync.

## Evidence
- Commit 59b95e3: 'fix(daemon): sync deterministic overflow test and snapshot resync guard'
- Before: needsResync.set(false); broadcastReady = true; queue.offer(frame) — offer result ignored
- After: if (queue.offer(frame)) { needsResync.set(false); broadcastReady = true } else { needsResync.set(true) }
- The diff shows diff frames are gated on needsResync.get() right after the snapshot branch
- A test file was changed alongside, per the commit message an overflow test

## Applies when
- Editing frame enqueue logic in the android-daemon ClientSession or similar bounded transport queues
- Changing state flags such as needsResync or broadcastReady that gate whether diffs may follow a snapshot
- Any code that calls offer() on a possibly bounded queue and then updates sync state

## Does not apply when
- Queues that are unbounded and cannot reject offers
- Frames whose loss does not affect later frames' validity, with no ready/resync state tied to them

## Ways to fix
- Check the return value of queue.offer and update readiness/resync flags only after the enqueue succeeds
- On a failed snapshot enqueue, keep or set the resync-needed state so diffs stay blocked until a snapshot really lands
- Cover the queue-full case with a deterministic overflow test that asserts the session stays in resync mode

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does my diff clear needsResync or set broadcastReady only inside a branch where queue.offer(snapshot) returned true? (offer returns false → needsResync stays true)

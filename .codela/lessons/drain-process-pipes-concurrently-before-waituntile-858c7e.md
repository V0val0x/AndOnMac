<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Drain Process pipes concurrently before waitUntilExit [high]

When running adb via Process, read stdout/stderr pipes concurrently before waitUntilExit; reading only after exit can deadlock when the pipe buffer fills.

## What went wrong
ADBService ran the adb Process with stdout and stderr Pipes. It called process.waitUntilExit() and only then read each pipe with readDataToEndOfFile(). The commit names this a pipe buffer deadlock: when a pipe's buffer fills and nobody is reading it, the child process can block, so it never exits and waitUntilExit never returns. The fix starts two DispatchQueue.global() readers, one per pipe, right after process.run(). It then waits for the process to exit and for both reads (via a DispatchGroup) before building the result. DependencyService also now clears the pipe's readabilityHandler after the process exits and on launch failure.

## Why it matters
ADBService.execute wraps every adb call in a continuation. If the child process blocks on a full pipe, the continuation never resumes, so the awaiting feature (device listing, shell commands, file pushes) hangs indefinitely.

## Evidence
- Commit message: 'fix(core): prevent pipe buffer deadlock'
- Before: process.waitUntilExit() was followed by stdoutPipe.fileHandleForReading.readDataToEndOfFile(), and stderr was read the same way only on non-zero exit
- After: stdout and stderr are each read on DispatchQueue.global().async inside a DispatchGroup, followed by process.waitUntilExit() and readGroup.wait()
- DependencyService: pipe.fileHandleForReading.readabilityHandler = nil added after waitUntilExit and in the catch branch

## Applies when
- Spawning adb or any child process with Process and Pipe for stdout/stderr
- Adding new command-execution helpers next to ADBService or DependencyService
- The command's output size is not known to be tiny (shell output, logs, listings)

## Does not apply when
- Output goes to a file or /dev/null rather than a Pipe
- Output is already streamed continuously via a readabilityHandler that stays active until exit (clear it afterwards)

## Ways to fix
- Start reading both stdout and stderr concurrently (background readers or readabilityHandler) immediately after process.run(), and only then wait for exit
- Wait for both the process exit and the completion of all pipe reads before resuming the continuation
- Always drain stderr even when you expect success, so a full stderr pipe cannot block the child
- Clear readabilityHandler after the process ends and on launch errors

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does every Process I spawn start reading both stdout and stderr pipes concurrently right after run(), before waitUntilExit()? (no reader before wait → fail)

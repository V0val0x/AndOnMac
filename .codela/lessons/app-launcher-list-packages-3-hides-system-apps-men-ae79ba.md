<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# App launcher: `list packages -3` hides system apps; menu bar ScrollView needs explicit height [medium]

`cmd package list packages -3` omits pre-installed apps like YouTube; list launchable apps via `query-activities` MAIN/LAUNCHER, and give the menu bar ScrollView explicit height.

## What went wrong
AndroidAppLauncherService.fetchInstalledApps listed apps with `adb shell cmd package list packages -3` (and `pm list packages -3` as fallback). The `-3` flag returns only third-party packages, so pre-installed or system apps such as YouTube, Chrome and Settings never appeared in the launcher. The fix first queries launchable activities with `cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.LAUNCHER`. Its lines have the form `package/activity`, so the parser was extended to take the part before the slash. Lines without a dot or containing spaces or '=' are rejected. If that query fails or parses to nothing, the code falls back to the unfiltered `list packages`. Separately, in MenuBarView the results ScrollView had only `.frame(maxHeight: 130)`, and the commit says results collapsed to 0px. The fix gives it an explicit height computed from the result count and capped at 135. The view also showed the 'Load Installed Apps' button whenever the filtered list was empty. That made a search with no matches look the same as an app list that had never been loaded.

## Why it matters
Users could not find or launch common pre-installed apps from the menu bar launcher. Even when results existed, the list could render with zero height, so search looked broken.

## Evidence
- Commit: 'list all launchable apps including system apps like YouTube and distinguish empty search'
- Commit: 'give MenuBarView app launcher ScrollView an explicit height so results do not collapse to 0px'
- Old code: `cmd package list packages -3` with fallback `pm list packages -3`
- New code: tries `cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.LAUNCHER` first, then the unfiltered `list packages`
- parsePackageList now handles `pkg/activity` lines and requires pkg to contain '.' and no '='
- `.frame(maxHeight: 130)` replaced with `.frame(height: min(count * 27 + 4, 135))`
- Empty state now checks `installedApps.isEmpty` for the load button and shows 'No matching apps found' when only the filtered list is empty

## Applies when
- Changing how the app launcher enumerates apps on the Android device via adb
- Parsing output of `cmd package` / `pm` commands
- Laying out a ScrollView inside the MenuBarView popover
- Writing empty states for the app search list

## Does not apply when
- The feature intentionally needs only user-installed third-party packages
- ScrollViews in regular resizable windows where the parent provides height

## Ways to fix
- Enumerate launchable apps using MAIN/LAUNCHER activity queries rather than the `-3` third-party filter. Fall back to the unfiltered package list if the query fails or yields nothing.
- Make the parser tolerate the output formats of all the commands it is fed (`package:` prefixes, `pkg/activity`). Filter out header or key=value lines that are not package names.
- Give menu bar ScrollViews a concrete height derived from the content, capped at a maximum, instead of relying on maxHeight alone.
- Keep 'list not loaded' and 'no search matches' as separate UI states.

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does my diff enumerate launchable apps via query-activities MAIN/LAUNCHER instead of the `-3` filter, and keep 'not loaded' distinct from 'no search matches'?

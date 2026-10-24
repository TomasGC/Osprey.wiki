# Roadmap

Tracked as [GitHub Issues](https://github.com/TomasGC/Osprey/issues) and the [project board](https://github.com/users/TomasGC/projects/13). Each issue carries the product rationale, the engineering scope, a definition of done and, once merged, a resolution note. This page is the sequencing, not a restatement of each issue.

## Done

**Foundation and the Kotlin rework (#1 to #15)**

- #1 Scaffold: `:core`, `:desktop`, `:app`, CI wired to Condor.
- #2 Core interfaces: `FileSystemRepository` and `MediaMetadataReader`, in-memory fakes, KDoc contracts.
- #3 to #8 The six actions ported into `:core` against the fakes: Flatten, Rename, Dedupe, Dates, Standardize, Visual Dupes (hand-rolled perceptual hash, union-find, burst rule).
- #9 Android SAF feasibility spike: no performance cliff, no interface shape change needed.
- #10 Desktop implementations, with a permanent real-files end-to-end test.
- #11 and #12 Desktop UI: sidebar and the five simple tabs, then the Visual Dupes screen.
- #13 and #14 Android implementations and UI: drawer navigation, all actions, Dates scan-only.
- #15 Python POC retired: Kotlin-only README, GPL-3.0.

**Fixes and additions since**

- #26 Visual Dupes threshold tightened so distinct-but-similar shots are no longer grouped.
- #32 Android first-run screen now paints the app theme background.
- #34 Dates and Standardize: impossible capture dates are rejected and video UTC times converted to local.
- #36 Year folders action: group files into year folders by capture date.
- #38 Trash: Dedupe and Visual Dupes park files in `<root>/Trash/<year>/<action>`, plus a one-time migration of old `TODELETE` folders. Checked on the Android emulator and on a copy of the real test set.
- #39 Settings: a persisted output folder and input folders with a Move / Copy switch each, folder rules that refuse overlaps, a cog on both platforms, and Settings opening first on a fresh install. Checked on the Android emulator.
- #40 Reorg: the first action, gathering media from every input folder into the output's year folders with a verified Move or a Copy, a content-based skip, progress, Stop and a failure report. Replaces the Year folders action. Checked on the Android emulator and on a copy of the real test set.
- #41 Trash screen: review the Trash by year and action with thumbnails, select across tabs, Delete (after a confirmation) and Restore (with a Windows-style conflict dialog), and a `Replaced` action folder so a swapped library file is never lost. Shared `MediaCard` and `MediaPreview` extracted from Visual Dupes. Checked on the Android emulator and on a copy of the real test set.
- #46 Testing: `:core` at 100% line and branch with a build rule that keeps it there, unreachable branches removed rather than excluded, the Android settings rules moved into a JVM-testable `SettingsCodec`, `:desktop` measured and merged into the coverage report, and the merged threshold raised from 0 to 65. Checked on the Android emulator.
- #49 Visual Dupes no longer runs out of memory on Android: photos are decoded at a bounded size (128 px for the hash, 512 px for cards, 2048 px for the Android preview).

## Next

The follow-ups found along the way.

1. **#50 Background jobs and notifications.** A foreground service on Android, a toast on desktop, and one shared job type replacing the per-action progress code. It reworks the Android and desktop controllers, so it brings them under test and raises the merged coverage threshold (65 today).
2. **#51 Zoom and rotate.** In the shared preview, view-only first, then an optional saved rotation.
3. **#53 PR-CI trigger.** PR-CI runs on `workflow_run` and ends in `startup_failure` on every pull request, so the title, secret and context checks never run; move it to `pull_request`, as Condor#19 did.

## Open, deferred

- **#29 Android all-files access.** The one real way to write modified times on Android. Deliberately deferred: it is heavyweight, Play-Store-gated, and the real library no longer has files with a wrong modified time, so it matters less for now.

## Known follow-ups, not yet issues

- Standardize for videos shot in another timezone: prefer the file name's local time when it matches the container instant within two minutes at a whole-timezone offset.
- Remove the `TODELETE*` skip rules from the other actions once a migrated library is the norm.
- In Move mode, an input file already in the output (for example after an interrupted Move) is skipped and stays; deleting a verified-identical original would clean these up.
- Two selected Trash files with the same name from different actions cannot both be restored to one year; the second is reported and stays in the Trash.
- Nothing but the Trash screen ever deletes.

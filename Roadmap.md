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
- #50 Jobs: every scan and apply is a job in one queue with progress and Stop between two files; a job strip on both platforms; the taskbar shows progress and flashes on desktop; on Android a foreground service keeps a run alive in the background with a progress notification, a Stop button and a result notification, and ends cleanly at Android's time limit. The Android controllers are now under test. Checked on the desktop with screenshots, on an emulator and on a Galaxy S23 Ultra (One UI 8.5).
- #53 PR-CI trigger: PR-CI runs on the pull request instead of after Push-CI, so its title and secret checks run again on every pull request (they ended in `startup_failure` since #40). The context check is off for Osprey, through a new `context-check` switch in Condor (Condor#21). Checked on its own pull request: a bad title fails, the corrected one passes.
- #56 Closing the window during a job: the desktop asks before closing while a job that changes files runs (Keep running, Stop and quit, Quit now), and the desktop state is no longer rebuilt when a job ends. It was built inside `application { }`, where reading Compose state subscribed that scope to the year list, so the end of a job recomposed it. Checked on the real window with screenshots; the close dialog and the state start have tests.
- #59 HEIC on desktop: HEIC photos decode through ffmpeg (cards, viewer, Visual Dupes hash), and any photo that cannot be decoded now says "Preview unavailable". Checked on 44 real HEIC photos on the desktop and on a Galaxy S23.
- #51 Upright photos, zoom and turn: photos show upright everywhere (cards, viewer and the Visual Dupes hash), read from EXIF or from the HEIC rotation property, so the Samsung HEIC and its JPEG now match. The viewer zooms, pans and turns on both platforms, in memory only. The Android instrumented tests moved to `:app-instrumented`, and the desktop got an end-to-end test of the real app. Checked on the desktop, on a Galaxy S23 and in push CI: both emulator shards and `:desktop:e2e` on the Linux runner.
- #60 Full-detail zoom on Android: zoomed in, the Android viewer draws tiles of the part in view at the photo's real pixels over the 2048 px picture, planned by pure `:core` code (region mapping through the 8 orientations, tile grid, memory budget) and decoded with `BitmapRegionDecoder`. Desktop is unchanged. Checked on a Galaxy S23 Ultra and on the API 34 emulator with generated photos, and in push CI.
- #61 Save a turn: a **Save turn** button in the viewer writes the turn into a JPEG by changing its EXIF orientation value in place, one byte, with no pixel, metadata or trailer change (checked on real Samsung Gallery files). Written and verified on desktop and on Android through SAF; undo is turning the other way, with no history. PNG and HEIC show the button off with the reason. Checked on the real desktop window, a Galaxy S23 Ultra and the emulator.
- #70 Save a turn into a PNG: the same **Save turn** button writes the turn into a PNG's pixels, losslessly (every colour type and bit depth, every other chunk kept, an EXIF orientation baked in and reset), through a safe replace that keeps the handle valid. Measured on four real 12 MP photos: about 1.5 s on the desktop, 3 s on the emulator and 8 s on a Galaxy S23 Ultra, with the output within a few percent of the original size. An interlaced, animated or damaged PNG, or one too big for the free memory, is refused with a message and left untouched. Checked on the real desktop window, the emulator and a Galaxy S23 Ultra.
- #71 Save a turn into a HEIC: **Save turn** works on `.heic` and `.heif`. Most phone HEICs are turned in place, three bytes (the `irot` rotation property and the Exif orientation, written together because Samsung Gallery follows the Exif and Osprey follows `irot`), written, read back and put back on a mismatch. A HEIC with no `irot` (41% of 44 real photos) gets one inserted and the file replaced, only when no data has to move and after the new file is re-read and checked item by item; other layouts, mirrored and damaged files are refused and left untouched. An Exif block with no orientation entry is saved with a note that apps reading it may still show the photo unturned. Checked on 44 real photos (132 saves, every one decoded identical to the original turned the same way), the real desktop window, the emulator, a Galaxy S23 Ultra and Samsung Gallery. Not checked: Windows Photos, Google Photos.
- #64 End-to-end checks per environment: Push-CI declares `app-environments` (Condor#23) and shows three parallel checks, `E2E (android)`, `E2E (windows)` and `E2E (linux)`, each with its passed, failed and skipped counts; `:desktop:e2e` left the integration-real tier and now also runs on Windows.
- #76 Real photos in the tests, with #72: the tests that need photos a phone really produced read a private `Osprey-fixtures` repository, found through `FIXTURES_DIR` and read by Push-CI with a read-only deploy key (Condor#25). They cover saving a turn into real HEICs, Dedupe and Visual Dupes on real bursts and re-encodes, and the Android reading of a HEIC's rotation, and a guard fails the build if a fixture keeps metadata. The photos found a bug, fixed: a HEIC stored as a grid of tiles showed as one 512 px tile when ffmpeg decodes only the first tile (ffmpeg 8.0 on Ubuntu); the desktop renderer now composes the grid and the rotation itself, pixel-identical to ffmpeg 8.1. The 13 folder-grant Android tests, which skipped on CI, take their grant from the system picker (UI Automator) and run there: `E2E (android)` 25 + 19 tests, none skipped, for about 20 seconds more. Not checked: Windows Photos, Google Photos.
- #74 Progress while a turn is saved: the viewer shows a spinner and "Saving..." next to **Save turn** while the file is written (about 1.5 s for a 12 MP PNG on a computer, 5 s on a Galaxy S23 Ultra), on desktop and Android. `ViewTurns` now holds which photos are being saved and what the last save of each said, so closing the viewer lets the save finish and keeps its outcome, a second save of a photo that is already being saved is refused (before, reopening the viewer in the middle of a save could start one), and a saver that throws is a failed save, not a crash.
- #75 The Android viewer tests run on the current phone and no longer lose a gesture: `espresso-core` is pinned to 3.7.0, because the 3.5.0 that the Compose BOM brings in fails on Android 17 (API 37) with `NoSuchMethodException: InputManager.getInstance`, which had stopped every test using the Compose rule on the Galaxy S23 Ultra (21 of 47); the gesture tests wait for the photo, not the "100%" readout, which shows before the photo is loaded, so a double-tap sent early did nothing (about 1 run in 30); the detail-layer setup no longer reads pixels, and a pixel timeout names the colour it last read. The CI timeout of `zoomingBackToFitDropsTheDetail` happened in setup, before any tap, and was not reproduced and the issue was closed without a week of CI pushes; reopen it if the timeout comes back, its message names the colour read.
- #79 A history of runs: every job, and every Save turn, is kept as a run (action, times, state, log, files), and a History screen on desktop (a clock under the sidebar) and Android (a drawer item) lists them by state and opens a page for each, its files grouped failed first, with before and after for Dates, Standardize, Rename and Save turn (and a SHA-256 for Save turn, JPEG, PNG and HEIC). One JSON-lines file per run, the last 10 kept, no new dependency; a run the app died in shows as Interrupted at the next start. No action stops on a failing file any more, file paths carry the year, and a job shows as finished only after its completion hook has run (the race of #50). The Android drawer now scrolls. Checked on the real desktop window, the emulator and a Galaxy S23 Ultra (a real force-stop in the middle of a 3,000-file scan), and by `:desktop:integrationMock` (every action over real files), a killed child process, real fixture photos and the instrumented tests. Not checked: the real window and the phone after the last changes (automated tests only), and a real HEIC Save turn through the desktop app.

## Open, deferred

- **#29 Android all-files access.** The one real way to write modified times on Android. Deliberately deferred: it is heavyweight, Play-Store-gated, and the real library no longer has files with a wrong modified time, so it matters less for now.
- **#62 Recognise more image types** (`.webp`, `.avif`, `.tiff`; `.heif` came with #71), unscheduled.
- **#67 Android viewer follow-ups from #60**: the slow base picture of a large sideways photo, a region decoder kept open for the viewer, and tile speed for large HEIC photos. Do if needed.

## Planned, in the backlog

Each of these has an issue and, where it changes what the user sees, a drawing on [[Planned]].

- #83 Retry the failed files of a run from its page.
- #84 Standardize: use the file name's local time for videos shot in another timezone.
- #85 Trash: restore two same-name files to one year by suffixing the second with its action.
- #86 Android: keep copying through the Storage Access Framework fast as a folder grows (about 1 s to 7 s per file at a few hundred files on the emulator today).
- #87 Desktop: speed up Visual Dupes on a large HEIC library (about 0.5 s of decoding per photo).
- #88 Check Samsung Gallery's Revert and saving on cloud and SD-card folders.
- #89 Give the headless Compose tests of `:desktop` a timeout.
- #90 Measure the cost of the history store and of the Save turn hash on a phone.
- #91 Reorg: settle a Move input already in the library with a side-by-side dialog and the Trash.
- #92 Cleanup: remove every trace of the old folders system and the Migrate old trash action.
- #93 Build: bring every library and tool up to date, major versions included (this also drops the ignored Guava advisory GHSA-xxph-c9ww-hj94).
- #94 Android: keep the Stop button of the running job visible on One UI.

## Known follow-ups, not yet issues

- Nothing but the Trash screen ever deletes.
- A headless Compose test in `:desktop` that waits for a state that never arrives hangs the test run instead of failing (seen while writing `CloseGuardTest`; #89 adds a timeout). Write such a test as `waitForIdle()` then assert, and wait for async work on plain state (a `StateFlow`) instead of polling the screen (`SaveProgressTest`, #74).
- A turn that fails to save after the viewer was closed, on a photo the user never opens again, is listed in the History as a failed Save turn (#79), besides the message kept per photo and shown when that photo is opened (#74).
- Run ids start again at 1 after Clear history and a restart (#79); a test pins it, and nothing clashes since the files are gone.
- `DetailLayerInstrumentedTest.zoomingBackToFitDropsTheDetail` timed out once on the CI emulator (Android 11), in setup before any tap, and passed on a re-run; not reproduced in about 35 local runs (#75). A native crash in that emulator's runtime GC (`Runtime::ProcessWeakClass`) hit 1 of 10 full-suite runs once and none of the next 60.

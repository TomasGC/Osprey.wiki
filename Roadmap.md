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

## Next

The follow-ups found along the way.

1. **#75 Make the Android detail-layer instrumented tests reliable** on CI and on the phone.

## Open, deferred

- **#29 Android all-files access.** The one real way to write modified times on Android. Deliberately deferred: it is heavyweight, Play-Store-gated, and the real library no longer has files with a wrong modified time, so it matters less for now.
- **#79 Keep a history of runs** with their logs, the files they touched and their failures, on top of the job queue of #50: stacked actions, a run page, a bounded local store. Not needed for the first version.
- **#62 Recognise more image types** (`.webp`, `.avif`, `.tiff`; `.heif` came with #71), unscheduled.
- **#67 Android viewer follow-ups from #60**: the slow base picture of a large sideways photo, a region decoder kept open for the viewer, and tile speed for large HEIC photos. Do if needed.

## Known follow-ups, not yet issues

- Standardize for videos shot in another timezone: prefer the file name's local time when it matches the container instant within two minutes at a whole-timezone offset.
- Remove the `TODELETE*` skip rules from the other actions once a migrated library is the norm.
- In Move mode, an input file already in the output (for example after an interrupted Move) is skipped and stays; deleting a verified-identical original would clean these up.
- Two selected Trash files with the same name from different actions cannot both be restored to one year; the second is reported and stays in the Trash.
- On a Samsung, One UI stacks the running job with the finished ones, so the Stop button of the notification is one tap further inside the stack.
- Copying through the Storage Access Framework slows as a folder grows (about 1 s to 7 s per file at a few hundred files on the emulator).
- Nothing but the Trash screen ever deletes.
- A headless Compose test in `:desktop` that waits for a state that never arrives hangs the test run instead of failing (seen while writing `CloseGuardTest`); the module sets no test timeout. Write such a test as `waitForIdle()` then assert, and wait for async work on plain state (a `StateFlow`) instead of polling the screen (`SaveProgressTest`, #74).
- Visual Dupes on a large HEIC library is slow (about 0.5 s of decoding per photo); decoding several photos at once would be its own issue.
- The Guava advisory GHSA-xxph-c9ww-hj94 is ignored for `32.0.1-jre` in `.osv-scanner.toml` (it comes from the Android Gradle plugin's build tools and the desktop test pin); raise the pin and drop the ignore once AGP ships Guava 33.7.2 or later.
- Samsung Gallery's Revert reaction to a photo Osprey turned, and saving on cloud or SD-card folders, were not tested.
- A turn that fails to save after the viewer was closed, on a photo the user never opens again, is not shown anywhere else: the message is kept per photo and shown when that photo is opened (#74); #79 would list it.
- `DetailLayerInstrumentedTest.zoomingBackToFitDropsTheDetail` timed out once on the CI emulator (Android 11) and passed on a re-run of the same commit; its four screen-capture siblings time out on one Galaxy S23 Ultra on `main` as well.

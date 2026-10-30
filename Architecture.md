# Architecture

## Modules

Plain `kotlin("jvm")` core, one app module per platform: the same shape this org already ships in Anglerfish and Raven, not Kotlin Multiplatform with `expect`/`actual`.

```
:core      Business logic only. Zero Android or Desktop imports. "What should happen",
           never "how to touch the OS".
:desktop   Compose Desktop app. Real filesystem and metadata implementations for plain
           Windows/Unix paths.
:app       Compose Android app. Real implementations over the Storage Access Framework (SAF).
```

`:desktop` and `:app` depend on `:core`; `:core` depends on neither. The Android module is `:app`, not `:android`: see [[Development Conventions]].

## The two platform interfaces

Defined in `:core`, implemented per platform. `:core` never sees a `java.nio.file.Path` or a SAF `Uri`, only these.

- **`FileSystemRepository`** (which also extends **`FileTransfer`**: `copyTo`, `delete`, `contentHash`): `list`, `rename`, `move`, `createFolder`, `deleteEmptyFolder`, `readBytes`, `readRange`, `overwriteAt`, `readTimestamps`, `writeTimestamps`, and `replaceContent` (from **`ContentReplacer`**, a separate small interface so the repositories stay under the member limit). `readRange` and `overwriteAt` read or replace a byte range of an existing file; the size never changes (#61). `replaceContent` replaces a file's whole content, whatever the size (#70): the handle stays valid, and a failure leaves the original content or names the copy that was kept. Every method takes and returns an opaque `FileHandle`. `list` of a missing folder is empty, not an error. `rename`, `move` and `createFolder` never overwrite: they throw `FileAlreadyExistsException`; `deleteEmptyFolder` throws `DirectoryNotEmptyException`. `createFolder` is idempotent for an existing folder.
- **`MediaMetadataReader`**: EXIF capture time for images, container creation time for video, and decoding an image or one video frame into a plain pixel buffer. `decodeFrame(entry, maxSide)` takes an optional longest side (#49): `null` is the full resolution, a value is subsampled while reading, so the full image is never allocated. `subsampleStepFor` in `:core` is the one rule both platforms use; the result lands between `maxSide` and about twice it, never upscaled. Every frame the app decodes comes back upright (#51): `UprightMediaMetadataReader` wraps each platform reader and turns the pixels by an `OrientationSource` (`ExifOrientation`, `PixelBuffer.oriented`), so the cards, the viewer and the Visual Dupes hash follow one rule. `ViewTransform` and `ViewTurns` in `:core` hold the viewer's zoom, pan, clamping and turns (and the per-photo turn kept for the session); each platform only maps its gestures onto them. `imageSize(entry)` and `decodeRegion(entry, region, sampleSize)` (#60) have defaults that answer "not supported", so only Android implements them: a platform reader answers in stored pixels, `UprightMediaMetadataReader` in upright pixels, mapping the region with `PhotoRegion.toStored` and turning the tile with `oriented`, so a tile matches the fit view. `detailTiles` in `:core` plans the tiles for a `ViewTransform` built from the full photo's size, and `missingWithinBudget` keeps what is held within a byte budget.

In-memory fakes of both back every planner's unit tests, so planning logic is tested without a disk, a phone or ffmpeg.

## Planners

Every action is a planner in `:core` with the same three steps: **plan** reads and returns a plan, **describe** turns it into the log lines the user reviews, **apply** performs exactly that plan. Planners share small building blocks instead of each re-deriving them:

- **`resolveMediaDate`** (with `utcToLocal`): the one date resolution used by Dates, Standardize and Reorg. EXIF, then video container (UTC converted to local), then the file name; a date before 1970 counts as missing.
- **Reorg** (`app.osprey.actions.reorg`): `ReorgPlanner` plans from the output and the reachable inputs, scanning recursively and never entering a Trash folder. Content duplicates are found by a `ContentIndex` (size first, hash only on a size match, built per scan). Destination names come from `DestinationNames` (`__yearN`). Move is copy, verify size and SHA-256, then delete; cancellation is a predicate polled between files.
- **`FileTransfer`**: the cross-folder copy, delete and chunked SHA-256 (`sha256Hex`) that Reorg needs. Desktop copies to `<name>.osprey-part` then renames; Android stream-copies across SAF providers to the same temporary name, because `moveDocument` only works inside one provider.
- **`TrashLocation`, `TrashAction`, `TrashFolders`, `freeTrashName`**: where a year's trash lives (`<root>/Trash/<year>/<action>`), created lazily so a run with nothing to move leaves no clutter, and one shared `__dupN` collision rule.
- **Trash screen** (`app.osprey.actions.trash`): `TrashScanner` reads `Trash/<year>/<known action>/` only; `TrashClearer` and `TrashRestorer` find every file again by name through a `TrashLocator` before touching it, so a handle from outside the Trash is never deleted; cancellation is a predicate polled between files. `TrashSelection` is a set of entry labels, stable across a rescan. Restore never overwrites: a name clash becomes a `RestoreConflict` settled as Trash copy (the library file goes to `Trash/<year>/Replaced`), library copy or both (`__dupN`).
- **Visual Dupes** uses a hand-rolled perceptual hash, a union-find for grouping and a burst-id rule. It has no `apply()` on purpose: review-before-apply lives in the UI, and "move unchecked" is a separate core function.

## Settings

The folder rules and the state of the Settings screen are `:core` logic; only reading and writing is per platform.

- **`FolderLocation`** (volume plus path segments, compared case-insensitively) lets two folders be compared without a platform path type: desktop builds one from a `Path`, Android from a SAF tree document id.
- **`MediaSettings`** holds the output and the inputs (`COPY` or `MOVE`); changes that break a folder rule come back as a refusal naming both folders.
- **`SettingsSession`** is the value a screen edits: each change returns the next session, with the refusal message when there is one, so the screens only save when the settings actually changed.
- **`SettingsStore`** is the persistence interface. `DesktopSettingsStore` shares the config JSON file (merging on write, reading an older library path as the output); `AndroidSettingsStore` keeps JSON in the preferences and drops any folder whose persisted grant is gone.
- On Android each folder is its own SAF grant, released as soon as a pick is refused or an input removed.

Planners that run on the library root (Migrate old trash) take the root handle; Reorg takes the output handle plus the input folders; the others take the selected year folder plus a `TrashLocation` where they park files.

## Desktop implementation

- `DesktopFileSystemRepository` over `java.nio.file`; wraps `java.nio` exceptions as the interface's own, keeping the cause.
- `readRange` and `overwriteAt` use a `FileChannel` (write without truncate or create, then `force`).
- `DesktopMediaMetadataReader`: EXIF through metadata-extractor, video dates and frames through `ffprobe`/`ffmpeg`. Missing ffmpeg degrades gracefully instead of failing.
- HEIC (#59): `ImageIO` has no reader for it, so `.heic` goes to `ffmpeg` through the `HeicRenderer` seam (`FfmpegHeicRenderer`): one frame as PNG on stdout, compression level 1, read on its own thread with a 60 s limit. ffmpeg stitches the tile grid and applies the rotation, so the pixels come out upright; the PNG then goes through the same subsampling decoder as video frames. Measured on 44 Samsung photos (grids of 512 px tiles, 4000 x 3000): 420 to 746 ms each, median 534 ms. The embedded thumbnail is not used: finding it costs an ffprobe call, so the saving is small, and a hash taken from it differs from the full photo's by up to 8 bits.
- Orientation (#51): `DesktopOrientationSource` reads the EXIF tag with metadata-extractor (JPEG, and the PNG EXIF chunk); a HEIC and a video frame answer upright without being read, because ffmpeg already turned them. `desktopAppState()` is the one place the real parts are wired, used by `Main.kt` and by the end-to-end test.
- Created time is written on Windows through `BasicFileAttributeView`; elsewhere only the modified time is set.
- The settings (output and input folders) are saved in `~/.osprey/config.json`, merged on write so other keys are never dropped.

## Android implementation

- `AndroidFileSystemRepository` over `DocumentFile` and `DocumentsContract`; `AndroidMediaMetadataReader` with `androidx.exifinterface` for EXIF and `MediaMetadataRetriever` for video.
- `readRange` and `overwriteAt` go through `openFileDescriptor(uri, "r"/"rw")` and a `FileChannel` over the descriptor (#61); never `"rwt"`, which truncates the document, except in `AndroidContentReplacer` (#70), behind a verified backup copy.
- Orientation (#51): `AndroidOrientationSource` reads the EXIF tag with `androidx.exifinterface`; a HEIC uses its rotation property (`irot`, through `MediaMetadataRetriever`, API 28 and later), which the platform decoder ignores and the format makes authoritative, so only one of the two is ever applied. The viewer decodes the whole photo at 2048 px and, zoomed in past what that holds, draws tiles over it (#60): `BitmapRegionDecoder` over a file descriptor (a stream would copy the whole file into memory for every tile), driven by `rememberDetailTiles`, which waits 150 ms for the view to settle, drops tiles it no longer needs and decodes the missing ones one at a time, in view first. A photo the region decoder cannot read keeps the base picture.
- Measured on an API 34 emulator with 120 files: list 133 ms cold / 46 ms warm, rename 58 ms, move 52 ms. No performance cliff.
- Raw-path recovery from a SAF tree works for primary storage but is an undocumented trick, so it is a fast path at most, never the design.
- `ffmpeg-kit-android` was dropped before any code used it: it is archived and unmaintained, and `MediaMetadataRetriever` provides the same video date and frame with no third-party dependency.
- `move` renames before moving: a `DocumentFile` wrapper from `fromSingleUri` cannot rename after a move.
- `writeTimestamps` is a permanent no-op. SAF exposes no writable timestamp column and scoped storage blocks a raw-path write, so Dates is scan-only on Android.
- `FileHandle` stayed an opaque marker throughout: the SAF spike confirmed the interface needed no shape change.
- `JobService` is a foreground service of type `dataSync` (#50). It watches the queue, keeps the ongoing notification (progress bar, Stop through a `PendingIntent` to the service) and posts a result per finished job while no activity is started (counted by `OspreyApplication`). The notification permission is requested when the first job starts; a refusal does not stop the job. `onTimeout` (Android 15 and later) stops the jobs, ends the service and posts a notice. WorkManager was not used: no new dependency, and an in-memory plan cannot be resumed after a restart anyway.
- A later measurement (#50, emulator): copying into a folder of a few hundred files through SAF slowed from about 1 s to about 7 s per file, so the earlier "no performance cliff" holds for listing and renaming at 120 files, not for copying into a large folder.

## Saving a turn (#61, #70)

- **JPEG, tag only.** `JpegOrientation` finds the EXIF Orientation value in IFD0 of the APP1 block (little or big endian, one SHORT) and `rewrite` returns a copy with its two value bytes set. The value is 1 to 8, so a turn changes exactly one byte; no pixel, other EXIF field, segment or trailer moves (a Samsung trailer's offsets stay valid). `ExifOrientation.turnedBy` is the quarter-turn table.
- **JPEG, in place, verified.** `TurnSaver` reads the first 256 KB, writes only the changed range, re-reads the header, and puts the old bytes back on a mismatch or a failed write; the modified time is restored best effort. A one-byte write cannot tear, so there is no temporary copy and the file handle does not change. A JPEG with no orientation entry is refused; `.jpg` and `.jpeg` take this path, `.png` the next one, and anything else is refused.
- `ChannelRange` holds the positional read and write loops, shared by both platforms and tested once in `:core`.
- **PNG, pixels turned (#70).** A PNG has no tag every viewer honours, so `PngTurnSaver` turns the pixels and replaces the file. `PngTurn` (JDK only) reads the chunks (signature, lengths, every CRC, exactly one file), checks they can be carried through (one header, IDAT as one run, a palette when needed, known or safe-to-copy chunks only, no animation, not interlaced), inflates the scanlines into one buffer, un-filters in place, moves whole pixels with the eight orientations as affine tables (sub-byte depths move bits in place), filters and compresses again, and writes the chunks back: every other chunk byte for byte, `pHYs` with its axes swapped, an `eXIf` orientation turned together with the pixels and reset to upright. It answers `Turned`, `Unchanged` (nothing to write) or `Refused(reason)`.
- **Measured choices.** Rows are filtered Up for pixels of a byte or more and not at all for palette and sub-byte pixels: on four real 12 MP photos and a screenshot Up gave the smallest file every time, at a sixth of the cost of choosing a filter per row. The zlib level is 6 up to 16 MiB of scanlines and 3 above (three times faster and no larger on a photo; level 6 keeps a flat screenshot close to its original size). A chunk is a view into the file bytes, so the image data exists once.
- **Replace.** `ContentReplacer.replaceContent`: desktop (`DesktopContentReplacer`) rewrites a sibling copy that keeps the original's attributes, reads it back and moves it over the original in one step, then restores the creation time best effort; Android (`AndroidContentReplacer`) uses `BackedUpReplace`, which lives in `:core` against `FileTransfer` so its failure paths are tested there at 100%: verified backup copy, truncating write, hash check, delete the copy, or put the original back.
- **Memory guard.** `PngTurnSaver` reads the file, then allows `freeHeap / 3` bytes of scanlines (the unfiltered picture, the turned one and the compressed result), capped at 48 MiB; over that it answers `Refused(TOO_BIG)` before touching a pixel, because running out of memory ends an Android app. Free heap is `maxMemory - used` after a requested GC, injected so the boundary is tested. On the desktop JVM a 12 MP photo needs about 110 to 120 MB, and the guard refuses below about 135 MB.
- **State.** `ViewTurns` keeps a per-photo revision beside the view turn. A successful save raises the revision, then clears the turn, so no view draws the old sideways picture without its turn; cards, viewer size and tiles are keyed on `(handle, revision)` and read the photo again.

## Jobs (#50)

One mechanism for every long run, with no Android or Desktop import in `:core`. See [[Jobs]] for what the user sees.

- **`JobQueue(scope)`** runs jobs one after the other: one worker drains a channel, and each job is plain blocking code that takes a `JobControl`. `enqueue(name, onDone, writes, work)` returns a `JobHandle` (`writes` is false for a scan, true by default); `entries` is a `StateFlow` of immutable `JobEntry` snapshots (queued, running with a `JobProgress`, finished with a `JobOutcome`; the last five finished are kept). A job that throws becomes a failed outcome and the queue goes on; `onDone` also fires for a job removed while it waited, and a failing callback cannot end the queue. `stop(id)` removes a waiting job or asks a running one to stop.
- **`JobControl`** is what a job sees: `report(done, total, current)` and `shouldStop()`. Every `plan()` and `apply()` of every planner takes one (default `NoJobControl`) and goes through the one loop `JobControl.forEachUntilStopped`, so progress and Stop are identical everywhere and a stop is seen before the next item, never inside one. A stopped apply returns how many it handled; a stopped scan where a partial plan would mislead (Dedupe, Visual Dupes) returns an empty plan; the controllers discard the plan of any stopped scan.
- **Pure functions** in `:core`, tested: `progressText`, `jobTitle`, `jobBody`, `withStoppedNote`, `ongoingNotification`, `resultNotification`, `backgroundLimitNotification`, `taskbarProgress`, `newlyFinished` and `closeRisk` (a job that writes is queued or running), so both platforms use the same words and numbers.
- **Controllers** (`SimpleActionController`, `ReorgController`, `TrashController`, `VisualDupesController`, one copy per platform) enqueue the jobs and write the result into their state from the job itself, so it lands even when the screen that started the job is gone. The only per-action state left is `busy`.
- **Desktop:** `AppState` owns the queue and is built and started in `main()` before `application { }`, outside composition (#56): a state read while composing subscribes that scope, so building it inside made `application` recompose, and rebuild the state, when a job ended and wrote the year list. `start()` also reads nothing observable, and a test pins it. `CloseGuard` asks on close while `closeRisk` is true. `Taskbar.kt` bridges to `java.awt.Taskbar` behind `isSupported` checks; `TaskbarEffect` feeds it from `entries`.
- **Android:** `OspreyApplication` owns the queue and `AndroidAppState`, so a run survives the activity being recreated. It starts `JobService` when a job becomes active.

## UI structure

- **Desktop:** a collapsible sidebar (library and year picker, one button per action). **Android:** a navigation drawer with the same entries, chosen over a bottom bar because there are too many destinations.
- Most actions share one generic `SimpleActionController<Plan>` and `ActionPane`: scan caches the plan, apply consumes that exact plan once, never re-scanning; each runs as a job. The planners themselves stay separate. A job strip under the content lists the jobs (see [[Jobs]]).
- Migrate old trash uses a root-scoped path of the same controller. Both it and Reorg work without a selected year and refresh the year list after apply; the content pane treats them as one small `RootAction`.
- Reorg has its own `ReorgController` per platform: it runs on the folders from Settings, runs as jobs (progress per file, Stop between files) and keeps going past a failed file. Migrate old trash is listed only while old folders exist.
- `MediaCard` and `MediaPreview` are the one card and lightbox of Visual Dupes, the Trash and the restore-conflict dialog. Cards decode at 512 px (`CARD_DECODE_MAX_SIDE`); the Android lightbox at 2048 px plus full-detail tiles when zoomed (#49, #60), the desktop one at full resolution; `formatSize` and the destructive button colour are shared too.
- Visual Dupes is its own screen (grid, stats, lightbox, burst badges); on Android the grid wraps to about two columns by itself.
- The Trash screen (#41) is a screen on both platforms too, opened from a bin icon beside the cog; it is a flag on the app state, not an `ActionTab`, and works on the library root. A `TrashController` per platform holds the scanned `TrashContents` and a `TrashSelection` in Compose state and delegates to the `:core` classes; Delete and Restore run as jobs.
- Settings is a screen on both platforms, opened from a cog (sidebar bottom on desktop, drawer on Android); it is the first screen until an output folder is set, and the actions read the output as the library.
- Dates on Android shows its limit in the UI: Apply is disabled with an inline explanation.
- A photo that cannot be decoded (ffmpeg missing, a damaged file) shows "Preview unavailable" in its card and in the viewer on both platforms (`FrameState`); a video whose frame cannot be read keeps its play button and no placeholder.

## CI

Wired to the org's shared Condor Gradle pipelines (`push-ci.yml`, `pr-ci.yml`, `cd.yml`), the same pattern as Otter and Anglerfish: validation and lint (detekt, ktlint, Android Lint, dependency scan, secret scan), then unit, integration-mock and integration-real test tiers, then the APK build and a merged Kover coverage gate (line coverage of `:core`, `:desktop` and `:app` without the Compose screens, threshold 75). `:core` is held at 100% line and branch by `:core:koverVerify`, which the coverage report task depends on: see [[Development Conventions]]. `:core` and `:desktop` carry `test`, `integrationMock` and `integrationReal` suites. `:app-instrumented` (a `com.android.test` module, as in Anglerfish) holds the Android instrumented tests, run on an emulator by Condor's instrumented job; `:desktop:e2e` drives the real desktop app headless on a temp library. Each runs as its own check after the integration-real tier, declared in `push-ci.yml` as `app-environments: ["android", "windows", "linux"]` (Condor#23, #64): `E2E (android)` on the emulator (two shards, one summary), `E2E (windows)` and `E2E (linux)` for `:desktop:e2e`, each with its passed, failed and skipped counts. The APK build runs because `android` is listed. Neither counts toward coverage.

PR-CI runs on the pull request itself (`pull_request`: opened, reopened, synchronize, edited), not after Push-CI (#53). Its checks sit on the PR's head commit, a title edit re-runs them, and a PR opened after its last push is checked. It checks the title format and scans the change for secrets. The context check is switched off (`context-check: false`, Condor#21): Osprey keeps its context in this wiki, not in a `contexts/` folder. Push-CI validates every commit message with the same format.

Dependency verification metadata regenerated on Windows misses Linux-only artifacts that only CI resolves (`aapt2`, Compose Desktop and skiko runtimes); when that happens the Linux hashes are added explicitly.

## Origin

The Python proof of concept was the spec and oracle for behavior: every action's validated rules carried over exactly. The Kotlin build is a re-platform, not a line-by-line port, so Python-specific shortcuts were replaced by what each platform offers natively. The POC was never committed to the repository.

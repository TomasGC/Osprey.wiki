# Development Conventions

## Commit format

`#N: type: description`, for example `#38: feat: move Dedupe and Visual Dupes files to Trash`. Types: feat, fix, refactor, test, docs, chore, style, perf. Always prefix with the GitHub issue number, `docs` commits included: the commit-message check rejects a `docs:` commit without one (the only exception is a commit that touches `kanban.md`). Matches the sibling Kotlin projects (Otter, Anglerfish).

## Branch naming

`feature/N-description` or `bugfix/N-description` (no `#`), enforced by Condor's branch-name check on every push. One issue, one branch, one pull request titled like the commit.

## Module naming

`:core`, `:controllers`, `:desktop`, `:app`: not `:android`. Condor's shared APK-build workflow hardcodes `app/` output paths, so the Android module has to be named `:app`. The coverage report paths are inputs since Condor#27 (see below).

## Code style

- Kotlin, one class or interface per file; detekt enforces the rest on every Kotlin file, tests and the Gradle scripts included (for example, a file named after its single top-level class, no loop with more than one `break` or `continue`, lines of at most 120 columns). Rules that do not fit test code are off for the test folders in `config/detekt/detekt.yml`, which lists them once: a new test source set goes in that list (#107).
- `:core` holds zero Android or Desktop imports: see [[Architecture]].
- No hardcoded values: named constants or config.
- The contract of every `FileSystemRepository` and `MediaMetadataReader` method (what `list` returns for a missing folder, whether `move` overwrites) is documented with KDoc.
- A planner has the shape plan, describe, apply, and never touches the disk while planning.

## Dependencies

Every library and tool stays on its latest stable version, major versions included (#93): with one developer, a delay only makes the next upgrade bigger. How it is kept:

- **Dependabot keeps the libraries current** (`.github/dependabot.yml`), monthly: one pull request for the Gradle libraries and wrapper, one for GitHub Actions, each titled `#96: chore: ...`. Condor's checksum workflow adds the new checksums on the bot's branch and starts Push-CI (Condor#28). The private photos are not used there, so an update touching photo or video handling is run locally with them before merging. Read the list of added checksums before merging. Still by hand: the Android `compileSdk`, pins with a look-again date, `.osv-scanner.toml` entries and old checksum entries. Merge only when the pull request shows `Checks started by Condor (push-ci.yml)` as passed. GitHub holds the pull request's own checks on the bot's checksum commit until **Approve workflows to run** is pressed. If the Condor line stays failed after Push-CI passed on a re-run, re-run the failed job of `Dependabot checksums`.
- **A version is pinned only with a written reason and a date to look again, next to the pin.** Today: Guava 33.8.0-jre for the build tools (root `build.gradle.kts`: the Android Gradle Plugin still brings 33.4.0, affected by GHSA-xxph-c9ww-hj94) and for `:desktop`'s tests (Truth asks for 28.1); both looked at again on 2027-01-05. `detekt` 1.23.8 is the latest stable (2.0 is alpha only, under a new group, `dev.detekt`), and its analysis target stops at 22: that is what keeps the build on JDK 21 (below).
- **The dependency lock** is `gradle/verification-metadata.xml`. After an update it is regenerated from scratch (an empty components list, then `--write-verification-metadata sha256` with the gate's tasks), and the Linux files a Windows run cannot record (`aapt2`, the Compose desktop and skiko runtimes) are recorded by a temporary job on a throwaway branch, because CI runs on Linux. The dependency scan reads this file: a library that is no longer listed needs no ignore, so `.osv-scanner.toml` keeps only what the scanner flags in the file, each entry scoped to the exact version, naming its source and its advisory, with a date. To see what the scanner flags, run it with no config (a throwaway branch with `google/osv-scanner-action`); an entry for a package that is not flagged any more is dropped.
- **Desktop Compose (#183).** The libraries are declared in the version catalog, `material3` with a version of its own: no stable `material3` matched Compose Multiplatform 1.10 to 1.12. Compose UI asks for Skiko's native libraries of every platform (`skiko-awt-runtime-all`); a component rule in `desktop/build.gradle.kts` replaces them with the build platform's at the same version, and `SkikoRuntimeTest` fails if more than one platform's library is back.
- **A dependency or tool that is new to the project is asked about first**, and must be free and open source.
- **The build runs on JDK 21**: `jvmToolchain(21)` in `:core` and `:desktop`, Java and Kotlin target 21 in the Android modules. It is the JDK of Condor's pipelines, so nothing is downloaded. JDK 25 (the newer LTS) was measured on 2026-11-11, with Gradle itself on 25: the Android modules take a Java 25 target and every tier, `:desktop:e2e` and the `:core` gate pass; only `detekt` fails, because 1.23.8 accepts an analysis target of 22 at most (`Invalid value (25) passed to --jvm-target`). The move waits for a stable detekt that accepts 25 (#104).
- **The Gradle wrapper** is 9.9.3 with the distribution checksum pinned, and downloads with `retries=3`, `retryBackOffMs=1000` and `networkTimeout=60000`, since the Gradle service failed twice on CI with HTTP 500 and 504 (#103, Condor#30).

## Testing

- `:core` has `test`, `integrationMock` and `integrationReal` suites; `:controllers` has `test` (the controller tests, on the in-memory fakes; its test fixtures `immediateJobQueue` and `HeldDispatcher` are shared with `:app` and `:desktop`); `:desktop` has the same three as `:core`; `:app` has `testDebugUnitTest`. `:app-instrumented` holds the Android instrumented tests (Compose test rule and real touch input, pinch included), and `:desktop:e2e` runs the real desktop app headless on a temp library; end-to-end runs are never part of the coverage figure. In CI each environment is its own check, declared in `push-ci.yml` as `app-environments` (Condor#23, #64): `E2E (android)` runs `:app-instrumented:connectedDebugAndroidTest` on the emulator in two shards, `E2E (windows)` and `E2E (linux)` run `:desktop:e2e`; each shows its passed, failed and skipped tests.
- Every `:core` planner is tested against the in-memory fakes, never the real implementations.
- **Theme (#217).** Its tests run in `:desktop:test` (`app.osprey.theme`): contrast of every colour pair in both modes (4.5:1 text, 3:1 disabled), focus rings drawn, icons drawn. Source tests fail a screen that holds a colour, corner or font size literal, a stock Material button, icon button, check box or switch, or a glyph used as an icon. Accessibility checks: `AccessibilityTest` on desktop (names, order, text at 150 and 200 percent) and `AccessibilityInstrumentedTest` on Android (names, order, text at 200 percent).
- Real file-system and media behavior is covered by `:desktop`'s own real tier and by manual checks on the Android emulator.
- **Every action over real files (#79).** `:desktop:integrationMock` runs each action through its real controller, a real job queue, real temp folders and a history on disk (`ActionHarness`), with only the media reader stubbed, and reads the history back as a new launch would; `:desktop:integrationReal` sees the same harness. `:desktop:e2e` can start the app's pieces as a process of its own (`KilledMidRun`, given the e2e classpath through the `osprey.e2e.classpath` property) and kill it, to prove what a crash leaves on disk.
- **Tests that kill the app (#79, #91, #124).** A test starts a child JVM of `:desktop:e2e` (`KilledMidRun`, `KilledMidMove`) that works up to the point to be killed, says `READY` and blocks (`blockAfterSaying`). `startUntilReady` waits for that line and returns the running process; the test kills it (`destroyForcibly`) and checks what a new launch sees: the History shows the run as Interrupted, or Reorg offers the leftover as a pair. A child that never says READY, within the timeout or before it ends, is destroyed and the start fails with the stage, the timeout and what the child said, so it cannot outlive the test. `StubChild` and `ChildProcessEndToEndTest` test that path, including a reader slower than the timeout and a child whose output is buffered. A small hook such as `onLine` is how a path no real child reaches is made testable.
- **Making a file fail, and testing a retry (#83).** A failure comes from a wrapper over the real file system (`FailsToMove`, `FailsToRemove`, `FailsToRename`, `FailsToStamp`, `FailsToCopy` in `ActionHarness`) or from `FaultyFileSystemRepository` in the `:core` test fixtures; a retry is tested by a second launch over the same history files, the way the History screen starts it, and by asserting that the retry run is linked to the first and that the files outside the failed run are untouched. The real-photo tests do the same on real jpg and heic fixtures.
- **A test must not depend on the order files are processed in.** Directory order is alphabetical on Windows and unspecified on the Linux runner: compare maps keyed by name, or sort first. A list compared in processing order passed locally and failed in CI (#79).
- **Tests first.** A new behavior starts with failing tests, shown failing for the right reason, then the implementation.
- **A `:desktop` test may run 2 minutes (#89).** Every `:desktop` test class extends `TimedTest`, which fails a test that runs longer than 120 s with `TestTimedOutException`, naming the test and the stack it was stuck in, instead of hanging the run. The slowest passing tests take about 26 s (the real-photo HEIC decoding of `integrationReal`), 18 s (`e2e`) and 17 s (`test`), so the limit has room for a slower CI runner. A class with a test that is slow on purpose raises its own limit, `class MyTest : TimedTest(limitSeconds = 300)`, chosen from the slowest passing run with room. A `TimedTestGuardTest` in each tier fails and lists any test class that forgets the base class. The rule is `SameThreadTimeout`, not JUnit's `Timeout`: `Timeout` starts every test in a new thread group, AWT gives each group its own event thread, and a Compose test then hung for good in 2 of 3 full runs of the `test` tier. A test that ignores the interrupt for 10 s after its limit is named on stderr and the test worker is halted, so a hang cannot block a run.
- **The system folder dialog (#172, #188).** `FolderPickerEndToEndTest` clicks the real buttons; `FolderDialogAnswer` answers the dialog through a PowerShell script (`answer-folder-dialog.ps1`), since Java cannot see inside a native window. It drives the Windows dialog only and is skipped elsewhere: the GTK dialog is checked by hand. The app receives its picker (`AppState.folderPicker`), so `FolderPickerButtonsTest` covers the same buttons on any machine.
- **Compose UI tests use the v2 APIs (#93)**: `androidx.compose.ui.test.v2.runComposeUiTest` and `androidx.compose.ui.test.junit4.v2.createAndroidComposeRule`; the old ones are deprecated. They run coroutines on a queued `StandardTestDispatcher`, as production does.
- **A gesture handler reads the transform when an event arrives, never a value copied at the last composition (#93).** A swipe delivered several pointer events between two compositions, each pan was added to the same stale transform and only the last step counted: `DetailLayerInstrumentedTest` failed in 16 of 20 runs on the CI emulator image (API 30) with the newer Compose and passes 20 of 20 now; the 67 instrumented tests pass three times in a row.
- **A test that is flaky after an update is measured, not retried (#93).** Run the class many times on the old and the new stack, bisect the library version, print what the app sees at the failure (the requested tile regions, the real exception of a refused move), and fix the cause. Never raise a limit or skip the test to pass.
- Every planner is also checked for idempotence: applying a plan and planning again must find nothing (see the generated mixes below, #129).
- Real-photo checks run on copies of a real library test set that is kept local and never committed or shared.
- **Real photos from a private repository (#76).** Tests that need photos a phone really produced (HEIC tile grids, bursts for Visual Dupes and Dedupe, rotated copies) read the private `Osprey-fixtures` repository, never this one: pushed files would stay in its history and in forks. `Photos` finds the folder through `FIXTURES_DIR`, else a sibling `Osprey-fixtures` clone; without it the tests skip with a message, and `REQUIRE_FIXTURES=1` (set by Push-CI) makes a missing folder fail. A guard test fails if a fixture keeps metadata beyond the orientation, or has a camera-style name; a new photo is scrubbed first (`tools/scrub_heic.py` in that repository). On the Android emulator the files are pushed to `/data/local/tmp/osprey-fixtures`. The videos in `mp4/` are the exception: they keep the camera's names and container times, since for a video those are what the tests compare (#84). Their guard is separate (#131): `Mp4Scrub` reads each clip's atoms and fails on a location, device or other tag, more than a video and an audio track, an unexpected atom, a body over 16 MB or device or GPS text in the index; beyond the standard atoms it allows only the `udta` encoder tag and WhatsApp's small `beam`. `FixtureScrubMp4Test` also lists the expected clips with their container times, and the clips named in the fixtures README must be the clips in the folder: a new clip goes in the table, the README and that list.
- **A test that depends on the machine's zone must hold in any zone (#84).** Take the expected branch from `ZoneId.systemDefault().rules.getOffset(instant)`, or build inputs that discriminate in every zone (two videos at the edges of a year for Reorg). A fixed `+5:45` name only fails to discriminate in Nepal. To run a test in another zone on the desktop, `JAVA_TOOL_OPTIONS=-Duser.timezone=<zone> ./gradlew --no-daemon <task> --rerun` (without `--rerun` an up-to-date task does not run); on the emulator, see [[Testing on Android]]. CI runs the unit tier on Asia/Kolkata (`.github/condor.yml`), and the coverage job runs the same tests again on UTC. To reproduce the CI zone: `JAVA_TOOL_OPTIONS=-Duser.timezone=Asia/Kolkata ./gradlew --no-daemon :core:test :app:testDebugUnitTest :desktop:test --rerun-tasks`.
- **An invariant over random mixes (#85).** When a rule has many interacting cases (names colliding with the library, with each other, with `__dupN` forms), add one seeded random test that checks the property that must always hold (no two files share a name, none overwrites the library) next to the named cases; its seed is fixed so a failure repeats. A line no test can reach, because the case it guards cannot happen with today's values, stays only with a comment saying why, and the PR says so; a mutant that survives is explained, never ignored.
- **An idempotence invariant over generated mixes (#129).** Every planner keeps one promise: apply a plan, plan again, and nothing is left to do, nothing new is unfixable, and no file is lost or overwritten (Standardize, Dates, Reorg). Two more hold between planners: Dates then Standardize and Standardize then Dates leave the same modified times, and Reorg gives a file the same year before and after Standardize. `PlannerIdempotenceTest` (`:core`, about 1 s) checks each over 300 mixes, and `GeneratedMixesIntegrationMockTest` (`:desktop:integrationMock`) checks it on real files for 5 seeds through the real controllers, job queue and history.

  ```
  seed -> MixGenerator -> mix (FileSpec: name + metadata)
                              |
            MixedFolder  <----+   fake file system + metadata reader
                 |
            property: plan, apply, plan, compare
            and: FileSpec.expectedDate() -> candidates -> what the planner gave
                 | fails
                 v
            shrink: drop one file, clear one file's metadata, repeat
                 |
                 v
            seed=N: <what differs>, the smallest mix, a replay line
  ```

  A mix has 2 to 10 files. Names cover every convention the name reader knows plus standardized names, `__dupN` copies, WhatsApp, epoch, undated, impossible and non-media names. A video's metadata is none, EXIF, an unset container (1904) or a container shot at the machine's offset, a few minutes off it, or any quarter hour from -12:00 to +14:00. The machine's zone is never changed: the shooting offset varies instead, which covers every relation to the zone the test runs in.

  **Reading a failing seed.** The first line names the seed and what differs (`renames planned again`, `contents`, `modified time of ...`). The list under it is the smallest mix that still fails, one `#id name  metadata` per file, and the metadata is what the reader would return (`Container(utc, offsetSeconds)` is a video shot where the clock was that many seconds ahead of UTC). Replay it with `GeneratedMixes.check(listOf(<seed>L)) { mix -> ... }` and the same body. Fix the planner or the name reader, never the seed or the generator. A seed that fails only on real files is usually a metadata registered on a path that was renamed or copied (the fake reader keys it by handle or path), or a file system that keeps names apart that another does not.

  **The date each file must get (#136).** Each generated file knows the date it stands for, and Dates, Reorg (the year) and Standardize (the time in the new name) are checked against it, before and after Standardize renamed the files, so a planner that gives every file the same wrong date, every run, fails. EXIF comes first, whatever the name says. A video container is shown on the machine, and wins when it is at the machine's own offset or the name holds no clock time. Without metadata, or with an unset container, the name's date is used (a date-only name reads as midnight, an epoch name as an instant on the machine), or the file is undated: Dates lists it unfixable and Reorg does not file it. A video at another offset under a name with a clock time must get the container's time or the name's time; which of the two is #84's rule and its named tests, and any third value fails. A date mismatch prints `Dates time X, expected one of [A, B]`: read the candidates first. Change `FileSpec.expectedDate()` only when it contradicts [[Date Resolution]], never to make a planner pass.

  What it proves: removing the standardized pattern from the name reader, or the collision check from Standardize (the two defects of #84), turns it red, and so does a time written an hour late, or a source read in the wrong order. What it does not: which of the two dates is right for a video at another offset (the named tests of #84); real clips through the real metadata reader.
- **Names that differ only by case (#132).** Every planner and the Trash compare names ignoring case, on every platform (`TakenNames`), so a library stays portable. Tests use `FakeFileSystemRepository(ignoreCase = true)`; on real files they probe the folder (`ignoresCase`) and only what the repository refuses depends on the probe. Two generated invariants meet such names: Standardize with extensions in capitals, decided per file so that a shrunk mix keeps its names, and Reorg with a twin of every file in another folder.
- **Only `:desktop:e2e` runs on the Windows runner.** Every other desktop tier runs on Linux in CI, so behaviour that only Windows shows needs an end-to-end test (#132).
- **A Linux check of HEIC needs an ffmpeg as new as CI's** (#141). CI runs Ubuntu 26.04 with ffmpeg 8.0.1; ffmpeg 6.1 (Ubuntu 24.04) does not decode the real HEIC photos, so run that tier in an `ubuntu:26.04` container.
- **A Linux test container needs `docker run --init`** (#87). Without it, a killed grandchild process stays as a zombie, looks alive, and the tests that check it ended fail.
- Throwaway validation code is reverted before committing.
- A test that pins behaviour which already worked cannot be shown failing first; say so in the pull request instead of pretending. Instead, check it by **breaking the code it covers** (a mutation: drop a line, change a constant, swap an argument) and seeing the test fail; a mutation that survives means the test is too weak, so strengthen it and run the mutations again. Done by script at each step of #79, on the emulator too for the Android tests.

How a test that kills the app works (#79, #91, #124):

```mermaid
sequenceDiagram
    participant T as Test (JVM 1)
    participant C as Child app process (JVM 2)
    participant H as Files and History on disk
    T->>C: startUntilReady(command, stage, timeout)
    C->>H: works (scan, copy, move) up to the point to kill it at
    C-->>T: says READY, then blocks (blockAfterSaying)
    alt READY on a line of its own within the timeout
        T->>C: destroyForcibly()
        T->>H: a new launch opens the History
        H-->>T: the run is Interrupted, or Reorg offers the pair
    else no READY (hung, or ended first)
        T->>C: destroyForcibly(), wait, read what it said
        T-->>T: AssertionError(stage, timeout, what it said)
    end
```

## Coverage (#46)

Kover measures line and branch coverage. Two numbers matter, and they are enforced differently.

| Module | Measured | Enforced by |
|--------|----------|-------------|
| `:core` | 100% lines (2649/2649), 100% branches (1743/1743) | `:core:koverVerify`: two rules at 100, no exclusions. A new decision in `:core` needs the test that asserts it, or the build fails. |
| `:desktop` | Counted in the merged figure only, outside its Compose screens (its classes share packages with `:core` there, so no exact figure of its own) | The merged threshold below. No rule of its own. |
| `:controllers` | Counted in the merged figure only | The merged threshold below. No rule of its own: the 100% rule is `:core`'s. |
| `:app` | Counted in the merged figure only, outside its Compose screens | The merged threshold below. The app state and the settings codec are tested on the JVM; what is left is device-only (see below). |
| Merged | 89% (3955/4458) measured locally after #87 (3509/3996 after #91, 3319/3764 after #93, 3394/3873 after #79; the CI runner matches locally) | `coverage-threshold: 75` in `push-ci.yml`, line coverage only. The runner installs ffmpeg (`.github/tools/ffmpeg.sh`, named in `.github/condor.yml`), so the ffmpeg-based reader tests run there as they do locally. Raise the threshold as glue gets tests. |

How it is wired: Kover 0.9 keeps the name `debug` for the Android variant, which holds neither `:core` nor `:desktop`, so the four modules each declare a `merged` variant (`:core`, `:controllers` and `:desktop` add their `jvm` variant, `:app` adds `debug` and the dependencies' `jvm`). `push-ci.yml` names that report to Condor's coverage job: `coverage-report-tasks: '["koverXmlReportMerged", "koverHtmlReportMerged"]'` and `coverage-xml-path: app/build/reports/kover/reportMerged.xml` (Condor#27, #99). Kover writes `reportMerged.xml` and `htmlMerged/` itself; the old bridge that disguised the merged report as `reportDebug.xml` is gone, and so is the Android-only `reportDebugOnly.xml`. `koverXmlReportMerged` depends on `:core:koverVerify` (`app/build.gradle.kts`), so the `:core` rule is enforced in CI without a change to Condor (`pre-test-command` is not an option: it is also passed to every tier job); a Gradle dry run lists it before the report task. A bad value stops the first job with the input and the rule, and a missing report names the path and the XML files found next to it. The merged report holds `:app` plus `:core`, `:controllers` and `:desktop`. Read its line total after any Kover or Android Gradle Plugin update: a report that lost a module still builds and only the threshold notices (#93: 47% instead of 88%).

```mermaid
flowchart LR
    subgraph M["Kover variant merged"]
        C[":core jvm"]
        D[":desktop jvm"]
        A[":app debug + jvm"]
    end
    C --> R
    D --> R
    A --> R
    R["koverXmlReportMerged"] -->|"runs first"| V[":core:koverVerify, 100% line and branch"]
    R --> X["app/build/reports/kover/reportMerged.xml"]
    H["koverHtmlReportMerged"] --> U["htmlMerged/, uploaded as artifact"]
    X --> K["Condor check-coverage: line total against threshold 75"]
    P["push-ci.yml: coverage-report-tasks, coverage-xml-path"] -.->|"names"| R
```

Deliberately outside the merged report, and why:

- **Compose screens** (`android.ui`, `desktop.ui`, `ComposableSingletons*`, `MainActivity*`, `MainKt*`): tested headless on the desktop with `ui-test-junit4` (`runComposeUiTest`, no real window: `CloseGuard`, the History screens, the sidebar, the whole app over temp folders) and on Android by `:app-instrumented` (the viewer's gestures, the drawer, the History screens, the whole shell with the system Back button). A real window and a real phone are still checked by hand at the end of an issue.
- **Device-only Android code** is still in the report but cannot be reached by JVM tests: `AndroidFileSystemRepository`, `AndroidFileTransfer`, the metadata readers, `AndroidSettingsStore`'s thin shell over preferences, and the job service (`JobService`, `JobNotifications`, `OspreyApplication`). The instrumented tests cover the first ones but Kover does not count them; the service was checked on the emulator and on a real phone.
- **Paths that need a race or a missing tool**: `DesktopFileTransfer`'s lost-race catch and the `ffmpeg`/`ffprobe` failure paths.

Rules that keep `:core` at 100%:

- A branch no input can reach is removed, not excluded. Dead safe-calls, impossible checks and exhaustive `when` arms that can never fail are rewritten. Do not add an annotation or a Kover filter to get past the gate.
- A file system error is turned into a failure by `failureReason` (`filesystem/`), never by a new copy of the catch block.
- A test for a file system failure uses `FaultyFileSystemRepository`, a delegating test double whose `copyTo`, `move` and `deleteEmptyFolder` can be made to throw.
- A test over an enum asserts a result for every value, so adding a value without handling it fails.
- Android logic that has to be tested on the JVM lives in a class with no Android type in it (`SettingsCodec`), with the platform call passed in. The `:app` unit tests get a real `org.json` through `testImplementation(libs.json)`.

Rules for jobs (#50):

- Every `plan()` and `apply()` takes a `JobControl` (default `NoJobControl`) and loops through `forEachUntilStopped`; a new action does not keep a progress or stop flag of its own.
- A stop is asked for between two items, never inside one, and a test per planner pins that a stopped run leaves the rest untouched and that a new scan finds exactly the remainder.
- Test doubles shared by several modules (`FakeFileSystemRepository`, `FakeMediaMetadataReader`, `FaultyFileSystemRepository`) live in `:core`'s test fixtures (`java-test-fixtures`), excluded from its Kover report. A controller test that needs a job runs on a queue whose scope is `Dispatchers.Unconfined`, so the job has run when `enqueue` returns.
- Text and numbers shown by a notification or the taskbar are decided in `:core` and tested there; the platform code only draws them.
- A UI change is checked on the real window or device with screenshots (cropped to the app, synthetic files only): the desktop state was rebuilt at the end of a job and nothing but the window showed it. Since #56 a test also reads the Compose state touched while the state starts, but the screenshots stay the check for the rest.

On the CI emulator, `E2E (android)` runs the instrumented tests in two shards, with none skipped (157 tests at #132, none `@Ignore`d). The tests that need a folder grant take it from the system picker (`SafGrant`, driven with UI Automator through the app's own Add folder button) when the run passes `grantViaPicker=1`, which Push-CI sets through `android-instrumentation-arguments` (#72); on a phone they reuse the grant already given to the app, or take a new one the same way, and with neither they skip. On an emulator, `adb shell am instrument -w -e grantViaPicker 1 ...` does the same. The picker is driven by resource ids, never by labels, so the phone's language does not matter (#97). The helper finds the picker through the shell, because the app's own package manager does not see it on recent Android, and it removes its `osprey_instrumented_*` folder and grant before each picker flow and when the run ends, through `OspreyInstrumentationRunner`: run by hand with `app.osprey.instrumented/app.osprey.android.OspreyInstrumentationRunner`, a phone's own grant is never touched. To count skipped tests, run with `am instrument -r` and look for status `-4` (a skipped assumption reports as passed otherwise). The CI image is the plain AOSP one, whose picker is another app than the Google one, with the same ids: reproduce a CI failure on the `dev30_default_x86_64_Pixel_4` device Gradle creates, with the same `numShards` and `shardIndex` arguments.

Instrumented Compose tests wait for the photo node (its content description), never for the zoom readout: "100%" is shown before the photo exists, and a gesture sent then is lost (#75). `ViewerGesturesInstrumentedTest`'s fake reader sleeps 1 s in `decodeFrame`, so a test that does not wait fails every time. A pixel wait that times out reports the last colour read. On a phone, wake the screen before each run (`input keyevent KEYCODE_WAKEUP`): on battery it times out mid-run and the activity does not launch ("No compose hierarchies found"). Notification tests read the system's notifications and `dumpsys`, hold their jobs until the service shows them, and run on the phone inside a work profile; see [[Testing on Android]].

## The local gate

Run before every commit, and it must be fully green:

```
./gradlew build detekt :core:test :controllers:test :core:integrationMock :core:integrationReal \
  :app:testDebugUnitTest :desktop:test :desktop:integrationMock :desktop:integrationReal :desktop:e2e \
  :core:koverVerify koverXmlReportMerged :app-instrumented:assembleDebug
```

`detekt` runs on `:app`, `:app-instrumented`, `:controllers`, `:core`, `:desktop` and the root project's scripts (#107); Condor's Kotlin Quality job runs the same `./gradlew detekt`. Condor's ktlint and TODO scan read the folders named by `source-dirs` in `push-ci.yml` (Condor#48, v2.2.0, #199): `core/src controllers/src desktop/src app/src`. ktlint has no `.editorconfig` here and is non-blocking (it comments on changed lines only): it reported 523 findings over the four folders when first run, mostly argument-list-wrapping and import-ordering.

On Windows, if it runs in the background, redirect its output to a file rather than piping it, or a detached Gradle daemon can hold the pipe open.

If a dependency is added, regenerate `gradle/verification-metadata.xml` with a clean `GRADLE_USER_HOME` so Linux-only artifacts are included.

## Android verification

Android changes are checked on the `dev30` API 30 emulator (the CI one) with a real folder grant, then on the phone inside the Test DPC work profile (see [[Testing on Android]]), driving the UI with exact `uiautomator` bounds instead of guessed coordinates, and the result is compared against the files on the device. How to start that emulator by hand on Windows is in [[Testing on Android]].

## Per-issue workflow

1. Read the issue and what it names as precedent.
2. Settle the open product decisions with the owner before coding, with a recommendation for each.
3. Plan, tests first, implement, full gate.
4. Pull request, watch CI to green.
5. After merge: append a "Resolution note" to the issue body, post one product-voiced and one technical comment, and confirm the issue is closed.

## CI

Push-CI, PR-CI and CD are Condor's shared Kotlin pipelines: see [[Architecture]]. PR-CI runs on the pull request and checks the title format and scans for secrets; there is no context check, since the context lives in this wiki. The end-to-end checks are listed per environment in `push-ci.yml`.

The title (and every commit message) is `#N: type: description`, with a type from `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, `perf`. `ci` is not one of them: a CI change is `chore`. Editing a title re-runs the title check.

## Forks and the real photos

A fork has no access to `Osprey-fixtures`, so the tests that read it skip and everything else runs. To run them anyway, make your own private repository with `heic/`, `jpg/` and `png/` folders of photos scrubbed of everything but the orientation (the guard test says what is left), and point `FIXTURES_DIR` at a clone of it.

Push-CI in a fork cannot read the original repository, and with `require-fixtures: true` it fails at the fixtures step on purpose. Either drop `fixtures-repo`, `require-fixtures`, `fixtures-environment` and `android-fixtures-device-path` from `push-ci.yml`, or point `fixtures-repo` at your own private repository: add a read-only deploy key to it, store the private half as a repository secret named `FIXTURES_DEPLOY_KEY`, and create a `fixtures` Environment whose branch rules allow your branches. Condor's README, section Private fixtures, has the steps.

## Project tracking

- Backlog and status: [GitHub Issues](https://github.com/TomasGC/Osprey/issues) and the [project board](https://github.com/users/TomasGC/projects/13).
- Sequencing: [[Roadmap]].

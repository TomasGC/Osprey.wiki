# Development Conventions

## Commit format

`#N: type: description`, for example `#38: feat: move Dedupe and Visual Dupes files to Trash`. Types: feat, fix, refactor, test, docs, chore, style, perf. Always prefix with the GitHub issue number, `docs` commits included: the commit-message check rejects a `docs:` commit without one (the only exception is a commit that touches `kanban.md`). Matches the sibling Kotlin projects (Otter, Anglerfish).

## Branch naming

`feature/N-description` or `bugfix/N-description` (no `#`), enforced by Condor's branch-name check on every push. One issue, one branch, one pull request titled like the commit.

## Module naming

`:core`, `:desktop`, `:app`: not `:android`. Condor's shared APK-build and coverage workflows hardcode `app/` output paths, so the Android module has to be named `:app`.

## Code style

- Kotlin, one class or interface per file; detekt enforces the rest (for example, a file named after its single top-level class, no loop with more than one `break` or `continue`).
- `:core` holds zero Android or Desktop imports: see [[Architecture]].
- No hardcoded values: named constants or config.
- The contract of every `FileSystemRepository` and `MediaMetadataReader` method (what `list` returns for a missing folder, whether `move` overwrites) is documented with KDoc.
- A planner has the shape plan, describe, apply, and never touches the disk while planning.

## Testing

- `:core` has `test`, `integrationMock` and `integrationReal` suites; `:desktop` has the same three; `:app` has `testDebugUnitTest`. `:app-instrumented` holds the Android instrumented tests (Compose test rule and real touch input, pinch included), and `:desktop:e2e` runs the real desktop app headless on a temp library; end-to-end runs are never part of the coverage figure. In CI each environment is its own check, declared in `push-ci.yml` as `app-environments` (Condor#23, #64): `E2E (android)` runs `:app-instrumented:connectedDebugAndroidTest` on the emulator in two shards, `E2E (windows)` and `E2E (linux)` run `:desktop:e2e`; each shows its passed, failed and skipped tests.
- Every `:core` planner is tested against the in-memory fakes, never the real implementations.
- Real file-system and media behavior is covered by `:desktop`'s own real tier and by manual checks on the Android emulator.
- **Tests first.** A new behavior starts with failing tests, shown failing for the right reason, then the implementation.
- Every planner is also checked for idempotence: applying a plan and planning again must find nothing.
- Real-photo checks run on copies of a real library test set that is kept local and never committed or shared.
- Throwaway validation code is reverted before committing.
- A test that pins behaviour which already worked cannot be shown failing first; say so in the pull request instead of pretending.

## Coverage (#46)

Kover measures line and branch coverage. Two numbers matter, and they are enforced differently.

| Module | Measured | Enforced by |
|--------|----------|-------------|
| `:core` | 100% lines (1041/1041), 100% branches | `:core:koverVerify`: two rules at 100, no exclusions. A new decision in `:core` needs the test that asserts it, or the build fails. |
| `:desktop` | 84% of lines outside its Compose screens (482/574) | The merged threshold below. No rule of its own. |
| `:app` | 49% of lines outside its Compose screens (320/656) | The merged threshold below. The controllers, the app state and the settings codec are tested on the JVM; what is left is device-only (see below). |
| Merged | 81% locally (1843/2271), 79% on the CI runner (1813/2271) | `coverage-threshold: 75` in `push-ci.yml`, line coverage only. The runner skips the ffmpeg-based reader tests, hence the gap. Raise the threshold as glue gets tests. |

How it is wired: Condor's coverage job runs the three test tiers and then `koverXmlReportDebug`, so `:app:koverXmlReportDebug` depends on `:core:koverVerify`. That enforces the `:core` rule in CI without a change to Condor (`pre-test-command` is not an option: it is also passed to every tier job). The merged report is the one Condor reads: `:app` plus `:core` and `:desktop`.

Deliberately outside the merged report, and why:

- **Compose screens** (`android.ui`, `desktop.ui`, `ComposableSingletons*`, `MainActivity*`, `MainKt*`): checked by hand on the emulator and the desktop. A desktop dialog with logic of its own (`CloseGuard`) is also tested headless with `compose.desktop.uiTestJUnit4` (`runComposeUiTest`, no real window); the Android viewer's gestures are tested on a device by `:app-instrumented`.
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

On the CI emulator, `E2E (android)` runs the instrumented tests in two shards. The tests that need a persisted folder grant skip there (10 of 33 at #64); they run on the phone and on a prepared emulator with `adb shell am instrument`, and the summary shows skipped on purpose so the gap stays visible.

## The local gate

Run before every commit, and it must be fully green:

```
./gradlew build detekt :core:test :core:integrationMock :core:integrationReal \
  :app:testDebugUnitTest :desktop:test :desktop:integrationMock :desktop:integrationReal :desktop:e2e \
  :core:koverVerify koverXmlReportDebug :app-instrumented:assembleDebug
```

On Windows, if it runs in the background, redirect its output to a file rather than piping it, or a detached Gradle daemon can hold the pipe open.

If a dependency is added, regenerate `gradle/verification-metadata.xml` with a clean `GRADLE_USER_HOME` so Linux-only artifacts are included.

## Android verification

Android changes are checked on the API 34 emulator with a real folder grant, driving the UI with exact `uiautomator` bounds instead of guessed coordinates, and the result is compared against the files on the device.

## Per-issue workflow

1. Read the issue and what it names as precedent.
2. Settle the open product decisions with the owner before coding, with a recommendation for each.
3. Plan, tests first, implement, full gate.
4. Pull request, watch CI to green.
5. After merge: append a "Resolution note" to the issue body, post one product-voiced and one technical comment, and confirm the issue is closed.

## CI

Push-CI, PR-CI and CD are Condor's shared Kotlin pipelines: see [[Architecture]]. PR-CI runs on the pull request and checks the title format and scans for secrets; there is no context check, since the context lives in this wiki. The end-to-end checks are listed per environment in `push-ci.yml`.

The title (and every commit message) is `#N: type: description`, with a type from `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `style`, `perf`. `ci` is not one of them: a CI change is `chore`. Editing a title re-runs the title check.

## Project tracking

- Backlog and status: [GitHub Issues](https://github.com/TomasGC/Osprey/issues) and the [project board](https://github.com/users/TomasGC/projects/13).
- Sequencing: [[Roadmap]].

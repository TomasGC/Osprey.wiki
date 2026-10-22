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

- `:core` has `test`, `integrationMock` and `integrationReal` suites; `:desktop` has the same three; `:app` has `testDebugUnitTest`. Android instrumented tests are skipped in CI.
- Every `:core` planner is tested against the in-memory fakes, never the real implementations.
- Real file-system and media behavior is covered by `:desktop`'s own real tier and by manual checks on the Android emulator.
- **Tests first.** A new behavior starts with failing tests, shown failing for the right reason, then the implementation.
- Every planner is also checked for idempotence: applying a plan and planning again must find nothing.
- Real-photo checks run on copies of a real library test set that is kept local and never committed or shared.
- Throwaway validation code is reverted before committing.

## The local gate

Run before every commit, and it must be fully green:

```
./gradlew build detekt :core:test :core:integrationMock :core:integrationReal \
  :app:testDebugUnitTest :desktop:test :desktop:integrationMock :desktop:integrationReal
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

Push-CI, PR-CI and CD are Condor's shared Kotlin pipelines: see [[Architecture]]. PR-CI checks the title format and scans for secrets.

## Project tracking

- Backlog and status: [GitHub Issues](https://github.com/TomasGC/Osprey/issues) and the [project board](https://github.com/users/TomasGC/projects/13).
- Sequencing: [[Roadmap]].

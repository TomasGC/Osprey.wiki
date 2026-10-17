# Development Conventions

## Commit format

`#N: type: description`, e.g. `#2: feat: add FileSystemRepository fake`. Types: feat, fix, refactor, test, docs, chore, style, perf. Always prefix with the GitHub issue number, except `docs` commits, which never carry one. Matches the sibling Kotlin projects (Otter, Anglerfish) for consistency across this org.

## Branch naming

`feature/N-description` or `bugfix/N-description` (no `#`) — enforced by Condor's branch-name validation check on every push.

## Module naming

`:core`, `:desktop`, `:app` — not `:android`. Condor's shared `kotlin-build-apk.yml` and `kotlin-coverage.yml` hardcode `app/` output paths rather than parameterizing by module name, so the Android app module has to be named `:app` for CI to pass, matching Otter and Anglerfish's own naming.

## Code style

- Kotlin, one class/interface per file.
- `:core` holds zero Android/Desktop imports — see [[Architecture]].
- No hardcoded values — named constants or config.
- Every `FileSystemRepository`/`MediaMetadataReader` method's contract (what "list" returns for a non-existent folder, whether rename overwrites, etc.) is documented with KDoc, carried over explicitly from the Python POC's `plan_X` functions rather than re-derived.

## Testing

- `:core` has `test`/`integrationMock`/`integrationReal` JVM test suites from #1 onward; later issues add sources, not build wiring.
- Every `:core` planner is tested against in-memory fakes of `FileSystemRepository`/`MediaMetadataReader` (#2), never the real desktop/Android implementation.
- Real file-system/SAF/ffmpeg behavior is covered by `:desktop`'s and `:app`'s own implementation issues (#10, #13), not by `:core`'s tests.
- All tests must pass before a commit lands.

## CI

Push-CI/PR-CI/CD wired to Condor's shared Kotlin pipelines (same pattern as Otter/Anglerfish) — see [[Architecture]] for what each tier runs.

## Project tracking

- Backlog and status: [GitHub Issues](https://github.com/TomasGC/Osprey/issues) + [project board](https://github.com/users/TomasGC/projects/13).
- The Python POC (same repo, `Python-POC/`) is the spec/oracle every port issue works against, not code being carried forward — see [[Architecture]].

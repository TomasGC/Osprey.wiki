# Architecture

## Module layout

Plain `kotlin("jvm")` core, one app module per platform — the same shape this org already ships twice (Anglerfish's DNS/NAT core, Raven), not Kotlin Multiplatform with `expect`/`actual`.

```
:core      Business logic only. Zero Android/Desktop imports. "What should happen,"
           never "how to touch the OS." Depends on nothing platform-specific.
:desktop   Compose Desktop app. Real FileSystemRepository/MediaMetadataReader for
           plain Windows/Unix paths.
:app       Compose Android app. Real FileSystemRepository/MediaMetadataReader for
           Android's scoped storage (SAF).
```

`:desktop` and `:app` both depend on `:core`; `:core` depends on neither. (Named `:app`, not `:android` — see [[Development Conventions]] for why.)

## The two interfaces every action needs

Every one of the six actions in [[Product Requirements]] needs to answer "what files exist, what's their timestamp/EXIF/video metadata, how do I rename/move them" — on two very different storage models. Two interfaces, defined in `:core`, with no implementation there:

- **`FileSystemRepository`** — list entries in a folder, rename, move, read/write timestamps, read raw bytes (for hashing).
- **`MediaMetadataReader`** — EXIF datetime, video-container creation-time, decode an image (or a video frame) into a plain pixel buffer for perceptual hashing.

`:core` never sees a `java.nio.file.Path` or a SAF `Uri`/`DocumentFile` — only these interfaces. That's deliberate: Android's real implementation won't have a `Path` for an arbitrary user-picked folder in general, so keeping `:core` on an interface means that distinction never leaks into planning logic. In-memory fake implementations of both, in `:core`'s own test sources, back every planner's unit tests from here on.

This is the same dependency-inversion shape Anglerfish already ships (`BlocklistRepository`/`AppRepository` interfaces in `:core`, real implementations kept in `:app`, deliberately excluded from `:core`'s coverage gate because OS/network glue isn't meaningfully unit-testable).

## Android's open question: SAF

Android's scoped storage means a user-picked folder outside app-private storage typically comes back as a SAF tree URI + `DocumentFile`, not a raw path — the exact thing every `:core` planner assumes it can get via `FileSystemRepository`. A dedicated spike answers, against a real device: whether SAF operations cover everything the interface needs at acceptable performance for hundreds of files, whether a real path is ever recoverable from a SAF tree, and whether `ffmpeg-kit-android` needs a real path or can consume a `Uri` directly. If the answer forces an interface shape change (e.g. an opaque handle instead of a path-like value), that's a tracked follow-up on the interface issue, not a silent reinterpretation later — see [[Roadmap]].

## CI

Wired to this org's shared Condor Gradle pipelines (`push-ci.yml`, `pr-ci.yml`, `cd.yml`), the same pattern as Otter and Anglerfish: validation + lint (detekt, ktlint, Android Lint, OSV dependency scan, secret scan) beside a chained unit → integration-mock → integration-real tier, then APK build + size gate and a merged Kover coverage gate. `:core` carries `test`/`integrationMock`/`integrationReal` JVM test suites from the start so later issues only add sources, never touch build wiring.

## Explicitly not a continuation of the Python POC

The Python app (same repo, `Python-POC/`) is the spec and oracle for behavior — every action's validated rules (copy-suffix cutoff, date priority order, burst-frame handling) carry over exactly — but it is not code being wrapped or ported line-for-line. The Kotlin build is a fresh implementation treated as a re-platform of a proven design, not a port, specifically so Python-specific shortcuts (e.g. pywin32 for Windows Created-time) get replaced by whatever the native target actually offers (e.g. desktop's `BasicFileAttributeView`) instead of carried along out of inertia.

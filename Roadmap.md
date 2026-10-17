# Roadmap

Tracked as [GitHub Issues](https://github.com/TomasGC/Osprey/issues) and the [project board](https://github.com/users/TomasGC/projects/13). Each issue is written with product rationale, an architecture decision, an implementation plan, and a definition of done — this page is the sequencing, not a restatement of each issue's content.

## #1 — Scaffold ✅ done

`:core`/`:desktop`/`:app` Gradle modules, CI wired to Condor. See [[Architecture]].

## #2 — Core interfaces

`FileSystemRepository`/`MediaMetadataReader`, defined in `:core` with in-memory fakes, no real implementation yet. Everything else in `:core` depends on this landing first.

## #9 — Android SAF feasibility spike (parallel with #3-8)

The highest-uncertainty item in the backlog, run alongside the `:core` ports rather than after them, specifically because its answer may force a shape change on #2's interfaces before more code builds on top of them. Time-boxed, throwaway code, output is a decision document.

## #3-8 — Port the six actions into `:core`

Each ports one action from the Python POC (treated as spec/oracle, not code to carry forward — see [[Architecture]]), against `FileSystemRepository`/`MediaMetadataReader`'s fakes:

- #3 Flatten
- #4 Rename
- #5 Dedupe
- #6 Dates
- #7 Standardize
- #8 Visual Dupes (highest-value, highest-risk: perceptual hash, burst-frame handling)

## #10 — Desktop: real `FileSystemRepository`/`MediaMetadataReader`

Plain Windows/Unix paths. Desktop goes first because it's the platform that already works today (the POC) — this is what proves the Kotlin rework end-to-end before Android-specific complexity enters the picture.

## #11 — Desktop: UI shell + simple actions

The first point in the rework where someone can actually open Osprey-in-Kotlin and clean up a real folder. Scoped to the five non-review actions (Flatten/Rename/Dedupe/Dates/Standardize); Visual Dupes' heavier UI is split out to #12 so this ships sooner.

## #12 — Desktop: Visual Dupes UI

Grid, lightbox, burst-set badges, stats chips — ports the POC's already-validated, already-redesigned screen as-is. Review-before-apply, never auto-applied.

## #13 — Android: real `FileSystemRepository`/`MediaMetadataReader`

Turns #9's findings into a real implementation. Everything upstream (the whole `:core` port) was designed so this is the *only* place Android's storage model has to be dealt with.

## #14 — Android: Compose UI for all actions

The payoff for the whole Android track: an installable app running the same six actions against a real camera roll / synced folder, mobile-adapted layout, same scan → review → apply mental model as desktop.

## #15 — Retire the Python POC

Once Kotlin desktop is confirmed at parity, the POC (`Python-POC/`) is a deliberate, confirmed cutover — not left around as a "safety net" that's actually just two implementations to maintain.

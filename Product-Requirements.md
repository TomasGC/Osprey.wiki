# Product Requirements

## Problem

A photo/video library accumulated over 10+ years of camera dumps, phone syncs, and app forwards ends up with nested date folders, sync-tool copy-suffix noise ("photo (2).jpg"), byte-identical duplicates, visually-identical-but-different-bytes duplicates (recompression, re-export, cross-device forwards), timestamps scrambled by sync/forwarding, and inconsistent camera/screenshot/app filenames. Osprey is a six-action cleanup pipeline for exactly this, validated against a real multi-year library before any of it is trusted.

## The six actions (all proven in the Python POC)

1. **Flatten** — collapse nested `<year>/<month>/[<day>]/files` folders into the year folder. Handles the one real collision case: two subfolders producing the same destination filename.
2. **Rename** — strip sync/OS copy-suffix noise ("photo (2).jpg", "photo - Copy.jpg", "photo_1.jpg"), while deliberately leaving multi-digit underscore suffixes alone (`_12`, `DSC_0067`) because those are real camera/sequence filenames, not copy markers.
3. **Dedupe** — remove byte-identical duplicates. The safest, highest-confidence action in the tool; never touches anything already parked in `TODELETE`.
4. **Dates** — fix scrambled timestamps, in priority order: EXIF, then video-container metadata, then a date parsed from the filename. That priority order is a product decision, validated by hand against a real library (idempotent re-run, zero mismatches on a 207-file sample).
5. **Standardize** — rename every file to `IMG_YYYY-MM-DD_HH-MM-SS` / `VID_...`, resolving its own date independently of whether Dates has already run.
6. **Visual Dupes** — find same-photo-different-bytes duplicates (perceptual hash) that byte-hash dedup can never catch, including recompression and cross-date forwards. Burst-mode frames (visually near-identical, but N distinct real shots) are explicitly recognized and excluded from being treated as duplicates of each other. Always review-before-apply, never auto-applied — perceptual similarity can still be wrong (e.g. an annotated photo vs. its clean original).

Only Visual Dupes requires manual per-group review; the other five run scan → dry-run count → apply.

## Platforms

- **Desktop** (Windows/Unix) — where the product already works today (Python POC); the Kotlin rework proves end-to-end viability here first, before Android-specific complexity (scoped storage, bundled ffmpeg) enters the picture.
- **Android** — the platform the Python/pywebview build structurally cannot reach at all. Storage access goes through Android's Storage Access Framework (SAF) rather than raw file paths; see [[Architecture]].

## Explicitly out of scope

- No cloud sync, no account, no server — fully local to the device/library being cleaned.
- No automatic application of anything perceptual (Visual Dupes) — always scan → review → apply.
- No reinterpretation of the POC's validated behavior during the rework — every `:core` port issue treats the Python POC as the spec/oracle, not as a starting point to redesign from.

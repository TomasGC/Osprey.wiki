# Flatten

Collapses nested date folders into the year folder, so every file sits directly in `<year>/`.

**Runs on:** the selected year folder. **Status:** shipped on desktop and Android.

## What it does

- Every file in every subfolder (`06/`, `06/15/`, ...) moves up into the year folder.
- The now-empty subfolders are removed, deepest first. A folder that gained a file after the scan is left in place and logged.
- A name collision (two subfolders producing the same file name, or a name already in the year folder) gets a `__flatN` suffix; nothing is overwritten.
- Names that differ only by case collide too (#132): of `06/a.jpg` and `07/A.JPG` one keeps its name and the other gets `__flatN`; which one depends on the order the file system lists the subfolders in.

## Log lines

`FLATTEN 06/a.jpg -> a.jpg`, with `(renamed, name collision)` appended when a suffix was needed.

## Notes

- Suggested first step in the order: [[Reorg|Action Reorg]], Flatten, Rename, Dedupe, Visual Dupes, Dates, Standardize.
- Idempotent: once flat, a second scan finds nothing.

_Screenshots and a short clip will be added once the app is finished._

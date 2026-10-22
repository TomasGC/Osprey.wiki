# Standardize

Renames every image and video to a uniform `IMG_YYYY-MM-DD_HH-MM-SS` or `VID_YYYY-MM-DD_HH-MM-SS` name built from its capture date.

**Runs on:** the selected year folder. **Status:** shipped on desktop and Android.

## What it does

- Resolves each file's own date with the shared [[date resolution|Date Resolution]], independently of whether Dates has already run.
- Images get the `IMG_` prefix, videos `VID_`; the original extension is kept. Files that are neither are skipped silently.
- A file that cannot be dated is listed as unfixable and left alone. An already-standardized name is a silent no-op.
- A name collision gets a `__dupN` suffix, numbered from 2 (a quirk carried over from the original Python on purpose).
- Subfolders, including `Trash`, are never touched.

## Known follow-up

A video shot in another timezone keeps the right instant but shows Paris wall-clock in its name. A later change will prefer the file name's local time when it matches the container instant within two minutes at a whole-timezone offset.

## Notes

- Idempotent: once standardized, a second scan finds nothing.

_Screenshots and a short clip will be added once the app is finished._

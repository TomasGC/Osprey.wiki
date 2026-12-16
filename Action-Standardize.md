# Standardize

Renames every image and video to a uniform `IMG_YYYY-MM-DD_HH-MM-SS` or `VID_YYYY-MM-DD_HH-MM-SS` name built from its capture date.

**Runs on:** the selected year folder. **Status:** shipped on desktop and Android.

## What it does

- Resolves each file's own date with the shared [[date resolution|Date Resolution]], independently of whether Dates has already run.
- A video shot in another timezone is named after the time in its file name when that equals the container's instant at a real UTC offset (see [[date resolution|Date Resolution]]); the log says `FILENAME`.
- Images get the `IMG_` prefix, videos `VID_`; the original extension is kept. Files that are neither are skipped silently.
- A file that cannot be dated is listed as unfixable and left alone. An already-standardized name is a silent no-op: Standardize reads back its own names, so a file with no metadata (or a WhatsApp clip) renamed once is not reported unfixable the next time.
- A file that gives no date from inside and whose first bytes cannot be read is listed as `UNREADABLE` and keeps its name, which stays taken. The History records it as Failed, "could not be read".
- A video whose date cannot be read keeps its name: `NO FFPROBE name` when `ffprobe` cannot be found, `UNREADABLE` when it cannot read that video (#194, see [[Dates|Action Dates]]).
- A damaged photo or video is listed as `UNREADABLE` too (#209, see [[date resolution|Date Resolution]]).
- A name collision gets a `__dupN` suffix, numbered from 2 (a quirk carried over from the original Python on purpose). A file that already carries its own `__dupN` is left alone, so a second run does not move it to the next number.
- Names that differ only by case are one name (#132): `a.PNG` and `b.png` taken the same second give `IMG_..._15-26-02.PNG` and `IMG_..._15-26-02__dup2.png`. A file whose own name differs from its standard name only by case (`img_...`) is renamed to it.
- Subfolders, including `Trash`, are never touched.

## Notes

- Idempotent: once standardized, a second scan finds nothing, for videos shot in another timezone, collision names and files with no metadata too.

_Screenshots and a short clip will be added once the app is finished._

# Dates

Sets each file's timestamps from its best known capture date, so gallery apps sort the library correctly.

**Runs on:** the selected year folder. **Status:** shipped on desktop; **scan-only on Android** (see [[Android Platform|Android Platform]]).

## What it does

- The date comes from the shared [[date resolution|Date Resolution]]: EXIF, then video container metadata, then a date parsed from the file name.
- A video shot in another timezone gets the time in its file name as its modified time (see date resolution), the same time Standardize puts in its name. A photo or clip renamed by Standardize with no metadata is dated from that name.
- A file whose timestamps already match is left alone. A file with no resolvable date is listed as unfixable.
- A file that gives no date from inside and whose first bytes cannot be read is listed as `UNREADABLE`, counted as `unreadable=N`, and nothing is planned for it, even if its name holds a date. The History records it as Failed, "could not be read", so the run is listed under Failed; Apply still works for the other files. A damaged photo or video is listed the same way (see [[date resolution|Date Resolution]]); a healthy file that holds no date is not.
- On desktop, when `ffprobe` cannot be found, videos are left out: each is logged as `NO FFPROBE name`, the summary ends with `N videos skipped (ffprobe not found)`, and the History records them as Failed. Photos are planned as usual. A video `ffprobe` cannot read, or gives up on after 30 s, is listed as `UNREADABLE`. Neither is dated from its name (#194).
- Both created and modified times are set where the platform allows it: on Windows both, elsewhere on desktop the modified time.
- Reference point: Google Photos orders a library by EXIF date taken, then by file modified time, and ignores file names. This is why fixing the modified time matters.

## On Android

Scan works normally, but the framework allows no timestamp writes and Android has no API for a creation time. Apply is disabled and the screen says why. The one other option, the "all files access" permission, was closed as won't do ([#29](https://github.com/TomasGC/Osprey/issues/29)).

## Notes

- Idempotent: applying and scanning again finds nothing.
- Checked against the original Python behavior on 117 real files: no mismatches across the POC, desktop and Android once video UTC times are converted to local.

_Screenshots and a short clip will be added once the app is finished._

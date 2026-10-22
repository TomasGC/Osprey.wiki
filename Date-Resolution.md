# Date resolution

One rule decides a file's capture date, shared by [[Dates|Action Dates]], [[Standardize|Action Standardize]] and [[Year folders|Action Year Folders]] (and by Reorg later). Because it is one function, these actions can never disagree about a file.

## Priority order

1. **EXIF** capture date, for images.
2. **Video container** creation time, for videos. This is UTC, so it is converted to local time first.
3. A **date parsed from the file name** (for example `IMG_20160828_193034.jpg`).

If none works, the file is undated: actions leave it where it is and list it, rather than guessing.

## Guards

- A date before 1970 is treated as missing. An unset camera clock leaves an EXIF date with year 0, and an MP4 with no creation time reports its 1904 epoch; neither is a real capture date.
- Dates carry no timezone, because EXIF and file names do not. Only the video container is converted (UTC to local) so it is comparable with the others. The year used by Year folders is the local one, so the machine's zone decides a 31 December night.

## Validation

- Compared against the original Python implementation on 117 real files: zero mismatches across the POC, desktop and Android once video UTC times are converted to local.
- After conversion to local time, every camera-named 2020 and 2022 video landed within two minutes of its file-name time.
- Videos shot in another timezone keep the right instant but show the local wall-clock of the machine; see the follow-up on [[Standardize|Action Standardize]].

# Date resolution

One rule decides a file's capture date, shared by [[Dates|Action Dates]], [[Standardize|Action Standardize]] and [[Reorg|Action Reorg]]. Because it is one function, these actions can never disagree about a file.

## Priority order

1. **EXIF** capture date, for images (JPEG, PNG, HEIC and HEIF, and since #62 WebP, AVIF and TIFF).
2. **Video container** creation time, for videos. This is UTC, so it is converted to local time first (one exception, below).
3. A **date parsed from the file name** (for example `IMG_20160828_193034.jpg`).

The letters of a naming convention are read in any case: `img_20160828_193034.jpg` dates like `IMG_...` (#132).

If none works, the file is undated: actions leave it where it is and list it, rather than guessing.

## Guards

- A date before 1970 is treated as missing. An unset camera clock leaves an EXIF date with year 0, and an MP4 with no creation time reports its 1904 epoch; neither is a real capture date. A photo whose capture date holds an unset value like that has no EXIF date, and the date of its last edit is not used instead (#212); it is dated from its name.
- Dates carry no timezone, because EXIF and file names do not. Only the video container is converted (UTC to local) so it is comparable with the others. The year used by Reorg is the local one, so the machine's zone decides a 31 December night.
- The file name is a fallback only for a file that was read and holds no date. If the date inside could not be read, or the tool that reads it is missing, the file is not dated at all (#194, #209).

## When the date cannot be read

- A photo, on both platforms: it cannot be opened or parsed, or it ends too soon, or its EXIF is damaged and no capture date comes out of it. Since #62 that covers a WebP that ends too soon and an AVIF whose boxes end before their declared size (its parser reports nothing, so the boxes are walked); the same is true of a TIFF. The date of the last edit is not used then. Errors outside the EXIF, such as a bad colour profile, do not count.
- A video on desktop: `ffprobe` cannot read it.
- A video on Android: the file is refused or has no picture track. A refused AVI counts as holding no date, because Android refuses some healthy ones.

Such a file is listed as `UNREADABLE` and nothing is planned for it.

## A video shot in another timezone

The container time is UTC and shown in the machine's zone, while a camera writes the local time of the place of shooting in the file name. For a video shot in another timezone the two disagree, and the name is the better witness of what the clock showed there. So there is one exception to the order above, for videos only:

- The name must hold a full date and time: a camera pattern (`VID_20200710_134500`, `Screenshot_20200710-110000`...) or the `IMG_`/`VID_` name Standardize writes (an optional `__dupN` may follow). A date-only name (WhatsApp) reads as midnight and an epoch-millis name is an instant in the machine's zone, so neither counts.
- The name's time must equal the container's instant at a real UTC offset: a multiple of 15 minutes from -12:00 to +14:00 (whole hours, the half-hour zones and Nepal's 45 minutes, with no list of zones), within two minutes. Camera clocks drift by seconds, so an exact match would miss most of them; two minutes is far below the 15-minute grid, so two offsets never both match.
- Then the name's time wins and the source is `FILENAME`.
- A name that already agrees with the container within the same two minutes changes nothing: that is a video shot at home, and the container and `VIDEO-META` stay.
- A name that is no offset of the container (a clock set wrong) keeps the container's time.

Images are unchanged: EXIF is a wall-clock time already. The rule is in the shared function, so Dates, Standardize and Reorg agree on the same video: Dates sets such a video's modified time to the name's, and Reorg takes its year from the name.

Standardize writes `IMG_YYYY-MM-DD_HH-MM-SS` and `VID_...` names and the name reader reads them back, so a second run reaches the first run's answer instead of renaming the video back to the container's time, and a renamed photo or clip with no metadata keeps its date.

## Validation

- Compared against the original Python implementation on 117 real files: zero mismatches across the POC, desktop and Android once video UTC times are converted to local.
- After conversion to local time, every camera-named 2020 and 2022 video landed within two minutes of its file-name time.
- Two phone videos shot at UTC+2 have names 17 s and 11 s off the container's instant; that is why the window above is two minutes.

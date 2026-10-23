# Year folders

Sorts photos and videos into `<library root>/<year>/` by capture date, creating year folders as needed. It also repairs misfiled files: a 2016 photo sitting in `2019` ends up in `2016`.

**Runs on:** the library root (no year selection needed). **Status:** replaced by [[Reorg|Action Reorg]] (#40), of which it is the special case where input and output are the same folder. The action no longer exists in the app; this page records what it did (shipped in #36).

## What it does

- Considers images and videos directly in the library root, and directly in a four-digit year folder whose year differs from the file's capture year.
- The year comes from the shared [[date resolution|Date Resolution]] in local time, so this action, Dates and Standardize cannot disagree, including around 31 December and 1 January.
- A file with no resolvable date is never guessed: it stays where it is and is listed as `UNDATED`.
- Other subfolders (`Trash`, `TODELETE`, `TODELETEDUPS`, any non-year folder) are never entered. Files that are not images or videos are ignored.
- A name collision in the destination gets a `__yearN` suffix; nothing is overwritten.

## Log lines

`YEAR 2019/a.jpg -> 2016/a.jpg` per move, `UNDATED name` per file left in place.

## Notes

- Idempotent: after apply, a second scan finds nothing.
- Checked on a flattened copy of a real library: 117 of 119 files placed, and the 2 left undated were the same 2 that Dates cannot date.
- The tab works on a library with no year folders yet, and the year list refreshes after apply.

_Screenshots and a short clip will be added once the app is finished._

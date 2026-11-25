# Dedupe

Finds byte-identical duplicates and sets all but one of each group aside in the [[Trash]]. The safest, highest-confidence action in the tool.

**Runs on:** the selected year folder. **Status:** shipped on desktop and Android. Since #38 it parks files in `Trash/<year>/Dedupe`.

## What it does

- Groups the year folder's files by size first (cheap), then by content hash only within same-size groups (expensive).
- In each group the file with the shortest name is kept; ties are broken alphabetically, case-insensitively. Every other file moves to `Trash/<year>/Dedupe`.
- A name already taken in that Trash folder gets a `__dupN` suffix; nothing is overwritten.
- A name in the Trash that differs only by case is taken too (#132). A `trash` folder in another case is used as the Trash.
- Only files directly in the year folder are considered; subfolders are never touched.
- The Trash folder is created only if there is something to move, so a run with no duplicates leaves no clutter.

## Log lines

`TRASH b.jpg  (dup of a.jpg)`.

## Notes

- Idempotent: after apply, a second scan finds nothing.
- A photo saved turned (#61, #70, #71) changes its bytes (one byte of a JPEG, a few bytes of a HEIC or the whole file when it had no rotation property, the whole file of a PNG), so it is no longer byte-identical to an unturned copy and Dedupe does not group them.
- Checked on a real library copy and on the Android emulator, where a planted duplicate ended up under `Trash/2022/Dedupe`.

_Screenshots and a short clip will be added once the app is finished._

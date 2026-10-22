# Migrate old trash

A one-time step for libraries cleaned with an earlier version of Osprey, which parked files in `<year>/TODELETE` and `<year>/TODELETEDUPS`. It moves them into the [[Trash]] layout.

**Runs on:** the library root. **Status:** shipped (#38). The tab is shown only while an old folder exists and disappears once the library is migrated.

## What it does

- `<year>/TODELETE` moves to `Trash/<year>/Dedupe`; `<year>/TODELETEDUPS` moves to `Trash/<year>/VisualDupes`.
- Only four-digit year folders are read, and only files directly inside the old folders are moved.
- A name collision in the Trash gets `__dupN`; nothing is overwritten.
- Emptied old folders are removed. An old folder that still holds a subfolder is left in place and logged.
- Nothing happens until the user applies the scan.

## Log lines

`TRASH 2019/TODELETE/a.jpg -> Trash/2019/Dedupe/a.jpg`.

## Notes

- Idempotent: a second scan finds nothing, and the tab is gone.
- Until a library is migrated, the other actions keep skipping old `TODELETE*` folders so nothing parked there is flattened or redated by mistake.
- Checked on a real library copy (no file lost, no old folder left) and on the Android emulator.

_Screenshots and a short clip will be added once the app is finished._

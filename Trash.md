# Trash

No action deletes anything. A file an action does not want is moved to the Trash, and the user clears it out when ready, in the [[Trash screen|Trash Screen]]: the only place Osprey ever deletes.

## Layout

```
<library root>/Trash/<year>/<action>/
```

- `<year>` is the year folder the file came from.
- `<action>` is the action that set it aside: `Dedupe`, `VisualDupes` or `Reorg` (or `Replaced`, for a library file a restore swapped out). It is always obvious what is waiting to be deleted, and why.
- `Trash` is not a four-digit folder, so it is never listed as a year and never reorganized.
- Folders are created only when something is actually moved.
- A name collision gets `__dupN`; a file in the Trash is never overwritten.

## Who writes to it

- [[Dedupe|Action Dedupe]] to `Trash/<year>/Dedupe`.
- [[Visual Dupes|Action Visual Dupes]] to `Trash/<year>/VisualDupes`.
- [[Migrate old trash|Action Migrate Old Trash]] fills it from the earlier `TODELETE` layout.

## History

Before #38, each year folder held its own `TODELETE` and `TODELETEDUPS`. Moving them to one root-level folder keeps year folders to keepers only and makes the whole Trash reviewable in one place.

## Reviewing and emptying it

The [[Trash screen|Trash Screen]] lists the Trash by year and action, restores files to their year and deletes them for good after a confirmation.

_Screenshots will be added once the app is finished._

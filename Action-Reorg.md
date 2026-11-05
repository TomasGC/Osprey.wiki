# Reorg

Gathers every photo and video from the input folders saved in [[Settings]] into the output folder, sorted into `<output>/<year>/`, so the other actions work on one library. Shipped in #40 on desktop and Android. It is the first action of the list and replaces [[Year folders|Action Year Folders]].

**Runs on:** the folders from Settings, not on the selected year.

## What it does

- Each input folder is scanned recursively. Every image or video goes to `<output>/<year>/`.
- The output is always scanned too, for misfiled files (a 2016 photo in `2019`). It has no Move / Copy switch, files only move within it, and it is never in the input list. A file nested deeper than `<output>/<year>/` moves up to the year folder.
- `Trash` and legacy `TODELETE*` folders are never read, in the inputs or the output.
- The year comes from the shared [[date resolution|Date Resolution]] in local time. A file with no resolvable date stays where it is and is listed as `UNDATED`.
- **Per input, Move or Copy:**
  - **Copy** keeps the original.
  - **Move** copies, verifies (size, then a SHA-256 of both read in chunks, so videos are never loaded whole), then deletes the original. A failed verification discards the copy, keeps the original and is reported.
- A file whose content is already in the output is skipped (size first, hash only when a size matches), so a Copy rerun plans nothing and never adds duplicates, even after Rename or Standardize changed names. The same content in two inputs is taken once. In Move mode a skipped file's original stays and is listed as `SKIP`. Planned (#91): a dialog will let the user choose which of the two identical files goes to the Trash, see [[Planned]].
- Remaining name collisions get a `__yearN` suffix; nothing is overwritten.

## Safe against interruption

The copy is written under a temporary `.osprey-part` name and renamed when complete, so the real name only ever holds a whole file. An interruption can leave a file twice, never zero times. After one, the leftover original is skipped on the next run as "already in the output" and stays.

## Progress and failures

- The scan and the apply are [[Jobs]]: the job strip shows the file being handled with a progress bar, and on Android a notification does the same while the app is in the background.
- **Stop** (in the job strip or the notification) ends the run between two files. A stopped scan plans nothing; after a stopped apply, scanning again finds exactly the files left.
- A second job started while one runs waits its turn.
- A file that fails is listed with its reason (`FAILED name: reason (source kept)`) and the run carries on.
- An input that is not reachable (grant revoked, drive gone) is listed as `UNREACHABLE` and skipped; the rest still runs.

## Log lines

`COPY`, `MOVE` or `REFILE` per file (`MOVE WhatsApp/Media/a.jpg -> 2019/a.jpg`), then `SKIP`, `UNDATED` and `UNREACHABLE` lines. After apply, a result line `APPLIED copied=.. moved=.. refiled=.. failed=..`.

## Checked

A copy of the real test set was split over two inputs and an output holding 16 misfiled files, with a legacy `TODELETE` folder and a duplicate under another name. On desktop and on the Android emulator both gave 38 copied, 50 moved, 16 refiled, 0 failures. A content-hash comparison found no loss and no duplicate, every year matched the date evidence in the manifest, and a second run planned nothing.

## Risks

- Moving out of an app folder such as WhatsApp can break that app's own references, which is why Move is a per-folder choice.
- On Android a copy across providers is a stream copy then a delete, so it is slower than a move inside one provider.

_Screenshots will be added once the app is finished._

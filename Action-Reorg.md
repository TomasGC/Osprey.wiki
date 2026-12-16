# Reorg

Gathers every photo and video from the input folders saved in [[Settings]] into the output folder, sorted into `<output>/<year>/`, so the other actions work on one library. Shipped in #40 on desktop and Android. It is the first action of the list and replaces [[Year folders|Action Year Folders]].

**Runs on:** the folders from Settings, not on the selected year.

## What it does

- The scan belongs to the settings it was made from: choosing another output folder, adding or removing an input, or switching Move / Copy empties the pane and turns Apply off until you scan again (#174).
- Each input folder is scanned recursively. Every image or video goes to `<output>/<year>/`.
- The output is always scanned too, for misfiled files (a 2016 photo in `2019`). It has no Move / Copy switch, files only move within it, and it is never in the input list. A file nested deeper than `<output>/<year>/` moves up to the year folder.
- The `Trash` folder is never read, in the inputs or the output.
- The year comes from the shared [[date resolution|Date Resolution]] in local time (for a video shot in another timezone, the time in its file name). A file with no resolvable date stays where it is and is listed as `UNDATED`.
- A file that gives no date from inside and whose first bytes cannot be read is listed as `UNREADABLE` (`unreadable=N`) and is neither copied, moved nor compared. The History records it as Failed, "could not be read". Because an unreadable library file is not compared, an input holding a copy of it is added again, under a `__yearN` name when the names match.
- A video whose date cannot be read is neither copied, moved nor compared: `NO FFPROBE name` when `ffprobe` cannot be found, `UNREADABLE` when it cannot read that video (#194). A library video left out this way is not compared either.
- A damaged photo or video is listed as `UNREADABLE` too (#209, see [[date resolution|Date Resolution]]). A damaged library file is not compared either.
- The same listing applies to a file that gives a date but whose content cannot be read to be compared (a damaged sector further in, #195): an input file is not planned; a library file is listed once, matches nothing and its refile is not planned. Only a file that an input file's size reaches is found this way, since the library is hashed only when a size matches.
- **Per input, Move or Copy:**
  - **Copy** keeps the original.
  - **Move** copies, verifies (size, then a SHA-256 of both read in chunks, so videos are never loaded whole), then deletes the original. A failed verification discards the copy, keeps the original and is reported.
- A file whose content is already in the output is skipped (size first, hash only when a size matches), so a Copy rerun plans nothing and never adds duplicates, even after Rename or Standardize changed names. The same content in two inputs is taken once. A Copy input's file is skipped (`SKIP`). A Move input's file that is already in the output is a pair, see "Identical files in a Move input" below; one already planned from an earlier input is still a `SKIP`.
- Remaining name collisions get a `__yearN` suffix; nothing is overwritten.
- Names are compared ignoring case: `x.jpg` next to `X.JPG` is a collision, in the year folder and in `Trash/<year>/Reorg` (#132).

## Identical files in a Move input (#91)

Apply opens **Which files do you want to keep?** when a Move input holds a file whose content (same size, then same SHA-256) is already in the output. Each pair shows the input file on the left and the library file on the right, **ticked means keep**; both start ticked.

| Left box | Right box | What happens to that pair |
|---|---|---|
| ticked | ticked | nothing |
| unticked | ticked | the input file goes to the Trash (the Move is finished) |
| ticked | unticked | the library file goes to the Trash |
| unticked | unticked | both go to the Trash |

- **Miniatures** or **Details** view (a compact list); the choice is kept for the session. A header box ticks or unticks a whole column. A click on a miniature or a name opens the zoomable preview, which has its own Keep box.
- The footer says how many files will go to the Trash. **Continue** moves them to `Trash/<year>/Reorg`, each under its own year (a side with no year folder uses the other side's year). **Cancel** changes nothing.
- A file the dialog trashes can be put back from the Reorg tab of the [[Trash screen|Trash Screen]].
- A refile planned for a library file that is trashed in the same run is dropped, and the History says so.
- A half copy is never listed and its original is never touched. After an interruption between the verified copy and the delete, the next run lists the leftover original as a pair.

## Safe against interruption

The copy is written under a temporary `.osprey-part` name and renamed when complete, so the real name only ever holds a whole file. An interruption can leave a file twice, never zero times. After one, a Copy input skips the leftover original as "already in the output"; a Move input offers it as a pair.

## Progress and failures

- The scan and the apply are [[Jobs]]: the job strip shows the file being handled with a progress bar, and on Android a notification does the same while the app is in the background.
- **Stop** (in the job strip or the notification) ends the run between two files. A stopped scan plans nothing; after a stopped apply, scanning again finds exactly the files left.
- A second job started while one runs waits its turn.
- A file that fails is listed with its reason (`FAILED name: reason (source kept)`) and the run carries on.
- An input that is not reachable (grant revoked, drive gone) is listed as `UNREACHABLE` and skipped; the rest still runs.

## Log lines

`COPY`, `MOVE` or `REFILE` per file (`MOVE WhatsApp/Media/a.jpg -> 2019/a.jpg`), then `DUPLICATE <input> == <library>` (a pair waiting for the dialog), `SKIP`, `UNDATED`, `UNREADABLE` and `UNREACHABLE` lines. After apply, a result line `APPLIED copied=.. moved=.. refiled=.. trashed=.. failed=..`.

## Checked

A copy of the real test set was split over two inputs and an output holding 16 misfiled files, with a duplicate under another name. On desktop and on the Android emulator both gave 38 copied, 50 moved, 16 refiled, 0 failures. A content-hash comparison found no loss and no duplicate, every year matched the date evidence in the manifest, and a second run planned nothing.

## Risks

- Moving out of an app folder such as WhatsApp can break that app's own references, which is why Move is a per-folder choice.
- On Android a copy across providers is a stream copy then a delete, so it is slower than a move inside one provider.

_Screenshots will be added once the app is finished._

# Planned: Reorg

Issue [#40](https://github.com/TomasGC/Osprey/issues/40). **Not built yet.**

## Why

A phone keeps media in many places. Reorg gathers every photo and video from the chosen input folders into the output folder, sorted into year subfolders, so the other actions work on one library. It becomes the first action of the list and replaces [[Year folders|Action Year Folders]], which is its special case where input and output are the same folder.

## What

- For each input folder from [[Settings]], scan recursively and send every image or video to `<output>/<year>/`. The output folder is also scanned, always, for misfiled files: it needs no Move / Copy switch and is never in the input list. `Trash` and legacy `TODELETE*` folders are never read as sources.
- The year comes from the shared [[date resolution|Date Resolution]]. A file with no resolvable date stays where it is and is listed.
- **Per input, Move or Copy:**
  - **Move** is copy, verify (size, then content), then delete the source. A file that fails verification keeps its source and is reported.
  - **Copy** keeps the source.
- A file whose content is already in the output is skipped (size first, then hash), so re-running in Copy mode plans nothing and never adds duplicates, even after Rename or Standardize changed names in the output.
- Remaining name collisions get a `__yearN` suffix; nothing is overwritten. Re-running changes nothing.
- Cross-folder copy and delete are added to the filesystem interface for both platforms (on Android, copy then delete across providers).

## Risks being designed for

- Moving out of an app folder such as WhatsApp can break that app's own references, which is why Move is a per-folder choice.
- A move across storage locations is a copy then a delete on Android, so an interruption must never leave a file missing.

## Depends on

The Trash layout (#38) and [[Settings]] (#39), both shipped.

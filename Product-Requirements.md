# Product Requirements

## Problem

A photo and video library built over 10+ years of camera dumps, phone syncs and app forwards ends up with files in the wrong or no year folder, nested date folders, sync-tool copy-suffix noise ("photo (2).jpg"), byte-identical duplicates, same-picture-different-bytes duplicates (recompression, re-export, cross-device forwards), scrambled timestamps and inconsistent file names. On Android the media is also spread over many places (Camera, WhatsApp, Pictures, Videos). Osprey cleans this up, and every rule was validated against a real multi-year library before it was trusted.

## Principles

- **Scan, review, apply.** Scan shows the exact plan; apply performs that plan and nothing else. Nothing is applied automatically.
- **No action deletes.** Files that are not wanted move to the [[Trash]]; the user decides when to clear it, in the [[Trash screen|Trash Screen]], the only place a file is deleted, after a confirmation.
- **Never overwrite.** A name collision gets a suffix, never replaces a file.
- **Idempotent.** Running an action again right after applying it finds nothing to do.
- **Never guess.** A file whose date cannot be resolved stays where it is and is listed.
- **Local only.** No cloud, no account, no server.

## Library layout

```
<library root>/
  2016/  2017/  ...  2022/      year folders: the keepers
  Trash/<year>/<action>/        files an action set aside (Dedupe, VisualDupes)
```

The library root is the output media folder chosen in [[Settings]]. `Trash` is not a four-digit folder, so no action ever treats it as a year. See [[Trash]] and the [[Trash screen|Trash Screen]].

## Settings

One output media folder and a list of input media folders, each input with a Move / Copy switch, saved between launches. A fresh install opens Settings first; the actions then only ask for the year. Details and the folder rules: [[Settings]].

## Actions

Most actions run on the selected year folder; Reorg runs on the folders from Settings and Migrate old trash on the library root. Suggested order: Reorg, Flatten, Rename, Dedupe, Visual Dupes, Dates, Standardize. None depends on another's output.

| Action | Runs on | In one line |
|--------|---------|-------------|
| [[Reorg\|Action Reorg]] | Settings folders | Gather media from the input folders into the output year folders, and refile misfiled ones |
| [[Flatten\|Action Flatten]] | year | Collapse nested date folders into the year folder |
| [[Rename\|Action Rename]] | year | Strip sync and OS copy-suffix noise when safe |
| [[Dedupe\|Action Dedupe]] | year | Set byte-identical duplicates aside in the Trash |
| [[Visual Dupes\|Action Visual Dupes]] | year | Find same-picture-different-bytes duplicates, reviewed per group, burst-aware |
| [[Dates\|Action Dates]] | year | Set timestamps from EXIF, video metadata or the file name |
| [[Standardize\|Action Standardize]] | year | Rename to `IMG_YYYY-MM-DD_HH-MM-SS` / `VID_...` |
| [[Migrate old trash\|Action Migrate Old Trash]] | library root | One-time move of old `TODELETE` folders into the Trash |

How a capture date is decided, shared by Dates, Standardize and Reorg: [[Date Resolution]].

## Platforms

- **Desktop** (Windows/Unix): all actions. Needs `ffmpeg` and `ffprobe` on the path to read video dates and frames; without them video dates and frames are skipped instead of failing. Dates sets the Created time on Windows only, the modified time elsewhere. The output and input folders are remembered between runs: see [[Settings]].
- **Android** (API 26+): all actions through the Storage Access Framework, with every folder picked through the system picker (see [[Settings]]). **Dates is scan-only** there. See [[Android Platform]].

## Planned

Tracked in [[Roadmap]].

- Zoom and rotate when comparing photos (#51), saving a turn into a JPEG's, PNG's or HEIC's file (#61, #70, #71), and long actions running in the background with notifications (#50).

## Out of scope

- No cloud sync, no account, no server.
- No automatic application of anything perceptual (Visual Dupes): always scan, review, apply.
- No inline video playback on desktop: video cards show their representative frame and open the file in the system player.

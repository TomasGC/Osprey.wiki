# Trash screen

Where the [[Trash]] is reviewed and emptied. Shipped in #41 on desktop and Android. It is the only place Osprey ever deletes a file.

## Opening it

A bin icon beside the Settings cog, at the bottom of the desktop sidebar and of the Android drawer. It works on the library root, so it needs no selected year, and it reads the Trash again each time it opens. Opening it closes Settings, and choosing an action or Settings closes it.

## What it shows

- One tab per year, one sub-tab per action: `Dedupe`, `VisualDupes`, `Reorg` (a file set aside by the [[Reorg|Action Reorg]] duplicate dialog) and `Replaced` (see Restore below). Each tab shows its file count.
- The files of the open tab as cards: a thumbnail (a video shows its frame and opens in the system player), the name and the size. A card opens a large preview.
- A card turns with the viewer: **Rotate left/right** in the preview turn the photo in memory for the session and the card follows. A turn that is not saved is dropped when the preview is left (#181); rotating an Android screen is not leaving it. **Save turn** writes the turn into a JPEG's, PNG's or HEIC's file (#61, #70, #71): a JPEG changes its EXIF orientation value only, so every other byte stays as it was; a PNG has its pixels turned and every other part of the file kept (text, colour profile, physical size); a HEIC (`.heic` or `.heif`) changes its rotation property and its Exif orientation, a few bytes, or gets a rotation property added when it had none. In every case the photo is upright in the apps that were checked. The button is off until the photo is turned and says why for any other format. A JPEG with no orientation tag, an interlaced, animated or damaged PNG, a PNG or HEIC too big for the free memory, and a mirrored or damaged HEIC, or one whose layout cannot take a rotation property without moving data, are refused and left untouched. A HEIC whose Exif has no orientation entry is saved, with a note under the button that apps reading the Exif, such as Samsung Gallery, may still show it unturned; it stays until the next turn. While the file is written (about 1.5 s for a 12 MP PNG on a computer, 5 s on a phone) a spinner and "Saving..." show next to the button and it stays off; closing the preview lets the save finish, and what it said (a failure, a refusal or the note) is shown under the button when the photo is opened again (#74). The preview zooms (mouse wheel at the cursor, double-click and drag on desktop; pinch, double-tap and drag on Android; from 100% to 800%, a double-tap goes to 300%), and a click or tap on the dark area around the photo closes it (#51). On Android the part in view is shown at the photo's real pixels once the zoom needs them (#60).
- A tick on each card. The ticks are kept while moving between tabs. **Select all in this tab** ticks or unticks a whole year-and-action in one go, which is how a year or an action is cleared.
- On Android in landscape, the header and tabs sit beside the files, so a file can be reached while jobs are shown (#181).

Choosing another output folder starts the screen afresh (#172): the ticks, the last report, a pending "Permanently delete" question and the open tab are forgotten, and they do not come back if the first library is selected again. Restore conflicts waiting for another library stay for it (#167). The output folder cannot change while a Trash job runs, so a delete or restore always ends on the library it was asked in.

## Delete and Restore

One **Delete** and one **Restore** at the top act on everything ticked, across tabs. Both stay disabled while nothing is ticked: there is no "all" when nothing is selected.

**Delete** is the only irreversible step in Osprey, so it always asks first, stating the scope, the number of files, their total size and that it cannot be undone:

> Permanently delete 34 files (212 MB) from Trash/2019/Dedupe? This cannot be undone.

The scope reads `Trash/<year>/<action>`, `Trash/<year>` or "the Trash, across N years", depending on what is ticked. Delete and Restore run as [[Jobs]]: the job strip shows the file being handled, **Stop** ends the run between two files, and a file that cannot be deleted is listed with its reason while the rest carry on. A folder left empty is removed with its last file (the action folder, then the year folder); `Trash` itself always stays.

**Restore** moves the ticked files back into `<output>/<year>/`, recreating the year folder if it is gone. It never overwrites. When a file of the same name is already there, a dialog shows both files side by side (thumbnail, name, size) and asks:

A library file whose name differs only by case is the same name: the dialog asks, and shows each side under its own name. A library file moved to `Replaced` keeps its own name (#132).

| Choice | Result |
|--------|--------|
| Keep Trash copy | The Trash file takes the name; the library file is moved to `Trash/<year>/Replaced`, so nothing is lost |
| Keep library copy | The library file stays; the Trash file stays in the Trash |
| Keep both | The Trash file is restored as `name__dup1` (next free `__dupN`) |

"Do this for all" applies the choice to every waiting conflict as one job, **Trash restore conflicts** (#167): it shows progress, stops between two files, and is kept in the History with one line per file. After a Stop the dialog does not come back: the files not reached stay in the Trash, to be restored again. Conflicts are asked about only while the library they were found in is selected, and not while a Trash job runs. A conflict answered on its own is settled at once, outside Jobs. A conflict that cannot be settled is listed and the others carry on. If swapping in the Trash copy fails, the library file is put back.

### Two files with the same name (#85)

Files ticked together that would get the same name in one year are all restored. The one whose action comes first in the tab order (Dedupe, Visual Dupes, Replaced, Reorg) keeps its name; each later one is restored as `<name>_<Action>.<ext>`, with the suffix before the extension. If that name is taken too, in the library or by another file of the restore, the next free `__dupN` name is used. A file that meets a file already in the library goes through the dialog above, unchanged. The History page shows "restored as IMG_001_VisualDupes.jpg".

```mermaid
flowchart TB
    R["Restore: Dedupe/IMG_001.jpg and VisualDupes/IMG_001.jpg ticked together"] --> Q{"Same name in the same year?"}
    Q -->|"No"| OK["Restored under its own name"]
    Q -->|"Yes, the first file"| F["2021/IMG_001.jpg"]
    Q -->|"Yes, the next ones"| N["2021/IMG_001_VisualDupes.jpg"]
    L["A file with that name already in the library"] --> C["Existing dialog: keep library copy, replace, or keep both as name__dupN"]
```

## Safety

A delete only touches a file it finds again under `Trash/<year>/<known action>/` of the library, so nothing outside the Trash can be removed. Folders that are not a year, action folders Osprey does not know, loose files and subfolders are not listed at all.

## Checked

On a copy of the real test set, on the desktop file system: clearing a year, then one action, then restoring a year, then clearing the rest each changed exactly their scope, and restored files were byte-identical. On the Android emulator: counts per tab, Cancel deleting nothing, Delete removing exactly the ticked files and pruning the emptied folder, and a restore with a name clash resolved with Keep both. #85: on two real photos trashed under one name by two actions, a restore gave back both, the second suffixed, byte for byte; through the real Trash screen on desktop and Android, and on a real Storage Access Framework tree on the emulator. #172: the lock and the reset on desktop, on an API 30 emulator and on a Galaxy S9+ (Android 10), through the real folder pickers.

## Known limits

- Names are compared with exact case, and a suffixed name is not checked against the file-name length limit: neither case is handled or tested (#85).
- A turn can only be saved into a JPEG, a PNG or a HEIC. A save that fails after the preview was closed, on a photo that is not opened again, is listed in the History as a failed Save turn (#79), see [[Jobs]].
- On Android a saved photo's modified time becomes the time of the save (#29); desktop keeps it.
- A saved photo is no longer byte-identical to an unturned copy of it.
- Windows Photos and Google Photos were not checked on a saved HEIC.

_Screenshots will be added once the app is finished._

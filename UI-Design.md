# UI design

The agreed look and wording of both apps, decided in #189. The follow-up issues build it; this page is what they build to. Nothing here is shipped yet: each section says which issue delivers it.

Mockups below are synthetic (no file or name from the private test sets). They are drawings of the target, not screenshots of the app.

## Principles

- **One identity, two platforms.** The same colours, type, spacing, icons and wording on desktop and Android. Each platform keeps its own navigation (sidebar or drawer), dialogs and pickers.
- **Read, then act.** A scan result is counts and a table, never a raw log. The explanation of an action is always on screen.
- **Colour means something.** Red is for permanent deletion only. Amber is for moving files to the Trash. Teal is the brand and the primary action.
- **Behaviour does not change** unless this page says so; the changes are listed in [Behaviour changes](#behaviour-changes).

## Theme

One shared theme source, read by both apps: a light scheme, a dark scheme, shapes and a type scale. A screen never writes a colour, a corner radius or a font size of its own; it reads the theme. It follows the system light or dark setting. The source is one folder both apps compile (no new module and no new dependency); both apps already use Material 3 and the package is the same on both. Checked on a throwaway copy: it builds on desktop and on Android (#189).

Built in #217: the folder `theme/src/main/kotlin/app/osprey/theme/`, compiled into both apps.

### Colours

The brand is **Bleu Canard `#048B9A`**. It is used where no text sits on it (progress bar, status dot, focus and selection accents). White text on it is only 4.1:1, below the 4.5:1 AA minimum, so text-bearing fills use a darker tone in light mode and a lighter one in dark mode.

| Role | Dark | Light |
|---|---|---|
| Background | `#0D1516` | `#F4FAFB` |
| Surface | `#141E1F` | `#EBF3F4` |
| Card | `#1D292B` | `#FFFFFF` |
| Text | `#E2E8E9` | `#121A1C` |
| Muted text | `#9EB0B3` | `#516467` |
| Primary (buttons, links) | `#5AD2E2` on `#00262B` | `#036B78` on `#FFFFFF` |
| Selected | `#17494F` on `#BAF0F7` | `#CEEEF3` on `#02272C` |
| Brand (graphics only) | `#048B9A` | `#048B9A` |
| Danger (permanent delete) | `#FFB4AB` on `#561E19` | `#BA1A1A` on `#FFFFFF` |
| Amber (move to Trash) | `#FFB870` on `#3A1F00` | `#9A4A00` on `#FFFFFF` |
| Success | `#7FDC9A` | `#1B6B3A` |
| On a photo (lightbox, card overlays) | `#FFFFFF`, muted `#B8B8B8`, on `#000000` | same |

Contrast, computed (WCAG ratios): body text 14.9:1 dark, 16.7:1 light; muted text on a card 6.6:1 and 6.2:1; primary button 9.0:1 and 6.2:1; danger button 7.8:1 and 6.5:1; amber button 9.0:1 and 6.3:1. Disabled controls: Material's own 38 percent content was 2.9:1 in dark and 2.3:1 in light, so the theme uses 60 percent, 4.2:1 or more on every surface of both modes, measured by a test. The red button today is about 2.0:1.

### Shape, type, size

- Corners: buttons 6 dp, cards and panels 20 dp, chips 10 dp, thumbnails 12 dp.
- Text: body 13, small 11, screen title 1.35 times the body. One family: the platform's (Segoe UI on Windows, Roboto on Android).
- Type scale in the theme: labelSmall 10, labelMedium 11, labelLarge 13 (medium), bodySmall 12, body 13, titleMedium 16 (semibold), headings 18 and 20; line height 1.4 times the size.
- Android buttons are 40 dp tall with a 48 dp tap area. Desktop buttons are not changed.
- Icons: Material Symbols (Apache-2.0) as vector files in the repo, replacing the text glyphs and emoji. No new library and no font.
- The ten icons: menu, history, settings, trash, close, info, play, check, rotate left, rotate right (Material Symbols Outlined, one vector file each in `OspreyIcons`).
- Motion: only the job bar expanding and collapsing, and the standard press effect.
- Desktop gets a visible hover and keyboard-focus state, so every control is reachable with Tab and Enter. No keyboard shortcuts are added.
- Focus: a 2 dp ring in the text colour on every control, on both platforms (`Modifier.focusRing`, and the Osprey button, icon button, check box and switch that carry it).

## Names and explanations

Every action gets a plain name and a one-line explanation, always visible under its title. These are screen labels only: the folders in the Trash keep their names (`Reorg`, `Dedupe`, `VisualDupes`, `Replaced`), and history entries already written keep the names they were written with.

| Was | English | French | Explanation (English) |
|---|---|---|---|
| Reorg | Import | Importer | Brings photos and videos from your input folders into year folders, and moves misfiled ones to the right year. |
| Flatten | Merge | Regrouper | Moves files from subfolders up into the year folder and removes the emptied folders. |
| Rename | Clean names | Nettoyer | Removes endings like "(2)" or "- Copy" from names when the clean name is free. |
| Dedupe | Duplicates | Doublons | Finds identical files, keeps one, and moves the others to the Trash. |
| Visual Dupes | Look-alikes | Similaires | Finds the same picture saved differently, such as a forwarded copy. You choose what to keep. |
| Dates | Fix dates | Dates | Sets each file's date to when it was taken, so galleries sort correctly. |
| Standardize | Date names | Nom daté | Renames files to a uniform date and time, such as `IMG_2019-04-12_10-15-00`. |

The sidebar groups them, in this order: **Bring in** (Import, Merge), **Remove copies** (Clean names, Duplicates, Look-alikes), **Dates and names** (Fix dates, Date names). The order is a suggestion: no action depends on another.

The French explanations are written (in the mockups) and move into the translation files with the translation issue.

Delivered by: #219.

## Languages

English and French at first, more later. One text file per language in `:core`, read by both apps, so a translator edits text and never code:

- A test fails when a language lacks a key, or when its placeholders (`%d`) differ from English.
- A count has two keys, one and many.
- Not translated: file names, `IMG_` and `VID_` prefixes, the Trash folder names on disk.
- The files are read as UTF-8. Checked on a throwaway copy: the files are inside the APK and the core jar, and accented French reads correctly on the API 30 emulator. API 26 to 29 not checked.
- History entries stay in the language they were written in.

The language is switched in **Settings**, with two flags at the top right and no text: the UK flag for English, the French flag for French. Each flag has an accessible name ("English", "Français"). The change applies at once, even while a job runs, since it changes no folder. Flags are image files in the repo, because Windows draws no flag emoji. A first run follows the system language if it is English or French, and English otherwise.

Delivered by: #218.

## Screens

All screens use the same frame: a title, the explanation line, **Scan** and **Apply** at the right, then the content. Apply stays off until a scan has finished.

### Sidebar and drawer

Library folder name and the year (just `2019`, no label) at the top, the grouped actions, and History, Settings and Trash as icons at the bottom. On Android, a clock icon at the top right of an action screen also opens History.

![Import after a scan](images/ui-design/mockup-import.png)

### Scan results

Counts at the top and one row per planned change: action, file, from, to, status. A name that is already taken is flagged, not hidden in a log. A reason is a sentence ("from the file name"), not a keyword. Files that cannot be placed are counted at the bottom.

Before the first scan, an action shows its explanation, a hint and the Scan button.

![Empty state](images/ui-design/mockup-empty.png)

### Which files do you want to keep?

Opens at Apply of **Import** when a Move folder holds a file already in the library. Same choices as today (ticked means keep, Thumbnails or Details, column boxes, Continue or Cancel), with a clearer footer: how many files go to the Trash.

![Keep dialog](images/ui-design/mockup-keep-dialog.png)

### Look-alikes

Group by group; the Keep badge marks what stays. **Move the others to the Trash** is amber, not red: it is reversible.

![Look-alikes](images/ui-design/mockup-lookalikes.png)

### Jobs

One collapsed bar at the bottom: the running job, its progress and Stop. Open it for the finished jobs, with Dismiss for each or all. It no longer stacks every finished scan.

![Job bar, open](images/ui-design/mockup-jobs.png)

### Trash

One filter row for the year and one for the action (tabs labelled with the new names), Restore and Delete in the header. **Delete** is red, and only it.

![Trash](images/ui-design/mockup-trash.png)

### History and Settings

History shows its title once, with the date on the same line as the entry. Settings keeps its content; the flags sit at the top right and there is no language row.

![Settings](images/ui-design/mockup-settings.png)

### Android

The same screens on the phone. The app stays in portrait, except while a photo or video preview is open.

![Android import](images/ui-design/mockup-android-import.png)

![Android drawer](images/ui-design/mockup-android-drawer.png)

## Behaviour changes

Agreed in #189 (everything else on this page is looks and wording):

1. Language switch with flags in Settings, allowed while a job runs. The rest of Settings is still locked during a job ([[Settings]]).
2. A scan result is a summary and a table in place of the raw log. Same data, no new action.
3. One collapsed job bar, with finished jobs behind it.
4. Sidebar groups.
5. New action names and a visible explanation line.
6. Portrait only on Android, except in a preview.
7. A History shortcut in the Android app bar, next to the drawer entry.
8. Moving files to the Trash is amber; red is for permanent delete only.
9. The desktop and Android language is chosen from the system language on the first run.
10. An About block at the bottom of Settings: version, licence, third-party licences and links (#228).
11. Sizes, counts and dates follow the app language, not the machine's (#218).
12. Every failure message says what happened and what to do next (#221, #223).
13. The desktop window remembers its size and position (#220).

## Accessibility

Every screen meets these rules, checked in the tests of the issue that builds it:

- Status is never shown by colour alone: each state also has an icon or a word.
- Text scales: Android at the largest system font size, desktop at 150 and 200 percent, with no clipped or overlapping text.
- Screen-reader order follows the reading order, every control has a name, and the desktop Tab order follows the screen.
- The system "remove animations" setting is respected: the app writes no animation of its own (none in the sources, the job bar included), so only Material's built-in transitions (drawer, switch, dialogs) remain, and those are the platform's. Not measured against the setting yet.
- A photo's selection toggle is named "Select" and says "Selected" or "Not selected"; the Android top bar is read before the screen.

## Issues

Theme #217, translation #218, names #219, sidebar and job bar #220, action screens #221, Look-alikes and keep dialog #222, Trash, History and Settings #223, Android portrait and touch targets #224, app icon #225, packaging bug #226, how-to page #227, About #228, screenshot tests #229, notifications check #230.

## What stays as it is

Everything the earlier UI work settled: the Settings lock during a job (#172), the year lock (#174), the job strip height cap (#175), edge to edge on Android (#176), the 800 by 600 minimum desktop window (#178), the previews (#181), Settings first on a fresh install (#159). Not designed here: the folder picker and system notifications, which the platform draws. Larger screens (tablet, big monitor) are out of scope until there is one to test on.

## Not decided

The app icon (its own issue), and the how-to page, which is written after the screens are built, with real screenshots.

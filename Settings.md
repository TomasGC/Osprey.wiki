# Settings

Where Osprey is told which folders to work with, and where that choice is remembered. Shipped in #39 on desktop and Android.

## Why

Media is rarely in one place, especially on Android (Camera, WhatsApp, Pictures, Videos). Osprey needs to know where to read from and where everything should end up, and it must not ask again at every launch.

## Opening it

- A cog at the bottom of the desktop sidebar and of the Android drawer, an icon with no word beside it (#175): a tooltip names it on desktop, and a screen reader says its name, not the icon, on both. It replaces the old "Change library" button.
- It opens by itself on a fresh install, as the first screen, until an output folder is set.
- Until then it is also the only entry: the sidebar and the drawer do not show the actions, History or Trash, since none of them can run without a library (#159).
- Someone who already had a library keeps it: that library becomes the output folder, and Settings opens once so inputs can be added. After **Done** it is not shown again.

## While a job is waiting or running (#172)

No setting can be changed while a job is waiting or running, scans included. The screen shows "Settings can't be changed: you've got jobs in progress or queued." and turns off **Change** (or **Choose folder**), **Add folder**, the Move / Copy switches and the remove buttons. **Done** still works. Settings open again when the job is over, or when a waiting job is stopped.

Changing the output folder, adding or removing an input, or switching Move / Copy also drops the Reorg scan, which was made from them.

Why: a job reads the output and input folders when it runs, so a change in between would send its files to another library. A job stuck on one file keeps Settings locked until it ends or is stopped, since Stop acts between two files.

## Appearance (#217)

A choice of **System**, **Light** or **Dark**, under the folders. System follows the light or dark setting of the device; Light and Dark fix the colours whatever the device says. It starts on System, is saved at once, and applies to the whole app as soon as it is chosen, on Android the system bars included. It is not a folder, so it can be changed while a job runs and it never drops a scan.

## The two kinds of folder

- **Output media folder:** the one root holding the year folders and the [[Trash]]. It is the library every action works on, so once it is set the action screens only ask for the year.
- **Input media folders:** a list, with an **Add folder** button. Each one has a **Move / Copy** switch and a remove button.

## Move or Copy

- **Copy** (the default for a new input) keeps the original in the input folder.
- **Move** removes the original once the copy is verified.
- On desktop a tooltip on the switch explains this; on Android an info button opens a short dialog, since touch has no hover.
- The choice is used by [[Reorg|Action Reorg]], which does the gathering. Files already in the output are skipped by content, so Copy never imports the same file twice.

## Rules

A change that would break one of these is refused. Nothing is saved, and a message names both folders.

| Refused | Because |
|---------|---------|
| An input that is the output or sits inside it | The output is where the year folders live; gathering from inside it would loop |
| An input that contains the output | Same, the other way round |
| An input that overlaps another input, or repeats one | A file would be reached twice |
| An output that overlaps an input | Same as the first two, from the other side |

Folders are compared by volume and path, ignoring case, so the same rules apply to desktop paths and to Android tree ids. The output itself is always a source for misfiled files in [[Reorg|Action Reorg]]; it never needs to be in the input list.

## Where it is saved

- **Desktop:** the existing config file in the user's home (`~/.osprey/config.json`), with `output_path`, `input_folders` and `theme`. Other keys in the file are kept, a corrupt file means "nothing saved yet", and `--library` on the command line still sets the output.
- **Android:** the app's preferences, one persisted folder grant per folder. A saved folder whose grant was revoked is dropped, never reused. The grant of a refused pick or of a removed input is released at once, so grants do not pile up against the system's limit.

## Android notes

- Each folder is picked with the system folder picker. Android itself refuses a few folders (the top-level Download folder, for example) before the app sees them.
- Checked on the emulator: a pre-existing library pre-filled as the output, a folder inside the output refused with the message, an input added, switched to Move and still there after a relaunch, and its grant released when removed.

## Related

[[Architecture]] describes how the rules and the two stores are structured. The next step that uses these settings is [[Reorg|Action Reorg]].

_Screenshots will be added once the app is finished._

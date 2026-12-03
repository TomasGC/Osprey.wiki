# Android platform

What is the same as desktop, and the limits that come from Android itself.

## Access to files

Android reaches files through the Storage Access Framework (SAF): the user picks a folder with the system picker and grants access to it. Osprey keeps one grant per folder between launches. All actions run on top of it, through the same `:core` planners as desktop.

Measured on an API 34 emulator with 120 files: listing 133 ms cold and 46 ms warm, a rename 58 ms, a move 52 ms. Nothing slow enough to matter in an interactive screen.

## Limits

- **Dates is scan-only.** SAF exposes no writable timestamp column, and scoped storage blocks writing through a raw path even when one can be recovered. Android also has no API at all to set a creation time. Apply is disabled and the screen explains why.
- **Only primary storage for the raw-path trick.** It is an unofficial fast path, never something the design relies on.
- **One grant per folder.** Each folder Osprey reads from or writes to needs its own persisted grant; the [[Settings]] page manages several, releasing a grant when its folder is refused or removed.

- **The storage picks another name and says it worked (#132).** Shared storage takes names that differ only by case for one name, and asked for a taken one (a file's own name in another case included) it gives `name (1)` and reports success; `createDirectory` makes `Trash (1)` beside `trash`. `DocumentFile.findFile` compares exactly, so it does not see this coming. The repository therefore looks names up ignoring case, checks the name it got after every rename and undoes a different one, and changes only the case of a name in two steps through a temporary name (`<name>.osprey-rename-<id>.<ext>`). An app killed between the two steps leaves the file under that name, content intact; Standardize gives a dated file its name back. Seen on the API 30 emulator, and the same tests pass on a phone.
- **Cross-provider copy is a stream copy.** `DocumentsContract.moveDocument` only works inside one provider, so [[Reorg|Action Reorg]] copies by stream to a temporary name, renames, verifies and only then deletes. It is slower than a move; it was measured on the emulator with 100+ files and took about 40 seconds. It used to slow as the destination folder grew, about 1 s per file at first and about 7 s per file once the folder held a few hundred files (#50, emulator): every copy read the name of each file in the folder, one provider call each, twice. Since #86 a copy asks the provider once for all the names and returns the renamed document without searching again. Measured on the emulator (API 30) and the Galaxy S9+ (Android 10), a copy takes 63 / 249 / 321 ms and 74 / 104 / 149 ms at 100 / 500 / 1,000 files in the folder. It still grows a little: the one query returns a row per file, and the provider reads each file to build it, about 0.1 to 0.3 ms per file. Keeping the names in memory for a run would remove most of that, and was not done: the provider's own rename is the check that cannot go stale.
- **Move, rename and createFolder ask once for the names (#162).** Each used to read every file's name one provider call at a time, so a move into 1,000 files took 5.4 s on the Galaxy S9+. It now takes 357 ms; a rename takes 146 ms and a new folder 116 ms. The number of provider queries no longer depends on the folder; the time still rises, because the provider reads each file to answer one query. The emulator is slower and less steady. A moved file is picked in its new folder by the id the move returns. The same tests pass on an SD card in the S9+, with similar timings (a move into 1,000 files: 362 ms). Looking through the Trash folders is a separate lookup, expected to grow with their size and not yet measured (#163).
- **An input file set aside is copied, verified, deleted.** The Reorg duplicate dialog (#91) sends an unticked input file to `Trash/<year>/Reorg` the same way, because the input may be on another provider; an unticked library file is moved inside the library's provider. Checked on the emulator with one granted tree (one provider); a trash across two providers was not run on the phone.

- **Photos are decoded at a bounded size.** The app heap is small (192 MB on the emulator), so a full-resolution decode of a 40 MP photo cannot be held. Hashing uses about 128 px, grid cards 512 px and the lightbox 2048 px (#49). Zoomed in, the viewer adds tiles of the part in view at the photo's real pixels (#60): `BitmapRegionDecoder` reads each 512 px tile, about 9 to 65 ms for a 50 MP JPEG on a Galaxy S23 Ultra (more the deeper the tile sits in the stored file), one at a time, never more than 40 MB held on top of the base picture. A 50 MP photo gets tiles above about 380% zoom, a 108 MP photo at 300%; below that the base is already enough. A video, or a format the region decoder refuses, keeps the 2048 px picture.

## Background runs (#50)

A run keeps going with the app in the background and the screen off. See [[Jobs]] for the behaviour; what is Android-specific:

- **A foreground service of type `dataSync`** keeps the process alive and shows an ongoing notification with a progress bar and a **Stop** button, then a result notification per finished job when no screen of the app is showing. `OspreyApplication` owns the queue and the state, so rotating the device or closing the activity does not lose a run. The ongoing and result notifications are in two channels of the same importance, so One UI keeps the running card, with Stop, in front (#114).
- **Paced notification posts (#112):** every notification post (ongoing and result) waits until 0.5 s after the last one, with one clock for the whole process, because Android sheds a package's posts that come too close together. A burst of queue changes posts its first state and, 0.5 s later, the latest one.
- **A service that can be asked again while it stops (#111):** every new job sends a start command (`startedNewJob`), with no "already started" flag to go stale. A command that reaches an instance that has already left the foreground puts it back; the final `stopSelf(lastStartId)` is ignored by Android when a newer command arrived, and the check and the stop run under the same lock as the commands.
- **Results announced from a baseline, not from the queue (#108):** the app keeps what the screens and the service have already shown (`OspreyApplication.announced`), and the service starts watching from it, so a job that ended before the watcher began is announced and the ones announced earlier are not. The queue conflates states, so a job that returns at once can first be seen already finished: the app's own watcher starts the service for any new job (`newJobAppeared`), in whatever state.
- **Notification permission** (Android 13 and later): asked when the first job starts. A refusal changes nothing about the run; there is just no notification.
- **Time limit.** From Android 15 the system ends a data-sync service after about six hours of background work in a day, gives it a few seconds to stop, and kills the app if it does not. `JobService.onTimeout` stops the jobs, ends the service and posts "Osprey stopped. Android limits how long a job can run in the background. Open Osprey and scan again to continue." Measured on a Galaxy S23 Ultra (Android 16) with the limit shortened to 60 s (`device_config put activity_manager data_sync_fgs_timeout_duration 60000`): without the handler the process was killed about 75 s in; with it the service ended at 60 s and the process stayed.
- **Samsung (One UI 8.5, Galaxy S23 Ultra, Android 16), over wireless debugging with synthetic files:** a 775-file copy ran for 15+ minutes with the screen off and was not touched by One UI (standby bucket active, no battery exemption); Stop from the notification ended it after the current file. On One UI a notification's actions show only when its card is expanded, and only the top card opens by itself. Osprey draws its own collapsed running card with Stop inside it (#94), and clears the result notifications when a new job starts (they stay in the History), so Stop is visible without a tap. A result stays when a job that was already waiting runs next.
- **Not verified:** runs of hours, and One UI's longer-term rules (such as putting unused apps to sleep after days).

```mermaid
flowchart LR
    subgraph Before["Before, One UI"]
        B1["Running job + 2 results"] --> B2["One stack of 3"] --> B3["Stop inside the stack: one more tap"]
    end
    subgraph After["After (#94)"]
        A1["A job starts"] --> A2["Earlier results cleared<br/>kept in the History"] --> A3["Running card alone,<br/>Stop drawn inside it"]
        A4["A job already waiting runs next"] --> A5["Result stays, running card in front<br/>with Stop, stack badge"]
    end
```

## Decisions

- `ffmpeg-kit-android` was dropped before any code used it (archived, unmaintained). Video dates and frames come from `MediaMetadataRetriever`, with no third-party dependency.
- Navigation is a drawer, not a bottom bar: there are too many destinations for a bottom bar, and the drawer maps one to one onto the desktop sidebar. It scrolls (#79): with a library and a year chosen it is taller than a phone screen, and its last items, History among them, were out of reach.
- The run history (#79) is kept in the app's private files (`filesDir/history`), one file per run, and never leaves the device. A date write is ignored on Android (#29), so Dates shows the same "after" as "before" there.
- The app is dark-only by design.
- A saved JPEG turn (#61) is written in place with `openFileDescriptor("rw")`: one byte of the original document, so the handle is unchanged. Proven on a real SAF tree on a Galaxy S23 Ultra and the emulator (about 120 ms from tap to written file); cloud providers and SD cards were not tried, and a provider that refuses the write makes the save fail with a message and leaves the file untouched.
- A saved HEIC turn (#71) takes one of the two paths above. Most photos are patched in place with `overwriteAt`, three bytes (the `irot` byte and the Exif orientation), read back and put back on a mismatch, so the handle is unchanged. A photo with no rotation property gets one inserted and goes through the same backed-up replace as a PNG. The photo is read whole and refused when its size times five exceeds the free heap. The Android instrumented tests save generated HEICs on the emulator and on a Galaxy S23 Ultra (a real HEVC-coded photo is needed to test the platform orientation reader, which a device cannot generate; tracked in #76); real photos were saved by the desktop code and checked in Samsung Gallery on the phone.
- A saved PNG turn (#70) rewrites the whole document, which a byte range cannot do once the size changes. A verified copy is made beside it first (`<name>.osprey-backup-<id>`, a stream copy whose SHA-256 must match), the document is rewritten through `"rwt"` (truncating, which is why the copy exists) and read back by hash, and the copy is deleted; on any failure the copy is written back and checked, and only if that fails too does the error name the copy that was kept. The handle is unchanged, so the Trash keeps working. The app heap limit differs per device (201 MB on the emulator, 268 MB on a Galaxy S23 Ultra), so a picture whose copies would not fit the free heap is refused with a message before any pixel is touched. A 12 MP photo saves in about 8 s on a Galaxy S23 Ultra (peak heap seen 119 to 160 MB) and about 3 s on the emulator.

## Not planned

The "all files access" permission would allow writing modified times. It is heavyweight and gated by the Play Store, and the real library no longer has wrong modified times, so it will not be done ([#29](https://github.com/TomasGC/Osprey/issues/29)).

_Screenshots will be added once the app is finished._

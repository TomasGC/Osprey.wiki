# Testing on Android

Why Osprey is tested on three Android environments, and how. The commands live in [[Development Conventions]]; this page is the reasoning and the phone setup.

## Three environments

| Environment | What it proves | When |
|---|---|---|
| JVM tests (`:core`, `:app:testDebugUnitTest`) | Decisions, texts, removal rules | Every change, in the local gate |
| The CI-matching emulator (`dev30_default_x86_64_Pixel_4`, API 30, headless) | The instrumented suite as CI runs it | Before CI, in two shards |
| A spare Galaxy S9+ (Android 10), normal profile | The suite on real Samsung hardware and its older folder picker | Last step before a pull request |
| The Galaxy S23 Ultra, in a work profile | What the S9+ cannot show: a current One UI, its notification shade and picker | Only when a change calls for it |

CI comes last. Everything is made to pass locally first, in this order: gate, emulator, phone.

```mermaid
flowchart LR
    G["Local gate<br/>JVM tests, detekt, Kover 100% on :core"] --> E["CI-matching emulator<br/>API 30, headless, 2 shards"]
    E --> P["Spare phone<br/>Galaxy S9+, Android 10"]
    P --> C["CI on GitHub<br/>last"]
    C --> M["You merge"]
```

## The spare phone

The usual phone is a spare Galaxy S9+ (Android 10), used in its normal profile; the Galaxy S23 Ultra, in its work profile, only when a change calls for it. Over Wi-Fi: with the S9+ on a PC by USB run `adb tcpip 5555`, then `adb connect <phone-address>:5555`; this lasts until the phone restarts. Name it in every command (`adb -s <phone-address>:5555`), as another phone may be connected, and do not use Gradle's `connected` tasks. Keep its screen on for the run (`adb shell svc power stayon true`, restored after), and uninstall both apps afterwards. The private photos are not pushed to it. A memory card left in it gets a test folder, removed after. Keep it on a charger: unplugged it falls asleep during a run.

## Why a work profile on the phone

The instrumented tests copy photos, grant folders, post notifications and stop jobs. Run in the personal profile they would mix test files and test history with the real Osprey. A work profile is a second, isolated copy of the app: its own files, grants, history and notifications. The personal Osprey is never touched.

```mermaid
flowchart TB
    subgraph Phone["Galaxy S23 Ultra"]
        subgraph U0["User 0: personal"]
            O0["Osprey (real use)<br/>own files, grants, history"]
        end
        subgraph U12["User 12: Test DPC work profile"]
            O12["Osprey (debug) + test APK<br/>own files, grants, history"]
            DPC["Test DPC = profile owner<br/>clears no_debugging_features"]
        end
        subgraph U150["User 150: Secure Folder"]
            X["adb refused"]
        end
    end
    ADB["adb --user 12"] --> U12
    ADB -. "refused" .-> U150
```

Findings that led here (Galaxy S23 Ultra, One UI, Android 17):

- Shelter (a work-profile app) and Samsung's Secure Folder both create a profile, but `adb` is refused inside them: "Shell does not have permission to access user N". The cause is the `no_debugging_features` user restriction, which only the profile's owner app can clear.
- Test DPC (Google's sample device-policy app, Apache-2.0) can be the profile owner and clear that restriction. Shelter is GPL-3.0 and does not expose it.
- Test DPC refuses to be set up while another work profile exists: delete Shelter's profile first.
- Files could not be moved between the personal and the work profile with the file manager here (the cause was not found); fixtures are pushed straight into the work profile.

## Setting up the work profile

1. Delete any existing work profile (Settings, Accounts, Work profile).
2. Install Test DPC and set it up as the profile owner (Set up profile).
3. In Test DPC, under User restrictions, turn `no_debugging_features` off, and keep Install apps and Debugging features allowed.
4. Enable wireless debugging; keep the phone unlocked and awake.
5. Find the profile's user id with `adb shell pm list users` (here 12).

## Running the CI emulator on Windows

CI runs the instrumented suite on a plain AOSP API 30 Pixel 4. The same device can be started by hand. These steps were followed from a clean shell on Windows (#133): PowerShell for the emulator, Git Bash for `adb`.

1. Prepare the device once, from the repository root: `./gradlew pixel4api30Setup`. Gradle keeps it under `%USERPROFILE%\.android\avd\gradle-managed\` as `dev30_default_x86_64_Pixel_4`.
2. Start it headless, from PowerShell or cmd:
   ```
   $env:ANDROID_AVD_HOME = "$env:USERPROFILE\.android\avd\gradle-managed"
   & "$env:LOCALAPPDATA\Android\Sdk\emulator\emulator.exe" -avd dev30_default_x86_64_Pixel_4 -no-window -no-audio -no-snapshot
   ```
3. Wait for boot: `adb -s <serial> shell getprop sys.boot_completed` prints `1`. The serial is the `emulator-NNNN` of `adb devices`. Always pass `-s`: with a phone attached too, `adb -e` is refused ("more than one emulator"), and `-s` keeps every command off the phone.
4. Push the fixtures: `adb -s <serial> push C:/dev/.../Osprey-fixtures/. /data/local/tmp/osprey-fixtures/` (the sibling clone of the private repository; about 140 MB, a few seconds).
5. Build both APKs, because `:app-instrumented:assembleDebug` does not rebuild `:app`, and install them with `C:/` paths: `./gradlew :app:assembleDebug :app-instrumented:assembleDebug`, then `adb -s <serial> install -r -t C:/.../app/build/outputs/apk/debug/app-debug.apk` and the same for `app-instrumented/build/outputs/apk/debug/app-instrumented-debug.apk`.
6. Run, as CI does in two shards: `adb -s <serial> shell am instrument -w -r -e numShards 2 -e shardIndex 0 -e requireFixtures 1 -e grantViaPicker 1 app.osprey.instrumented/app.osprey.android.OspreyInstrumentationRunner`, then `shardIndex 1`. One class: add `-e class app.osprey.android.media.AndroidRealVideoInstrumentedTest`.
7. Stop it with `adb -s <serial> emu kill`.

**On the phone.** Steps 3 to 6 work the same inside the Test DPC work profile (set up above): give `install` and `am instrument` `--user <id>`, keep `-s <serial>` and the `C:/` paths, and wake the screen first. The class above passes there in the phone's own zone (#133). The clock change below does not: `adb root` is refused on a production build, and the zone is device-wide, so changing it in Settings would change the personal profile too. The phone is run in the zone it is in; the zone checks run on the emulator and the desktop.

## Running tests in the profile

Every `adb` command takes `--user <id>`:

```
adb install --user 12 -r -t app-instrumented-debug.apk
adb shell am instrument --user 12 -w -r -e numShards 2 -e shardIndex 0 \
  -e requireFixtures 1 -e grantViaPicker 1 \
  app.osprey.instrumented/app.osprey.android.OspreyInstrumentationRunner
```

Fixtures live in `/data/local/tmp/osprey-fixtures` (not on the sdcard). In Git Bash set `MSYS_NO_PATHCONV=1` for device paths. Never clear the app's data on the phone. The phone's serial is never pasted in logs or issues.

## Which emulator image to use locally

Use the CI-matching image (`dev30_default_x86_64_Pixel_4`, API 30, plain AOSP) for the run you trust before CI: it is what CI runs and it starts from a known state. Use a Google image (Google API 34) once more when a change touches the picker flow, because the phone's picker is Google's DocumentsUI and the AOSP one is not. Since #130 the picker classes pass on both, and a mutant that stops releasing the grant fails on both. A fresh image of either kind behaves the same.

An image kept for months can carry stale state. The Google picker opens where it was last left; if that was inside a folder named `osprey_instrumented_<ms>`, every later flow created its folder inside it, and a cleanup that only looked at the storage root never released those grants or removed those folders, so the state kept itself going (#130). The cleanup now finds them at any depth. Since #157 the picker flow works in one folder, `osprey_instrumented`, at the top of the shared storage or a card: it takes the folder when it is there, makes it otherwise, and empties it before use, and the runner tidies before and after the tests. One test of two granted folders also takes `osprey_instrumented_second` and removes it (#165). To look at a device: `adb shell "find /sdcard/ -name 'osprey_instrumented*'"` and `adb shell dumpsys activity permissions | grep osprey_instrumented`. A run on the same device should leave the first empty and no access held. `SettingsPickerInstrumentedTest` (#172) changes the app's output folder through the real picker, using `osprey_instrumented` and `osprey_instrumented_second`; it saves the app's settings first and puts them back. On the S9+ a tap on a menu entry sometimes did nothing, perhaps because the menu was still sliding in, so `SafGrant.openFromMenu` taps again while the menu stays open.

## What the notification tests check, and how

The system's own state is read, never the screen:

- `NotificationManager.activeNotifications` for what is posted (id, channel, title, text).
- `dumpsys activity services <package>`, run through UI Automator, for whether the job service is alive (the old `getRunningServices` is deprecated).
- UI Automator opens the shade and taps Stop by its label, with no expanding first (#94).

```mermaid
sequenceDiagram
    participant T as Test (instrumentation)
    participant Q as App queue (HeldJob)
    participant S as JobService
    participant N as NotificationManager
    participant UI as UI Automator
    T->>Q: enqueue held job
    Q->>S: service starts, posts first notification
    T->>N: wait: title shown, then text has watched.jpg
    T->>UI: open shade, find "Stop" on the job's card
    UI->>S: tap Stop (collapsed, no expand)
    S->>Q: stop the job
    T->>Q: read: job Finished, stopped = true
    T->>N: read: its result notification is posted
```

## Traps found

- **The emulator list (#133).** `emulator -list-avds` reads `~/.android/avd`, so Gradle's device in `gradle-managed` is listed only when `ANDROID_AVD_HOME` points at that folder, and only as a Windows path: `/c/Users/...` lists nothing. In Git Bash the inline assignment was rewritten as well, so start the emulator from PowerShell or cmd.
- **Paths for adb (#133).** `adb.exe` is a Windows program, so `install` and `push` need `C:/...`. With `/c/...` it fails with `failed to stat` and the OLD APK stays installed, on the emulator and on the phone: a script that does not stop on the error runs the old build, and the run can pass for the wrong reason (a test total equal to the previous run's is the giveaway). Check with `adb shell dumpsys package app.osprey | grep lastUpdateTime`, which must be after the build. Set `MSYS_NO_PATHCONV=1` in Git Bash so device paths such as `/data/local/tmp` are not rewritten.
- **A clock change for a test (#133).** On the emulator: `adb root`, `adb shell setprop persist.sys.timezone Asia/Kolkata`, `adb shell service call alarm 3 s16 Asia/Kolkata`, `adb unroot`. adb restarts at each step: wait a few seconds and read the serial again; `adb shell date` shows the new zone. The real-video class passes in Europe/Paris and in Asia/Kolkata. A phone cannot do this (`adbd cannot run as root in production builds`).
- **The shell command has no shell (#130).** `UiDevice.executeShellCommand` splits at spaces and runs one program: no `&&`, no `[ ]`, no quotes, no glob. A path handed back from a listing breaks at a space in a folder name above it, so removal is done by `find ... -exec rm -rf {} +`, and the tests that stage folders (`StagedPaths`) run each command as `sh -c` with `${IFS:0:1}` for a space. A glob such as `-name osprey_instrumented_*` reaches `find` as typed, which is what is wanted.
- **The shell's storage is user 0's (#130).** In the work profile the shell's `/sdcard` is the personal profile's, and `/storage/emulated/12` is denied to it: the shell can neither see nor remove the app's folders there, and a check "no folder left" through it passes without looking. The app sees its own storage (`File(Environment.getExternalStorageDirectory(), ...)`) and its own grant, so the picker test checks through those, and the shell-based steps and tests skip when the app is not user 0.
- **A folder removed through its grant revokes the grant (#130).** Read the held grants again before releasing; releasing the old list throws `SecurityException`.
- **A removable volume on the emulator (#130).** `adb shell sm set-virtual-disk true`, then `sm partition <disk> public` (the disk is named by `sm list-disks`); it mounts under `/storage/<id>` in about 15 s, and `sm set-virtual-disk false` removes it. The volume tests do this themselves on an emulator (`ro.kernel.qemu`) and skip anywhere else: a phone cannot be given one, and the setting is device-wide. A file made right after its folder on a freshly mounted volume can be lost, so staging checks and retries.
- **Removing a virtual disk (#162).** `sm set-virtual-disk false` returns before Android has reset its storage: the shared storage is unmounted about 0.6 s later and mounted again about a second after that. A test starting in between finds no storage. The volume class waits for `ACTION_MEDIA_MOUNTED` on the shared storage before it ends.
- **A held job.** An instant job ends before the service watches it, so tests hold a job until the service shows it (`HeldJob`). Since #108 such a job does get its result (`aJobThatEndsAtOnceStillLeavesItsResult`), so `HeldJob` is only for tests that need to see the running state.
- **Capitals.** The text of a Material button reads as upper case ("STOP"): match it case-insensitively.
- **Notification rate.** Android sheds a package's posts that come too soon after another: logcat says `Package enqueue rate is 9.5. Shedding ...`. The service starts a foreground notification with two posts about 9 ms apart, so even a first update can be shed. Fixed in #112: every post waits until 0.5 s after the last one (`notificationDelayMs` in `:core`, one clock for the whole process). The proof is a job that ends and another that starts back to back, 20 runs in a row on the emulator, with no pause in the test.

```mermaid
sequenceDiagram
    participant J as Jobs (first ends, second starts)
    participant S as JobService
    participant A as Android
    J->>S: queue changes (first finished)
    S->>A: post result of first (now, or after the wait)
    Note over S: wait until 0.5 s after the last post
    S->>A: post running card of the second job
    Note over A: posts are 0.5 s apart: none is shed
```

- **One UI stacking (#114, fixed).** On the phone the result card was sometimes the front card of a stack and hid the running card's Stop (3 of 20 runs in the issue, 1 of 60 later). Android ranks by channel importance first and the running channel was LOW while the results' was DEFAULT; the running channel now has the same importance, silent, and sorts first by sort key. It is rare, so a clean run proves little: 100 clean runs on the phone were taken as strong evidence. A mutant that creates the real channel with another importance poisons the device (the importance stays): uninstall the app on the emulator before the next run.

- **A service that stops.** A job queued while the service stops used to run without a service (no notification, no result) and once crashed the app (`ForegroundServiceDidNotStartInTimeException`). Fixed in #111: every new job sends a start command, every command puts the service in the foreground again if it left it, and the service ends with `stopSelf(lastStartId)`, which Android ignores when a newer start arrived. The window is a few milliseconds wide, so `aJobQueuedWhileTheServiceStopsGetsAService` queues the next job at every delay from 0 to 700 ms in 10 ms steps (about 3 minutes); before the fix it failed at 430 ms. Tests still wait for the previous service to be gone before they start, so each one starts from a known state.
- **Method names.** Test method names use camelCase: dex at minSdk 26 rejects spaces.
- **The process.** Instrumentation ends with the test and kills the app process.
- **Picker.** A node can go stale while the picker scrolls; the helper retries the whole find and click.
- **Compose rule and the picker (#141).** A test holding a Compose test rule could not take a folder grant from the picker: the app drawer did not open. Without the rule the same flow passed; the likely cause is the rule holding the frame clock.
- **Back on the root activity (#182).** Back on a task's root activity finishes it only when the system calls back, so a test waits for `isFinishing` instead of reading it once. To reproduce a timing failure, repeat the test while `while :; do :; done` loops (three per core) load the emulator.
- **Picker not opening (#185, not reproduced).** Once on the API 30 emulator the picker was not there after "Add folder": Settings was still in front. 75 class runs and 300 openings did not repeat it, and the cause is unknown. `openPicker` now fails at that step with what is on screen; keep the logcat and look for the `OPEN_DOCUMENT_TREE` start line.
- **Turning the screen in a test (#181).** `setOrientationLandscape()` returns before Android has made the activity again, so content set just after can be lost ("No compose hierarchies found"). `inLandscape` waits for an activity to resume in landscape.

## Which tests run where

```mermaid
flowchart LR
    T1["JobNotificationsInstrumentedTest<br/>6 tests"] --> OK["emulator + phone"]
    T2["JobServiceInstrumentedTest<br/>6 tests"] --> OK
    T3["StopFromNotificationInstrumentedTest<br/>2 tests"] --> OK
    T4["Rest of the suite<br/>picker, metadata, viewer"] --> OK
    T5["DuplicateReviewInstrumentedTest<br/>12 tests"] --> EM["emulator"]
    T6["ReorgDuplicateSafInstrumentedTest<br/>5 tests, real SAF tree"] --> EM
    T7["TrashRestoreSafInstrumentedTest<br/>1 test, real SAF tree"] --> EM
```

At #114 the full suite is 118 tests passing, none ignored, on the emulator (58 and 60 in the two shards). The phone work profile was last run in full at #83 (110 passing, 1 ignored), before the last two #83 tests were added: `HistoryEndToEndInstrumentedTest` retries a failed run from its page through the real app and checks the button is hidden once another year is selected (emulator only). #85's two new tests (`TrashRestoreSafInstrumentedTest`, and a restore through the Trash screen in `HistoryEndToEndInstrumentedTest`) ran on the emulator only. At #114 the jobs package ran on the phone 4 times with the first fix (3 clean, one with an empty shade in the stack test), then the notification class (6 of 6) and the stack test (20 of 20) with the final code. At #112 only the jobs package was run on it (17 of 20: the 3 failures are the stacked-result Stop test, then #114); it was not run in full at #111, #108, #109, #110, #91, #85 or #114.

One more trap: `:app-instrumented:assembleDebug` does not rebuild `:app`, so build both (`:app:assembleDebug :app-instrumented:assembleDebug`) or you test the old app.

# Jobs

Every scan and every apply runs as a job. A long run no longer depends on the screen that started it.

## What the user sees

- **A job strip** under the window (desktop) or the content (Android) lists the jobs that are waiting, running or just over: its name, the file it is on, a progress bar, **Stop** while it can still stop and **Dismiss** once it is over. The last five finished jobs stay until dismissed. It never takes more than a third of the window or screen and scrolls past that (with a scrollbar on desktop); a job that starts running is scrolled into view (#175).
- **One at a time.** Starting a job while another runs queues it ("Waiting for the jobs before it"). Stop on a waiting job removes it before it starts; on a running job it ends after the files it is on (a Visual Dupes scan may have four). The buttons of an action are off while one of its own jobs is queued or running.
- **Settings are locked** while any job is waiting or running (#172): no folder can be changed, so a job always ends on the library it started on. See [[Settings]].
- **The year is locked too** (#174): it cannot be picked while a job is waiting or running, and its label says so. A scan belongs to the year and library it was made on: picking another year or library empties the Flatten, Rename, Dedupe, Dates and Standardize panes and Apply stays off until you scan again.
- **Every action behaves the same.** Reorg, the Trash delete, restore and restore conflicts settled with Do this for all, Flatten, Rename, Dedupe, Dates, Standardize, Trash migration and Visual Dupes (its scan, and Move unchecked) all report per file and stop between two files. A stopped apply leaves the rest untouched and the next scan finds exactly what is left; a stopped scan plans nothing.
- **Desktop:** the taskbar button shows the progress while jobs run, turns red when the latest job had failures, and flashes when a job ends while the window is not focused (`java.awt.Taskbar`; nothing happens on a platform without one). The flash stops when the window is activated. There is no toast and no tray icon, by choice: it is modelled on how Explorer shows a copy (not compared side by side).
- **Desktop, closing the window:** while a job that changes files is queued or running, closing asks first: **Keep running**, **Stop and quit** (stops every job after the file it is on, then quits) or **Quit now**. A scan only reads, so closing during one quits at once, and a finished job never counts. If the job ends by itself while the question is open, the question goes away and the app stays open. Jobs end with the app: there is no tray icon, by choice.
- **Android:** see [[Android Platform]]. A notification shows the job with a progress bar and a Stop button while it runs, and a result notification when it ends and the app is not on screen.

A result reads like `Reorg: 375 done, 0 failed (stopped)`.

## What it guarantees

- A file is finished or untouched, never half-handled by a stop: the stop is checked between two files.
- A job that fails (an unexpected error, or running out of memory) ends as a failed result with its message; the queue goes on.
- Quit now on the desktop, or killing the Android process, ends the run at once. Nothing is lost (a Move copies, verifies, then deletes the source), and a new scan finds what is left. A cut copy can leave a `<name>.osprey-part` file; it is left alone, and a later run overwrites the same name.
- The job strip keeps the last five finished jobs; the History (below) keeps runs for 24 hours after they end.
- A file that fails does not stop the run: it is recorded as failed and the other files are processed.
- A Dates, Standardize or Reorg scan records each file it cannot read as failed (#192). A retry records a file its scan still cannot read as Failed, "could not be read", not as gone.

## The History (#79)

Every job, and every Save turn, is kept as a run: the action, when it was queued, started and ended, how it ended, its log and the files it touched. The History screen (the clock under the sidebar on desktop, the History item in the drawer on Android) lists the runs by state (Running, Waiting, Failed, Stopped, Interrupted, Done) and opens a page for each. A long press on a run checks it and shows checkboxes (desktop: a checkbox column); the button then reads Clear selected, and otherwise Clear successful, which removes the runs that went well (no failure, not stopped) and keeps Failed, Stopped and Interrupted ones. On Android, swiping a run to the right removes it; on desktop the Delete key removes the checked runs. A waiting or running run can be neither checked nor removed.

- A run page shows its summary, start time and duration, counts, log and files grouped by result: failed first, then skipped, then done. Dates, Standardize, Rename and Save turn show each file before and after (name, size, dates; Save turn also its SHA-256). The other actions show the path, the result and where the file went. Paths carry the year ("2021/sub/a.jpg"). A Visual Dupes file that could not be moved shows its size.
- A run the app died in is shown as Interrupted at the next start.
- A run is kept for 24 hours after it ends (the 3 newest ended runs always stay, and past 50,000 file records in all the oldest go first), on the device only (desktop: a `history` folder beside the config file; Android: the app's private files). A removal shows "N runs removed" with an Undo for 8 seconds (swipe the notice away on Android, or use its close button on desktop, to make it final at once), and the runs go for good only then. Dismissing a job on the strip never touches it.
- **Retry failed (#83).** A run that ended Failed with a failed file shows **Retry failed (N)** on its page. It rescans, keeps only the files the run failed on, records the ones that are gone as Skipped ("no longer there or already handled") and applies the rest as a new run, linked to the first and reading "Retry of run #N: ...", then goes back to the list. Every action except Save turn and Trash restore conflicts can be retried. Trash delete asks "Delete for good?" first; a Trash restore whose name was taken meanwhile restores the rest and reports that file as Skipped. The button is hidden when the library (or the selected year, for an action that ran on one) is not the run's, for a Stopped or Interrupted run, and for a run recorded before #83 (it carries no origin). A restore of same-name files records the renamed ones as "restored as <name>"; its retry keeps the suffixes, and a retry that finds only the suffixed file, with the plain name taken since, reports it Skipped (#85). A Visual Dupes retry skips a file that is no longer the size the failed run saw ("changed since the failed run"); a run recorded before #181 has no size and is retried as before.
- Not built: undoing a run.

## Where it lives

See [[Architecture]]: `JobQueue` and `JobControl` in `:core`, the controllers of each platform, and the Android `JobService`. How the numbers behind it are tested: [[Development Conventions]].

# Osprey

Photo and video library cleanup tool for desktop (Windows/Unix) and Android. It sorts a library into year folders, strips sync copy-suffix noise, finds exact and visually-identical duplicates (burst-aware), fixes timestamps from EXIF, video metadata or the filename, and standardizes file names. No action deletes anything: unwanted files are moved to a `Trash` folder, which the user reviews, restores from or empties in the Trash screen.

Every action works the same way: **scan, review, apply**. Scan shows exactly what would change; apply performs that exact plan.

One Kotlin codebase: a platform-independent `:core` (all the planning logic) with a Compose Desktop app and a Jetpack Compose Android app on top. It is a Kotlin rewrite of a Python proof of concept that was validated against a real 10+ year photo library; the POC was the behavioral spec and was never published.

## Status

Shipped on desktop and Android: Reorg (gathering media from several folders), Flatten, Rename, Dedupe, Visual Dupes, Dates, Standardize, the Trash layout and the Trash screen (review, restore, delete), the one-time migration of old `TODELETE` folders, Settings (an output folder and input folders, remembered between launches), and background [[Jobs]] with progress, Stop and notifications. Dates is scan-only on Android (platform limit, see [[Product Requirements]]).

Next: saving a turn for PNG and HEIC, the pull-request checks, and the follow-ups listed in [[Roadmap]].

## Pages

- [[Product Requirements]]: the problem, principles, library layout, the action table, platforms
- Actions: [[Reorg|Action Reorg]], [[Flatten|Action Flatten]], [[Rename|Action Rename]], [[Dedupe|Action Dedupe]], [[Visual Dupes|Action Visual Dupes]], [[Dates|Action Dates]], [[Standardize|Action Standardize]], [[Migrate old trash|Action Migrate Old Trash]]
- Concepts: [[Settings]], [[Trash]], [[Trash screen|Trash Screen]], [[Jobs]], [[Date Resolution]], [[Android Platform]]
- [[Architecture]]: modules, the two platform interfaces, how each platform implements them, UI structure, CI
- [[Roadmap]]: what is done, what is next and why, issue by issue
- [[Development Conventions]]: commits, branches, tests, the local gate, the per-issue workflow

Screenshots and short clips of each action will be added once the app is finished.

## Links

- Code and README: [TomasGC/Osprey](https://github.com/TomasGC/Osprey)
- Backlog: [GitHub Issues](https://github.com/TomasGC/Osprey/issues) and the [project board](https://github.com/users/TomasGC/projects/13)
- License: GPL-3.0

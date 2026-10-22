# Planned: Settings

Issue [#39](https://github.com/TomasGC/Osprey/issues/39). **Not built yet.**

## Why

Today the user picks a library folder, then a year, every time the app opens. On Android media is spread over many places (Camera, WhatsApp, Pictures, Videos), so Osprey needs to know where to read from and where everything should end up, and remember it.

## What

A Settings page, opened from a cog icon next to the Trash icon (bottom of the side panel on desktop, the drawer on Android).

- **Output media folder:** the one root holding the year folders and the [[Trash]]. It replaces the library picker.
- **Input media folders:** a list with an add-folder button. Each entry has a **Move / Copy** switch with a tooltip: Copy keeps the original, and files already imported are skipped by content rather than imported again.
- Settings are saved between launches; nothing is asked twice. On Android this includes the persisted folder grant of every input and of the output.
- An input may not contain the output or sit inside it, and two inputs may not overlap; Settings rejects those with a clear message.
- Once an output folder is set, the action screens no longer ask for a folder, only for the year.

## Depends on

The Trash layout (#38, shipped).

## Next

[[Reorg|Planned Reorg]] reads these settings.

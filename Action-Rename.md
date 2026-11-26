# Rename

Strips the copy-suffix noise that sync tools and operating systems add to file names.

**Runs on:** the selected year folder. **Status:** shipped on desktop and Android.

## What it does

- Removes suffixes such as `(2)`, `_1`, `- Copy` and `copy 2` from a name when that is safe.
- The word `copy` is read in any case (#141). The same word in other languages is not recognised yet (#143).
- Multi-digit underscore suffixes (`_12`, `DSC_0067`) are left alone: those are real camera and sequence names, not copy markers.
- It never renames onto a name that is already taken. A file whose clean name is already used is skipped and reported, not overwritten. Those leftovers are usually exact copies that [[Dedupe|Action Dedupe]] then handles.
- A clean name used in another case is taken too (#132): `photo (1).jpg` next to `photo.JPG` is skipped and reported.

## Notes

- Idempotent: after apply, a second scan finds nothing new.
- Runs after Flatten and before Dedupe in the suggested order, so the copies it frees up are easier to see.

_Screenshots and a short clip will be added once the app is finished._

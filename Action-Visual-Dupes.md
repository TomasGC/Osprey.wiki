# Visual Dupes

Finds the same picture saved as different bytes (recompression, re-export, a forward through a messaging app), which byte-level [[Dedupe|Action Dedupe]] can never catch. It is the only action that needs a human review per group.

**Runs on:** the selected year folder. **Status:** shipped on desktop and Android. Since #38 unchecked files go to `Trash/<year>/VisualDupes`.

## What it does

- Images and videos are compared with a perceptual hash (videos use one representative frame, the same one shown on the card). The hash is computed from a copy decoded at about 128 px on its longest side, never from the full-resolution image (#49): that is what lets Android scan a year of 12 to 40 MP photos inside its app memory limit.
- **Burst-mode frames** (visually near-identical but distinct real shots) are recognized and never treated as duplicates of each other.
- The match threshold is deliberately strict (#26): distinct-but-similar shots of the same scene are not grouped.
- HEIC photos are compared too (#59). On desktop each is decoded whole through ffmpeg, about 0.5 s per photo, so a year of 3000 HEIC photos takes around 25 minutes to scan; the hash is never taken from the embedded thumbnail, because it can drift past the match threshold. A HEIC and the JPEG Samsung saves of the same moment do not match until #51 applies the JPEG's stored orientation (distance 32 as stored, 0 with it applied).
- It is always **review before apply**, per group. The user checks the ones to keep; "Move unchecked" sends the rest to `Trash/<year>/VisualDupes`. At least one file must stay checked, and a group with nothing unchecked moves nothing.
- A name collision in the Trash gets `__dupN`. A file that vanished since the scan is skipped, not an error.

## The screen

A grid of groups with stats chips, a lightbox preview, and burst badges. Video cards show the representative frame with a play badge; on desktop a click opens the file in the system player (no inline playback). On Android the grid wraps to about two columns on its own.

## Notes

- This action has no automatic apply by design: perceptual similarity can still be wrong, for example an annotated photo against its clean original.
- Recompression is proven end to end against real JPEGs in a permanent test.
- Measured for #49 on a copy of the real test set: a recompressed copy (JPEG quality 0.6) stays within the threshold of 2 of its original on all 91 photos checked (80 at distance 0, 11 at 2; a full-resolution decode gives 87 and 4), and no two distinct photos came within it. Hashes made at 128 px differ from full-resolution hashes by up to 10 bits, which does not matter because a hash is only ever compared with hashes made the same way. 256 px is the fallback if real libraries show missed duplicates.

_Screenshots and a short clip will be added once the app is finished._

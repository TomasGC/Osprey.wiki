# Visual Dupes

Finds the same picture saved as different bytes (recompression, re-export, a forward through a messaging app), which byte-level [[Dedupe|Action Dedupe]] can never catch. It is the only action that needs a human review per group.

**Runs on:** the selected year folder. **Status:** shipped on desktop and Android. Since #38 unchecked files go to `Trash/<year>/VisualDupes`.

## What it does

- Images and videos are compared with a perceptual hash (videos use one representative frame, the same one shown on the card). The hash is computed from a copy decoded at about 128 px on its longest side, never from the full-resolution image (#49): that is what lets Android scan a year of 12 to 40 MP photos inside its app memory limit.
- **Burst-mode frames** (visually near-identical but distinct real shots) are recognized and never treated as duplicates of each other. They are known by `BURST` followed by digits in the file name, in any case (#141), so a burst lowercased by another tool is still one. `BURST` at the end of a word (`sunburst2`, `star-burst1`) is not one.
- The match threshold is deliberately strict (#26): distinct-but-similar shots of the same scene are not grouped.
- Photos are compared upright (#51). A JPEG or PNG stored sideways with an orientation tag and the same photo with its pixels already turned hash alike; a HEIC is read through its own rotation property. A turn saved into the file (#61, #70, #71) changes nothing here: the photo is compared upright either way.
- On desktop, the large preview of a HEIC whose rotation cannot be read says "Rotation could not be read: the photo may be shown sideways" (#206).
- HEIC photos are compared too (#59). The hash is never taken from the embedded thumbnail, which can drift past the match threshold. A HEIC and the JPEG Samsung saves of the same moment match (#51).
- WebP, AVIF and TIFF photos are compared too (#62). Desktop decodes WebP and AVIF through `ffmpeg` and TIFF through `ImageIO`. Android decodes WebP, AVIF from Android 12, and no TIFF. A photo the device cannot decode is counted in the scan's summary and listed as failed in the History, like a damaged one, and the rest are still compared. Its card says "Preview unavailable".
- Desktop scans several files at once, one per core and four at most (#87), with the same hashes and groups as one at a time. Measured: 190 HEIC photos in 40 s instead of 245 s, about 1.4 GB of memory. Very large photos run fewer at once. With 8K video, memory can go higher. Android scans one at a time.
- A file that gives no picture is counted in the scan's summary and listed as failed in the History (#87); a missing `ffmpeg` is said. A video of a second or less is compared by its first frame.
- It is always **review before apply**, per group. The user checks the ones to keep; "Move unchecked" sends the rest to `Trash/<year>/VisualDupes`. At least one file must stay checked, and a group with nothing unchecked moves nothing.
- A name collision in the Trash gets `__dupN`. A file that vanished since the scan is skipped, not an error. So is one that is no longer the size the scan saw, for example when another file has taken its name (#181). The size a saved turn left is accepted. Only sizes are compared.
- A Trash name that differs only by case is a collision too (#132).

## The screen

A grid of groups with stats chips, a lightbox preview, and burst badges. Video cards show the representative frame with a play badge; on desktop a click opens the file in the system player (no inline playback). On Android the grid wraps to about two columns on its own.

On Android the preview uses the whole window, with the controls beside the photo when it is wider than tall and below it otherwise. Rotating keeps the preview, the turn and the ticks; Back closes only the preview (#181).

## Notes

- This action has no automatic apply by design: perceptual similarity can still be wrong, for example an annotated photo against its clean original.
- Recompression is proven end to end against real JPEGs in a permanent test.
- Measured for #49 on a copy of the real test set: a recompressed copy (JPEG quality 0.6) stays within the threshold of 2 of its original on all 91 photos checked (80 at distance 0, 11 at 2; a full-resolution decode gives 87 and 4), and no two distinct photos came within it. Hashes made at 128 px differ from full-resolution hashes by up to 10 bits, which does not matter because a hash is only ever compared with hashes made the same way. 256 px is the fallback if real libraries show missed duplicates.

- Measured for #51 on a copy of the real test set (122 files, 41 JPEGs with a rotation tag): a recompressed copy with the rotation baked in (quality 0.6) stays within the threshold of 2 on 93 of 99 JPEGs, 67 of them at distance 0; before, only the 58 untagged photos did. The six that miss are at distance 4 and at 0 at full resolution: the 128 px decode samples from the stored corner, so a turned copy lands on a slightly different grid. The closest pair of distinct non-burst photos is above 8 and the closest burst pair is 6, so the strict threshold stays at 2.

_Screenshots and a short clip will be added once the app is finished._

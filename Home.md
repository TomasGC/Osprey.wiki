# Osprey

Photo/video library cleanup pipeline — flatten nested date folders, strip sync/OS duplicate-copy suffixes, remove byte-identical duplicates, find visually-identical duplicates (perceptual hash, burst-aware), fix timestamps from EXIF/video metadata or the filename, and standardize filenames.

Proven as a Python/pywebview desktop app against a real 10+ year photo library. Being rebuilt from scratch in Kotlin to reach native Windows/Unix desktop and Android from one codebase — see [[Product Requirements]] for what it does and [[Architecture]] for how.

## Pages

- [[Product Requirements]] — what the tool does, from a user point of view, validated by the Python POC
- [[Architecture]] — module layout (`:core`/`:desktop`/`:app`), the two storage/metadata interfaces, CI
- [[Roadmap]] — backlog sequencing, issue by issue
- [[Development Conventions]] — commit format, branch naming, test tiers, CI wiring

## Backlog

Tracked as [GitHub Issues](https://github.com/TomasGC/Osprey/issues) and the [project board](https://github.com/users/TomasGC/projects/13).

# Planned: Trash screen

Issue [#41](https://github.com/TomasGC/Osprey/issues/41). **Not built yet.**

## Why

Once actions park files in the [[Trash]], the user needs one place to see what is waiting and to empty it deliberately, instead of hunting for folders.

## What

- A Trash screen on desktop and Android, opened from a trash-bin icon next to the Settings cog.
- Tabs per year, sub-tabs per action, listing the files in `Trash/<year>/<action>/`.
- A clear button on top of the tabs for the selected scope, and a static footer button with the trash-bin icon that clears everything. Both ask for confirmation, and the confirmation states the file count.
- The planner lives in `:core` and is tested against the in-memory fake, so deleting can never happen outside `Trash`.
- Removing a file is the only irreversible step in Osprey: it needs an explicit confirmation and reports what it deleted.

## Depends on

The Trash layout (#38) and [[Settings]] (#39), both shipped; the icon sits next to the Settings cog.

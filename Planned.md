# Planned

What is decided and waiting in the backlog. Each section says what will change for the user, with a drawing, and what is still open. When an issue is done, its section moves into the product pages and the [[Roadmap]].

## #85 Restoring two files with the same name

```mermaid
flowchart TB
    R["Restore: Dedupe/IMG_001.jpg and VisualDupes/IMG_001.jpg ticked together"] --> Q{"Same name in the same year?"}
    Q -->|"No"| OK["Restored under its own name"]
    Q -->|"Yes, the first file"| F["2021/IMG_001.jpg"]
    Q -->|"Yes, the next ones"| N["2021/IMG_001_VisualDupes.jpg"]
    L["A file with that name already in the library"] --> C["Existing dialog: keep library copy, replace, or keep both as name__dupN"]
```

Today the second file stays in the Trash and is reported as failed. The dialog for a clash with a file already in the library is unchanged.

## Also planned

- #84 Standardize: use the file name's local time for videos shot in another timezone.
- #86 Android: copying through the Storage Access Framework stays fast as a folder grows.
- #87 Desktop: Visual Dupes on a large HEIC library decodes several photos at once.
- #88 Check Samsung Gallery's Revert and saving on cloud and SD-card folders.
- #90 Measure the history store and the Save turn hash on a phone.
- #92 Remove the old folders system and the Migrate old trash action for good.
- #96 Update the dependencies automatically with Dependabot (after Condor#28).
- #107 Lint the instrumented-test module with detekt.
- #114 Android: keep the running job's card in front when a result is stacked with it.

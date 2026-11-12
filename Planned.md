# Planned

What is decided and waiting in the backlog. Each section says what will change for the user, with a drawing, and what is still open. When an issue is done, its section moves into the product pages and the [[Roadmap]].

## #91 A Move input that is already in the library

Two situations look the same to the app: the content of an input file is already in the library.

```mermaid
flowchart LR
    subgraph A["A. A Move was interrupted"]
        A1["Copy checked: identical"] --> A2["App stops before the delete"]
        A2 --> A3["Original still in the input folder"]
    end
    subgraph B["B. The same photo came from elsewhere"]
        B1["Another input, or copied by hand"] --> B2["Library already holds the photo"]
        B2 --> B3["Input folder also holds it"]
    end
    A3 --> D{"Content already in the library?"}
    B3 --> D
    D -->|"Move input"| M["Dialog: which files do you want to keep?"]
    D -->|"Copy input"| S["Skipped, as today"]
    M --> T["Unticked files go to the Trash"]
```

Today the file is skipped and stays in the input folder. Planned: one dialog, laid out like the Windows file conflict dialog, **ticked means keep**, an unticked file goes to the **Trash**.

```
┌─ Which files do you want to keep? ──────────────────────────────────┐
│  View: (•) Miniatures  ( ) Details                                   │
│  [ ] Files from WhatsApp/Media        [ ] Files already in 2019      │
│                                                                      │
│  a.jpg                                                               │
│  [x] [thumb] 22 Oct 2026 11:21        [x] [thumb] 22 Oct 2026 11:21  │
│              784 KB                               784 KB             │
│  b.jpg                                                               │
│  [ ] [thumb] 03 Mar 2019 09:02        [x] [thumb] 03 Mar 2019 09:02  │
│              1.2 MB                               1.2 MB             │
│  ... the list scrolls ...                                            │
│                                                                      │
│  1 file will go to the Trash                    [Continue] [Cancel]  │
└──────────────────────────────────────────────────────────────────────┘
```

| Left box | Right box | What happens to that pair |
|---|---|---|
| ticked | ticked | nothing |
| unticked | ticked | the input file goes to the Trash (the Move is finished) |
| ticked | unticked | the library file goes to the Trash |
| unticked | unticked | both go to the Trash |

- The header checkbox of a column ticks or unticks the whole column. A click on a miniature opens the zoomable preview.
- **Details** view: no pictures, a compact list; each file name is a link that opens the same preview.
- Only files whose content is identical are listed (same size, then same SHA-256). A half copy is never in the list and its original is never touched.
- Only inputs set to **Move** get this dialog; **Copy** inputs keep skipping what is already copied.
- Open: which boxes start ticked, where a trashed input file goes in the Trash, the cost on Android (another provider).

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

## #83 Retry the failed files of a run

```mermaid
sequenceDiagram
    actor U as User
    participant H as History run page
    participant Q as Job queue
    U->>H: opens a run with failed files
    H-->>U: Failed (2), Done (2998), Retry failed
    U->>H: presses Retry failed
    H->>Q: new run of the same action on those 2 files
    Q-->>H: each file Done, or Failed again with the new reason
```

Open: which actions can be retried, and whether the new run is linked to the first.

## Also planned

- #84 Standardize: use the file name's local time for videos shot in another timezone.
- #86 Android: copying through the Storage Access Framework stays fast as a folder grows.
- #87 Desktop: Visual Dupes on a large HEIC library decodes several photos at once.
- #88 Check Samsung Gallery's Revert and saving on cloud and SD-card folders.
- #90 Measure the history store and the Save turn hash on a phone.
- #92 Remove the old folders system and the Migrate old trash action for good.
- #96 Update the dependencies automatically with Dependabot (after Condor#28).
- #107 Lint the instrumented-test module with detekt.
- #108 Android: post the result of a job that ends before the service watches.
- #109 History: keep runs for 24 hours after they end instead of the last 10.
- #110 History: clear successful runs, select and remove runs.
- #111 Android: a job that starts while the job service is stopping runs without a service.
- #112 Android: pace the notification updates so the last one is never dropped.

```mermaid
flowchart LR
    C["Queue changes: now"] --> D{"Last post under 0.5 s ago?"}
    D -- "no" --> P["Post now"]
    D -- "yes" --> W["Hold the latest state"] --> L["Post it when 0.5 s are up"]
```

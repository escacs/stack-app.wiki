Open **Project** (`⌘1` / `Ctrl+1`) to inspect and maintain everything imported into the active project.

## Imports tab

By default, **Imports** opens in **Folders** view (toggle between **Folders** and **List** at the top right; your choice is remembered):

- **Needs you** — attention cards grouped by state, each with its bulk action right on the card (**Update all**, **Restore files**).
- **Folders** — one card per kind (`Skills`, `Components`, `Styles`, `Templates`, `Workers`, `Libraries`), plus **Found in this project** if untracked folders match stack entries.

Click a folder card (or switch to **List**, or filter with the search box) to see rows. Clicking any row opens its **Details pane** on the right with:

- **Meta strip** — current state, copyable project path, and source commit (`@sha`).
- **Review changes** — unified diff with line numbers on both sides, `+` / `−` gutters, folded unchanged runs, and an **Expand** button for a wide side-by-side comparison dialog.
- **Per-file conflict choices** — when both you and upstream changed a file, choose **Keep mine**, **Take upstream** (saves yours as `<file>.mine`), or **Merge** (three-way merge with `<<<<<<<` conflict markers on overlapping lines), and click **Preview** to dry-run before applying.
- **Header actions** — the primary action (**Update**, **Review changes**, or **Restore files**) sits in the details pane header, with **Remove** and secondary actions in `⋯`.

### Import states

| State | Meaning |
| --- | --- |
| **Up to date** | Project files match the stack version recorded in `stack.toml`. |
| **Update available** | The stack repository has newer content for this entry. |
| **Edited** | One or more imported files were edited locally. |
| **Missing files** | One or more tracked files are missing (**Restore files** puts them back without overwriting edits). |
| **Gone** | The entry was removed from the stack repository, though local files remain. |

### Adopting existing folders

- Open **Found in this project** to view auto-detected folders with **Identical** or **Differs** hints and click **Adopt** to record them in `stack.toml` without modifying files.
- Or click `⋯` in the Project header → **Adopt a folder…** to pick any folder inside the project and match (or type) an entry ID.

## Worktrees & Threads tabs

- **Worktrees** — appears when the project has multiple Git or T3 Code worktrees. Shows branch, path, **Importing here** / **Up to date** / **Not set up**, and **Update all worktrees** in the header.
- **Threads** — appears when T3 Code is available. Lists project threads, their branch/model/provider, pending request badges, and links to open them in T3 Code.

See also: [[Browse]], [[Remote Hosts and T3 Code]], [[Keyboard Shortcuts]].

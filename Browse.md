Open **Browse** (`⌘2` / `Ctrl+2`) to search, inspect, and import entries from your stack repository.

## Folders, presets & filters

- **Folders view** *(default)* opens on one card per kind (**Skills**, **Components**, **Styles**, **Templates**, **Workers**, **Libraries**, plus **Presets**). Click a card to drill in (`Catalog / Skills`), or switch to **List** for collapsible kind sections.
- **Search** (`/` from anywhere) searches names, summaries, tags, IDs, and targets across the catalog.
- **Kind** and **Filter / Sort** menus filter by **Stable**, **Experimental**, **Custom**, **Imported**, or **Not imported**, and sort by **Name**, **Size**, **Status**, or **Recently imported**.
- **Presets** (the **Presets** card) let you inspect named entry bundles and import all members in one combined **Import plan**.
- **Refresh** (`r`) reloads the catalog; the `⋯` menu provides **Pull latest from origin** and **Copy catalog path**.

## Details pane (`EntryPreview`)

Clicking an entry opens the right-hand details pane (or slide-over sheet at `≤ 960px`):

- **Header:** Kind & status, summary, **`Import ▾`** split menu (**Import**, **Send to T3 thread…**, **Push to remote…**, **Copy entry ID**), and close (`Esc`).
- **Overview tab:** Destination path, clickable tags, `Requires`, `Related`, `Cited by`, `Upstream` source metadata, and rendered documentation.
- **Files tab:** Inline image previews, total file count and size, clickable file tree, and file contents.

## Import plan & batch importing

Press `i`, `⌘Enter` / `Ctrl+Enter`, or click **Import** to open the **Import plan** modal before anything is written:

- Displays every file grouped by folder: **`+`** (new file), **`!`** (collision — existing file differs), **`~`** (overwrite).
- Lists auto-included dependencies (`needed by …`) and `.gitignore` updates.
- Lets you customize **Destination folder** (skills default to `.agents/skills/<name>` with a `.claude/skills/<name>` link; components prompt for a path like `src/components/<name>`).
- Completed imports show a toast with **Undo**.

### Multi-select & library batch imports

- Select multiple rows with `Ctrl/Cmd+Click`, `Shift+Click` (range), `Space` (toggle cursor row), or `a` / `Ctrl+A` (select all not-imported rows in view).
- Inside a component library folder, click **Import all N** in the toolbar to import the entire library in one plan.

See also: [[Project]], [[Marketplaces]], [[Keyboard Shortcuts]].

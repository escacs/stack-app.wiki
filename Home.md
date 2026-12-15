# Stack

**Stack** (v0.4.1) is the desktop app and CLI by [escacs](https://escacs.net) for managing reusable agent skills, UI components, styles, templates, worker profiles, and presets across your projects.

Built with Tauri 2, SolidJS, and Vite for **macOS** (Apple Silicon & Intel), **Windows**, and **Linux**.

## Highlights

- **Calm 48px shell:** One header with a project/worktree scope switcher, `Project | Browse | Marketplaces | Repo`, borderless light & dark surfaces, and a command palette (`⌘K` / `Ctrl+K`).
- **Project:** Folder overviews grouped by *Needs you* (`Update all`, `Restore files`) and kind, plus a unified-diff details pane (with side-by-side expand and per-file `Keep mine` / `Take upstream` / `Merge` choices), folder adoption, **Worktrees**, and **Threads**.
- **Browse:** Folder cards by kind and **Presets**, fast search (`/`), multi-select batch imports, live doc/file previews, and an **Import plan** modal before anything touches disk.
- **Marketplaces:** Browse external **Claude Skills** marketplaces and **shadcn/ui** registries — add items to a project or curate them into your stack repo.
- **Repo:** Edit entry metadata with live autosave, inspect diffs, check your GitHub role and branch-protection workflow, and commit/push or open pull requests from **Changes**.
- **Remote hosts & T3 Code:** Push entries over SSH to remote projects, list **T3 Connect** linked environments, and inject entries into T3 Code threads.

## App Guide

- [[Install]] — macOS (`.dmg`), Windows (`.exe`), Linux (`AppImage`, `.deb`, `.rpm`), and the `stack` CLI
- [[First Run]] — Stack repository setup, worker selection, project picker, and Home
- [[Project]] — Tracked imports, diffs, conflict choices, adopt, worktrees, and T3 threads
- [[Browse]] — Folder cards, presets, search, batch import, and the Import plan
- [[Marketplaces]] — Claude Skills marketplaces and shadcn/ui registries
- [[Repo]] — Curating entries, GitHub roles, diffs, and creating pull requests
- [[Remote Hosts and T3 Code]] — SSH remote projects, T3 Connect, and thread injection
- [[Keyboard Shortcuts]] — Global, customizable, and Browse shortcuts
- [[Settings and Storage]] — Settings tabs, `config.json`, `stack.toml`, and `.gitignore`
- [[Updates and Releases]] — Signed in-app updates, nightly builds, and CLI updates
- [[Portability]] — Plain Git model, `stack.toml`, AI coding harnesses, and OS support
- [[Troubleshooting]] — Common issues and fixes
- [[Development]] — Contributing, checks, architecture, and mock bridge

## CLI (`@escacs/stack-cli`)

- [[CLI Overview]] — Installation, repo resolution, and architecture
- [[CLI Quick Tour]] — Creating/connecting a stack repo, browsing, importing, and updating
- [[CLI Importing]] — `init`, `import`, `status`, `update`, `remove`, `sync`, `restore`, `stack.toml`
- [[CLI Presets]] — Named bundles of entries
- [[CLI Output Modes]] — `--json` contract, `--color`, sanitization, and exit codes
- [[CLI Environment and Flags]] — Global flags and environment variables
- [[CLI Recipes]] — Team workflows, marketplaces, T3 Code, and CI scripting

---

Repo documentation: [README](https://github.com/escacs/stack-app/blob/main/README.md) · [INSTALL](https://github.com/escacs/stack-app/blob/main/docs/INSTALL.md) · [USAGE](https://github.com/escacs/stack-app/blob/main/docs/USAGE.md) · [UPDATES](https://github.com/escacs/stack-app/blob/main/docs/UPDATES.md) · [PORTABILITY](https://github.com/escacs/stack-app/blob/main/docs/PORTABILITY.md)

Open **Marketplaces** (`⌘3` / `Ctrl+3`) to discover skills and components from external ecosystems alongside your stack repository.

## Built-in sources

- **Anthropic Skills** (`anthropics/skills`, Claude Skills format)
- **shadcn/ui** (`https://ui.shadcn.com/r/registry.json`, shadcn/ui component registry)

## Browsing & installing

- Filter by text in **Search marketplaces**, pick a specific **Source**, or narrow by **Kind** (`All kinds`, `Skills`, `Components`).
- **Add to project** — imports the skill or component directly into your active project.
- **`⋯` → Add to stack repo…** *(requires contributor/maintainer access)* — opens the curate dialog to choose kind, slug, summary, and tags, saving the new entry to your stack repository's working tree and navigating to **Repo › Changes** ready to commit or open a PR.
- **`⋯` → Copy install command / Open docs** — copies the equivalent `stack marketplace install …` command or opens the item's documentation link.

## Managing sources

Click **Sources…** in the toolbar to:

- Toggle any source on or off without deleting it.
- Add custom **Claude Skills** marketplaces (`.claude-plugin/marketplace.json`), **GitHub skills repos** (`owner/repo` with `skills/*/SKILL.md`), or **shadcn/ui registries** (`registry.json`).
- Remove custom sources or click **Reset to defaults**.

See also: [[Repo]], [[Browse]], [[CLI Quick Tour]].

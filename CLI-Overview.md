`@escacs/stack-cli` is a standalone, zero-dependency Node.js (`>=22`) CLI for managing reusable skills, components, styles, templates, presets, external marketplaces, and T3 Code worktrees.

Full README: [packages/cli/README.md](https://github.com/escacs/stack-app/blob/main/packages/cli/README.md)

## Installation

```sh
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/escacs/stack-app/main/install.sh | sh

# Windows (PowerShell)
irm https://raw.githubusercontent.com/escacs/stack-app/main/install.ps1 | iex

# npm / npx
npm install -g @escacs/stack-cli
npx @escacs/stack-cli@0 list
```

If another `stack` binary (such as Haskell Stack) is already on `PATH`, use `stack-cli` — every command is identical.

## Stack repository resolution

1. `--stack <path>`
2. `STACK_DIR`
3. `ESCACS_STACK`
4. `stackPath` in `~/.config/stack/config.json` (or `$XDG_CONFIG_HOME/stack/config.json`)
5. `~/stack`
6. `~/escacs/stack`

If `<stack>/tools/stack/cli.mjs` is present, catalog and project commands automatically delegate to it; otherwise `@escacs/stack-cli` runs natively on any standard stack repository.

## Pages

- [[CLI Quick Tour]] — Create/connect a stack repo, browse, import, marketplaces, T3 Code, and skills
- [[CLI Importing]] — `init`, `import`, `status`, `update`, `remove`, `sync`, `restore`, `stack.toml`
- [[CLI Presets]] — Named bundles of entries
- [[CLI Output Modes]] — `--json` contract, `--color`, sanitization, and exit codes
- [[CLI Environment and Flags]] — Global options and environment variables
- [[CLI Recipes]] — Team curation, CI scripting, and multi-harness workflows

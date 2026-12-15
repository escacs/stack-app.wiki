## Create or connect a stack repository

```sh
# Scaffold a new standalone stack repository
stack repo init ~/my-stack

# Or connect an existing local or GitHub stack repo
stack repo connect owner/my-stack --dir ~/my-stack
stack repo info
```

## Browse & import into a project

```sh
stack list
stack search testing
stack show skill/starter

cd /path/to/your-project
stack init
stack import skill/starter
stack status
stack update
stack sync
```

## Presets

```sh
stack preset list
stack preset show starter
stack preset apply starter --dry-run
stack preset apply starter
```

## External marketplaces

```sh
stack marketplace add anthropic anthropics/skills --type claude-skills
stack marketplace add shadcn https://ui.shadcn.com/r --type shadcn
stack marketplace search button
stack marketplace install shadcn:button
stack marketplace install anthropic:pdf
```

## T3 Code & agent skills

```sh
stack t3 status
stack t3 register --title "My Project"
stack t3 inject skill/starter --new --prompt "Follow this workflow" --inline
stack t3 sync-worktrees

stack skill status
stack skill install
```

See also: [[CLI Importing]], [[CLI Output Modes]], [[CLI Recipes]].

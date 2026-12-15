## Curate a marketplace item & open a PR

```sh
stack auth status
stack repo curate anthropic:pdf --kind skill --summary "PDF extraction & editing" --tags pdf,docs
stack repo publish --pr --message "Add pdf skill"
```

## Sync skills across all agent harnesses

```sh
stack skill status
stack skill install --all    # ensures ~/.claude and ~/.agents as well as detected tools
```

## Sync imports across git / T3 worktrees

```sh
stack t3 sync-worktrees --restore
```

## Check project status in CI

```sh
stack status --json
```

See also: [[CLI Quick Tour]], [[CLI Output Modes]].

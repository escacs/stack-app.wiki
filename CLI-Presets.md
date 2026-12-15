Presets are named bundles of stack entries stored in your stack repository's `presets/` folder.

## Commands

```sh
# List available presets
stack preset list

# Inspect a preset's member entries and destinations
stack preset show starter

# Preview every file a preset would write
stack preset apply starter --dry-run

# Apply the preset into the current project
stack preset apply starter
```

Pass `--force` to overwrite colliding files, or `--json` for machine-readable output.

See also: [[CLI Importing]], [[Browse]].

Stack is the desktop client for the escacs/stack library: a Tauri 2 app with a SolidJS renderer. Pitch black, mono, minimal.

It lists the entries the stack holds, imports the ones you pick into a project folder, and tracks what it imported so you can update, remove or re-sync later. Every stack operation runs the stack's own CLI with `--json`; the app contains no import logic.

First-run flow:

```text
open -> choose who -> choose project -> browse + installed
```

## Pages

- [[Install]] — AppImage, Flatpak draft, prerequisites, provisioning, uninstall
- [[First Run]] — stack setup screen, who, project, switching later
- [[Browse]] — the catalog: home, kinds, search, entry pages, import
- [[Installed]] — row states, actions, presets, app updates
- [[Keyboard Shortcuts]] — keys per screen
- [[Settings and Storage]] — config.json, project files, caches, data sources
- [[Updates and Releases]] — update channel and cutting a release
- [[Troubleshooting]] — symptom table
- [[Development]] — build, tests, bridge, mock preview, layout, icons
- [[Portability]] — distro support and known limits

## CLI

The stack CLI lives in the private escacs/stack repo, and these pages document its behaviour: [[CLI Overview]], [[CLI Quick Tour]], [[CLI Discover]], [[CLI Importing]], [[CLI Presets]], [[CLI Remote Libraries]], [[CLI Recipes]].

Repo docs this wiki condenses: https://github.com/escacs/stack-app/blob/main/docs/USAGE.md, https://github.com/escacs/stack-app/blob/main/docs/INSTALL.md, https://github.com/escacs/stack-app/blob/main/docs/UPDATES.md, https://github.com/escacs/stack-app/blob/main/docs/PORTABILITY.md.

See also: [[Install]], [[First Run]], [[Browse]], [[Installed]].

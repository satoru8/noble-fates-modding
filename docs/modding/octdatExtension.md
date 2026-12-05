# NF OctDat VSCode Extension

The [NF OctDat extension](https://marketplace.visualstudio.com/items?itemName=Satoru.NF-OctDat) turns Visual Studio Code into a full editing environment for octdat files. Beyond syntax highlighting it indexes every id in your workspace, understands inheritance and references, and catches mistakes before the game ever sees them.

Install it by searching `octdat` in the VSCode extensions view, or from the [marketplace page](https://marketplace.visualstudio.com/items?itemName=Satoru.NF-OctDat).

**Theme**: the extension's highlighting is built around the Default Dark+ theme. Other themes work, but colors are tuned for Dark+.

## The Most Important Setup Step

The extension becomes dramatically more useful once it can see the base game files. Run `OctDat: Add Base OctDat Folder to Workspace...` from the command palette. It attempts to auto-detect common Steam install paths first, then falls back to manual folder selection. The folder you want is:

```
<SteamLibrary>\steamapps\common\Noble Fates\Noble Fates_Data\StreamingAssets\OctDats
```

With base files present, go to definition and find references work across the entire game, unknown-reference warnings become accurate, and you can browse how the game itself defines anything you are overriding.

Without base files the extension still works, it just cannot tell the difference between a typo and a valid base game id. When it detects many unknown references it will prompt you to add the base folder.

## Navigation and Indexing

The extension maintains a live index of every id defined or referenced in your workspace.

- **Go to Definition**: `Ctrl+Click` or `F12` on any id or `<...>` reference jumps to where it is defined
- **Find All References**: `Shift+F12` shows everywhere an id is used
- **Local id resolution**: `.ChildId` shorthand resolves to the fully qualified id automatically
- **Mod tracking**: definitions and references know which mod they came from
- **Status bar**: shows indexing state, wait for `OctDat: Indexed` before relying on navigation

After adding or removing many files, run `OctDat: Rebuild Index` to refresh.

## Diagnostics

Real-time warnings and errors as you type, several with quick fixes:

- Unknown references (when base files are present)
- Inline `//` comments after code, which the game parser does not support. Comments must be full-line
- Mismatched or unclosed `{}` and `[]` braces
- Missing space before `=`, which can break parsing
- Missing space after `=` (style hint)

## CodeLens

Inline annotations above id definitions:

- **Definition counts** with mod sources, so you can see at a glance when multiple mods define the same id
- **Duplicate detection**, warns when the same mod is installed multiple times
- **Inheritance chain**, shows which ids inherit from the current definition
- **Reference usage**, where the id is referenced via `<...>` tags
- **Local id resolution**, what a `.ChildId` resolves to

## Snippets

Tab-completable templates for common patterns. Type the prefix and press `Ctrl+Space`, then move through the fields with `TAB`.

| Prefix | Generates |
|--------|-----------|
| `newid` | New id skeleton |
| `meta` | Mod metadata header |
| `category` | Item category |
| `newitem` | Stacked item |
| `weapon` | Weapon |
| `corpse` | Corpse |
| `farm` | Farm |
| `meal` | Meal |
| `ingredient` | Recipe ingredient |
| `recipe` | Crafting recipe |
| `recipeCombo` | Combo recipe |
| `prop` | Prop |
| `prefab` | Prefab reference |
| `research` | Research entry |
| `researchBase` | Research base |
| `substance` | Substance |
| `workbench` | Workbench |

## Side Panel

The extension adds a Noble Fates icon to the activity bar. The panel contains:

- **Workspace status dashboard**: index state, base octdat detection, indexed file and unique id counts, unknown reference counts, last rebuild time
- **OctMod.info creator**: interactive form for mod metadata covering name, preview, description, compatibleVersions, compatibilityPatches, dependencies, localize, and defaultOrder, with folder navigation to pick the target location
- Quick actions: rebuild index, add base octdat folder
- Link to this documentation

## Commands

| Command | Effect |
|---------|--------|
| `Format .octdat Files in Directory` | Formats every octdat file in a folder, also `Ctrl+K 8` |
| `Create OctMod.info` | Creates a mod metadata file, also `Ctrl+K 9` |
| `OctDat: New Mod...` | Scaffolds a new mod |
| `OctDat: Add Base OctDat Folder to Workspace...` | Adds base game files for full navigation |
| `OctDat: Rebuild Index` | Manually refreshes the index |
| `OctDat: Show ID Definitions` | Views all definitions of an id with mod info |
| `OctDat: Show Overridden / Conflicting IDs` | Lists ids defined in more than one place |
| `OctDat: Toggle Live Indexing` | Enables or disables live indexing |
| `OctDat: Open Graph View` | Opens the graph view |

## Keybindings

| Keys | Action |
|------|--------|
| `Shift+Alt+F` | Format document |
| `F12` | Go to definition |
| `Shift+F12` | Find all references |
| `Ctrl+K 8` | Format all octdat files in directory |
| `Ctrl+K 9` | Create OctMod.info |

## Settings Worth Knowing

Search `octdat` in VSCode settings.

- `octdat.formatOnSave`: automatically format octdat files on save, default off
- `octdat.useTooltips`: hover tooltips, default on
- `octdat.indentation`: tab (default), two spaces, or four spaces
- `octdat.index.maxFilesForLiveIndexing`: disables live indexing above this file count, useful for huge workspaces
- `octdat.liveIndexing.debounceMs`: typing pause before live indexing runs
- `octdat.base.autoDetect.enabled`: auto-detect the base octdat folder
- `octdat.sidePanel.showWorkspaceStatus`: show or hide the dashboard

## Troubleshooting

- Highlighting missing: reload the window and confirm the file uses the `.octdat` extension. `.octdat.bak` backup files are also supported
- Navigation dead: check the status bar shows `OctDat: Indexed`, then rebuild the index
- Everything flagged unknown: your base octdat folder is missing, add it with the command above

Bugs and feature requests go to the [GitLab issue tracker](https://gitlab.com/satoru8/noblefates-octdat-plist-tmlanguage/-/issues).

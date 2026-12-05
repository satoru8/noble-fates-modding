# Wiki Authoring

Any mod can ship its own wiki pages. Drop markdown files into a `Wiki` folder inside your mod and NFWiki discovers, indexes, and searches them automatically, no code required. The same format is used by the built-in editor, so everything here applies to player submissions too.

## How Discovery Works

NFWiki scans every installed mod's folder for `Wiki/*.md` files:

- Folders under `Wiki/` become index categories, so `Wiki/Guides/Basics.md` appears under *Guides*
- The first `# ` heading becomes the page title, falling back to the file name
- Article content re-reads from disk every time a page is shown, so edits to an existing page appear as soon as you navigate back to it
- New files, renames, and new folders need an index rebuild: restart the game, or enable the **Watch Wiki Files** setting, which rebuilds the index within a second or two of any change while the wiki window is open

## Markdown Syntax

The renderer is a custom subset of markdown, tuned for the game's interface:

| Syntax | Renders as |
|:-------|:-----------|
| `**bold**` or `__bold__` | bold text |
| `*italic*` or `_italic_` | italic text |
| `***bold italic***` | bold italic |
| `` `code` `` | inline code styling |
| `#` to `####` | headers, largest to smallest, in the game's header color |
| `-`, `*`, `+` | bullet lists, indent two spaces per nesting level |
| `1.` | numbered lists |
| `>` | quote blocks, indented |
| `> [!NOTE]` `[!TIP]` `[!WARNING]` `[!IMPORTANT]` `[!CAUTION]` | colored callout blocks |
| three backticks on their own lines | fenced code blocks, indented |
| `---`, `***`, `___` | horizontal rule |
| pipe tables with `|---|` separators | tables, with `:---`, `:---:`, `---:` column alignment |

Line behavior is deliberate and worth understanding:

- Consecutive lines of text join into one paragraph, with a blank line separating paragraphs
- End a line with `\n` to force a line break inside a paragraph
- Put `\n` on its own line for a blank spacer line, or `\n3` for three spacers at once, any number up to 99 works

## Links

Links are inline and clickable:

```
[link text](entry:Page Title)
[link text](def:Oct.Items.Stackable.Lumber)
[link text](https://example.com)
```

- `entry:` links to another wiki page by its title, works across mods and across languages when you target the base page
- `def:` links to a generated definition page by its id, which is how you reference items, props, recipes, and characters
- `https:` opens an external page in the player's browser
- The *Referenced by* footer on each page lists whatever links to it automatically, so cross-linking is visible in both directions

## Images

```
![alt text](image.png)
```

Paths resolve relative to the `.md` file, so `Wiki/Guides/page.md` can embed `Wiki/Guides/image.png` as just `(image.png)`. PNG and JPG are supported, and images scale to fit the page width.

## Localization

Articles translate per page, not per line. To translate `Wiki/Guides/Food.md` into French, add a sibling file named `Food.Français.md` in the same folder:

- The suffix can be the language's display name as shown in the language menu (accents optional, `Francais` works) or the last segment of its definition id, for example `Japanese` for `Oct.Localization.Languages.Japanese`
- Prefix matching covers modded language variants like `Français（Bakery）`
- Translated files never appear as separate index entries, they replace the base page when their language is active
- Keep `entry:` links pointing at base page titles so links work in every language
- Put a translated `# ` heading first in the translated file, it becomes the displayed title
- Any mod can translate any other mod's pages from its own `Wiki/` tree, the file just needs to sit in the same folder path
- Pages with no translation fall back to the base file

Interface text like *Search*, *Close*, section names, and index categories goes through the game's normal `.loc` system instead, under `NFWiki.*` keys.

## Generated Pages

Items, props, recipes, characters, foliage, and every other definition get pages generated automatically, complete with *Crafted by*, *Used in*, and *Recipes crafted here* cross links. Your mod's content is documented just by being installed. Written articles complement these: use `def:` links to connect your guides to the generated reference pages.

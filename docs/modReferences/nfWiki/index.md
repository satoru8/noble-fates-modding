# NFWiki - In-Game Wiki and Definition Browser

NFWiki is an in-game wiki and definition browser for Noble Fates. Every item, prop, recipe, character, and foliage type in the game, plus anything added by other mods, gets an automatic reference page, alongside a set of written guides. It requires [NFCore](../nfCore/index.md).

## Features

- **Generated reference pages** for every definition, with stats, build costs, values, research requirements, and clickable links between related pages
- **Crafting connections everywhere**: what makes an item, what uses it, what a station crafts, what creatures drop
- **Written guides** covering food and farming, mortals and jobs, combat and gear, building and zones, heating and cooling, mood and needs, plus a frequently asked questions section
- **Full-text search** across titles and article bodies, a collapsible category index, back/forward navigation, and backlinks showing what references each page
- **Built-in page editor** with live preview, so anyone can write or improve pages without leaving the game and submit them for review, images included
- **Localizable** interface and articles, with translation file support built in

## For Mod Authors

Two integration points, no code required for the first:

- **[Wiki Authoring](authoring.md)**: drop markdown files into a `Wiki` folder in your mod and they are discovered, indexed, and searchable automatically. Your folder structure becomes the category tree, filename suffixes add translations, and pages can embed images and link to any game definition or article
- **[Wiki Api](api.md)**: open the wiki and deep-link to specific pages from your own interface through `NFCore.Bus`, for example a help button that jumps straight to your mod's documentation

## Contributing

The bundled guides and translations are community-written. The easiest way to contribute is inside the game itself: open the wiki, use the **New Page** or **Edit Page** buttons, write with the live preview, and submit. Accepted pages ship inside the mod for everyone. The full flow is covered in [Contributing](contributing.md).

## Pages

- [Wiki Authoring](authoring.md)
- [Wiki Api](api.md)
- [Contributing](contributing.md)

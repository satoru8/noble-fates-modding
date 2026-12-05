# Noble Fates Modding

Documentation and guides for modding the game **Noble Fates**. Covers everything from your first mod to advanced code mods: the octdat data format, how the game loads and runs mod code, the manager lifecycle, creating items and props, textures and materials, Blender asset creation, and the NFCore shared modding library API.

## Common Questions

**How do I make a mod for Noble Fates?**
Start with [Setting Up](docs/modding/setup.md), then [Your First Mod](docs/modding/firstMod.md). Mods are folders in the game's `Mods` directory containing an `OctMod.info` file and octdat data files. Many mods need no compiled code at all.

**What is octdat?**
Octdat is the game's plain text data format. Every item, prop, recipe, research entry, and game setting is defined in octdat files, and mods add or override content by shipping their own. See [Octdat Basics](docs/modding/octdatBasics.md), [Understanding Types](docs/modding/types.md), and the [Octdat Keywords reference](docs/octdat/keywords.md).

**How do I make a code mod (C# dll) for Noble Fates?**
See [Your First Code Mod](docs/modding/firstCodeMod.md). The game runs on Unity mono with .NET Framework 4.7.1. You compile a class library dll, drop it in your mod folder, and the game automatically instantiates every manager class inside it.

**How does the game load mod code? Do I need an entry point?**
No entry point, bootstrapper, or patcher is needed. Managers receive lifecycle callbacks like `BeginInitialization`, `Initialized`, `GameLoaded`, and update ticks. This is explained in detail in [Managers and Lifecycle](docs/modding/managers.md), the most important page for anyone writing a code mod.

**How do mod settings work? Can players change them in game?**
Mods declare settings in octdat (toggles, sliders, text fields, dropdowns, key bindings) and the game renders them in its own Options menu with no UI code required. Setting values are persisted by the game itself. Changes apply live through the virtual `Apply()` method on the setting definition, or can be read through at point of use. See [Logging & Settings](docs/modReferences/nfCore/logging-settings.md).

**What is NFCore?**
NFCore is a shared library mod that provides the infrastructure most code mods need: logging, settings, lifecycle helpers, save serialization guidance, UI windows, world and entity helpers, timing utilities, and inter-mod APIs. Using it keeps mod code small and correct. Start at the [NFCore overview](docs/modReferences/nfCore/index.md). It is available on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3619938904).

**How do I create custom 3D models and textures for mods?**
The Blender section covers asset creation: [Setup](docs/blender/setup.md), [Basics](docs/blender/basics.md), [Character Creation](docs/blender/characters.md), and the [Materials reference](docs/blender/materials.md).

## Contents

### Getting Started
- [Setting Up](docs/modding/setup.md)
- [Octdat Basics](docs/modding/octdatBasics.md)
- [VSCode Extension](docs/modding/octdatExtension.md)
- [Your First Mod](docs/modding/firstMod.md)
- [New Items](docs/modding/newItem.md)
- [Textures & Materials](docs/modding/textures.md)
- [Understanding Types](docs/modding/types.md)
- [Your First Code Mod](docs/modding/firstCodeMod.md)
- [Managers & Lifecycle](docs/modding/managers.md)

### Blender
- [Setup](docs/blender/setup.md) / [Basics](docs/blender/basics.md) / [Characters](docs/blender/characters.md) / [Materials](docs/blender/materials.md)

### References
- [Octdat Keywords](docs/octdat/keywords.md)
- NFCore: [Overview](docs/modReferences/nfCore/index.md) / [Logging & Settings](docs/modReferences/nfCore/logging-settings.md) / [Tools & Hotkeys](docs/modReferences/nfCore/tools.md) / [UI & Windows](docs/modReferences/nfCore/ui.md) / [World & Entities](docs/modReferences/nfCore/world.md) / [Data & Save](docs/modReferences/nfCore/data.md) / [Timing](docs/modReferences/nfCore/timing.md) / [Lighting](docs/modReferences/nfCore/lighting.md) / [Localization](docs/modReferences/nfCore/localization.md) / [Inter-Mod APIs](docs/modReferences/nfCore/bus.md)
- NFWiki: [Overview](docs/modReferences/nfWiki/index.md) / [Authoring](docs/modReferences/nfWiki/authoring.md) / [API](docs/modReferences/nfWiki/api.md)
- The Aether: [Overview](docs/modReferences/aether/info.md) / [Octdat](docs/modReferences/aether/octdat.md) / [Code](docs/modReferences/aether/code.md)

## Links

- [Noble Fates on Steam Workshop](https://steamcommunity.com/app/1769420/workshop/)
- [Rendered documentation site](https://satoru8.gitlab.io/noble-fates-mods/)
- [Source repository (GitLab)](https://gitlab.com/satoru8/noble-fates-mods) with the mods these docs describe

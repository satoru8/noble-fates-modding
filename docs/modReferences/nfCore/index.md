# NFCore - Noble Fates Core Library

NFCore is a shared modding library that provides common utilities and functionality for Noble Fates mods.

## Features

- **Logging System**: Centralized logging with timestamps, per-mod controls, and automatic caller info
- **Settings Management**: Read game settings by definition or string id
- **Debug Tools**: Debug tool registration with automatic tab organization
- **Lighting System**: Light configuration and management
- **Range Indicators**: Pooled world-space ring indicators
- **Entity Registry**: Stale-entry cleanup for actor/facet dictionaries
- **Facet Retro-Attach**: Attach facets to props that existed before your mod installed
- **Flow Gates**: Safe gate registration, toggling, and change callbacks
- **Tab Tools & Hotkeys**: Tool registration and rebindable key bindings
- **Build Menu Entries**: Add entries to the game's own Build tool menu
- **UI Scaffolding**: Popup windows, scenes, section titles, +/- rows
- **Draggable Windows**: Drag handles with screen clamping and position persistence
- **Confirm Dialogs**: Modal yes/no popups using the game's native dialog
- **Tile Picking**: Map/tool-state aware ground tile picking
- **Method Invocation**: Reflection invoke helpers for private game methods
- **Save Integration**: Field remaps, migration paths, load-complete hooks
- **Version Check**: `RequireVersion` for dependent mods
- **Inter-Mod APIs**: `NFCore.Bus` typed registry, publish/consume services between mods
- **Localization**: `NFCore.Localization` registers code-side strings into the loc harvest
- **Terrain Slots**: automatic ground material index allocation, no more mod conflicts over terrain indices

## Setup as Dependency

In your mod's `OctMod.info`:
```
name=MyMod
preview=Preview.png
dependencies=3619938904
compatibleVersions=v0.31;v1.0
```

Reference `NFCore.dll` in your csproj with `<Private>False</Private>`:
```xml
<Reference Include="NFCore">
  <HintPath>..\NFCore\bin\Release\NFCore.dll</HintPath>
  <Private>False</Private>
</Reference>
```

New to code mods entirely? [Your First Code Mod](../../modding/firstCodeMod.md) walks through the full project setup, build, and deploy loop from zero.

### Version Check

The examples below assume your mod defines a manager. If yours does not yet, see [Code Mods: Managers and Lifecycle](../../modding/managers.md).

`RequireVersion` logs an error and queues a toast (delivered once the player is in-game)
when the loaded NFCore is too old but it does **not** disable your mod by itself.
Store the result and gate every lifecycle method that does mod work:

```csharp
private static bool requirementsMet;

public override void BeginInitialization()
{
    base.BeginInitialization();
    requirementsMet = NFCore.RequireVersion("1.5.0", "MyMod");
}

public override void GameLoaded(string filename, string path = null)
{
    base.GameLoaded(filename, path);
    if (!requirementsMet) return;   // mod stays inert on old NFCore
    // ...
}
```

Gate `Initialized`, `Tick`, `NewGame`, `GameLoaded`, `PostLoad`, and any other work
entry points. Cleanup paths (`ResetGame`, `Destroy`) can stay ungated.

## Configuration

NFCore settings are available in the game's **Options > Mods > NFCore** section:

- **Remember Window Positions**: Persist draggable window positions between sessions (default: on)
- **Mod Logging keybinding**: Opens the Mod Logging window (default: RightAlt+L)

Logging itself is controlled per mod in the Mod Logging window: each mod gets
a logging toggle (default on) and a debug toggle (default off).

## Pages

- [Logging & Settings](logging-settings.md)
- [Tools & Hotkeys](tools.md)
- [UI & Windows](ui.md)
- [World & Entities](world.md)
- [Data & Save](data.md)
- [Timing](timing.md)
- [Lighting & Indicators](lighting.md)
- [Inter-Mod APIs (Bus)](bus.md)
- [Localization](localization.md)
- [Terrain Slots](terrain-slots.md)

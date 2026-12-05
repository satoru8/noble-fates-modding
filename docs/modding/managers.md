# Code Mods: Managers and Lifecycle

Octdat-only mods can go a long way, but eventually you will want code that reacts to the game: save loaded, new day started, player selection changed. This page explains the two shapes a code mod can take and how the game's lifecycle actually works. If you have never set up a C# project for modding, start with [Your First Code Mod](firstCodeMod.md) and come back here once it compiles.

## How the Game Loads Code Mods

When the game loads a mod dll it scans every type in the assembly. Anything assignable to `BaseManager` or `OctModBus` is instantiated automatically. There is no registration step and no octdat requirement.

Proof this works with zero configuration: the StorageViewer mod ships only a dll, pdb, preview image and `OctMod.info`, yet its manager receives `GameLoaded` callbacks on every save load.

## The Two Shapes

### Manager (recommended)

```csharp
public class MyModManager : Manager<MyModManager>
{
}
```

A manager is a singleton. Access it from anywhere with `MyModManager.Instance`. It receives the full lifecycle described below. Unused overrides cost nothing, so when in doubt use a manager.

### OctModBus

```csharp
public class MyModBus : OctModBus
{
    public override void Loaded()
    {
        base.Loaded();
        // your only callback, ever
    }
}
```

A bus receives exactly one virtual method: `Loaded()`. Nothing else. No save loading, no new game, no ticking. Use this only for mods that purely install Harmony patches or publish a service and never need to know anything about the game state afterwards.

If your mod references NFCore, derive from `NFCoreModBus` instead of the raw game class. It is the same single-callback shape, but isolates init exceptions per bus, records whether init succeeded for diagnostics, and makes your bus discoverable to other mods through `NFCore.Bus.FindBusses`. See [Inter-Mod APIs (Bus)](../modReferences/nfCore/bus.md).

If you find yourself patching another mod's manager methods (or the game's) just to learn when a save loaded, that is a sign you wanted a manager instead.

## Minimal Manager Template

```csharp
public class MyModManager : Manager<MyModManager>
{
    private static bool requirementsMet;

    public override void BeginInitialization()
    {
        base.BeginInitialization();
        requirementsMet = NFCore.RequireVersion("1.4.6", "MyMod");
    }

    public override void GameLoaded(string filename, string path = null)
    {
        base.GameLoaded(filename, path);
        if (!requirementsMet) return;
        // per-save setup, facet migration, cache rebuilds
    }

    public override void NewGame()
    {
        base.NewGame();
        if (!requirementsMet) return;
        // fresh game setup
    }
}
```

Rules of thumb:

- Always call `base.X()` first in an override.
- Gate work entry points on your requirements check, as shown. Cleanup overrides like `ResetGame` and `Destroy` can stay ungated.
- The constructor and static initializers run at dll load time, before most game systems exist. Do real work in lifecycle overrides, not in constructors.

## Lifecycle Reference

Everything fires on the main thread. Methods are listed in the rough order they matter.

### Loading and initialization (once per game launch)

| Method | When |
|---|---|
| `Loaded()` | dll discovery, before most systems exist |
| `PostLoad()` | after all mods finish loading |
| `BeginInitialization()` | initialization phase begins |
| `Initialize()` | your initialization work, return success |
| `Initialized()` | initialization completed |
| `PostInitialize()` | all managers initialized, settings ready. Earliest reliable point for settings-aware startup logic |

### Session

| Method | When |
|---|---|
| `NewGame()` | a brand new game starts |
| `GameLoaded(filename, path)` | an existing save finishes loading |
| `SaveGame(suffix)` | during the save flow |
| `StartPlaying()` | player takes control of the colony |
| `ResetGame()` | game state is being reset |

**Important:** `GameLoaded` does not fire for new games. If your logic applies to both, override both methods. Migration code (fixing up saves written before your mod existed) usually belongs only in `GameLoaded`. Content scans and cache rebuilds usually belong in both.

### Per-frame and time

| Method | When |
|---|---|
| `Tick(dt)` | every frame. Keep it cheap |
| `NewHour()` | in-game hour rollover |
| `NewDay()` | in-game day rollover |
| `NewSeason()` | season rollover |
| `NewYear()` | year rollover |

Prefer the time events over `Tick` polling when you only care about calendar rollovers. For example a structure that refills once per game day can live entirely in `NewDay` instead of comparing timestamps every frame.

### Map and UI

| Method | When |
|---|---|
| `OpenMap()` | map view opened |
| `CloseMap()` | map view closed |
| `SelectionChanged()` | player selection changed, fires often |
| `LanguageChanged()` | active language changed |

There are more virtuals beyond these (`RoomUpdated`, `ResearchChanged`, `MapGenerated`, and others). Browse `BaseManager` in dotPeek for the full list.

## Serialization: The Part Nobody Warns You About

Manager instances participate in save serialization. **Your instance fields are written into player saves.** This is powerful and dangerous.

Rules learned the hard way from real save corruption:

1. **Mark runtime-only state with `[field: OctSaveIgnoreField]`.** Caches, lookups, references to Unity objects, anything rebuildable.
2. **Never serialize references to anonymous or runtime-created objects.** Inline OctDat objects created in code (like an item filter without an `id`) are unaddressable. If one ends up inside a serialized collection, the save becomes unloadable. This is not theoretical: a recipe using an anonymous inline filter permanently poisoned real player saves.
3. **Rule of thumb: if it can be rebuilt, do not serialize it.** Rebuild caches in `GameLoaded`/`NewGame` instead.
4. Keep serialized state to primitives, strings, enums, and references to proper game objects.

## Optional: Injecting Settings Through Octdat

Lifecycle needs no octdat at all. But if your manager declares fields for octdat references, you can wire them by shipping an octdat object whose `type` is your manager class:

```
{
    id MyMod.Manager
    type MyModManager

    mySetting = <MyMod.Settings.MySetting>
}
```

NFCore does this for its settings toggles. The object exists purely for injection; the manager instance still comes from dll auto-discovery.

## Migrating a Bus Mod to a Manager

If your mod already exists as an `OctModBus`, conversion is mechanical:

1. Change the base class: `public class MyModBus : OctModBus` becomes `public class MyModManager : Manager<MyModManager>`.
2. Keep patch installation in `Loaded()` since it still fires. Move anything that was waiting for "the game is ready" into `PostInitialize()` instead.
3. Move per-save work into `GameLoaded(filename, path)`. If it also applies to fresh games, override `NewGame()` too.
4. Delete any Harmony patches that target `NFCore` or other mods purely to observe lifecycle timing. You receive those events natively now.

Converting before your first release costs nothing. Converting after release is also safe: neither type is serialized into player saves by identity, so existing saves do not care which shape your mod uses.

## When You Need Neither

Pure octdat mods (items, props, settings tweaks) need no code at all. Small Harmony-only mods can live with just patch classes and never define a manager or bus. Add the structure when the lifecycle demands it, not before.

# Terrain Slots

Automatic terrain substance index allocation for mods that add ground materials.

## The problem

Terrain substances (dirt, stone, ores) carry a byte `index` in octdat. The rendering
pipeline only supports indices 0-15 (the substance data texture is 16 pixels wide),
vanilla occupies 0-9, and mod authors pick indices by hand. Two mods claiming the
same index means the engine throws during initialization and the game dies at boot.

Worse, indices are baked into save files through the map tile data, so any system
that reshuffles assignments when the mod set changes corrupts existing maps visually.

## What NFCore provides

`NFCore.TerrainSlots` is a sweep that runs before the engine builds its rendering
tables and resolves collisions automatically:

- Vanilla substances always keep their declared index
- Mod substances keep whatever slot they first claimed, forever
- Conflicting newcomers relocate to a free slot in 10-15 with a logged warning
- Genuine overflow (more mods than slots) produces a player-facing error naming
  every slot owner instead of a mystery crash

Assignments persist machine-wide in PlayerPrefs (`NFCore.TerrainSlots` key), so
removing a mod never reshuffles the survivors and disable/re-enable cycles are safe.

## Activating it in your mod

NFCore itself carries no Harmony dependency, so the sweep only runs if a mod
installs one small patch. Any mod can be the carrier, and several carriers at once
is harmless because the sweep is idempotent:

```csharp
using System.Reflection;
using System.Runtime.CompilerServices;
using HarmonyLib;

public class TerrainSlotsBus : NFCoreModBus
{
    protected override string ModName => "MyMod";

    protected override void OnLoaded()
    {
        if (!NFCore.RequireVersion("1.5.0", ModName)) return;
        InstallPatch();
    }

    [MethodImpl(MethodImplOptions.NoInlining)]
    private static void InstallPatch()
    {
        var harmony = new Harmony("mymod.terrainslots");
        harmony.Patch(
            AccessTools.Method(typeof(TerrainManager), "BeginInitialization"),
            prefix: new HarmonyMethod(typeof(NFCore.TerrainSlots), nameof(NFCore.TerrainSlots.BeforeTerrainInit))
            {
                priority = Priority.High
            });
    }
}
```

That is the entire integration. Once any installed mod carries this, every terrain
mod in the load order benefits, including ones that have never heard of NFCore.

The priority matters: other terrain frameworks (notably Expanded Terrain Core) read
substance indices in their own `BeginInitialization` prefixes, and the sweep must
finish rewriting before they read. High priority puts the sweep first.

## Indices above 15

Vanilla can only render indices 0-15, but virtualization frameworks make higher
logical indices usable. The sweep is range-aware:

- Unique indices above 15 are left exactly as declared, they are legitimate under
  a virtualization framework
- Collisions inside 0-15 relocate within 10-15
- Collisions above 15 relocate within 16-254, never crowding the renderable range

A substance at a high index with no virtualization framework installed breaks the
game the same way it would without NFCore; the sweep never makes that worse.

## Diagnostics

The debug tools tab has a **List Terrain Slots** entry (NFCore section) that writes
the current slot assignments to Player.log, sorted numerically and annotated per
entry as active (substance present this boot) or uninstalled (a ghost of a removed
mod; the slot stays owned so the mod keeps it if reinstalled).

Next to it is **Reset Terrain Slots**, which wipes the registry entirely. Assignments
are remade from scratch on next boot, so existing saves using modded ground may
change appearance. Intended for testing and for clearing out long-accumulated
ghost entries.

Players can reset all assignments by deleting the `NFCore.TerrainSlots` PlayerPrefs
key, at the cost of reshuffling existing maps that use modded substances.

## Notes for terrain mod authors

- Pick any index you like in octdat. If it is free you keep it; if not, you are
  relocated cleanly and your mod still works. Using 10-15 keeps things tidy.
- Warn your players that removing a terrain mod breaks maps that contain its
  substance regardless of allocation, same as removing any content mod.
- If a future game update claims a mod slot for vanilla, the mod substance relocates
  instead of crashing. Saves using it may change appearance; the log says so.

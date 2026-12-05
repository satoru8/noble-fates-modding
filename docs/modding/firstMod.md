# Making Your First Mod

Ready to start modding? Let's create your first mod step by step.

## Setting Up Your Mod

1. Navigate to your new mod folder, `MyMod`.
2. Create or open `MyMod.octdat` file.

If you like, you can add some basic metadata to your mod file:

```
// Author: YourName
// Version: 1.0
// Description: New mod
```

## Editing Game Settings

1. Open the OctDats folder in your workspace.
2. Navigate to Settings > GameSettings.octdat.
3. Copy the base game RaidChance setting to your mod.

```
{
    id Oct.Settings.Game.RaidChance
    type SliderSettingDefinition
    name = Raid Chance
    order = -900
    category = <Oct.Settings.Game>
    min = 0
    max = 2
    step = .1
    unit = x
    defaultValue = 1
}
```

**How it works:**
- The `id` must match the existing game ID exactly
- Add only the properties you want to change
- The game will merge your changes with existing settings

## Implementing Your Mod

Back in your MyMod.octdat paste the following content. Set the value to whatever you want:

```
{
    id Oct.Settings.Game.RaidChance
    type SliderSettingDefinition

    max = 5
}
```

## Testing Your Mod

1. Save the file and load the game.
2. To check this setting, load into a new or saved game, then navigate to Options > Game
3. Verify that the Raid Chance slider now goes up to 5 instead of 2

## Common First Mod Ideas

- **Simple items**: Tools, materials, decorations
- **Building materials**: New wood types, stone variants
- **Food items**: New cooking ingredients
- **Props**: Furniture, decorations, storage

## Next Steps

The mods above are pure octdat. When you are ready to write C# that reacts to the game (save loaded, new day, selection changed), read [Code Mods: Managers and Lifecycle](managers.md).

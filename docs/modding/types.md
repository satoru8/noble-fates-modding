# Understanding Types

In the guide we've touched upon types, but let's delve deeper into them. Understanding types is pivotal for mod development, as they define the behavior and characteristics of objects within the game.

## What a type really is

Think of octdat objects as extensions of the C# classes in the game's code. The `type` assigns that class to be used by the ids in the octdats. When the game loads your object, it instantiates that class and feeds your properties into it. Everything the object can do comes from its class, everything unique about it comes from your properties.

The type name in the octdat is the plain class name, no namespace:

```
{
    id MyMod.Items.FancyWood
    type StackedItemType
    ...
}
```

## Types inherit, and most of them look empty

Types form inheritance chains, and the leaf types are often empty classes that exist only to mark a category. `WorkbenchPropType` is a good example:

```
WorkbenchPropType → TilePropType → PropType → OctDatGlobal
```

`WorkbenchPropType` itself defines almost nothing. Everything it does, placement rules, health, crafting interactions, research visibility, comes from somewhere up the chain. The same pattern shows up everywhere, for example `StackedItemType → ItemType` for stackable resources.

This has two practical consequences:

- **When you explore a type in a decompiler and it looks empty, follow the base class.** The properties you can actually set are spread across the whole chain.
- **Every public field anywhere up the chain is a valid octdat property.** If `ItemType` declares `public float maxDurability = 100f`, then durability is settable on every item type in the game, and `100` is what you get when you say nothing.

## Properties and their defaults

Class fields carry default values, which is why most octdat objects only set a handful of properties. Looking at `ItemType` in the decompiled game, you'll find declarations like:

```csharp
public float maxDurability = 100f;
public float weight = 1f;
public TimeFrame indoorDecayAfter;
public bool temperatureAffectsDecay;
```

Reading the class tells you both what is settable and what you get for free. `weight` never appears in most item octdats because the default is fine, but `indoorDecayAfter` has no default, so items that decay must set it explicitly.

A few type translation rules worth knowing:

- Fields typed `LocalizedString` accept plain text in octdat, `name = Fancy Wood`
- Fields typed as a C# class reference accept the plain class name, `itemClass = StackedItem` or `behavior = StackedItemBehavior`
- Enum fields accept plain member names, for example `value = Exceeded` where the script condition expects a `CharacterNeedSatisfaction`
- References to other objects use angle brackets, `category = <Oct.Items.Categories.Resources>`
- The octdat `abstract` keyword on an object is unrelated to abstract C# classes. An octdat-abstract object is just a template other objects `inherit` from, covered in [Octdat Basics](octdatBasics.md)

## Choosing the right type

The reliable method: **find base game content that behaves like what you want, and copy its type.** The game files under `Noble Fates_Data/StreamingAssets/OctDats` are plain text, so search them freely. If your new thing is a workbench, open a workbench and use what it uses.

These are the types you will meet most often, by domain:

| Purpose | Type | Notes |
|:--------|:-----|:------|
| Stackable resources, materials | `StackedItemType` | most common item type in the game |
| Food items | `StackedFoodItemType` | adds meal and nutrition behavior |
| Meat specifically | `StackedMeatItemType` | used for all meat items |
| Weapons | `WeaponItemType` | |
| Unique non-stacked items | `InstancedItemType` | armor, tools, things with individual durability |
| Crafting recipes | `ItemRecipe` | |
| Research entries | `ResearchEntry` | |
| Furniture, workbenches | `TilePropType` | base for most full-tile props |
| Crafting stations | `WorkbenchPropType` | adds workbench behavior to a tile prop |
| Beds | `BedPropType` | |
| Doors | `DoorPropType` | |
| Walls | `WallPropType` | wall posts use `WallPostPropType` |
| Small quarter-tile props | `QtrTilePropType` | decorations, small objects |
| Wall-mounted props | `WallAttachedPropType` | torches, signs |
| Trees and plants | `FoliageType` | |
| Creatures and mortals | `CharacterType` | |
| Stats | `StatType` | character stats |

Many of these are leaf types in longer chains. `BedPropType`, `DoorPropType`, and `WorkbenchPropType` all ultimately extend `PropType`, so the shared prop properties, health, build costs, research requirements, apply to all of them.

## Exploring the assembly

For anything beyond the common cases, read the classes directly. The game ships its pdb files alongside the dlls, so decompilers produce unusually clean output with original names and structure.

Noble Fates Assembly-CSharp.dll path: `..\SteamLibrary\steamapps\common\Noble Fates\Noble Fates_Data\Managed\Assembly-CSharp.dll`

In these examples we use JetBrains dotPeek and Visual Studio, feel free to use whatever you prefer. [ilSpy](https://github.com/icsharpcode/ILSpy) is a free alternative, and dnSpy works too.

- In dotPeek we can open the `Assembly-CSharp.dll` and look at the `WorkbenchPropType` class.
- In Visual Studio we add it as a reference in the project.

<video width="500" height="320" src="../../assets/types1.mp4" controls></video>

In this example we have a prop type from the Advanced Forge mod. The type is `WorkbenchPropType`. When we look at this the first thing you notice is it seems empty. We can see that it inherits from another class, so lets follow it back.

Not all properties will be used in the octdats all the time. Learning to check the classes and see what else might be possible or set as a default can be quite helpful.

## A practical workflow

1. Decide what you are making and find the closest base game equivalent in the streaming assets octdats
2. Copy its `type` and skim the object for properties you had not thought of
3. Open the type's class in a decompiler and walk up the chain, noting fields with interesting defaults
4. Set only what you need, let the defaults carry the rest
5. When something behaves wrong in game, the class is the ground truth for what a property actually does, the field name is sometimes only half the story

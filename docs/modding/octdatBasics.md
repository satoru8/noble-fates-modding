# Octdat Basics

Welcome to Octdat Basics! This guide will teach you the fundamental concepts of octdat modding.

## What is Octdat?

Octdat is the configuration format used by Noble Fates to define game content. Think of it as a blueprint system where you can:
- Create new items, props, and buildings
- Modify existing game content
- Define behaviors and properties
- Set up crafting recipes and research

Every mod uses octdat files to tell the game what to add or change.

## Understanding IDs

Serving as unique identifiers for octdat objects within your mod. While you have the freedom to create IDs as you see fit, its essential to keep them simple, descriptive, and easy to read.

<h3>Naming Convention Example</h3>

Heres a suggested naming convention for your IDs:
- Start with your mod name, such as 'Alchemy'.
- Followed by the item category, such as 'Props' or 'Items'.
- Specify the item name, and optionally append a tier or naming convention if needed.

**Examples:**  

- `Alchemy.Props.Chair.Stone`  
- `Alchemy.Props.Chair.Wood`  
- `Alchemy.Props.WoodChair`  

By following this convention, you can easily reference specific sections or items in your mod and avoid potential conflicts with other mods using similar IDs.

## Basic Octdat Structure

Every octdat object follows this basic pattern:

```octdat
{
    id YourMod.Category.ItemName    // Unique identifier
    type SomeType                   // What kind of thing this is
    
    // Properties go here
    name = "Item Name"
    description = "What this item does"
}
```

**Key Points:**  

- Always wrap objects in curly braces `{}`  
- `id` and `type` are usually required for every object  
- Properties use `key = value` format  
- Use quotes for text values  
- Comments start with `//`  

## Common Data Types

Octdat supports several basic data types:

| Type | Example | Description |
|------|---------|-------------|
| Text | `name = "Wooden Chair"` | Text values in quotes |
| Number | `maxHealth = 100` | Whole numbers |
| Decimal | `weight = 2.5` | Numbers with decimals |
| Boolean | `canStack = true` | true or false |
| Array | `ingredients = [item1, item2]` | List of values |
| Vector | `offset = vector(1, 0, 2)` | 3D coordinates |
| Reference | `category = <Oct.Items.Categories.Food>` | Link to another ID |

## Utilizing Inherits

Inherits enable you to inherit properties & attributes from another ID. This allows you to minimize repetition and efficiently manage your mods content. While not mandatory, they are highly recommended for maintaining an organized mod structure.  

### Why Use Inherits?

- **Avoid repetition**: Copy properties from existing objects
- **Stay updated**: Automatically get changes from base objects
- **Organize content**: Create templates and variations
- **Modify game content**: Override base game properties

#### Example 1: Creating Variations

In this example:
- The first object is `abstract` - it can only be inherited from
- It defines common properties for all building gems
- The second object inherits all those properties without repeating them

```octdat
{
	id Alchemy.Research
	type ResearchEntry
	abstract
	
	verb = to Create
	skill = Alchemy
}
{
	id Alchemy.Research.Amulet.Basic
	type ResearchEntry
	inherit Alchemy.Research
	
	name = Basic Amulet
	prerequisite = <Alchemy.Research.Accessories>
	tooltipProvider = <Alchemy.Recipes.Amulet.Basic>
	tierOffset = 6
}
```
  
### Example 2: Modifying Base Game Content

What if you want to change something from the base game? You can edit from existing game IDs and override specific properties. Simply copy the ID and TYPE. Then add the properties you want to edit and the values for them.

Here we will change a few properties to the `Oct.Characters.Needs.Light` ID. 

```octdat
{
    id Oct.Characters.Needs.Light
    type CharacterStatNeedType

    unmetOpinion = 0
    decreasePerHour = 0
    subceededOpinion = 0
}
```
  
This modifies the base game's Light need to not decrease over time and not affect character opinions when unmet.

## Working with Arrays

Arrays are used to store lists of values. They're commonly used for ingredients, buffs, and other collections:

```octdat
// Array of ingredients
ingredients = 
[
    {
        type PropIngredient
        filter = <Oct.Items.Stackable.Lumber>
        count = 2
    }
    {
        type PropIngredient
        filter = <Oct.Items.Stackable.SteelCouplers>
        count = 1
    }
]

// Array of colors
colorSlots =
[
    {
        type PropColorSlot
        name = Wood
        palette = <Oct.Props.Palettes.Wood>
    }
]
```

## Common Pitfalls to Avoid  

1. **Missing Required Fields**: Every object needs `id` and `type`  
2. **Invalid References**: Make sure referenced IDs actually exist  
3. **Wrong Data Types**: Numbers don't need quotes, text does  
4. **Missing Commas**: Arrays and objects need commas between items  
5. **Typos in IDs**: References must match exactly  
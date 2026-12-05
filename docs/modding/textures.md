# Textures & Materials

Every visual in the game, props, items, characters, tiles, gets its surface from a texture file plus a material configuration. Noble Fates has a specific way of wiring these up.

## The Core Rule

**Textures ship as loose files inside your mod folder.** Avoid embedding them in your dll or baking them into base64 for world art. A texture is a png or jpg sitting next to your models, referenced from octdat by path.

A real example from a shipping mod:

```
MyMod/
  Assets/
    Crystals/
      MiniNode.fbx
      BlueNode.png
```

```
_AlbedoMap = tex(/Assets/Crystals/BlueNode.png, bilinear, mips)
```

The leading `/` in a `tex()` path is your mod folder's root, so `/Assets/Crystals/BlueNode.png` resolves to `Mods/MyMod/Assets/Crystals/BlueNode.png`. Since the files live inside the mod folder, Steam Workshop uploads and version updates include them automatically, there is nothing extra to package.

Formats are PNG and JPG. PNG is the right default, especially anything needing transparency.

## The tex() Function

`tex()` takes the path first, then any number of comma-separated keywords in any order. Keywords are case-insensitive, and an unrecognized keyword logs an error to the player log, so typos are safe to test.

```
tex(/Assets/Crystals/BlueNode.png, bilinear, mips)
tex(/Icon.png, bilinear, clamp)
tex(/Assets/DustNormal.png, bilinear, mips, normals, linear)
```

| Keyword | Effect | Default |
|---------|--------|---------|
| `point`, `bilinear`, `trilinear` | Filter mode | `bilinear` |
| `repeat`, `clamp` | Wrap mode | `repeat` |
| `mips`, `nomips` | Generate mipmaps | `nomips` |
| `uncompressed`, `compressedHighQuality` | Override compression | compressed |
| `linear`, `srgb` | Color space | `srgb` |
| `normals` | Treat as a normal map | off |
| `aniso2`, `aniso4` | Anisotropic filtering level | 1 |

Rules of thumb:

- World props and items want `mips`, they are viewed at many distances and mipmaps prevent shimmer and improve performance
- Normal maps want `normals` and `linear`, normal data is not color and srgb correction corrupts it
- UI icons and small flat images typically want `clamp` and no mips
- Leave compression alone unless you see artifacts

## Applying Materials to Prefabs

Textures reach a model through `material` blocks inside the prefab definition. The properties you set are inputs to the game's own custom shader, not the Unity standard shader.

### Single-material meshes

If your model has one material, one block covers it:

```
prefab =
{
    type Prefab
    path = /Assets/Crystals/MiniNode.fbx
    name = Aquamarine
    behavior = StackedItemBehavior

    material =
    {
        type Material
        _Smoothness = 0
        _Metallic = 0
        _AlbedoMap = tex(/Assets/Crystals/BlueNode.png, bilinear, mips)
        _AOGradientWorld = 1
    }
}
```

### Multi-material meshes

If the fbx contains several materials, use a `materials` list with a condition matching the material name from the model file. This is the game's own pattern, straight from the CraftingTable:

```
materials =
[
    ?(name == darkwood_mat) {
        type Material
        _AlbedoMap = tex(/Art/Props/Wood/woodGrainLarge.png, bilinear, mips)
    }
    ?(name == Skin) {
        type Material
        _AlbedoMap = tex(/Art/Items/Leather/Textures/leather_base_texture.png, bilinear, mips)
        _Smoothness = .3
        _ShowDamage = 0
    }
]
```

The `?(name == x)` prefix applies the block only to the submesh whose imported material is named `x`, which is the material name you assigned in Blender or your modeling tool. Blocks without a condition apply to everything.

Characters and equipment variants additionally have `renameMaterials` and `sharedMaterials` for reusing material sets across definitions. Those are an advanced topic, the base game character octdats are the reference if you ever need them.

## Shader Properties

The game's shader exposes more than the standard Unity properties. These are the ones in real use across the base game files, ordered by how often they appear:

| Property | Type | Purpose |
|----------|------|---------|
| `_AlbedoMap` | texture | The base color texture, the one you almost always need |
| `_Smoothness` | float 0-1 | Surface glossiness |
| `_AOGradientWorld` | float | World-space ambient occlusion gradient, gives the game its soft shaded look |
| `_Metallic` | float 0-1 | Metallic reflectance |
| `_NormalMap` | texture | Normal map, remember `normals, linear` in the tex() call |
| `_AOGradientMin`, `_AOGradientExponent`, `_AOGradientHeight`, `_AOGradientOffset` | float | Fine control over the ao gradient |
| `_EmissionColor` | color | Self-illumination tint for glowing parts |
| `_ShowDamage` | float | Whether the damage overlay applies to this material |

This is not exhaustive. The reliable way to discover properties is to read the octdat of a base game object similar to what you are making and copy its material block as a starting point.

## Icons Are Automatic

Item and prop icons in inventories and menus are not separate artwork. The game renders them at runtime from the prefab itself through a camera system, so a correct prefab with correct materials is the whole job. There is no icon field on item definitions and nothing extra to author.

## Why Not Embedded in the Dll

Modders coming from other Unity games sometimes embed textures as dll resources or base64 strings and decode them in code. In Noble Fates this is the wrong tool for world art:

- **The game collapses textures.** Everything loaded through `tex()` goes through the game's asset pipeline, which combines textures into shared atlases so dozens of different objects batch into few draw calls. A texture you decode yourself bypasses that entirely, costing extra draw calls and memory for every object that uses it, forever
- **Dll size is download size.** Textures compress poorly inside a managed dll, inflating workshop downloads and load times for zero benefit
- **It fights the content pipeline.** Your texture becomes invisible to anything the game or other tools do with octdat-referenced assets, and nobody can inspect or override it without decompiling your mod

Small UI icons follow the same rule, no exceptions. Mod and tab tool icons load as textures through octdat injection into the manager, which is how the NF mods themselves do it:

```
{
    id MyMod.Manager
    type MyModManager

    path = tex(/Icon.png, bilinear, clamp)
}
```

The full workflow in both directions: author or export the png into your mod folder, reference it with `tex()`, set the material properties the shader expects. Nothing ever goes inside the dll.

# Octdat Configuration

The Aether system is designed to work primarily through octdat configuration. You can create fully functional powered devices without writing any code by using the built-in facet classes.

## Key Principle: Configure in Octdat, Code Only When Necessary

- **Default behavior**: Use existing facet classes with octdat configuration
- **Custom behavior**: Subclass only when you need new logic (e.g., special effects, unique mechanics)

## Octdat Examples

### 1. Simple Consumer (Lamp)

```octdat
{
    id Aether.Props.Lamp
    type AetherConsumerQtrPropType  // Quarter-tile device
    actorType = AetherConsumerQtrPropActor  // Built-in actor
    
    name = Aether Lamp
    description = A lamp that glows when connected to an Aether field.
    
    category = <Aether.Categories.Aether>
    selectionMode = QtrTile
    buildingMode = QtrTileProps
    
    facets =
    [
        {
            id .Consumer
            type AetherConsumerFacetType  // Built-in consumer facet
            facetClass = AetherConsumerFacet  // Built-in facet class
            
            // Amount of Aether required to function. Default is 5
            aetherConsumption = 5
            
            // Can use multiple aether sources. Default is false
            allowMultipleAetherSources = true
            
            // Materials that glow when powered
            glowMaterials =
            [
                Lamp_Head
            ]
            
            // Light configuration (optional)
            aetherLight =
            {
                type NFCoreLightConfig
                enabled = true
                offset = vector(0, 0.63, 0)
                range = 3
                intensity = 20
                color = color(0.0, 0.3, 0.8, 1.0)
                castShadows = true
                shadowStrength = 0.65
            }
        }
    ]
    
    prefabs =
    [
        {
            type Prefab
            path = /Assets/AetherLamp.fbx
            name = Aether Standing Lamp
            behavior = PropBehavior
        }
    ]
}
```

### 2. Aether Generator

```octdat
{
    id Aether.Props.Generator
    type AetherGeneratorPropType
    actorType = AetherGeneratorPropActor  // Built-in generator actor
    
    name = Aether Generator
    description = Converts Aether Fuel into a magical field that powers nearby devices.
    
    category = <Aether.Categories.Aether>
    selectionMode = Tile
    buildingMode = Props
    
    facets =
    [
        {
            id .Generator
            type AetherGeneratorFacetType  // Built-in generator facet
            facetClass = AetherGeneratorFacet  // Built-in facet class
            
            // Fuel configuration
            fuelType = <Aether.Items.AetherFuel>
            fuelPerHour = 20
            
            // Aether output (can reference settings)
            aetherOutputSetting = <Aether.Settings.Game.GeneratorOutput>
            
            // Range configuration (all have sensible defaults)
            aetherRange = 5           // Horizontal range in tiles
            verticalRange = 1         // Vertical range in tiles
            baseOutput = 50          // Total aether output
            maxRelays = 2            // Max relays that can be powered
            maxBatteries = 2         // Max batteries per generator
            
            // Visual effects
            glowMaterials =
            [
                AetherCrystal_Emit
            ]
            
            // Built-in light system
            aetherLight =
            {
                type NFCoreLightConfig
                enabled = true
                offset = vector(-0.145, .255, -0.035)
                rotation = vector(0, -90, 0)
                range = 0.75
                intensity = 6
                color = color(0.0, 0.3, 0.8, 1.0)
                lightType = Spot
                spotAngle = 65
            }
        }
    ]
    
    prefabs =
    [
        {
            type Prefab
            path = /Assets/AetherGenerator.fbx
            name = Aether Generator
            behavior = PropBehavior
        }
    ]
}
```

### 3. Range Extender (Relay)

```octdat
{
    id Aether.Props.Relay
    type AetherRelayPropType  // Specialized consumer type
    actorType = AetherRelayPropActor  // Built-in relay actor
    
    name = Aether Relay
    description = Extends an Aether fields reach to power distant devices.
    
    category = <Aether.Categories.Aether>
    selectionMode = Tile
    buildingMode = Props
    
    facets =
    [
        {
            id .Consumer
            type AetherConsumerFacetType
            facetClass = AetherConsumerFacet
            
            // Relays consume aether to extend range
            aetherConsumption = 5
            
            // Relays should only use one source (prevents loops)
            allowMultipleAetherSources = false
            
            glowMaterials =
            [
                AetherCrystal_Emit
            ]
            
            aetherLight =
            {
                type NFCoreLightConfig
                enabled = true
                offset = vector(0, 0.63, 0)
                range = 1
                intensity = 12.5
                color = color(0.0, 0.3, 0.8, 1.0)
                castShadows = true
                shadowStrength = 0.35
            }
        }
    ]
    
    prefabs =
    [
        {
            type Prefab
            path = /Assets/AetherRelay.fbx
            name = Relay
            behavior = PropBehavior
        }
    ]
}
```

### 4. Aether Storage (Battery)

```octdat
{
    id Aether.Props.Battery
    type AetherBatteryPropType  // Specialized battery type
    actorType = AetherBatteryPropActor  // Built-in battery actor
    
    name = Aether Battery
    description = Stores Aether energy for use when generators run dry.
    
    category = <Aether.Categories.Aether>
    selectionMode = Tile
    buildingMode = Props
    
    facets =
    [
        {
            id .Battery
            type AetherBatteryFacetType  // Built-in battery facet
            facetClass = AetherBatteryFacet  // Built-in facet class
            
            // Storage configuration
            maxCapacity = 600          // Max aether battery can hold
            chargeRate = 1             // Charge rate multiplier (1.0 = 100% spare aether)
            
            // Can accept aether from multiple sources
            allowMultipleAetherSources = true
            
            glowMaterials =
            [
                AetherCrystal_Emit
            ]
        }
    ]
    
    prefabs =
    [
        {
            type Prefab
            path = /Assets/Battery01.fbx
            name = Battery
            behavior = PropBehavior
        }
    ]
}
```

### 5. Production Consumer (Workbench)

```octdat
{
    id Aether.Props.Workbench
    type AetherWorkbenchPropType  // Extends WorkbenchPropType
    actorType = AetherWorkbenchPropActor  // Built-in workbench actor
    
    name = Aether Workbench
    description = A crafting station enhanced by Aether energy
    
    category = <Aether.Categories.Aether>
    selectionMode = Tile
    buildingMode = Props
    
    facets =
    [
        {
            id .Storage
            type StoragePropFacetType
            facetClass = StoragePropFacet
            slots =
            [
                vector(0, .325, .1625)
            ]
        }
        {
            id .Consumer
            type AetherConsumerFacetType
            facetClass = AetherConsumerFacet
            
            // Higher consumption for production boost
            aetherConsumption = 15
            allowMultipleAetherSources = true
        }
    ]
    
    prefabs =
    [
        {
            type Prefab
            path = /Art/Props/Wood/CraftingTable/CraftingTable.fbx
            name = CraftingTable
            behavior = WorkbenchPropBehavior
        }
    ]
}
```

## Octdat Configuration Reference

### Consumer Facet Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `aetherConsumption` | float | 5 | Aether required per hour to function |
| `requiresAether` | bool | true | Whether device needs aether to function |
| `allowMultipleAetherSources` | bool | false | Can receive aether from multiple generators |
| `glowMaterials` | array | - | Materials that glow when powered |

### Generator Facet Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `fuelType` | item | - | Required fuel item |
| `fuelPerHour` | float | - | Fuel consumption rate |
| `aetherRange` | int | 5 | Horizontal aether range in tiles |
| `verticalRange` | int | 1 | Vertical aether range in tiles |
| `baseOutput` | float | 50 | Total aether output |
| `maxRelays` | int | 2 | Maximum relays that can be powered |
| `maxBatteries` | int | 2 | Maximum batteries per generator |

### Battery Facet Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `maxCapacity` | float | 250 | Maximum aether storage |
| `chargeRate` | float | 1.0 | Charge rate multiplier |
| `requiresAether` | bool | true | Needs aether to charge |
| `aetherConsumption` | float | 0 | Aether consumption when discharging |

### Visual Effects Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `glowMaterials` | array | Materials that toggle on/off with aether |
| `aetherLight` | NFCoreLightConfig | Dynamic light configuration |
| `lightMaterials` | array | Materials that disappear when unpowered |

## Battery Mechanics

### How Charging Works

Batteries charge automatically when powered:

1. **Aether Source**: Generator provides spare aether (output - consumption)
2. **Charge Rate**: Battery receives spare aether × `chargeRate` multiplier
3. **Capacity**: Charges up to `maxCapacity` limit
4. **Multiple Sources**: Can charge from multiple generators if `allowMultipleAetherSources = true`

### Charge Rate Examples

- Generator output: 50, Consumer consumption: 30 = 20 spare aether
- Battery with `chargeRate = 1.0` charges at 20/hour
- Battery with `chargeRate = 0.5` charges at 10/hour
- Battery with `chargeRate = 1.5` charges at 30/hour

### Discharging

Batteries act as backup aether when generators cant meet demand:

- **Trigger**: Generator runs out of fuel or has insufficient output
- **Behavior**: Battery supplements the generators aether to keep consumers running
- **Priority**: Generators are always the primary source; batteries only kick in when needed
- **Drain**: Battery charge depletes based on how much aether its providing to consumers

## When You Need Custom Code

Only write code when you need:

1. **New mechanics**: Solar panels that only work during day
2. **Complex logic**: Devices that change behavior based on charge level
3. **UI integration**: Custom status displays or controls
4. **Network interactions**: Devices that communicate with each other

For standard powered devices, octdat configuration is sufficient.

# Lighting & Indicators

## Lighting

```csharp
Light myLight = null;

NFCoreLightConfig config = NFCore.Lighting.CreateDefault();

NFCore.Lighting.Create(ref myLight, transform, config);
// Sync is an alias for Create, it destroys the light when config.enabled is false
NFCore.Lighting.Sync(ref myLight, transform, config);
NFCore.Lighting.Update(myLight, newConfig);
NFCore.Lighting.Destroy(ref myLight);

if (NFCore.Lighting.IsValid(myLight)) { /* light exists */ }
```

### OctDat Configuration

`NFCoreLightConfig` is a first-class OctDat type. Define it on a FacetType:

```csharp
public class AetherGeneratorFacetType : FuelBurnerPropFacetType
{
    public NFCoreLightConfig aetherLight;

    public AetherGeneratorFacetType(OctDatGlobalInitializer initializer)
        : base(initializer)
    {
        aetherLight = NFCore.Lighting.CreateDefault();
    }
}
```

Then configure in OctDat (see The Aether's `Generator.octdat` for a full example).

### NFCoreLightConfig

```csharp
public struct NFCoreLightConfig
{
    public bool enabled;        // Must be true for light to be created
    public Vector3 offset;      // Local position offset
    public Vector3 rotation;    // Local euler angles
    public float range;         // Light range (default: 3)
    public float intensity;     // Light intensity (default: 2)
    public Color color;         // Light color (default: warm white)
    public LightType lightType; // Point, Spot, etc. (default: Point)
    public bool castShadows;    // Enable shadows (default: true)
    public float shadowStrength;// Shadow intensity (default: 0.5)
    public float spotAngle;     // Spot light angle (default: 45)
}
```

## Range Indicators

Pooled world-space ring indicators (shared 64-segment circle cache):

```csharp
GameObject indicator = null;

// Creates (or reuses) a ring under parent, hover height is configurable
indicator = NFCore.Indicators.Create(transform, range: 5f, color: Color.cyan, width: 0.1f);

// Returns the object to the pool and nulls the reference
NFCore.Indicators.Destroy(ref indicator);
```

### NFCoreIndicatorConfig

Octdat-friendly struct for `Indicators.Create`: `range`, `color`, `width`, `heightOffset`.

```csharp
public NFCoreIndicatorConfig indicator;
var ring = NFCore.Indicators.Create(transform, indicator);
```

## API Reference

### NFCore.Lighting
| Method | Description |
|--------|-------------|
| `CreateDefault()` | Returns default `NFCoreLightConfig` |
| `Create(ref light, parent, config)` | Create or update a light (destroys if disabled) |
| `Sync(ref light, parent, config)` | Alias for `Create` |
| `Update(light, config)` | Update existing light properties |
| `Destroy(ref light)` | Destroy light and null the reference |
| `IsValid(light)` | Check if light exists and is usable |
| `GetSharedIndicatorMaterial()` | Shared unlit material for line renderers |

### NFCore.Indicators
| Method | Description |
|--------|-------------|
| `Create(parent, range, color, width, heightOffset)` | Get a pooled ring indicator |
| `Create(parent, NFCoreIndicatorConfig)` | Get a pooled ring from an octdat config |
| `Destroy(ref indicator)` | Return indicator to pool |
| `Cleanup()` | Drain the pool (called by NFCore on reset/destroy) |

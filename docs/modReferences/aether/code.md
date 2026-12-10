# Code Reference

## Core Interfaces

```csharp
// Implemented by powered devices (consumers, relays)
public interface IAetherPowered
{
    void OnAetherPowerChanged(bool powered);
}

// Implemented by power sources (generators)
public interface IAetherPowerSource
{
    PropActor prop { get; }
    List<AetherConsumerFacet> poweredDevices { get; }
    string aetherNetworkId { get; }
}

// Implemented by consumer types
public interface IAetherConsumerType
{
    bool requiresAether { get; }
}
```

## AetherGeneratorFacet

Handles aether generation and distribution.

**Key Features:**

- Extends `FuelBurnerPropFacet` for fuel consumption
- Implements `IAetherPowerSource` for aether distribution
- Scans for nearby consumers within range
- Manages aether allocation and relay connections
- Updates visual indicators (lights, glowing materials)

**Aether Distribution:**

1. Find all consumers within horizontal and vertical range
2. Filter to consumers on the same network (`networkId` must match the generators)
3. Sort by distance (closest first)
4. Allocate aether up to `baseOutput` limit
5. Handle relay connections (up to `maxRelays`)
6. Notify consumers of aether state changes

**Network Isolation:**

The network filter is applied inside the scan itself, covering both the direct range scan and the relay chaining scan. Because relays are discovered through the consumer scan, a relay on a different network is never even seen, so chains can never cross networks. `AetherConsumerFacet.AddPowerSource` additionally rejects mismatched sources as a defensive check, so custom code cannot accidentally wire networks together either.

## AetherConsumerFacet

Handles aether consumption.

**Key Features:**

- Tracks aether sources providing aether
- Manages `allowMultipleAetherSources` setting
- Notifies parent actor of aether state changes
- Handles visual effects (lights, materials)
- Registers/unregisters with AetherManager

**Power State Management:**

```csharp
public bool IsPowered()
{
    return powerSources.Count > 0;
}

public void SetPowerSource(AetherGeneratorFacet generator, bool powered)
{
    if (powered)
    {
        if (!allowMultipleAetherSources && powerSources.Count > 0)
            return;
        powerSources.Add(generator);
    }
    else
    {
        powerSources.Remove(generator);
    }
    
    // Notify actor
    if (prop is IAetherPowered powered)
    {
        powered.OnAetherPowerChanged(IsPowered());
    }
}
```

## AetherRelayPropActor

Handles relay-specific behavior.

**Key Features:**

- Extends aether network range
- Acts as both consumer and range extender
- Configurable relay range and vertical range
- Can be chained for extended networks

**Range Extension:**

- Relays receive aether from generators
- When powered, they extend the effective range
- Generators can aether consumers through relays
- Maximum relay count prevents infinite chains

## Extending the System

### Adding New Aether Sources

To create a new type of generator:

1. **Create a new facet type** extending `AetherGeneratorFacetType`
2. **Create a new facet class** extending `AetherGeneratorFacet`
3. **Override aether generation logic** as needed
4. **Define in octdat** with custom parameters

```csharp
public class SolarGeneratorFacet : AetherGeneratorFacet
{
    private const float DayThreshold = 0.5f;
    private const float NightThreshold = 0.35f;
    private const float CheckInterval = 1f;
    private bool wasDay;
    private float checkTimer;

    public override void Tick(float dt)
    {
        base.Tick(dt);

        if (TimeManager.Instance == null) return;
        if (dt <= 0f) return;

        checkTimer -= dt;
        if (checkTimer > 0f) return;
        checkTimer = CheckInterval;

        float daylight = TimeManager.Instance.daylight;
        bool isDay = daylight >= DayThreshold;
        bool isNight = daylight <= NightThreshold;

        if (isDay && !wasDay)
            SetActive(true);
        else if (isNight && wasDay)
            SetActive(false);

        wasDay = daylight >= NightThreshold;
    }
}
```

### Adding Aether Storage

The built-in battery works via `AetherBatteryFacet`/`AetherBatteryFacetType`. You generally configure it in octdat (e.g., `maxCapacity`, `chargeRate`, `requiresAether`, `aetherConsumption`) without touching code.

**Default use:** Define your battery type in octdat with the desired capacity/rate settings.

**When to subclass:** Only if you need custom runtime behavior (e.g., passive self-discharge, special UI) should you derive from `AetherBatteryFacet`/`AetherBatteryFacetType` and override methods.
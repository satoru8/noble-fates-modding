# The Aether Mod

The Aether is a Noble Fates mod that implements a wireless energy distribution system. This guide explains the mods architecture and how to create similar systems or extend this one.

## Overview

The Aether mod introduces a wireless energy network where:

- **Generators** produce aether by burning fuel
- **Consumers** (lamps, workbenches, etc.) use aether within range
- **Relays** extend the aether network range
- **Batteries** store aether for later use

All aether transmission is wireless and range-based, creating an aether field.

The system supports multiple independent networks. The Aether mod itself runs on the default network, and other mods can define their own isolated networks (for example "Wireless Electricity") purely through octdat configuration. Devices on different networks never interact, even when physically overlapping.

## System Components

#### 1. AetherManager

The central manager that tracks all aether sources and consumers.

- Maintains lists of all generators, consumers, and relays
- Handles registration/unregistration of components
- Cleans up destroyed components

The manager is a singleton shared by all networks. Network isolation is not enforced by separate managers but by filtering: every device carries a `networkId` from its octdat facet type, and generators only power consumers with a matching id. Registries track devices across all networks, while scans and stats are filtered per network.

#### 2. Aether Sources (Generators)

Generators produce aether and distribute it to nearby consumers.

**Features:**

- Range-based aether distribution (configurable radius)
- Vertical range support (multi-floor buildings)
- Fuel consumption system
- Maximum relay/battery limit
- Visual indicators (glowing materials, lights, range)

#### 3. Aether Consumers

Devices that require aether to function.

**Types:**

- **Simple Consumers**: Lamps, basic devices
- **Production Consumers**: Workbenches that speed up crafting
- **Relays**: Special consumers that also extend range
- **Batteries**: Consumers that store aether

#### 4. Aether Relays

Extend the aether network by receiving aether and retransmitting it.

**Features:**

- Configurable relay range
- Aether consumption
- Can chain multiple relays
- Visual aether indicators

## Getting Started

### For Players

1. **Research** the Aether technology tree
2. **Craft** your first Generator using Aether Ore
3. **Create** Aether Fuel from ore or trade for it
4. **Place** devices within 5 tiles of generators
5. **Use** batteries to store excess energy

### For Modders

Start with the [Octdat Configuration](octdat.md) section to see how to create powered devices without writing code. If you need custom behavior, check the [Code Reference](code.md) for extending the system.

To build on this system, depend on the **Aether Core** library mod (the one shipping `AetherCore.dll`) and declare your props in octdat. Never copy `AetherCore.dll` into your own mod: the game would load every type twice, one copy shadows the other, and octdat injection of newer fields silently fails. This applies to extending the existing aether network with new devices, and to defining your own independent network with `networkId` (see [Your Own Network](octdat.md#6-your-own-network-wireless-electricity-example)).

### Basic Octdat Facet & Prop example

```
{
    id MyMod.Props.MyDevice
    type AetherConsumerPropType
    actorType = AetherConsumerPropActor
    
    facets =
    [
        {
            id .Consumer
            type AetherConsumerFacetType
            facetClass = AetherConsumerFacet
            aetherConsumption = 15
        }
    ]
}
```
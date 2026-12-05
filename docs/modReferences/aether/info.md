# The Aether Mod

The Aether is a Noble Fates mod that implements a wireless energy distribution system. This guide explains the mods architecture and how to create similar systems or extend this one.

## Overview

The Aether mod introduces a wireless energy network where:

- **Generators** produce aether by burning fuel
- **Consumers** (lamps, workbenches, etc.) use aether within range
- **Relays** extend the aether network range
- **Batteries** store aether for later use

All aether transmission is wireless and range-based, creating an aether field.

## System Components

#### 1. AetherManager

The central manager that tracks all aether sources and consumers.

- Maintains lists of all generators, consumers, and relays
- Handles registration/unregistration of components
- Cleans up destroyed components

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
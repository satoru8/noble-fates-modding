# World & Entities

## World Helpers

```csharp
// Camera + selection (auto-handles room layering)
NFCore.World.Focus(actor);          // focus camera + select
NFCore.World.Focus(actor.pos);      // focus only
NFCore.World.Select(actor);         // select only

// Visit props carrying a facet type
NFCore.World.VisitPropsWithFacet<StoragePropFacetType>(prop => { /* ... */ });

// Player-faction check
if (NFCore.World.PlayerOwned(prop)) { /* ... */ }

// Drop an item onto open ground (never re-stores into storage/stockpiles)
bool usedGroundTarget = NFCore.World.DropToGround(itemActor);
bool found = NFCore.World.FindOpenGround(itemActor, ref qtr);
```

## Game State & Tile Picking

```csharp
// InGame: actively playing a kingdom (GameState.Playing)
// InMap: a map is loaded (Playing or Observing)
if (!NFCore.World.InMap()) return;

// PointerBlocked: pointer over UI or a click already consumed by UI this frame
if (NFCore.World.PointerBlocked()) return;

// Pick the ground tile under the mouse. requireIdleTools (default true)
// refuses the pick while the game's build/designation tools have work
// in flight (build mode active, bulk tool, previews).
if (NFCore.World.PickTile(out TilePos tile))
    StartPlacement(tile);
```

## Facet Retro-Attach

Attach your facet to props that already existed when a save was loaded:

```csharp
public override void GameLoaded(string filename, string path = null)
{
    base.GameLoaded(filename, path);
    // Visits built props whose PropType declares StorageViewerFacetType,
    // and attaches any that are missing. Requires an (Actor, FacetType) constructor.
    int attached = NFCore.Facets.EnsureAttached<StorageViewerFacetType>(logName: "StorageViewer");
}
```

### NFCoreCharacterFacet / NFCorePropFacet

Facet base classes with `AddPlayerSelectionButton(visitor, text, onClick)`, which wraps the "single selection + player faction + icon button" pattern. The same logic is available statically as `NFCore.Facets.AddPlayerSelectionButton(visitor, actor, text, onClick)`.

```csharp
public class MyFacet : NFCoreCharacterFacet
{
    public override void VisitProperties(IActorPropertyVisitor visitor)
    {
        base.VisitProperties(visitor);
        AddPlayerSelectionButton(visitor, "Do Thing", () => OpenMyWindow());
    }
}
```

## Flow Gates

```csharp
// For mod-owned gates: marks transient + non-tutorial, optionally opens.
// Must run BEFORE creating gate-bound TabTool/TabToolEntry entries.
NFCore.Gates.EnsureGate("My.Flow.Gate", open: true);

// For any gate (including built-in game gates, never mark those)
bool open = NFCore.Gates.IsOpen("Oct.Flow.Debug");
NFCore.Gates.Open("Oct.Flow.Debug");
NFCore.Gates.Close("Oct.Flow.Debug");
bool nowOpen = NFCore.Gates.Toggle("My.Flow.Gate");

// Fires immediately with current state, then on every change
NFCore.Gates.OnChanged("My.Flow.Gate", isOpen => RefreshUI(isOpen));
```

## Entity Registry Cleanup

Replace repeated "sweep destroyed entries" loops:

```csharp
// Removes entries whose value is stale, returns count removed
int removed = NFCore.Registry.SweepStale(
    myRegistry,
    v => v == null || v.prop == null || v.prop.destroyed
);
```

### NFCore.EntityRegistry<K,V>

```csharp
private readonly NFCore.EntityRegistry<TilePos, Generator> generators = new NFCore.EntityRegistry<TilePos, Generator>(sweepInterval: 10f);

public override void Tick(float dt)
{
    float now = (float)TimeManager.Instance.seconds;
    generators.SweepEvery(now, g => g == null || g.prop.destroyed); // throttled stale cleanup
    // or unconditionally:
    generators.SweepStale(g => g == null || g.prop.destroyed);
}
```

## GameObject Pool

```csharp
private readonly NFCore.GameObjectPool pool = new NFCore.GameObjectPool(
    () => new GameObject("MyMarker"), capacity: 16);

GameObject marker = pool.Get();      // reactivated pooled or new
pool.Release(marker);                // deactivates + unpools
pool.Clear();                        // destroys pooled objects
```

## API Reference

### NFCore.World
| Method | Description |
|--------|-------------|
| `Focus(actor or pos, snap)` | Camera focus (+ select for actors) |
| `Select(actor)` | SelectionManager select |
| `VisitPropsWithFacet<TFacetType>(visitor, state)` | Visit props declaring a facet type |
| `PlayerOwned(prop)` | Player-faction check |
| `FindOpenGround(itemActor, ref qtr)` | Nearest storage-free walkable qtr tile |
| `DropToGround(itemActor)` | Ground drop that can't silently re-store |
| `InGame()` | True while playing a kingdom (`GameState.Playing`) |
| `InMap()` | True while a map is loaded (Playing or Observing) |
| `PointerBlocked()` | Pointer over UI or click already consumed by UI |
| `PickTile(out tile, requireIdleTools)` | Ground tile under the mouse, tool/state guarded |

### NFCore.Facets
| Method | Description |
|--------|-------------|
| `EnsureAttached<TFacetType>(requireBuilt, propFilter, logName)` | Retro-attach facets to existing props |
| `AddPlayerSelectionButton(visitor, actor, text, onClick)` | Selection button pattern (static form) |

### NFCore.Gates
| Method | Description |
|--------|-------------|
| `EnsureGate(name, open)` | Mark a mod-owned gate transient + non-tutorial, optionally open |
| `IsOpen / Open / Close / Toggle(name)` | Gate state control (any gate) |
| `OnChanged(name, callback)` | Gate change callback (fires immediately) |

### NFCore.Registry
| Method | Description |
|--------|-------------|
| `SweepStale<K,V>(dict, isStale)` | Remove entries where `isStale(value)` is true |

### NFCore.EntityRegistry<K,V>
| Method | Description |
|--------|-------------|
| `SweepStale(isStale)` | Remove stale entries now |
| `SweepEvery(now, isStale)` | Throttled sweep (built-in IntervalTimer) |

### NFCore.GameObjectPool
| Method | Description |
|--------|-------------|
| `new GameObjectPool(factory, capacity)` | Queue-based pool |
| `Get()` | Reactivated pooled or factory-made object |
| `Release(obj)` | Deactivate + pool or destroy |
| `Clear()` | Destroy all pooled objects |

# Inter-Mod APIs (Bus)

`NFCore.Bus` is a typed service registry, one mod publishes an API object,
others consume it. The game's `OctModBus` is *not* a bus despite the name:
instances are stored in a private `OctMod.busses` list that nothing reads. Its
only real value is as an early-load hook. `NFCore.Bus` is the actual mechanism.

## Providing an API

```csharp
public interface IMyApi { int CountStored(string itemId); }
public class MyApi : IMyApi { ... }

public override void BeginInitialization()
{
    base.BeginInitialization();
    NFCore.Bus.Register<IMyApi>(new MyApi());
}
```

Register an interface type, not a concrete class, consumers depend on the
interface, not your internals.

## Consuming (hard dependency)

```csharp
if (NFCore.Bus.TryGet<IMyApi>(out var api))
    Logger.Log($"stored: {api.CountStored("Wood")}");
```

`Get<T>()` returns the api or `default` with a warning; `TryGet<T>` is silent, use it when the other mod is optional.

## Consuming (optional dependency)

Reference the provider's dll in your csproj with `<Private>False</Private>`,
the same pattern as referencing NFCore. This is a compile-time reference only,
nothing is redistributed with your mod. Then consume normally:

```csharp
NFCore.Bus.OnRegistered<IMyApi>(api => /* use api */ );
```

If the player does not have the provider installed the callback simply never
fires, so degrade gracefully, for example by hiding the button that deep-links
into the other mod. Referencing the dll does not create a hard dependency at
runtime.

`NFCore.Reflect` can technically consume an api with zero dll reference at all
(`ResolveType` by name, then `InvokeMethod`), but it is deliberately not the
pattern: untyped, no compile-time checking, and it hides what your mod does
from the workshop scanner. Prefer the compile reference.

## Load order

A consumer's `BeginInitialization` can run before the provider's. Either
consume lazily (first use), or subscribe:

```csharp
NFCore.Bus.OnRegistered<IMyApi>(api => /* provider just registered */);
```

Fires immediately if already registered; otherwise queued until the provider
calls `Register`. Callbacks are exception-isolated, a throwing callback logs an
error without breaking registration or other callbacks.

After a game loads, NFCore logs a warning for any callbacks still waiting on a
provider that never registered, naming the subscribing class, useful for
spotting a missing optional dependency.

Re-registration is last-wins and notifies pending callbacks, but consumers that
already received an earlier api keep the old reference. Prefer `Bus.Get<T>()`
at call time over caching the object.

## OctModBus interop

```csharp
// Bootstrap base class for pre-init work (Harmony patching, early setup).
// Loaded() fires when your dll mounts, before octdat parsing and before
// BeginInitialization:
public class MyBootstrap : NFCoreModBus
{
    protected override string ModName => "MyMod";
    protected override void OnLoaded() { /* early work */ }
}
```

Every `NFCoreModBus` also records whether its `OnLoaded` succeeded, exposed as
`InitError` and `InitCompleted` on the instance, and aggregated by
`NFCoreModBus.DescribeInitHealth()` into a per-bus status table. Useful for
debug views and for triage when a player reports mod trouble: which ecosystem
busses mounted, which threw during init, and the first line of the failure.
The *Mod Bus Health* debug tool writes this table to Player.log in game.

Duplicate protection is automatic. If a player enables two copies of the same
mod (local and workshop), both load as separate assemblies and both bus
instances would mount, running every patch twice. The first bus instance to
claim a class name runs normally; later duplicates skip their `OnLoaded`, show
as `duplicate, skipped` in the health table, and the player is told to disable
one copy.

## Lifecycle hooks

Beyond `OnLoaded`, NFCore's own manager forwards five game lifecycle moments to
every bus.

```csharp
protected override void OnPostInitialize() { }
protected override void OnGameLoaded(string filename) { }
protected override void OnNewGame() { }
protected override void OnSaveGame(string filename) { }
protected override void OnTick(float dt) { }
```

`OnPostInitialize` fires once per game launch after every manager (vanilla and
mod) has finished Initialize/Initialized. All octdat is parsed and all managers
exist, so this is the correct moment for cross-mod type scans, runtime settings
generation, and settings-aware startup logic.

`OnGameLoaded` fires once per save load after deserialization fully completes,
before play resumes. Note it also fires at boot when the main menu startup save
loads, not only for player-initiated loads, and it does not fire for fresh new
games. The filename is the save's name.

`OnNewGame` is the counterpart for fresh starts, fired after the game resets.

`OnSaveGame` fires after the save file has been written. It is a notification,
not a preparation hook: you cannot use it to change what gets serialized.

`OnTick` fires every frame the game ticks its managers. `dt` is game time, so
at high game speed it fires multiple times per frame. Keep the work cheap. This
covers input polling and continuous state reactions with no MonoBehaviour and
no manager.

Hook ordering caveat: hooks fire during the game's per-manager dispatch loop,
so another manager's own callback for the same moment may not have run yet. For
`OnGameLoaded` the deserialization itself is fully complete regardless.

Fault rule, uniform across all hooks: the first exception a bus throws in any
hook is recorded into `InitError` and that bus receives no further hooks of any
kind for the rest of the session. Isolation exists to protect the other mods
and the game, not the faulting mod. If your per-load or per-frame logic is
risky, wrap it in your own try/catch. Duplicate-skipped buses and buses that
failed `OnLoaded` never receive hooks.

```csharp
protected override void OnLoaded()
{
    if (!NFCore.RequireVersion("1.6.0", ModName))
        throw new InvalidOperationException("MyMod requires NFCore 1.6.0 or newer.");
}
```

## API Reference

| Method | Description |
|--------|-------------|
| `Register<T>(api)` / `Register(Type, api)` | Publish an api object; last wins + warning on collision |
| `Get<T>()` / `Get(Type)` | Api object or default/null + warning |
| `TryGet<T>(out api)` | Silent existence check + retrieval |
| `Has<T>()` / `Has(Type)` | Whether an api is registered |
| `OnRegistered<T>(callback)` | Fires now or when the provider registers |
| `OnRegistered(Type, callback)` | Same, for consumers holding only a `Type` |
| `NFCoreModBus.InitError` / `InitCompleted` / `DuplicateSkipped` | Per-bus init outcome for diagnostics |
| `NFCoreModBus.DescribeInitHealth()` | Status table of every ecosystem bus and whether init succeeded |

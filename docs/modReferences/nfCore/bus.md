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
// Find live bus instances across the NFCore ecosystem. Instances
// self-register when the game mounts their dll
var providers = NFCore.Bus.FindBusses<ISomeCapability>();

// Only busses built on NFCoreModBus are tracked. Busses from mods that do not
// use NFCore are not discoverable; that is deliberate.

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

## API Reference

| Method | Description |
|--------|-------------|
| `Register<T>(api)` / `Register(Type, api)` | Publish an api object; last wins + warning on collision |
| `Get<T>()` / `Get(Type)` | Api object or default/null + warning |
| `TryGet<T>(out api)` | Silent existence check + retrieval |
| `Has<T>()` / `Has(Type)` | Whether an api is registered |
| `OnRegistered<T>(callback)` | Fires now or when the provider registers |
| `OnRegistered(Type, callback)` | Same, for consumers holding only a `Type` |
| `FindBusses<T>()` | Live bus instances matching T (usually an interface) across self-registered `NFCoreModBus` instances |
| `NFCoreModBus.InitError` / `InitCompleted` | Per-bus init outcome for diagnostics |
| `NFCoreModBus.DescribeInitHealth()` | Status table of every ecosystem bus and whether init succeeded |

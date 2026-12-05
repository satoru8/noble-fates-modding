# Data & Save

## Reflection Helpers

Reflection is the last resort, not a primary tool. You should not need reflection unless you cannot modify the underlying type. Modders can never modify game types, so the exception technically always applies, but the reach order still matters:

1. **Octdat injection** for config and references, the game wires it for you
2. **Public APIs** on game managers and types, they exist more often than people expect
3. **The lifecycle and facet systems** for behavior, many reflection uses turn out to be a hook the game already offers once you know it exists
4. **Reflection** only when none of those exist, for genuinely private internals

When you do reach the fourth rung, do it through these helpers rather than raw `GetField` calls scattered through your mod. The difference matters on game updates: private internals shift without warning, and a wrapped call fails soft with a log line naming your mod and a fallback value, while raw reflection throws in player saves with nothing pointing at you. Centralized calls also mean one obvious place to audit when an update breaks something, instead of hunting reflection sites through your whole codebase.

```csharp
// Set a bool/property by name with logged errors and type conversion
NFCore.Reflect.SetProperty(CharacterManager.Instance, "debugEnabled", true, "MyMod");

// Read a property with fallback
bool enabled = NFCore.Reflect.GetProperty(CharacterManager.Instance, "debugEnabled", false, "MyMod");

// Fields work too including private ones (e.g. StatusEffectManager's private type list)
var types = NFCore.Reflect.GetField<List<StatusEffectType>>(StatusEffectManager.Instance, "types", null, "MyMod");
```

### Method Invocation

Invoke public or private methods, pass a `Type` as `target` for static methods. Without `paramTypes`, matching is best effort by name + arg count, so pass explicit types for ambiguous overloads.

```csharp
// Private method on a game class
object result;
bool ok = NFCore.Reflect.InvokeMethod(BuildingActor.Instance, "CopyPlan", null, new object[0], out result, "MyMod");

// Static method, pass the Type as target
bool ok2 = NFCore.Reflect.InvokeMethod(typeof(PropType), "InstancePlanProp",
    new[] { typeof(PlanDetails), typeof(PlanProp), typeof(PropType) }, args, out result, "MyMod");

// Typed with fallback (Convert.ChangeType applied if needed)
float v = NFCore.Reflect.InvokeMethod<float>(target, "Compute", args, fallback: 0f, modName: "MyMod");
```

### Type Resolution

```csharp
// Resolves assembly-qualified names like "MyMod.MyWindowContents, MyMod" (cached).
// Unqualified names only cover NFCore itself and game types, not your mod.
Type t = NFCore.Reflect.ResolveType("MyMod.MyWindowContents, MyMod", "MyMod");
```

## Save Integration

Most of these wrap public game APIs directly, and the migration machinery is the same system the game uses. The game itself registers renames for types it has moved or renamed in past updates, so using these is not working around the save system, it is using it the way it was designed.

```csharp
// Rename a saved field without losing old saves
NFCore.Save.AddFieldRemap<MyType>("oldFieldName", "newFieldName");

// Declare a migration path between save versions
NFCore.Save.AddMigrationPath("1.0.0", "1.0.1");

// Register a save system version
NFCore.Save.AddSystemVersion("1.0.1");

// Run code after the next save load completes (one-shot)
NFCore.Save.AddLoadComplete(() => FixupLoadedState());
```

## OctDat Type Lookup

Fetch octdat-declared global types by id (works for any type referenceable via `<...>` in octdat):

```csharp
var facetType = NFCore.OctDats.Type<StorageViewerFacetType>("StorageViewer.Facet");
var itemType = NFCore.OctDats.Type<ItemType>("Oct.Items.Stackable.Lumber");
OctDatObject obj = NFCore.OctDats.Object("Some.Id"); // raw object lookup
```

## Text Helpers

`LocalizedString.ToString()` returns the type name, not the text, use these:

```csharp
string name = NFCore.Text.Of(itemCategory.name);          // LocalizedString -> string
ResolvedString label = NFCore.Text.Resolved(propType.name); // -> ResolvedString for UI
string msg = NFCore.Text.Format("{0} of {1}", used, total);
```

## API Reference

### NFCore.Reflect
| Method | Description |
|--------|-------------|
| `SetProperty(target, name, value, modName)` | Reflection property set with logging |
| `GetProperty<T>(target, name, fallback, modName)` | Reflection property get with fallback |
| `SetField(target, name, value, modName)` | Reflection field set (incl. private fields) |
| `GetField<T>(target, name, fallback, modName)` | Reflection field get (incl. private fields) |
| `InvokeMethod(target, name, paramTypes, args, out result, modName)` | Invoke instance or static (Type target) methods |
| `InvokeMethod<T>(target, name, args, fallback, modName)` | Typed invoke with fallback |
| `ResolveType(typeName, modName)` | Resolve an assembly-qualified type name ("Namespace.Type, Assembly") |

### NFCore.Save
| Method | Description |
|--------|-------------|
| `AddFieldRemap<T>(from, to)` | Remap a renamed save field |
| `AddMigrationPath(dataVersion, systemVersion)` | Register a migration path |
| `AddSystemVersion(version)` | Register a save system version |
| `AddLoadComplete(callback)` | One-shot post-load callback |

### NFCore.OctDats
| Method | Description |
|--------|-------------|
| `Type<T>(id)` | Octdat global type lookup by id |
| `Object(id)` | Raw `OctDatObject` lookup |

### NFCore.Text
| Method | Description |
|--------|-------------|
| `Of(LocalizedString)` | Resolved display string |
| `Resolved(string / LocalizedString)` | `ResolvedString` for UI calls |
| `Format(template, args)` | `string.Format` passthrough |

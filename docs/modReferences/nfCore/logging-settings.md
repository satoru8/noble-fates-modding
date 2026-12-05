# Logging & Settings

## Logging

```csharp
// Basic logging: automatically includes timestamp, class name, and method
NFCore.Logger.Log("Message", "MyMod");
NFCore.Logger.Warning("Warning", "MyMod");
NFCore.Logger.Error("Error", "MyMod");

// Verbose logging: emitted when the global Verbose Logging setting is on
// OR when debug logging is enabled for this mod specifically
NFCore.Logger.Debug("Debug info", "MyMod");

// Lazy variant: the lambda only runs when verbose logging is on,
// so expensive message building costs nothing when disabled
NFCore.Logger.Debug(() => $"Scanned {results.Count} nodes", "MyMod");

// Critical: ALWAYS emitted, bypasses per-mod and global logging toggles.
// Reserve for unrecoverable diagnostics (save corruption class) where a
// silenced report defeats the purpose. Do not use for anything routine.
NFCore.Logger.Critical("Unrecoverable state detected", "MyMod");
```

**Output format:**
```log
[16:09:09] [Aether] [AetherManager.AddAetherGenerator] Added generator (-4, 0, -1)
[16:09:10] [Aether] [AetherGeneratorFacet.FindAllConsumersInRange] Scanning for devices
```

**Per-mod logging control:**

Toggles persist across restarts automatically (PlayerPrefs, one key per mod).
Players can also control everything in game without touching code: RightAlt+L
(rebindable in settings, Mods, NFCore) opens the Mod Logging window listing
every mod that has logged, with per-mod logging and debug toggles. The same
window is available from the NFCore debug tab for dev workflows.

```csharp
// Disable logging for a specific mod
NFCore.SetModLoggingEnabled("MyMod", false);

// Check if logging is enabled before expensive operations
if (NFCore.IsModLoggingEnabled("MyMod"))
{
    NFCore.Logger.Log($"Detailed state: {ExpensiveDebugString()}", "MyMod");
}

// Enable verbose debug output for one mod only, independent of the global
// Verbose Logging setting. This is how you debug your own mod in a live
// game without log spam from every other NFCore mod.
NFCore.SetModDebugEnabled("MyMod", true);

if (NFCore.IsModDebugEnabled("MyMod"))
{
    NFCore.Logger.Debug(() => $"Dump: {ExpensiveDebugString()}", "MyMod");
}

// Mods can surface the control window to their users directly
NFCore.OpenLoggingControls();
```

Debug output for a mod is emitted when EITHER the global Verbose Logging
setting is on OR the mod has debug enabled, AND the mods logging is enabled
(logging is the master per-mod gate).

**When mods appear in the control window:**

- Mods that call `NFCore.RequireVersion` are registered automatically at
  startup, so they appear before logging anything. Pass the same name string
  to RequireVersion and Logger or the mod registers twice under two names.
- Mods that do not use RequireVersion can register explicitly:
  `NFCore.RegisterModLogging("MyMod")` once during startup.
- Otherwise a mod appears after its first log attempt. This still covers the
  player use case: anything spamming the log has necessarily logged already.
- Always pass your mod name to Logger calls. The default modName is `"Mod"`,
  so nameless output from every mod piles into one shared entry that cannot
  be controlled independently.

## Settings

> **Note**: `GetSettingFloat` and `GetSettingInt` treat the setting value as a **multiplier** applied to `baseValue`.
> For direct value retrieval, use `GetSetting<T>()`, `GetSettingBool`, or `GetSettingText`.

```csharp
// Define a setting property (populated from OctDat)
public SettingDefinition outputMultiplierSetting { get; set; }
public float baseOutput = 50f;

// Multiplier pattern: returns baseValue * settingValue
public float aetherOutput => NFCore.ModSettings.GetSettingFloat(outputMultiplierSetting, baseOutput);

// Direct value retrieval by definition
bool enabled = NFCore.ModSettings.GetSettingBool(setting, true);
string text = NFCore.ModSettings.GetSettingText(setting, "default");
float rawValue = NFCore.ModSettings.GetSetting<float>(setting, 1.0f);

// Direct value retrieval by string id (missing ids return the fallback)
bool pauseRendering = NFCore.ModSettings.GetGlobalBool("Oct.Settings.Global.Graphics.PauseRenderingUnderMenus");
float panSpeed = NFCore.ModSettings.GetGlobalFloat("Oct.Settings.Global.Controls.Camera.Pan.Near.Speed", 1f);
string name = NFCore.ModSettings.GetGameString("My.Settings.Id", "default");

// Typed setting definition lookup by id (global, then game dictionaries)
var binding = NFCore.ModSettings.GetSettingDefinition<KeyBindingSettingDefinition>("My.Binding.Id");
```

### Live settings: two patterns

**Pattern 1, read-through (prefer this when possible).** Setting values are never cached by the game or NFCore, every `GetSetting*` call reads the current value straight from the settings store. If your mod simply reads the setting at the moment it needs it, inside the logic that uses it rather than into a field at startup, it is already fully live with zero extra work. NFCore's own logging toggles work this way.

**Pattern 2, reacting to changes.** Only needed when a change requires *rebuilding* something, refreshing an open window, reapplying a visual override, re-running setup. Reading the new value is not enough there because the effect of the old value is still in place. For this, the game provides a native hook: `SettingDefinition.Apply()` is virtual and the game calls it the moment a player changes the value in the Options menu. Do not write your own subclass, NFCore ships ready-made ones. Point your setting's OctDat type at the NFCore variant and register a handler:

```octdat
{
	id MyMod.Settings.MyToggle
	type NFCoreToggleSettingDefinition
	...
}
```

```csharp
// in your manager's BeginInitialization, after RequireVersion:
NFCore.ModSettings.OnApplied("MyMod.Settings.MyToggle", OnSettingsChanged);
```

Available shim types: `NFCoreToggleSettingDefinition`, `NFCoreSliderSettingDefinition`, `NFCoreTextSettingDefinition`, `NFCoreChoiceSettingDefinition`, `NFCoreKeyBindingSettingDefinition`. Handlers are fault-contained, an exception in your callback cannot corrupt the game's settings pipeline, and registrations can be removed with `NFCore.ModSettings.ClearApplied(id)`.

<details>
<summary>Manual equivalent (what the shims do for you)</summary>

Declare your own definition class in your mod's OctDat pointing at a subclass you control, override `Apply()`, and react:

```csharp
public class MyModToggleSettingDefinition : ToggleSettingDefinition
{
    public MyModToggleSettingDefinition(OctDatGlobalInitializer initializer)
        : base(initializer)
    {
    }

    public override void Apply()
    {
        base.Apply();
        if (MyModManager.Instance != null)
            MyModManager.Instance.OnSettingsChanged();
    }
}
```

The `Instance` null check matters: `Apply()` can fire before your manager exists during load. The NFCore shims remove this concern entirely, unregistered settings simply no-op, and handler registration in `BeginInitialization` is itself the readiness signal.

</details>

## API Reference

### NFCore.Logger
| Method | Description |
|--------|-------------|
| `Log(message, modName)` | Standard log message |
| `Warning(message, modName)` | Warning message |
| `Error(message, modName)` | Error message |
| `Critical(message, modName)` | Always emitted, bypasses all logging toggles; unrecoverable diagnostics only |
| `Debug(message, modName)` | Verbose log (global Verbose Logging setting or per-mod debug enabled) |
| `Debug(getMessage, modName)` | Lazy verbose log - `Func<string>` only evaluated when enabled |
| `LogOnce(message, modName)` | Emits only the first time this exact message fires from this call site; use in repeating logic so a persistent failure logs one line instead of flooding |
| `WarningOnce(message, modName)` | Warning variant of the once-only dedup |
| `ErrorOnce(message, modName)` | Error variant of the once-only dedup |

### NFCore per-mod logging
| Method | Description |
|--------|-------------|
| `SetModLoggingEnabled(modName, enabled)` | Master per-mod logging gate; persists across restarts |
| `IsModLoggingEnabled(modName)` | Logging state including the global logging gate |
| `SetModDebugEnabled(modName, enabled)` | Per-mod verbose opt-in; persists across restarts |
| `IsModDebugEnabled(modName)` | Per-mod debug state |
| `GetModLoggingStates()` | Copy of all registered mods logging states |
| `GetModDebugStates()` | Copy of all registered mods debug states |
| `RegisterModLogging(modName)` | Register a mod in the logging controls before its first log (redundant for RequireVersion users) |
| `OpenLoggingControls()` | Open the in-game mod logging control window (idempotent) |
| `ToggleLoggingControls()` | Open or close the control window; wired to the RightAlt+L hotkey |

### NFCore.ModSettings
| Method | Description |
|--------|-------------|
| `GetSetting<T>(setting, defaultValue)` | Generic direct value retrieval |
| `GetSettingFloat(setting, baseValue, fallbackMultiplier)` | Returns `baseValue * settingValue` |
| `GetSettingInt(setting, baseValue, fallbackMultiplier)` | Returns `baseValue * settingValue` |
| `GetSettingBool(setting, defaultValue)` | Direct boolean retrieval |
| `GetSettingText(setting, defaultValue)` | Direct string retrieval |
| `GetSettingDefinition<T>(id)` | Typed definition lookup by id (global then game) |
| `OnApplied(settingId, handler)` | Register a callback fired when the setting's value changes; requires the setting use an NFCore shim type in OctDat |
| `ClearApplied(settingId)` | Remove all registered handlers for a setting |
| `GetGlobalBool/Float/String(id, fallback)` | Global setting value by id |
| `GetGameBool/Float/String(id, fallback)` | Game setting value by id |

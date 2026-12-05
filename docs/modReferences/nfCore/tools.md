# Tools & Hotkeys

## Tab Tools & Hotkeys

```csharp
// gate must be marked first via Gates.EnsureGate
TabTool tool = NFCore.Tools.AddTabTool(icon, "My Tool", "My.Flow.Gate", sort: 100)
    .AddActivatedCallback(ShowWindow)
    .AddDeactivatedCallback(HideWindow);

// bindingId must be an octdat KeyBindingSettingDefinition id (rebindable in Controls)
NFCore.Tools.AddHotKey("Oct.Settings.Global.Controls.MyTool", () => ToggleMenu());

// Or with a fetched definition
var binding = NFCore.ModSettings.GetSettingDefinition<KeyBindingSettingDefinition>("My.Binding.Id");
NFCore.Tools.AddHotKey(binding, () => ToggleMenu());
```

## Build Menu Entries

Adds an entry to the game's own **Build** tool menu (vs `AddTabTool`, which creates a new tool). The icon is a loose png loaded through octdat `tex()` injection into your manager, see [Textures & Materials](../../modding/textures.md).

```csharp
TabToolEntry entry = NFCore.Tools.AddBuildEntry(icon, "Blueprint", () => StartPlacement(),
    keywords: "blueprint plan", sort: 100);
```

## Game Bindings

Piggyback the game's own rebindable bindings so the key stays remappable through the game's controls settings:

```csharp
// e.g. "Oct.Settings.Global.Controls.Building.RotatePropLeft"
if (NFCore.Tools.IsGameBindingTriggered("Oct.Settings.Global.Controls.Building.RotatePropLeft")) { /* ... */ }
```

## Debug Tools

Register tools that appear in the game's Debug menu:

```csharp
private void RegisterDebugTools()
{
    // Creates Debug > Aether > [tools] in the debug menu
    // Returns the created TabToolEntry[] for further configuration
    TabToolEntry[] entries = NFCore.DebugTools.RegisterTools(
        modName,
        ("Force Power Update", UpdateGenerators),
        ("Fill All Batteries", FillAllBatteries),
        ("Drain All Batteries", DrainAllBatteries)
    );

    // Optional: bind entries to a flow gate (mark the gate first via Gates.EnsureGate)
    NFCore.DebugTools.RegisterTools(modName, "My.Gate.Id",
        ("Gated Tool", DoThing));

    // Register a single tool later
    NFCore.DebugTools.RegisterTool(modName, "Extra Tool", DoExtra);
}
```

## NFCoreToolConfig

Octdat-friendly struct bundling a tool's registration data (replaces loose field sets like SecretMenu's): `icon`, `title`, `gate`, `hotkey` (keybinding setting id), `sort`, `keepSelection` (default false = selection cleared, matching `AddTabTool`'s default).

```csharp
public NFCoreToolConfig tool;   // populated from octdat

NFCore.Tools.AddTabTool(tool);                          // one-call registration
NFCore.Tools.AddHotKey(tool.hotkey, () => Toggle());    // matching hotkey bind
```

## API Reference

### NFCore.Tools
| Method | Description |
|--------|-------------|
| `AddTabTool(icon, caption, gate, sort, clearSelection)` | Register a toolbar tool |
| `AddTabTool(NFCoreToolConfig)` | Register from an octdat-populated config |
| `AddHotKey(bindingId, callback)` | Bind to a `KeyBindingSettingDefinition` id |
| `AddHotKey(binding, callback)` | Bind to a fetched binding definition |
| `AddBuildEntry(icon, caption, onActivate, keywords, sort, modName)` | Add an entry to the game's Build tool menu |
| `IsGameBindingTriggered(bindingId)` | True while a game's own rebindable binding fires |

### NFCore.DebugTools
| Method | Description |
|--------|-------------|
| `RegisterTools(modName, tools)` | Register debug tools, returns `TabToolEntry[]` |
| `RegisterTools(modName, gate, tools)` | Same, entries bound to a gate |
| `RegisterTool(modName, name, callback, gate)` | Register a single tool entry |
| `AreToolsRegistered(modName)` | Check if tools already registered |

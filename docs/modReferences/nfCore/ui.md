# UI & Windows

## UI Scaffolding

```csharp
// Modal popup with typed contents (InstanceContents<T> pattern)
var contents = NFCore.UI.OpenPopup<MyWindowContents>(c => c.SetData(data));

// Scene-backed window (PushScene<UIWindowScene> + InstanceContents<T>)
var sceneContents = NFCore.UI.SceneWindow<MyWindowContents>();

// Floating overlay window: no scene, no pause, no backdrop, HUD and camera
// stay live, world clicks pass through. Never auto-collapses (manualDestruction
// popup); Esc closes via escapeCloses. Pair with NFCoreWindowContents' Draggable
// for a moveable tool window:
var floating = NFCore.UI.FloatingWindow<MyWindowContents>();

// Center a window's RectTransform on screen
NFCore.UI.Center(window);

// Section title label (centered, size 20, width 670 by default)
NFCore.UI.SectionTitle(parent, "Traits");

// Destroy all children of a layout (for rebuild-on-refresh)
NFCore.UI.ClearChildren(rootLayout);

// [label][-][value][+] row with optional enable predicates
NFCore.UI.PlusMinusRow(parent, "Health",
    () => GetValueText(),
    () => Adjust(-1f),
    () => Adjust(+1f));
```

## Confirm Dialog

Modal yes/no dialog using the game's own `UIYesNoPopupWindowContents` on the scene stack. Esc or No closes without firing `onYes`. Both buttons close the window.

```csharp
NFCore.UI.Confirm("Delete?", $"Delete '{name}'?", () => Delete(path));

// Full form: custom captions, cancel callback, popup returned for tweaking
var popup = NFCore.UI.Confirm("Publish?", "Upload to Workshop?", OnPublish,
    yesCaption: "Publish", noCaption: "Cancel", onNo: () => Log("aborted"));
```

## Click Consumption & Typing

The game's own UI controls do **not** mark clicks as consumed, without this, a click on your UI can fall through to the world.

```csharp
// Call inside click/drag handlers (PlusMinusRow does this for you)
myButton.AddLeftClickHandler(() => { NFCore.UI.ClickedUI(); DoThing(); });

// Clickable elements built in UISearchList buildRow should also call ClickedUI.

// Guard hotkeys/tools while an input box has focus
if (NFCore.UI.IsTyping()) return;              // any UIInputBoxBehavior focused
if (NFCore.UI.IsTyping(myInputBox)) return;    // a specific box
```

## Draggable Windows

Drag windows by a handle and keep them on screen. Positions save to PlayerPrefs under `<persistKey>.window.x/y` as normalized screen coords, so they survive resolution changes and restarts.

```csharp
// One call on any window, dragHandle defaults to the whole window,
// pass a title bar/label for finer control. persistKey must be unique
// per window (e.g. "MyMod.OptionsWindow") or positions collide.
NFCore.UI.MakeDraggable(window, titleLabel, "MyMod.OptionsWindow");
```

With `NFCoreWindowContents` it's declarative:

```csharp
protected override bool Draggable => true;
protected override string DragPersistKey => "MyMod.OptionsWindow"; // null = no persistence
protected override UIElementBehavior DragHandle => titleLabel;     // assign during BuildContent
```

Position persistence is controlled by the **Remember Window Positions** setting (Options > Mods > NFCore, default on).

Manual primitives if you need them:

```csharp
Vector2 pos = NFCore.UI.ScreenPosition(element);                 // screen-space position
NFCore.UI.MoveByScreenPixels(element, new Vector2(10f, 0f));     // move by screen pixels
NFCore.UI.ClampToScreen(window, margin: 8f);                     // pull window back on-screen

NFCore.UI.SaveWindowPosition(window, "MyMod.OptionsWindow");
NFCore.UI.RestoreWindowPosition(window, "MyMod.OptionsWindow");  // also clamps
NFCore.UI.ResetWindowPosition("MyMod.OptionsWindow");            // forget saved position
```

## Text Helpers

```csharp
// Size a (wrapped) label's LayoutElement height to fit text at a width.
// Uses real TMP measurement when available.
NFCore.UI.FitLabelHeight(label, longText, width: 400f);
```

Textures are not a code concern in Noble Fates. They are loose files referenced through `tex()` in octdat, which keeps them inside the game's texture batching pipeline. See [Textures & Materials](../../modding/textures.md).

## Input Box Scrollbars

TMP input fields scroll internally but never show a scrollbar. `AttachInputScrollbar` adds one that looks and behaves like the game's own scrollbars, arrows plus the small notch handle in `headerTextColor`, driven through TMP's native scrollbar integration. The bar overlays the input's right edge and the text viewport is narrowed automatically so wrapped text never renders underneath it.

```csharp
var box = ui.AddInputBox(parent, "");
box.input.multiLine = true;
NFCore.UI.AttachInputScrollbar(box);
```

The visuals replicate the game's smooth scroll view exactly, including edge-dimmed arrows and hover brightening, and the whole bar hides itself while the content fits.

## Search List

```csharp
var searchList = new NFCore.UISearchList<ItemActor>(
    ui, parent, scrollHeight: 400f, scrollWidth: 530f,
    getItems: () => CollectItems(),
    searchText: a => a.item.type.GetName(),
    buildRow: (row, actor) => {
        ui.AddItemIcon(row, actor.item);
        ui.AddLabel(row, (ResolvedString)actor.item.type.GetName());
    },
    searchHint: "Find:", emptyMessage: "No items");

searchList.Refresh();            // rebuild rows
string query = searchList.Search; // current filter text
```

## Tooltips & Cursor Hint

```csharp
NFCore.UI.SetTooltip(element, "Static text");
NFCore.UI.SetTooltip(element, () => $"Live: {value}");
NFCore.UI.SetTooltip<MyTooltipContents>(element, c => c.SetData(data));

UIWindowBehavior hint = NFCore.UI.CursorHint("Click a tile"); // follows cursor, caller destroys
```

## Notifications (Toasts)

```csharp
NFCore.Notify.Info("Stored 24 wood", "MyMod");
NFCore.Notify.Success("Upgrade complete", "MyMod");
NFCore.Notify.Error("Something broke", "MyMod");

// Optional per-mod gating, wire once at init, every toast respects it:
NFCore.Notify.SetGate("MyMod", () => NFCore.ModSettings.GetGlobalBool("MyMod.Settings.ShowToasts", true));
// or a flow gate (display-time check via the game's requiredFlowGate):
NFCore.Notify.SetGate("MyMod", "MyMod.Gates.Toastable");

// Per-call gate override also available:
NFCore.Notify.Info("...", "MyMod", flowGate: "Oct.Flow.Debug");
```

Toasts fired while the game's toast system is squelched (main menu, load screens) are
queued internally and delivered once the player is in-game. Nothing is silently lost.

## NFCoreWindowContents

Abstract `UIWindowContents` base that handles window scaffolding: padding, spacing, centering, the root vertical group, and a `Refresh()` that clears + rebuilds. Subclasses implement `BuildContent(root)` only.

```csharp
public class MyWindow : NFCoreWindowContents
{
    protected override float? WindowWidth => 750f;
    protected override float? WindowHeight => 600f;
    protected override bool Draggable => true;
    protected override string DragPersistKey => "MyMod.MyWindow";

    protected override void BuildContent(UILayoutBehavior root)
    {
        NFCore.UI.SectionTitle(root, "My Window");
        // ... your content
    }
}
```

| Member | Description |
|--------|-------------|
| `BuildContent(root)` | Abstract: build your window content |
| `OnBuilt()` | Optional hook after each build/rebuild |
| `Padding` / `Spacing` / `WindowWidth` / `WindowHeight` | Virtual layout knobs |
| `Draggable` | Virtual: enable user dragging |
| `DragPersistKey` | Virtual: persist position under this unique key (null = don't save) |
| `DragHandle` | Virtual: element that drags the window (null = whole window); assign during `BuildContent` |

## NFCoreWindowButtonFacet (declarative button → popup)

A fully octdat-driven "selection button opens a window" facet. No facet code required. Declare the facet type in your octdat and point it at any `UIWindowContents` class:

```octdat
{
    id MyMod.Facet.Opener
    type NFCoreWindowButtonFacetType
    facetClass = NFCoreWindowButtonCharacterFacet   // or NFCoreWindowButtonPropFacet
    buttonText = "Edit"
    windowContents = "MyMod.MyWindowContents, MyMod"   // assembly-qualified: "Namespace.Type, Assembly"
}
```

`windowContents` must be an assembly-qualified type name pointing at your `UIWindowContents` class. The assembly part matters: unqualified names only resolve inside NFCore itself, not your mod. If the contents class implements `INFCoreActorWindow { void SetActor(Actor) }`, it receives the actor the button was pressed on.

## API Reference

### NFCore.UI
| Method | Description |
|--------|-------------|
| `OpenPopup<T>(setup)` | Modal popup with typed contents |
| `SceneWindow<T>()` | Scene-backed window contents |
| `Confirm(title, text, onYes, yesCaption, noCaption, onNo)` | Modal yes/no dialog (game's own popup) |
| `Center(window)` | Center a window RectTransform |
| `SectionTitle(parent, title, width, fontSize, height, alignment)` | Section header label (centered by default, pass `TextAlignmentOptions` to override) |
| `ClearChildren(component/transform)` | Destroy all children for rebuild |
| `PlusMinusRow(parent, label, getText, onMinus, onPlus, ...)` | +/- adjustment row (consumes clicks) |
| `SetTooltip(element, text/provider/setup, width?)` | Text, live-provider, or custom-contents tooltips (auto-sets wantsTooltips) |
| `CursorHint(text)` | Floating label that follows the cursor; survives clicks, caller destroys |
| `ClickedUI()` | Mark this frame's click as consumed by UI |
| `IsTyping()` / `IsTyping(box)` | Whether a `UIInputBoxBehavior` has keyboard focus |
| `MakeDraggable(window, dragHandle, persistKey)` | Draggable window with clamping and position persistence |
| `ScreenPosition(element)` | Screen-space position of an element |
| `MoveByScreenPixels(element, delta)` | Move an element by screen pixels |
| `ClampToScreen(element, margin)` | Pull an element back fully on-screen |
| `SaveWindowPosition / RestoreWindowPosition / ResetWindowPosition` | Persist/restore/clear a window position by key |
| `FitLabelHeight(label, text, width, minHeight, wrap)` | TMP-measured label height fit |
| `AttachInputScrollbar(box, width)` | Game-styled scrollbar for multiline input boxes |

### NFCore.UISearchList<T>
| Method | Description |
|--------|-------------|
| ctor `(ui, parent, h, w, getItems, searchText, buildRow, ...)` | Search box, scroll list, row builder |
| `Refresh()` | Rebuild filtered rows |
| `Search` | Current filter text |

### NFCore.Notify
| Method | Description |
|--------|-------------|
| `Show(msg, modName, stinger, priority, flowGate)` | Queue a toast |
| `Info / Success / Error(msg, modName, ...)` | Shorthand per stinger |
| `SetGate(modName, flowGate or predicate)` | Optional per-mod toast gating |
| `ClearGate(modName)` | Remove the mod's gate |

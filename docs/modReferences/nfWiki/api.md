# Wiki Api

NFWiki exposes a small api through `NFCore.Bus` so other mods can open the wiki and deep-link straight to a page, for example from a help button in your mod's own interface. General bus usage is covered in [Inter-Mod APIs (Bus)](../nfCore/bus.md), this page documents the wiki's surface specifically.

## INFWikiApi

```csharp
public interface INFWikiApi
{
    bool HasPage(string linkKey);
    bool OpenWiki(string linkKey);
}
```

| Method | Description |
|--------|-------------|
| `HasPage(linkKey)` | Returns whether a page exists |
| `OpenWiki(linkKey)` | Opens the wiki at the page, returns whether it resolved. Null or empty just opens the browser at its usual landing page |

The `linkKey` is the same target you would use in an `entry:` link, typically the page title as it appears in the index, like `Using This Wiki`. Resolution strips any `prefix:` and falls back to a case-insensitive title match.

## Consuming (hard dependency)

Reference `NFWiki.dll` in your csproj with `<Private>False</Private>`, the same pattern as referencing NFCore:

```csharp
NFCore.Bus.OnRegistered<INFWikiApi>(api =>
{
    if (api.HasPage("Using This Wiki"))
        api.OpenWiki("Using This Wiki");
});
```

## Consuming (optional dependency)

The same compile reference as above already behaves as a soft dependency at
runtime: if the player does not have NFWiki installed, callbacks never fire
and `TryGet` returns false. There is no need to avoid the dll reference, it
redistributes nothing and does not become a hard dependency. Avoid the
temptation to consume the api by reflection instead: it is untyped and hides
what your mod does from the workshop scanner.

## Behavior Notes

- `OnRegistered` fires immediately if the wiki is already loaded and the moment it finishes loading otherwise, so load order does not matter
- If the player does not have NFWiki installed the callback simply never fires. Deep-link buttons should degrade gracefully, for example by hiding themselves
- `OpenWiki` returns false when the page does not resolve, so callers can fall back, for example opening the wiki browser with no argument or showing their own text instead
- Opening while the wiki is already open navigates the existing window rather than duplicating it
- The toolbar tab does not highlight when the wiki is opened programmatically. This is cosmetic and self-corrects on the next interaction

## Typical Use

A help button in your mod's window or settings that jumps straight to your documentation:

```csharp
NFCore.Bus.OnRegistered<INFWikiApi>(api =>
{
    helpButton = ui.AddButton(parent, "Help", () => api.OpenWiki("MyMod Guide"));
});
```

Since your mod ships the target page in its own `Wiki` folder, the deep-link lands on content you control, rendered in the same browser players already know.

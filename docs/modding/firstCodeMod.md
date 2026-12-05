# Your First Code Mod

Everything up to this point in the guide used pure octdat, no compilation required. Code mods are the other half of modding: a C# dll that runs inside the game and can react to events, read and write game state, draw UI, and patch behavior.

This page walks through creating, building, and running a minimal code mod from zero, using [NFCore](../modReferences/nfCore/index.md) as the foundation. NFCore is a shared library that handles the un-fun parts (logging, settings, versioning, lifecycle quirks) so your mod code stays small. Nearly every capability a code mod wants already exists there, so read its reference pages before writing your own infrastructure.

## Prerequisites

- **Visual Studio Community** (free) or the smaller **Build Tools for Visual Studio**. Either gives you MSBuild, the compiler
- **.NET Framework 4.7.1 Developer Pack**, so the compiler knows the framework the game runs on. If you installed Visual Studio with the .NET desktop workload you already have it
- **NFCore installed** as a mod, since your mod will depend on it. It is on the [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3619938904)

The game is a Unity mono build running .NET Framework 4.7.1. Newer framework versions or .NET 6+ will not load.

## Mod Folder Layout

A code mod is a folder in `Noble Fates/Mods` with compiled dlls alongside the octdat files:

```
Mods/
  HelloMod/
    OctMod.info
    HelloMod.octdat
    HelloMod.dll
    HelloMod.pdb
    Preview.png        (optional)
```

The game scans the folder, loads `HelloMod.dll`, and instantiates every manager and mod bus class it finds inside. Nothing else registers or configures the dll, its mere presence is enough.

## OctMod.info

```
name=Hello Mod
preview=Preview.png
dependencies=3619938904
compatibleVersions=v1.0
```

`dependencies=3619938904` is NFCore's workshop id. This makes the game load NFCore before your mod and shows players a helpful message if they subscribe to your mod without it.

## The Project File

Create a class library project. The simplest reliable route is a classic .NET Framework csproj, this is the shape the existing NF mods use:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Project ToolsVersion="15.0" xmlns="http://schemas.microsoft.com/developer/msbuild/2003">
  <Import Project="$(MSBuildExtensionsPath)\$(MSBuildToolsVersion)\Microsoft.Common.props" Condition="Exists('$(MSBuildExtensionsPath)\$(MSBuildToolsVersion)\Microsoft.Common.props')" />
  <PropertyGroup>
    <Configuration Condition=" '$(Configuration)' == '' ">Debug</Configuration>
    <Platform Condition=" '$(Platform)' == '' ">AnyCPU</Platform>
    <ProjectGuid>{PUT-A-FRESH-GUID-HERE}</ProjectGuid>
    <OutputType>Library</OutputType>
    <RootNamespace>HelloMod</RootNamespace>
    <AssemblyName>HelloMod</AssemblyName>
    <TargetFrameworkVersion>v4.7.1</TargetFrameworkVersion>
    <FileAlignment>512</FileAlignment>
    <Deterministic>true</Deterministic>
  </PropertyGroup>
  <PropertyGroup Condition=" '$(Configuration)|$(Platform)' == 'Release|AnyCPU' ">
    <DebugType>pdbonly</DebugType>
    <Optimize>true</Optimize>
    <OutputPath>bin\Release\</OutputPath>
    <DefineConstants>TRACE</DefineConstants>
    <ErrorReport>prompt</ErrorReport>
    <WarningLevel>4</WarningLevel>
  </PropertyGroup>
  <ItemGroup>
    <Reference Include="Assembly-CSharp">
      <HintPath>E:\SteamLibrary\steamapps\common\Noble Fates\Noble Fates_Data\Managed\Assembly-CSharp.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="UnityEngine.CoreModule">
      <HintPath>E:\SteamLibrary\steamapps\common\Noble Fates\Noble Fates_Data\Managed\UnityEngine.CoreModule.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="NFCore">
      <HintPath>E:\SteamLibrary\steamapps\common\Noble Fates\Mods\NFCore\NFCore.dll</HintPath>
      <Private>False</Private>
    </Reference>
    <Reference Include="System" />
  </ItemGroup>
  <ItemGroup>
    <Compile Include="HelloModManager.cs" />
  </ItemGroup>
  <Import Project="$(MSBuildToolsPath)\Microsoft.CSharp.targets" />
</Project>
```

Adjust the HintPaths for your Steam library location. Three things matter here:

1. **Assembly-CSharp.dll** is the game itself, every game type lives in it
2. **`<Private>False</Private>`** on all three means the references are compile-time only. The dlls already exist inside the game or the NFCore mod at runtime, copying them into your mod folder would load duplicate conflicting types
3. The NFCore reference points at the installed NFCore mod's dll. If you build NFCore from source instead, point at that output

Depending on what you use, you may later need more Unity module references (UnityEngine.UI, UnityEngine.TextMeshPro and similar live as separate dlls in the same Managed folder). Add them the same way when the compiler complains.

## The Manager

`HelloModManager.cs`:

```csharp
public class HelloModManager : Manager<HelloModManager>
{
    public string greeting;

    private static bool requirementsMet;

    public override void BeginInitialization()
    {
        base.BeginInitialization();
        requirementsMet = NFCore.RequireVersion("1.4.7", "HelloMod");
    }

    public override void GameLoaded(string filename, string path = null)
    {
        base.GameLoaded(filename, path);
        if (!requirementsMet) return;
        NFCore.Logger.Log("save loaded: " + filename + ", greeting: " + greeting, "HelloMod");
    }
}
```

What each piece does:

- `Manager<T>` makes the class a game-managed singleton. The game instantiates it automatically when it scans your dll, and `HelloModManager.Instance` is available everywhere afterwards
- `BeginInitialization` runs once at startup. `RequireVersion` checks the player's NFCore is new enough for your mod and complains loudly if not. Store the result and gate your work on it, so an outdated NFCore degrades your mod to inert instead of broken
- `GameLoaded` runs every time a save finishes loading. This is where most per-save setup happens
- `NFCore.Logger.Log` writes to the game log with a timestamp, your mod name, and the calling class and method already attached. Per-mod logging can be toggled by players in the NFCore settings
- `greeting` is a plain public field, and the next section shows why that is interesting

## Wiring Config Through Octdat

`HelloMod.octdat`:

```
{
    id HelloMod.Manager
    type HelloModManager

    greeting = hello from octdat
}
```

This is the bridge between the two halves of modding. An octdat object whose `type` is your manager class causes the game to inject the listed properties into the manager instance's matching fields at startup. The `greeting` field now contains `hello from octdat` without any parsing code on your side. Designers (including future you) can tune behavior in octdat without recompiling.

Settings the player can edit are one step further, the same injection pattern points a field at a `SliderSettingDefinition` and the value appears in the game's Options menu. See [Logging & Settings](../modReferences/nfCore/logging-settings.md) for that.

## Building and Deploying

Build in Release:

```
msbuild HelloMod.csproj /p:Configuration=Release
```

Then copy `HelloMod.dll` and `HelloMod.pdb` from `bin\Release` into your `Mods\HelloMod` folder next to the octdat and info files. The pdb is optional but worth copying, it turns crash stack traces into file and line numbers.

**The game only picks up dll changes on restart.** Unlike octdat edits, there is no hot reload path. The `-moddev` command line flag described in [Setting Up](setup.md) shortens each restart cycle to seconds.

## Verifying It Works

Start the game, load or start a save, then open the player log:

```
%LocalLow%\Xobermon, LLC\Noble Fates\Player.log
```

You should find a line like:

```
[14:23:05] [HelloMod] [HelloModManager.GameLoaded] save loaded: mysave, greeting: hello from octdat
```

If the mod does nothing, the log is also where the reason will be: scan it for exceptions mentioning your mod name. The most common first-time failures are a missing NFCore dependency, a framework version mismatch, or the dll never being copied to the mod folder.

## Where To Go Next

- [Managers & Lifecycle](managers.md): every lifecycle callback, when each one fires, manager vs mod bus, and the savegame serialization rules you must not violate
- [NFCore reference](../modReferences/nfCore/index.md): settings, UI scaffolding, hotkeys, world queries, confirm dialogs, notifications, and more
- [Inter-Mod APIs](../modReferences/nfCore/bus.md): exposing your own api so other mods can integrate with yours, the same pattern the wiki uses for deep linking

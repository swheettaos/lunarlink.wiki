# Installing

## What you need

- **Moon Sweepers** with **BepInEx 6 (IL2CPP)**, run once so BepInEx has set itself up.
- **MoonFramework**, the framework most Moon Sweepers mods build on. LunarLink loads after it.
- To build from source (not needed for a release): the **.NET 8 SDK**.

## From a release

1. Download `LunarLink-<version>.zip` from the [latest release](https://github.com/swheettaos/lunarlink/releases/latest).
2. Close the game and unzip it into the game's folder, the one that holds `BepInEx/`. It adds
   `BepInEx/plugins/LunarLink/` (the core) and `BepInEx/hot/` (the modules).
3. Start the game.

**Updating** is the same: unzip the new release over the old files with the game closed. Modules you turned off stay
off. Each release's notes say what changed ([CHANGELOG](https://github.com/swheettaos/lunarlink/blob/main/CHANGELOG.md)).

## Build and install from source

```bash
git clone https://github.com/swheettaos/lunarlink.git
cd lunarlink
./build.sh --install      # with the game closed
```

The project builds against the game's own DLLs. By default it looks for the game in
`~/.local/share/Steam/steamapps/common/Moon Sweepers`; set `MOON_GAME_DIR` if yours is elsewhere. The SDK is expected
in `~/.dotnet` (or on your `PATH`).

```mermaid
flowchart LR
  repo["the lunarlink repo"] -- "./build.sh --install<br/>(game closed)" --> core["BepInEx/plugins/LunarLink/<br/>LunarLink.dll · installed-version"]
  repo -- "./build.sh --install" --> hot["BepInEx/hot/<br/>LunarLink.Api · .Perf · .Window"]
  repo -- "./build.sh --hot Api<br/>(game running)" --> hot
```

`build.sh --install` puts:

| What | Where |
|---|---|
| The core, `LunarLink.dll` | `BepInEx/plugins/LunarLink/` |
| The modules: `LunarLink.Api` (the endpoints), `LunarLink.Perf` (measuring and fps fixes), `LunarLink.Window` (F9) | `BepInEx/hot/` |
| The build's stamp | `BepInEx/plugins/LunarLink/installed-version` |

New modules are turned on in `BepInEx/hot/hot.json`; a module you turned off yourself stays off.

## Check it

Start the game and load a moon (LunarLink waits for the loading screen to finish), then:

```bash
curl -s 127.0.0.1:8765/status
```

The `version` it reports matches `installed-version`. If it's older, the game is still running the previous build:
restart the game.

## Allow changes

Reading works straight away. To build, remove, teleport or change settings through the API, create the file:

```bash
touch "<game>/BepInEx/plugins/LunarLink/allow-writes"
```

Delete it to make LunarLink read-only again. See [[Settings]].

## Updating

- The **core** (`LunarLink.dll`) loads only at game start: `./build.sh --install` with the game closed, then start it.
- A **module** reloads while the game runs: `./build.sh --hot Api` (or `Perf`, `Window`). See [[Hot Plugins]].

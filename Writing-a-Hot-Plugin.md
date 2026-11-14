# Writing a Hot Plugin

A hot plugin is a DLL that LunarLink loads from `BepInEx/hot/` and can reload while the game runs: build it, reload
it, and the game uses the new code within a frame. The same DLL still ships as a normal BepInEx plugin that doesn't need
LunarLink. You can write a new one from [`samples/HelloHot`](https://github.com/swheettaos/lunarlink/tree/main/samples/HelloHot) ([[Plugin Examples]] has its code and more), or [convert a plugin you already
have](#converting-an-existing-plugin): it's mostly moving code into `Start`, and writing a `Stop` that undoes it.

LunarLink is optional for your players: the DLL runs as a normal BepInEx plugin without it. In `BepInEx/hot/` with
LunarLink installed, the same DLL reloads in place, and turning it off unloads it from memory with no restart.

See [[Hot Plugins]] for how loading and reloading work, and [[Plugins with Buildings]] for plugins that add buildings.

## Start from HelloHot

1. Copy `samples/HelloHot` to `samples/<YourName>` (or to its own repo), and rename `HelloHot` everywhere: the folder,
   the `.csproj`, the namespace and the Harmony id in `Main.cs`, and the three names at the top of `HotHost.cs`.
2. Put your work in `Main`: start it in `Start`, undo it in `Stop`, and do per-frame work in `Update`.
3. Build it and load it hot, with the game running:

   ```bash
   ./build.sh --hot <YourName>      # build samples/<YourName>, copy it into BepInEx/hot/ and reload it
   ```

   A DLL new to `BepInEx/hot/` starts off. Turn it on once with F9 (HOT PLUGINS tab, **Enable**) or
   `POST /hot/enable?name=<YourName>`; it then stays on across restarts.
4. Change, `./build.sh --hot <YourName>` again, and the new code runs. `GET /hot/list` (or F9) shows its state, build
   time and any error.

A plugin in another repo builds against the game's DLLs the same way: copy [`Directory.Build.props`](https://github.com/swheettaos/lunarlink/blob/main/Directory.Build.props) from the repo (it holds
the references), build, copy the `.dll` and `.pdb` into `BepInEx/hot/`, and reload with F9 or
`POST /hot/reload?name=<YourName>`.

LunarLink itself doesn't use MoonFramework at compile time, so `Directory.Build.props` doesn't reference it. A plugin
that does (buildings, cargo, crew messages) adds it to its own `.csproj`:
`<Reference Include="$(GameDir)/BepInEx/plugins/MoonFramework.dll" Private="false" />`.

## Converting an existing plugin

A normal BepInEx plugin does its work in `Load()` and never expects to stop. To make it hot, split it in two: a plain
`Main` class that starts and stops, and a thin `BepInPlugin` host that only runs in the normal build.

| In the normal plugin | In the hot plugin |
|---|---|
| The work in `BasePlugin.Load()` | Moves to `Main.Start(string state)`, which runs once a moon has loaded |
| Nothing undoes it | `Main.Stop()` undoes **all** of it, in reverse |
| A MonoBehaviour of your own (`ClassInjector`, `AddComponent<T>()`) for `Update` | `Main.Update()` and `Main.LateUpdate()`: LunarLink calls them every frame |
| `Harmony.CreateAndPatchAll(...)` | `harmony = new Harmony(Id); harmony.PatchAll(...)` in `Start`, `harmony.UnpatchSelf()` in `Stop` |
| Static fields that live for the whole game | Fields on `Main`; what must survive a reload is returned by `Stop()` as a string (JSON) and read back in `Start(state)` |
| `Log` from `BasePlugin` | `Logger.CreateLogSource(name)` in `Start`, `Logger.Sources.Remove(log)` in `Stop` |
| `Config.Bind(...)` | `new ConfigFile(path, true)` in `Start` (the `BepInPlugin`'s `Config` exists only in the normal build) |
| `Moon.RegisterBuilding(...)` / cargo in `Load()` | `static void Boot()` on `Main` (see rule 4 below) |
| Event subscriptions, UI listeners, GameObjects | Made in `Start`, removed or destroyed in `Stop` |

The steps:

1. **Copy `HotHost.cs`** from `samples/HelloHot` into your project and change the three names at its top. It becomes the
   `BepInPlugin` class: it creates `Main`, calls `Start(null)` (call your `Boot()` just before it, if you have one),
   and drives `Update()` from its own MonoBehaviour - in the normal build only.
2. **Move your plugin class's work into `Main`**, following the table. Remove the old `[BepInPlugin]` attribute, so
   `HotHost` is the only one.
3. **Write `Stop()`** by reading `Start()` from the bottom up: every patch, subscription, object and thread it made gets
   undone. This is the whole job; the [rules](#the-rules) list what's easy to miss.
4. **Build it into `BepInEx/hot/`**, turn it on (F9 or `POST /hot/enable?name=`), and take the normal copy out of
   `BepInEx/plugins/` for now (F9's BEPINEX PLUGINS tab, then restart once).
5. **Reload it ten times** (`POST /hot/reload?name=`) and check `GET /hot/list?gc=1`: no `leftovers`, `oldCopiesAlive`
   0 or 1, and the plugin still behaves. If it doesn't, `Stop()` missed something.

Players keep installing it exactly as before: the same DLL in `BepInEx/plugins/` runs through `HotHost`.

How big the change is depends on how much the plugin hooks into: a plugin that patches a few methods converts in an hour.
One with hundreds of placed MoonFramework buildings also needs its machines handed over on a reload (see rule 4); done
that way, a plugin with 400+ placed buildings reloads in about a tenth of a second with every building's state kept.

## The contract

LunarLink finds one public class with a parameterless constructor and these methods, by name. The plugin needs no
reference to LunarLink.

| Method | Needed | When it's called |
|---|---|---|
| `void Start(string state)` | yes | After loading. `state` is what the previous copy's `Stop` returned (`null` on a first load) |
| `string Stop()` | yes | Before the copy is dropped. Undo everything `Start` did and return what the next copy should keep, as a string (JSON for anything structured) |
| `void Update()`, `void LateUpdate()` | no | Every frame |
| `string HandleHttp(string method, string path, NameValueCollection query, string body)` | no | For each request no LunarLink route answered. Return JSON, or `null` for "not mine" |
| `string[] HttpHelp()` | no | One line per endpoint, `"GET /path?x= \| what it does"`, for `/help`, `/help.html` and the API tab |
| `static void Boot()` | no | Once, at game start, from the first copy. The only place to register MoonFramework buildings and cargo |

State crosses as a string because each copy has its own versions of your types; only .NET's, the game's, Unity's and
MoonFramework's types are shared between copies.

## The rules

1. **No custom Il2Cpp types while loaded hot.** No `ClassInjector`, no MonoBehaviour of your own: a registered type can
   never be unregistered, so a second copy would clash with the first. Use `Update()`. Unity's own components (Canvas,
   Text, Button) are fine. `HotHost.cs` registers its MonoBehaviour only in the normal build, where the plugin loads once.
2. **One Harmony id** (your plugin's name, or ids starting with it), and `UnpatchSelf()` in `Stop()`. LunarLink takes
   out any patch left under that id after `Stop()` and reports it as a leftover.
3. **`Stop()` undoes everything:** destroy the GameObjects you made (and any EventSystem you created), remove UI listeners
   (`onClick.AddListener` points the game at the old copy), end threads and timers, unhook events, MoonFramework's
   included. MoonFramework's crew-message handlers have no remove call: take your own out of its list (by your
   assembly) in `Stop()`.
4. **Buildings and cargo only in `Boot()`.** MoonFramework accepts them only before its build menu is set up and can't
   unregister them. Changing a building's definition (model, ports, price, name) needs a game restart; what its machine
   does can reload: in `Start()`, put your machine factory on the building's spec (`Moon.BuildingOf(id).Spec.Machine`);
   in `Stop()`, save and stop your live machines and give their data back to MoonFramework so the next copy's machines
   start from it.

## Endpoints

`HandleHttp` gets every request no LunarLink route answered, in turn with the other plugins; answer the paths you own
(say `/yourname/...`) and return `null` for the rest. The pattern LunarLink uses: `GET /thing` lists it, `POST
/thing/check|create|modify|remove` changes it. A POST reaches a plugin only when the `allow-writes` file exists, so a
plugin needn't check that itself. Describe each endpoint in `HttpHelp()`: it then shows in `/help`, `/help.html` and F9's
API tab.

Installed the normal way, the `BepInPlugin` class (`HotHost`) forwards `HandleHttp` and `HttpHelp`, so LunarLink passes
requests to it just the same.

## Shipping it

Build it once more and give players the same DLL, in `BepInEx/plugins/<YourName>/`. BepInEx loads `HotHost`, which runs
`Main` and drives it every frame; LunarLink isn't needed.

On your own machine, never have it in both folders: BepInEx would load the `plugins/` copy at start, and LunarLink
refuses a hot copy of a plugin BepInEx already loaded (it says which to turn off). F9's BEPINEX PLUGINS tab turns the
`plugins/` copy off for the next start.

## When something's wrong

| What you see | What it means |
|---|---|
| `failed` with an error in F9 or `/hot/list` | It didn't load (no class with `Start`/`Stop`, a missing reference) or `Start`/`Update` threw. Nothing of it runs; fix and reload |
| `leftovers` after a reload | A Harmony patch was still in after `Stop()`; LunarLink took it out. Unpatch it in `Stop()` |
| `oldCopiesAlive` keeps growing (`/hot/list?gc=1`) | Something still points at an old copy: a listener, an event, a static in another plugin. `Stop()` should remove it |
| It runs twice | It's in `BepInEx/plugins/` too: turn that copy off |


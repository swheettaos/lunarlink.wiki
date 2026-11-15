# Plugin Examples

Working code for hot plugins. The full example lives in the repo as
[`samples/HelloHot`](https://github.com/swheettaos/lunarlink/tree/main/samples/HelloHot); copy that folder to start a
plugin (see [[Writing a Hot Plugin]]).

## HelloHot, the whole thing

`Main.cs` is the plugin: a Harmony patch it takes out again, a frame counter, an endpoint with its help line, and a
number handed from each copy to the next.

```csharp
// HelloHot: a small plugin that reloads in place, as an example and a template. Copy the folder, rename it and the
// class names, and put your work in Main. It shows each piece of the contract:
//   Start(state) / Stop()      start, and undo everything Start did (here: a Harmony patch), handing on what to keep
//   Update() / LateUpdate()    every frame (no MonoBehaviour of your own while it's loaded hot)
//   HandleHttp / HttpHelp      endpoints of its own, described for /help
//   UpdateFeed                 where its builds are, so LunarLink can update it (optional)
// HotHost.cs makes the same DLL a normal BepInEx plugin for players.
using System.Collections.Specialized;
using System.Reflection;
using HarmonyLib;
using UnityEngine;

namespace HelloHot
{
    public class Main
    {
        // one Harmony id for everything this plugin patches: Stop() takes it all out, and a loader can find leftovers by it
        internal const string Id = "HelloHot";
        static int productionSteps;                     // counted by the patch below
        Harmony harmony;
        int frames, starts;

        public void Start(string state)
        {
            int.TryParse(state, out starts);            // what the previous copy's Stop() handed over (null the first time)
            starts++;
            harmony = new Harmony(Id);
            harmony.Patch(typeof(MoonCleaners.MoonWorld).GetMethod("StepProduction", new[] { typeof(float) }),
                postfix: new HarmonyMethod(typeof(Main).GetMethod(nameof(AfterStep), BindingFlags.Static | BindingFlags.NonPublic)));
            Debug.Log($"HelloHot started (start {starts})");
        }

        public string Stop()
        {
            harmony?.UnpatchSelf(); harmony = null;      // undo everything Start did
            return starts.ToString();                   // the next copy's state
        }

        public void Update() => frames++;
        public void LateUpdate() { }

        static void AfterStep() => productionSteps++;

        public string[] HttpHelp() => new[] { "GET /hello | HelloHot: how many times it started, frames and production steps since its last start" };

        // Where this plugin's builds are, so LunarLink can update it from F9's UPDATES tab (optional; null = no updates):
        //   "github:you/yourplugin"                      your GitHub repo's latest release (its .zip)
        //   "https://example.com/yourplugin/update.json" any public HTTPS address of an update file (version, file, SHA-256)
        public string UpdateFeed() => null;

        public string HandleHttp(string method, string path, NameValueCollection query, string body)
        {
            if (path != "/hello") return null;          // not ours: the next plugin gets it
            if (method != "GET") return "{\"error\":\"use GET\"}";
            return "{\"ok\":true,\"starts\":" + starts + ",\"frames\":" + frames + ",\"productionSteps\":" + productionSteps + "}";
        }
    }
}
```

`HotHost.cs` makes the same DLL a normal BepInEx plugin, for players who don't run LunarLink. Only its three names
change from plugin to plugin.

```csharp
// The normal BepInEx way in, so the same DLL ships as a regular plugin: BepInEx loads this class, which runs Main and
// calls its Update/LateUpdate from a MonoBehaviour of its own (only here - a hot loader never runs this class, and
// drives Main itself). Copy this file next to your Main and change the three names below.
using System;
using System.Collections.Specialized;
using BepInEx;
using BepInEx.Unity.IL2CPP;
using Il2CppInterop.Runtime.Injection;
using UnityEngine;

namespace HelloHot
{
    [BepInPlugin(Guid, Name, Version)]
    public sealed class HotHost : BasePlugin
    {
        const string Guid = "example.hellohot", Name = "HelloHot", Version = "1.0.0";
        internal static Main Running;

        public override void Load()
        {
            // a plugin that registers MoonFramework buildings or cargo does it here, before Start (a static Boot() on Main)
            Running = new Main(); Running.Start(null);
            ClassInjector.RegisterTypeInIl2Cpp<HotHostDriver>();
            var go = new GameObject(Name); UnityEngine.Object.DontDestroyOnLoad(go); go.AddComponent<HotHostDriver>();
        }

        // so a mod serving HTTP can pass requests on to the plugin when it's installed the normal way too
        public string HandleHttp(string method, string path, NameValueCollection query, string body) => Running?.HandleHttp(method, path, query, body);
        public string[] HttpHelp() => Running?.HttpHelp();
        public string UpdateFeed() => Running?.UpdateFeed();
    }

    public sealed class HotHostDriver : MonoBehaviour
    {
        public HotHostDriver(IntPtr ptr) : base(ptr) { }
        void Update() => HotHost.Running?.Update();
        void LateUpdate() => HotHost.Running?.LateUpdate();
    }
}
```

Build, load and try it, with the game running:

```bash
./build.sh --hot HelloHot                              # build, copy into BepInEx/hot/, reload
curl -s -X POST "127.0.0.1:8765/hot/enable?name=HelloHot"   # the first time only: a new DLL starts off
curl -s 127.0.0.1:8765/hello                           # {"ok":true,"starts":1,"frames":...,"productionSteps":...}
./build.sh --hot HelloHot                              # change something, run it again: starts is now 2
```

## WorldHot: a plugin that sets up the world

[`samples/WorldHot`](https://github.com/swheettaos/lunarlink/tree/main/samples/WorldHot) shows what a plugin like
Mars Sweepers needs to reload mid-game: `StartEarly` (it starts before any world), `WorldLoaded()` and
`WorldUnloaded()` (a marker object placed in each world and removed when it goes, also right after a mid-game reload),
its own Unity type (`WorldMarker`, renamed `WorldMarker_hot2` in the next copy) and its counters handed over through
`Stop()`. `GET /worldhot` reports it all. Its `HotHost` calls the world events itself when it runs as a normal plugin.

```csharp
// WorldHot: an example of a hot plugin that sets up the world, the way a plugin like Mars Sweepers does. It shows:
//   StartEarly                  start at game start, before any world (where BepInEx starts normal plugins), so its
//                               patches are in before a save loads; Start() must not assume a world then
//   WorldLoaded() / WorldUnloaded()   set the world up and let it go: called each time a save finishes loading and once
//                               it's gone, and WorldLoaded() also right after Start() when a world is already loaded, so
//                               a copy reloaded mid-game sets the world up exactly as a fresh load would
//   its own Unity type          WorldMarker, a MonoBehaviour registered for Il2Cpp; LunarLink renames it in each later
//                               copy (WorldMarker_hot2...) so copies don't clash, and frees the old one
//   Stop() -> state             counters handed to the next copy (a real plugin hands over its machines' state)
using System;
using System.Collections.Specialized;
using Il2CppInterop.Runtime.Injection;
using UnityEngine;

namespace WorldHot
{
    public class Main
    {
        public static bool StartEarly => true;          // start before any world (LunarLink 1.3.0 and later)

        int starts, worldsLoaded, worldsGone; string startedWhere;
        GameObject marker;                              // what it adds to a world

        public void Start(string state)
        {
            if (state != null) { var p = state.Split(','); int.TryParse(p[0], out starts); int.TryParse(p[1], out worldsLoaded);
                int.TryParse(p[2], out worldsGone); }
            starts++;
            bool inWorld = UnityEngine.Object.FindObjectsOfType(Il2CppInterop.Runtime.Il2CppType.Of<MoonCleaners.MoonWorld>()).Length > 0;
            startedWhere = inWorld ? "in a world" : "before any world";
            if (!ClassInjector.IsTypeRegisteredInIl2Cpp<WorldMarker>()) ClassInjector.RegisterTypeInIl2Cpp<WorldMarker>();
            Debug.Log($"WorldHot started {startedWhere} (start {starts})");
        }

        // a world has finished loading (or was already loaded when this copy started): set it up
        public void WorldLoaded()
        {
            worldsLoaded++;
            marker = new GameObject("WorldHot marker");
            marker.AddComponent<WorldMarker>();
            Debug.Log($"WorldHot: world loaded ({worldsLoaded}); marker {marker.GetComponent<WorldMarker>().GetIl2CppType().Name} placed");
        }

        // the world is gone (the main menu): let go of what was set up in it
        public void WorldUnloaded()
        {
            worldsGone++;
            if (marker != null) UnityEngine.Object.Destroy(marker);
            marker = null;
        }

        public string Stop()
        {
            if (marker != null) UnityEngine.Object.Destroy(marker);   // undo what Start and WorldLoaded did
            marker = null;
            return starts + "," + worldsLoaded + "," + worldsGone;
        }

        public void Update() { }
        public void LateUpdate() { }

        public string[] HttpHelp() => new[] { "GET /worldhot | WorldHot: starts, where it last started, worlds loaded and gone, its marker's type" };
        public string UpdateFeed() => null;

        public string HandleHttp(string method, string path, NameValueCollection query, string body)
        {
            if (path != "/worldhot") return null;
            string type = null; try { type = marker != null ? marker.GetComponent<WorldMarker>().GetIl2CppType().Name : null; } catch { }
            return "{\"ok\":true,\"starts\":" + starts + ",\"startedWhere\":\"" + startedWhere + "\",\"worldsLoaded\":" + worldsLoaded
                + ",\"worldsGone\":" + worldsGone + ",\"marker\":" + (type == null ? "null" : "\"" + type + "\"") + "}";
        }
    }

    // its own Unity type: allowed in a hot plugin from LunarLink 1.3 (each copy's is renamed)
    public class WorldMarker : MonoBehaviour
    {
        public WorldMarker(IntPtr ptr) : base(ptr) { }
    }
}
```

```csharp
// The normal BepInEx way in, so the same DLL ships as a regular plugin: BepInEx loads this class, which runs Main, calls
// its Update/LateUpdate, and tells it when a world loads or goes (LunarLink does all that for a hot copy, which never
// runs this class).
using System;
using System.Collections.Specialized;
using BepInEx;
using BepInEx.Unity.IL2CPP;
using Il2CppInterop.Runtime.Injection;
using UnityEngine;

namespace WorldHot
{
    [BepInPlugin(Guid, Name, Version)]
    public sealed class HotHost : BasePlugin
    {
        const string Guid = "example.worldhot", Name = "WorldHot", Version = "1.0.0";
        internal static Main Running;

        public override void Load()
        {
            Running = new Main(); Running.Start(null);
            ClassInjector.RegisterTypeInIl2Cpp<HotHostDriver>();
            var go = new GameObject(Name); UnityEngine.Object.DontDestroyOnLoad(go); go.AddComponent<HotHostDriver>();
        }

        public string HandleHttp(string method, string path, NameValueCollection query, string body) => Running?.HandleHttp(method, path, query, body);
        public string[] HttpHelp() => Running?.HttpHelp();
        public string UpdateFeed() => Running?.UpdateFeed();
    }

    public sealed class HotHostDriver : MonoBehaviour
    {
        public HotHostDriver(IntPtr ptr) : base(ptr) { }
        bool inWorld; float nextLook;
        void Update()
        {
            HotHost.Running?.Update();
            if (Time.realtimeSinceStartup < nextLook) return;                // once a second: a world loaded, or gone
            nextLook = Time.realtimeSinceStartup + 1f;
            bool now = UnityEngine.Object.FindObjectsOfType(Il2CppInterop.Runtime.Il2CppType.Of<MoonCleaners.MoonWorld>()).Length > 0;
            if (now == inWorld) return;
            inWorld = now;
            if (now) HotHost.Running?.WorldLoaded(); else HotHost.Running?.WorldUnloaded();
        }
        void LateUpdate() => HotHost.Running?.LateUpdate();
    }
}
```

## Recipes

### Hand over structured state

`Stop()` returns a string; JSON carries anything structured. Both copies have their own types, so only plain data
crosses.

```csharp
using System.Text.Json;

sealed class Saved { public int Starts { get; set; } public List<int> Watched { get; set; } = new(); }
Saved saved = new();

public void Start(string state)
{
    if (state != null) saved = JsonSerializer.Deserialize<Saved>(state) ?? new Saved();
    saved.Starts++;
}

public string Stop() => JsonSerializer.Serialize(saved);
```

### Several endpoints, the LunarLink way

Reads are `GET`, changes `POST`; return `null` for any path that isn't yours so the next plugin gets it. LunarLink passes
a `POST` on only when `allow-writes` exists, so you needn't check it.

```csharp
public string HandleHttp(string method, string path, NameValueCollection query, string body)
{
    if (!path.StartsWith("/notes")) return null;
    switch (path)
    {
        case "/notes":
            return method == "GET" ? JsonSerializer.Serialize(notes) : "{\"error\":\"use GET\"}";
        case "/notes/create":
            if (method != "POST") return "{\"error\":\"use POST\"}";
            notes.Add(query["text"] ?? "");
            return "{\"ok\":true,\"count\":" + notes.Count + "}";
    }
    return "{\"error\":\"unknown path " + path + "\"}";
}

public string[] HttpHelp() => new[]
{
    "GET /notes | Every note",
    "POST /notes/create?text= | Add a note",
};
```

### A window of your own

Use Unity's own UI parts on a canvas you make, destroy it in `Stop()`, and draw it from `Update()` (no MonoBehaviour of
your own while hot).

```csharp
GameObject canvas;

void Open()
{
    canvas = new GameObject("MyPlugin window"); UnityEngine.Object.DontDestroyOnLoad(canvas);
    var c = canvas.AddComponent<Canvas>(); c.renderMode = RenderMode.ScreenSpaceOverlay; c.sortingOrder = 30000;
    canvas.AddComponent<CanvasScaler>();
    canvas.AddComponent<GraphicRaycaster>();
    // ... add Image / Text children ...
}

public string Stop()
{
    if (canvas != null) UnityEngine.Object.Destroy(canvas);    // nothing of the old copy stays on screen
    return null;
}
```

Buttons: don't use `onClick.AddListener` (the game would keep calling the old copy after a reload); raycast the mouse
press in `Update()` and run your own action, as LunarLink's window does.

### Patch a game method and take it out again

```csharp
Harmony harmony;

public void Start(string state)
{
    harmony = new Harmony("MyPlugin");                         // one id for all of this plugin's patches
    harmony.Patch(AccessTools.Method(typeof(MoonCleaners.MoonWorld), "StepProduction", new[] { typeof(float) }),
                  postfix: new HarmonyMethod(typeof(Main), nameof(After)));
}

public string Stop() { harmony?.UnpatchSelf(); return null; }

static void After() { /* runs after every production step */ }
```

If a patch is still in after `Stop()`, LunarLink takes it out and lists it as a leftover in `/hot/list`.

### Update itself

One method; LunarLink does the rest (check, SHA-256, install, reload). On `Main`, and the same on `HotHost` so it
works when installed normally:

```csharp
// your GitHub repo's latest release (its .zip)
public string UpdateFeed() => "github:you/yourplugin";

// or an update file on any public HTTPS host
public string UpdateFeed() => "https://example.com/yourplugin/update.json";
```

`update.json` names the version, notes, and the file with its SHA-256 (or several files, for a plugin made of
modules): see [[Writing a Hot Plugin]] ("Letting it update itself").

### Buildings

A plugin that adds MoonFramework buildings registers them in `static void Boot()` and swaps their machines on a
reload: see [[Plugins with Buildings]].

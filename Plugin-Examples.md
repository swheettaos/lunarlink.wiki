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

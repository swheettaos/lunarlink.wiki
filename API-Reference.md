# API Reference

Every endpoint LunarLink itself serves, by area, with its parameters, an example and a real answer from a running game
(cut to a couple of items). The [docs site](https://swheettaos.github.io/lunarlink/api.html) has the same as a
searchable page. In the game, `GET /help` and `/help.html` also list the endpoints of any plugin
that adds its own. Each endpoint says what it does and **what it's for**. See [[Using the API]] for the pattern, and [[API Recipes]] for
whole jobs step by step.

Which module serves an area: `LunarLink` is the core; the areas in brackets come from the hot modules
`LunarLink.Api` and `LunarLink.Perf` (see [[How It Works]]).

| Endpoint | What it does |
|---|---|
| **LunarLink** (core) | |
| [`GET /status`](#get-status) | Is LunarLink up: its build, whether a world is loaded, game time, queue and frames |
| [`GET /support`](#get-support) | Write a support file (BepInEx/lunarlink-support-<time>.zip) to attach to a GitHub issue: what failed, logs, plugins, settings, names blanked out |
| [`GET /hot/list`](#get-hotlist) | ?gc=1 : the hot plugins: state, build, newer build on disk, errors, leftovers, old copies still in memory |
| [`POST /hot/reload`](#post-hotreload) | ?name= : reload a hot plugin from the build on disk now (and turn it on); a wrapped plugin that loads its own content waits for the main menu while a world is loaded; ?all=1 : every one with a newer build |
| [`POST /hot/enable`](#post-hotenable) | ?name= : load and start a hot plugin, and remember it's on |
| [`POST /hot/disable`](#post-hotdisable) | ?name= : stop and unload a hot plugin, and remember it's off |
| [`POST /hot/rescan`](#post-hotrescan) | Pick up DLLs added to or removed from BepInEx/hot/ |
| **World** (LunarLink.Api) | |
| [`GET /structures`](#get-structures) | Every structure: id, kind, pos, rotation, support. ?x=&y=&z=&r= within r m of a point; ?kind=1,2; ?since=<id> only newer |
| [`GET /belts/marks`](#get-beltsmarks) | The belt Marks (Moon Sweepers 1.1: eight speeds): name, speed, capsules a minute, price per metre, and whether yours is unlocked |
| [`GET /belts`](#get-belts) | Every belt piece: id, start/end points and directions, length, speed and Mark |
| [`GET /stations`](#get-stations) | The stations: index, name, pos, intake sockets |
| [`GET /stations/shape`](#get-stationsshape) | ?index= : every collider of a station as the 8 corners of its box |
| [`GET /stations/footprint`](#get-stationsfootprint) | ?index=&step= : where a station's building really is (rays down onto its colliders) |
| [`GET /terrain`](#get-terrain) | ?x=&y=&z=&half=&step= : ground heights on a grid round a point |
| [`GET /canisters`](#get-canisters) | ?x=&y=&z=&radius= : capsules near a point: cargo, kg, riding, carried; and the totals |
| [`GET /kinds`](#get-kinds) | Structure kinds standing in the world; ?all=1 every kind the game defines: name, prefab, price, footprint, height, ports |
| [`GET /kit`](#get-kit) | The conveyor kit's limits: length, radius, slope, height, price per metre |
| [`GET /specs`](#get-specs) | Every machine kind the game defines: power, cycle time, slots; batch sizes; the standard belt speed |
| [`GET /sun`](#get-sun) | The sun: direction, height, lunar day length, clock |
| [`GET /moon`](#get-moon) | The cleaned share of the moon, as the map screen shows it |
| [`GET /dust/regions`](#get-dustregions) | Every region not complete: index, centre, dust left, dust it started with |
| [`GET /dust/geometry`](#get-dustgeometry) | Region centres and chunk-file centres, written to dust_geometry.json for offline save editing |
| **Base** (LunarLink.Api) | |
| [`GET /production`](#get-production) | Every production machine: cycles, progress, power, status, stored dust/sand/stone per slot |
| [`GET /catchers`](#get-catchers) | Every capsule catcher: kg stored, full, and whether its outlet works |
| [`GET /power`](#get-power) | The power grids: panels, machines, poles, stations, supply, demand, use, satisfaction, battery charge; every solar panel kind, the battery and the pole |
| [`GET /power/nodes`](#get-powernodes) | ?grid= : every power node (pole, panel, battery, station or powered machine) by grid, with its cable socket and the nodes it's cabled to, and each grid's meter |
| [`GET /power/history`](#get-powerhistory) | ?grid=&points=60 : a grid's recent power readings, oldest first: generation, consumption, demand, deficit, battery |
| [`GET /base/health`](#get-basehealth) | ?x=&y=&z=&r=100 : is a base working - machines the game says are stuck (and why), catchers with a dead outlet, robots docked here not cleaning, and power grids short anywhere; idle machines are only counted |
| [`GET /robots`](#get-robots) | Every J.O.O.N.A.S.: the game's robot map (dock, state, kg carried) with the region under it |
| **Build** (LunarLink.Api) | |
| [`POST /structures/check`](#post-structurescheck) | Body {kind, pos:[x,y,z], q:[x,y,z,w], support, raised, free, snapped}: the game's own placement check; builds nothing (changes nothing) |
| [`POST /structures/create`](#post-structurescreate) | Same body: build it with the game's TryBuildStructure (the player within about 22 m). Returns its id |
| [`POST /structures/remove`](#post-structuresremove) | ?ids=1,2,3[&refund=0][&robot=1] : out of the world from anywhere, refund paid unless refund=0; robots only with robot=1. One at a time with a gap |
| [`POST /belts/check`](#post-beltscheck) | Body {start, startDir, end, endDir, startStructure, endStructure, startBelt, endBelt}: can this belt be built, its length and price (changes nothing) |
| [`POST /belts/create`](#post-beltscreate) | Same body: build the belt (the player within about 22 m). Returns its id |
| [`POST /belts/remove`](#post-beltsremove) | ?ids=1,2,3 : belts out with the game's undo, from anywhere, refunded |
| [`POST /canisters/remove`](#post-canistersremove) | ?id= : delete one loose capsule (not riding, carried or flying) |
| [`GET /builder`](#get-builder) | The player's build tool: placing, ghost kind, valid, reason, plan, what overlaps the preview |
| [`POST /builder/aim`](#post-builderaim) | Body {kind, from:[x,y,z], to:[x,y,z], wheel, free}: pick a kind and aim the real build tool |
| [`POST /builder/place`](#post-builderplace) | Press place on the aimed build tool |
| [`POST /builder/stop`](#post-builderstop) | Put the build tool down |
| **Player** (LunarLink.Api) | |
| [`GET /player`](#get-player) | The local player: pos, forward, pitch, heading, camera forward |
| [`POST /player/modify`](#post-playermodify) | ?x=&y=&z= : move the player there with the game's teleport (ignored while they're in a vehicle) |
| [`GET /camera`](#get-camera) | Which camera draws: the game's or the observer camera, and where it is |
| [`POST /camera/modify`](#post-cameramodify) | ?x=&y=&z=&tx=&ty=&tz=[&fov=][&hide=1] : the observer camera there, looking at t; hide=1 stops the game's camera drawing |
| [`POST /camera/remove`](#post-cameraremove) | Remove the observer camera and give the game's camera back |
| [`POST /message`](#post-message) | ?text=[&ttl=15][&y=0.5][&size=20] : a line of text on screen; empty text hides it |
| [`POST /clean`](#post-clean) | ?x=&y=&z=&r=&a= : the game's own CleanAt round a point |
| **Game** (LunarLink.Api) | |
| [`GET /game/money`](#get-gamemoney) | The team's money |
| [`GET /game/mode`](#get-gamemode) | The world's play mode (Normal, Grind, Creative or Legacy), difficulty and what it multiplies, moon size and Creative workshop |
| [`POST /game/money/modify`](#post-gamemoneymodify) | ?add=<dollars> (may be negative) or ?set=<dollars> : change the team's money (the host only, in a crew game); logged |
| [`GET /debug/threads`](#get-debugthreads) | Every thread of the game's process: id, state, CPU seconds, when it started (for a hang) |
| **Host** (LunarLink.Api) | |
| [`GET /lobby`](#get-lobby) | What the hosted game publishes to Steam: the crew name and every lobby key |
| [`POST /lobby/modify`](#post-lobbymodify) | ?name= sets the hosted game's name; or ?key=&value= sets one lobby key. Host only |
| [`GET /vehicles`](#get-vehicles) | Every owned vehicle: storage id, owner, garage, type, in the world or stored, price |
| [`POST /vehicles/remove`](#post-vehiclesremove) | ?storage=[&refund=1] : take one owned vehicle away; refund=1 pays its garage price to the team |
| **Dev** (LunarLink.Api) | |
| [`GET /dev/find`](#get-devfind) | ?name= : every game method by that name: class, static, parameters, returns, live objects |
| [`GET /dev/xref`](#get-devxref) | ?find=text[&type=MoonCleaners.X] : game methods whose code uses a string containing text |
| [`GET /dev/dis`](#get-devdis) | ?type=MoonCleaners.X&method=Name[&n=0][&bytes=8192] : disassembly with its strings and called methods named |
| [`GET /dev/fields`](#get-devfields) | ?type=MoonCleaners.X : a class's fields with their memory offsets |
| [`GET /dev/name`](#get-devname) | ?addr=hex : which known method contains a code address |
| [`POST /dev/call`](#post-devcall) | ?type=&method= : call a parameterless game method (static, or on every live object of the class) |
| **Help** (LunarLink.Api) | |
| [`GET /help`](#get-help) | ?path= : every endpoint and what it does (this list); &details=1 adds LunarLink's own endpoints' parameters, examples and answers |
| [`GET /help.html`](#get-helphtml) | The same list as a searchable page, with the details: open it in a browser |
| **Storage** (LunarLink.Api) | |
| [`GET /silos`](#get-silos) | Every silo: kg held, each slot's goods, what it sends out, whether it holds, and why it's waiting |
| [`POST /silos/set`](#post-silosset) | ?id=&hold=0\|1&output= : a silo's hold switch and the goods it sends out (a cargo name or number) |
| [`GET /sorters`](#get-sorters) | Every sorter: its outputs, each one's port and filter, the last output used, and goods it's stuck on |
| [`GET /freight`](#get-freight) | The ground freight being carried: capacity, bays, and each box (id, position, kg, compressed) |
| [`POST /sorters/set`](#post-sortersset) | ?id=&output=&filter= : the goods one output of a sorter takes (a cargo name or number) |
| **Machines** (LunarLink.Api) | |
| [`GET /machines`](#get-machines) | ?id= : every production machine (or one): its recipe and on/off setting, progress, belt speed and its last minute's output |
| [`GET /machines/recipes`](#get-machinesrecipes) | Every machine kind's recipes from the game's catalogue: what each takes and makes, and seconds per cycle |
| [`GET /machines/history`](#get-machineshistory) | ?id=&buckets=60 : a machine's meter: its condition and rate, and its recent buckets (kg made against what it could have, seconds producing, starved, blocked, unpowered, off) |
| [`POST /machines/set`](#post-machinesset) | ?id=&off=0\|1&recipe= : switch a machine off or on, or change its recipe (its number in /machines/recipes) |
| **Progress** (LunarLink.Api) | |
| [`GET /research`](#get-research) | Research: whether it's open, the project running and seconds left, the queue, goods banked for it, grants |
| [`GET /research/projects`](#get-researchprojects) | Every research project (Moon Sweepers 1.1: 47): its tab, the projects it needs, the goods and kg it takes, seconds, what it unlocks, and whether it's done |
| [`GET /phases`](#get-phases) | The game's second phase: whether it has started, and each player's step in it |
| [`GET /milestones`](#get-milestones) | Milestones: each goal's metric, target and your progress, done or not, team or yours, and the team milestones |
| [`GET /recovery`](#get-recovery) | Recovery boxes waiting to be picked up: where, and the kg in each |
| [`POST /recovery/remove`](#post-recoveryremove) | ?ids=1,2,3 or ?all=1 : recovery boxes gone, their goods with them (nobody is paid for them) |
| **BepPlugins** (LunarLink.Window) | |
| [`GET /plugins`](#get-plugins) | The normal BepInEx plugins: name, guid, version, file, state, what needs them |
| [`POST /plugins/disable`](#post-pluginsdisable) | ?file= : off from the next game start (restart required) |
| [`POST /plugins/enable`](#post-pluginsenable) | ?file= : on from the next game start (restart required) |
| **Perf** (LunarLink.Perf) | |
| [`GET /perf`](#get-perf) | fps and ms per frame of the timed systems since the last read (read once, wait, read again); with the engine counters on, Unity's own (engineMs) |
| [`POST /perf/engine`](#post-perfengine) | ?on=1\|0 : Unity's own frame counters (frame, scripts, physics, rendering, GPU wait, draw calls) on or off |
| [`POST /perf/timers`](#post-perftimers) | Stopwatches on the game's and MoonFramework's main systems, read through /perf. They cost frame time: reload or disable the module to take them out |
| [`POST /perf/time`](#post-perftime) | ?type=Full.Name&method=Name/paramCount : a stopwatch on one method, read through /perf |
| [`GET /perf/methods`](#get-perfmethods) | ?type=X : the methods a class declares, to pick what to time |
| [`GET /census`](#get-census) | ?top= : every component class counted, with which have per-frame methods |
| [`GET /perf/fixes`](#get-perffixes) | The fps fixes: power (fast link on, offer back-off frames) and audio (silent beyond m metres), with their counters |
| [`POST /perf/fixes/modify`](#post-perffixesmodify) | ?name=power&on=1\|0 / ?name=power&backoffOn=1\|0&backoff=N / ?name=audio&on=1\|0&m=N : switch a fix on or off, or set its value (saved in BepInEx/config/LunarLink.Perf.cfg) |
| **Update** (LunarLink.Update) | |
| [`GET /update`](#get-update) | What LunarLink's updater knows: the running version, the latest release, each module in the module channel, each plugin with an UpdateFeed(), and how far an update got |
| [`POST /update/modify`](#post-updatemodify) | ?auto=1\|0 : check for updates by itself once a moon is loaded, at every game start (off by default: checking is manual) |
| [`POST /update/check`](#post-updatecheck) | Ask GitHub for LunarLink's latest release and the module channel, and each plugin's update feed, then read GET /update (changes nothing) |
| [`POST /update/apply`](#post-updateapply) | Install the latest release (modules reload in place; a new core needs a restart), or ?module=<name>\|all: modules from the channel, reloaded in place, or ?plugin=<name>: a plugin's own update (UpdateFeed). ?force=1 reinstalls the same release |

## LunarLink (core)

The core: status and hot plugins.

### `GET /status`

Whether LunarLink is up, which build is running and whether a moon is loaded. It answers at the main menu too, so a script can wait on it.

**What it's for:** The first call of any script: wait until it answers with `world: true` before doing anything else, and compare `version` with `installed-version` to know whether the game is running the build you installed.

**Example**

```http
GET /status
```

**Answer**

```json
{
 "ok": true,
 "version": "2026-11-13 15:34:00",
 "world": true,
 "time": 1219.458,
 "queued": 0,
 "served": 27,
 "frames": 35214
}
```

**Notes**

- `version` is the core's build stamp; `./build.sh --install` writes the same stamp to `BepInEx/plugins/LunarLink/installed-version`. If they differ, restart the game.
- `world`: a moon is loaded. `time`: game seconds. `queued`: requests waiting for a frame. `served`: requests answered since start. `frames`: frames since start.

### `GET /support`

Write a support file, `BepInEx/lunarlink-support-<date-time>.zip`, to attach to a bug report: what failed, the errors from the logs of this run and the previous one, the plugins and the settings, with names, Steam ids, the user name, LAN addresses and the access key blanked out.

**What it's for:** When something goes wrong (a plugin fails, crashes or doesn't load, the game freezes): open it in a browser and attach the zip it names to a GitHub issue. It answers at the main menu, while a module is broken, and while the game is frozen.

**Example**

```http
GET /support
```

**Answer**

```json
{
 "ok": true,
 "file": "C:\\Games\\Moon Sweepers\\BepInEx\\lunarlink-support-20261114-101500.zip",
 "problems": [
  "Hot plugin MyPlugin failed: TypeLoadException: ...",
  "3 errors from MoonFramework in the BepInEx log"
 ],
 "attach": "Attach this file to your issue at https://github.com/swheettaos/lunarlink/issues/new/choose"
}
```

**Notes**

- A browser gets a short page instead of JSON: where the file is, and what it found.
- In the zip: `summary.txt` (what looks wrong first, then the setup and the moment), `plugins/` (hot plugins, BepInEx plugins and their dependency errors, every DLL with its date and hash, the updater), `logs/` and `previous-run/` (errors with the lines round them, the start and end of the BepInEx, game and LunarLink logs, any freeze), `crashes/` (Unity's crash reports) and `config/`.
- LunarLink keeps a copy of the BepInEx log as the game runs (`plugins/LunarLink/support/`), so a crashed run's log is still in the file after a restart. The last five support files are kept.
- F9's **Support file** button does the same.

### `GET /hot/list`

Every DLL in `BepInEx/hot/`: its state, the loaded build's time, whether a newer build is on disk, its error, leftovers and the old copies still in memory.

**What it's for:** See whether your plugins are running, which failed and why, and whether a newer build is waiting on disk. With `?gc=1`, check that reloads don't pile up old copies in memory (`oldCopiesAlive` should stay 0 or 1).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `gc` | 1 | - | Collect garbage first (three passes), so `oldCopiesAlive` is exact. A short hitch |

**Example**

```http
GET /hot/list?gc=1
```

**Answer**

```json
{
 "dir": "C:\\Games\\Moon Sweepers\\BepInEx\\hot",
 "bridges": {
  "kept": 114,
  "freed": 0,
  "typesFreed": 0,
  "waiting": 0,
  "problem": null
 },
 "plugins": [
  {
   "name": "LunarLink.Api",
   "state": "running",
   "built": "2026-11-13 15:34:04",
   "error": null,
   "loads": 1,
   "boot": false,
   "newerOnDisk": false,
   "leftovers": [],
   "oldCopiesAlive": 0,
   "oldCopies": 0
  },
  {
   "name": "LunarLink.Perf",
   "state": "running",
   "built": "2026-11-13 15:34:04",
   "error": null,
   "loads": 1,
   "boot": false,
   "newerOnDisk": false,
   "leftovers": [],
   "oldCopiesAlive": 0,
   "oldCopies": 0
  }
 ]
}
```

**Notes**

- `state`: `running`, `loaded` (waiting for a moon), `disabled` or `failed` (with `error`).
- `boot`: `false` (no `Boot()`), `"done"`, or `"restart to boot"` when it was turned on after game start.
- `leftovers`: Harmony patches still in after its last `Stop()`, which LunarLink took out.
- `bridges`: the clean-up of Il2CppInterop and Harmony caches that frees old copies.

### `POST /hot/reload`

Reload a hot plugin from the build on disk now: the old copy's `Stop()`, then the new copy's `Start(state)` with what it handed over. Turns the plugin on if it was off.

**What it's for:** The heart of the edit-build-reload loop: after building a plugin into `BepInEx/hot/`, call this and the game runs the new code within a frame. `./build.sh --hot` calls it for you; `?all=1` picks up everything you rebuilt.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | - | The plugin's name: its DLL's name without `.dll`, as `/hot/list` shows it |
| `all` | 1 | - | Instead of `name`: reload every enabled plugin with a newer build on disk |

**Example**

```http
POST /hot/reload?name=HelloHot
```

**Answer**

```json
{
 "ok": true,
 "ms": 12,
 "plugin": {
  "name": "HelloHot",
  "state": "running",
  "built": "2026-11-13 16:02:11",
  "error": null,
  "loads": 4,
  "boot": false,
  "newerOnDisk": false,
  "leftovers": []
 }
}
```

**Errors**

- `{"error":"name= is required"}`
- `{"error":"no HelloHot.dll"}`: no such DLL in `BepInEx/hot/`
- `"ok": false` with the reason in `plugin.error`: it didn't load, or its `Start` threw; it's unloaded again

**Notes**

- With `all=1` the answer is `{"ok":true,"ms":40,"reloaded":[ ...one entry per plugin... ]}`.
- `./build.sh --hot <Name>` builds, copies and calls this for you.

### `POST /hot/enable`

Load and start a hot plugin, and remember in `hot.json` that it's on.

**What it's for:** Turn on a plugin you dropped into `BepInEx/hot/` (new DLLs start off), or one you turned off. It's remembered across restarts.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | - | The plugin's name, as `/hot/list` shows it |

**Example**

```http
POST /hot/enable?name=HelloHot
```

**Answer**

```json
{
 "ok": true,
 "ms": 9,
 "plugin": {
  "name": "HelloHot",
  "state": "running",
  "built": "2026-11-13 16:02:11",
  "error": null,
  "loads": 4,
  "boot": false,
  "newerOnDisk": false,
  "leftovers": []
 }
}
```

**Errors**

- `{"error":"name= is required"}`
- `{"error":"no HelloHot.dll"}`

**Notes**

- Before a moon is loaded the plugin is `loaded` and starts once one is.

### `POST /hot/disable`

Stop a hot plugin and unload it from memory, and remember in `hot.json` that it's off. Its code, patches and endpoints leave the game; no restart.

**What it's for:** Take a plugin out of the game completely while it runs: its code, patches and endpoints leave memory. Handy to rule a plugin out when hunting a problem, without restarting.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | - | The plugin's name, as `/hot/list` shows it |

**Example**

```http
POST /hot/disable?name=HelloHot
```

**Answer**

```json
{
 "ok": true,
 "ms": 3,
 "plugin": {
  "name": "HelloHot",
  "state": "disabled",
  "built": "2026-11-13 16:02:11",
  "error": null,
  "loads": 4,
  "boot": false,
  "newerOnDisk": false,
  "leftovers": []
 }
}
```

**Errors**

- `{"error":"name= is required"}`
- `{"error":"no HelloHot.dll"}`

**Notes**

- Disabling `LunarLink.Api` takes every game endpoint with it; `/status` and `/hot/*` stay, so you can turn it back on.

### `POST /hot/rescan`

Look at `BepInEx/hot/` again: DLLs added since are listed (and stay off until enabled), DLLs removed are stopped and unloaded.

**What it's for:** After copying DLLs into or out of `BepInEx/hot/` by hand, make LunarLink notice them without restarting.

Changes the game: needs `allow-writes`.

**Example**

```http
POST /hot/rescan
```

**Answer**

```json
{
 "ok": true,
 "added": [
  "HelloHot"
 ],
 "removed": []
}
```

## World (LunarLink.Api)

What's in the world, read only: structures, belts, stations, terrain, capsules, kinds, the conveyor kit, recipes, the sun, the moon's cleaned share and where dust is left.

### `GET /structures`

Every structure in the world: id, kind, position, rotation, what it stands on and what it stores. Filter it: on a big base the full list is thousands of entries.

**What it's for:** Find what's built where: everything near a point (`x,y,z,r`), only one kind (`kind=99`: the robots), or only what a script just built (`since=`). Almost every build or clean-up script starts here.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `x, y, z` | number | 0 | A world point (the moon's centre is 0,0,0; its surface is about 2000 m out) |
| `r` | number | every structure | Only within this many metres of the point |
| `kind` | ids | every kind | Only these kinds, comma-separated |
| `since` | int | - | Only ids above this one: what was just built |

**Example**

```http
GET /structures?x=0&y=1992&z=-11&r=20
```

**Answer**

```json
[
 {
  "id": 44462,
  "kind": 746,
  "pos": [
   19.059,
   1992.1,
   -15.637
  ],
  "yaw": 0,
  "placedPose": true,
  "q": [
   -0.006,
   -0.707,
   -0.0,
   0.707
  ],
  "support": 0,
  "stored": 0
 },
 {
  "id": 44463,
  "kind": 746,
  "pos": [
   14.639,
   1992.1,
   -7.846
  ],
  "yaw": 0,
  "placedPose": true,
  "q": [
   0.004,
   0.973,
   -0.002,
   -0.229
  ],
  "support": 0,
  "stored": 0
 }
]
```

**Notes**

- `yaw` and `q`: rotation as an angle and as a quaternion. `support`: the id it stands on (0 for the ground).
- `/kinds` names the kinds.

### `GET /belts/marks`

The belt Marks (Moon Sweepers 1.1: eight speeds): name, label, speed in m/s, capsules a minute, price factor and price per metre at your difficulty, and whether yours is unlocked (and why not).

**What it's for:** Pick the Mark a line needs: a line that carries 70 capsules a minute needs Mk 3.

**Example**

```http
GET /belts/marks
```

**Answer**

```json
[
 {
  "mark": 0,
  "name": "Mk 1",
  "label": "Mk 1  \u00b7  30 a minute",
  "speed": 0.375,
  "rate": "30 a minute",
  "priceFactor": 1,
  "perMinute": 30,
  "pricePerMetre": 1,
  "open": true
 },
 {
  "mark": 1,
  "name": "Mk 2",
  "label": "Mk 2  \u00b7  60 a minute",
  "speed": 0.75,
  "rate": "60 a minute",
  "priceFactor": 2,
  "perMinute": 60,
  "pricePerMetre": 2,
  "open": true
 }
]
```

**Notes**

- Cut to the first two Marks.

### `GET /belts`

Every belt piece: id, start and end points with their directions, length, speed (m/s), Mark (0-7: Mk 1 to Mk 8, Moon Sweepers 1.1) and whether it's a rail.

**What it's for:** Every belt with its ends and directions: for mapping a base's lines, finding a belt to extend or remove, or checking a script's belts.

**Example**

```http
GET /belts
```

**Answer**

```json
[
 {
  "id": 25067,
  "start": [
   19.067,
   1992.95,
   -19.545
  ],
  "startDir": [
   -0.989,
   0.148,
   0.0
  ],
  "end": [
   16.059,
   1993.4,
   -19.544
  ],
  "endDir": [
   -1,
   0,
   0
  ],
  "length": 3.046,
  "speed": 0.375
 },
 {
  "id": 25068,
  "start": [
   19.067,
   1992.95,
   -15.644
  ],
  "startDir": [
   -0.989,
   0.148,
   -0.0
  ],
  "end": [
   16.059,
   1993.4,
   -15.644
  ],
  "endDir": [
   -1,
   0,
   0
  ],
  "length": 3.046
 }
]
```

### `GET /stations`

The stations (the big depots): index, name, position and their conveyor intake sockets.

**What it's for:** Where the stations are and their conveyor intake sockets: the points to run belts into.

**Example**

```http
GET /stations
```

**Answer**

```json
[
 {
  "index": 0,
  "name": "TheCollector",
  "pos": [
   0,
   1992.1,
   -10.982
  ],
  "sockets": [
   {
    "name": "Conveyor intake 01",
    "pos": [
     -9.811,
     1993.4,
     -8.798
    ],
    "fwd": [
     -0.446,
     0,
     0.895
    ]
   },
   {
    "name": "Conveyor intake 02",
    "pos": [
     -13.301,
     1993.4,
     -10.538
    ],
    "fwd": [
     -0.446,
     0,
     0.895
    ]
   }
  ]
 },
 {
  "index": 1,
  "name": "The Collector (South station)",
  "pos": [
   0,
   -2000.803,
   -11.03
  ],
  "sockets": [
   {
    "name": "Conveyor intake 01",
    "pos": [
     9.854,
     -2002.109,
     -8.836
    ],
    "fwd": [
     0.446,
     0,
     0.895
    ]
   },
   {
    "name": "Conveyor intake 02",
    "pos": [
     13.359,
     -2002.109,
     -10.584
    ],
    "fwd": [
     0.446,
     0,
     0.895
    ]
   }
  ]
 }
]
```

### `GET /stations/shape`

Every collider of a station as the 8 corners of its box: what's solid there.

**What it's for:** The solid parts of a station as boxes: what a building or belt next to it must not overlap.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `index` | int | every station | The station's index (`/stations`) |

**Example**

```http
GET /stations/shape?index=0
```

**Answer**

```json
[
 {
  "station": 0,
  "name": "TheCollector",
  "trigger": false,
  "enabled": true,
  "corners": [
   [
    17.559,
    1991.98,
    10.982
   ]
  ]
 }
]
```

### `GET /stations/footprint`

Where a station's building really is: rays straight down onto its colliders on a grid, as world points.

**What it's for:** Where a station's building really stands on the ground, as points, so a script can plan floors and belts right up to it without guessing from its centre.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `index` | int | every station | The station's index |
| `step` | number | 1 | Grid step in metres (0.5 to 4) |

**Example**

```http
GET /stations/footprint?index=0&step=4
```

**Answer**

```json
[
 [
  16.031,
  2006.537,
  -13.56
 ],
 [
  16.031,
  2006.538,
  -17.56
 ],
 [
  16.031,
  2006.538,
  -21.56
 ]
]
```

### `GET /terrain`

Ground heights on a square grid round a point, in the point's own frame: east, north and up from the moon's centre.

**What it's for:** The ground's height on a grid round a point, before building: to find flat spots, plan posts and raised floors over slopes, or check a belt's slope.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `x, y, z` | number | 0, 2000, 0 | The centre point |
| `half` | number | 100 | Half the square's side in metres (5 to 400) |
| `step` | number | 2 | Grid step in metres (0.5 to 20) |

**Example**

```http
GET /terrain?x=-19&y=1993&z=-26&half=5&step=2
```

**Answer**

```json
{
 "centre": [
  -19.1,
  1993,
  -26.3
 ],
 "half": 5,
 "step": 2,
 "n": 6,
 "h": [
  -1.082,
  -1.082,
  -1.082,
  -1.082,
  -0.982,
  -0.982
 ]
}
```

**Notes**

- `h`: `n` x `n` heights in metres relative to the centre, row by row from north to south, each row west to east.

### `GET /canisters`

Capsules near a point (dust, sand, stone): cargo, kilograms, whether each is riding a belt or carried; and totals for the whole moon.

**What it's for:** See capsules near a point (cargo, weight, riding a belt or lying loose) and the moon's totals: whether a line is moving, or where capsules pile up.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `x, y, z` | number | 0 | A world point (the moon's centre is 0,0,0; its surface is about 2000 m out) |
| `radius` | number | 200 | Metres round the point |

**Example**

```http
GET /canisters?x=0&y=1992&z=-11&radius=30
```

**Answer**

```json
{
 "total": 1302,
 "riding": 1302,
 "near": [
  {
   "id": 32542640,
   "kg": 2,
   "cargo": "Stone",
   "pos": [
    10.271,
    1993.344,
    -7.876
   ],
   "riding": true,
   "carried": false
  },
  {
   "id": 32542552,
   "kg": 2,
   "cargo": "Stone",
   "pos": [
    -13.352,
    1993.429,
    -10.436
   ],
   "riding": true,
   "carried": false
  }
 ]
}
```

**Notes**

- `total`: dropped capsules on the moon. `riding`: capsules on belts.

### `GET /kinds`

Structure kinds: the ones standing in the world, or with `all=1` every kind the game defines. Name, prefab, price, footprint, height, reach and ports.

**What it's for:** The names, prices, footprints, heights and ports of every structure kind: what a build script needs to choose and place pieces. `all=1` includes kinds not yet built.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `all` | 1 | - | Every kind the game defines, not only those standing |

**Example**

```http
GET /kinds?all=1
```

**Answer**

```json
[
 {
  "kind": 126,
  "name": "Stilt platform - 4 m",
  "prefab": "square_stilts_4m",
  "price": 10,
  "scale": 1,
  "halfFootprint": [
   4,
   4
  ],
  "height": 4,
  "floorOffset": 0,
  "reach": 30,
  "groundTolerance": 0.12,
  "ports": []
 },
 {
  "kind": 101,
  "name": "Foundation - 1 m",
  "prefab": "square_foundation_1m",
  "price": 2,
  "scale": 1,
  "halfFootprint": [
   4,
   4
  ],
  "height": 1,
  "floorOffset": 0,
  "reach": 30,
  "groundTolerance": 0.12,
  "ports": []
 }
]
```

### `GET /kit`

The conveyor kit's limits: shortest and longest belt, tightest radius, steepest slope, lowest and highest point, and the price per metre.

**What it's for:** The belt rules: shortest and longest belt, tightest turn, steepest slope, height limits, price per metre. Check them before planning a route.

**Example**

```http
GET /kit
```

**Answer**

```json
{
 "minLength": 0.75,
 "maxLength": 30,
 "minRadius": 0.49,
 "maxSlope": 45,
 "minHeight": 0.35,
 "maxHeight": 6,
 "deckHeight": 0.85,
 "pricePerMetre": 0.5,
 "builder": true
}
```

**Errors**

- `{"error":"no conveyor kit"}`

### `GET /specs`

Every machine kind the game defines: name, product, power, cycle seconds and slots; the batch sizes; the standard belt speed and spacing (each belt's own speed is in /belts, the Marks in /belts/marks).

**What it's for:** Machine recipes and belt numbers (batch sizes, cycle times, power, belt speed): for working out how many machines a line needs.

**Example**

```http
GET /specs
```

**Answer**

```json
{
 "chamberBatchKg": 5,
 "pressDustPerBlockKg": 1,
 "pressSandPerBlockKg": 1,
 "stoneBlockKg": 2,
 "chamberPartBatchSeconds": 3,
 "beltSpeed": 1.1,
 "beltSpacing": 0.75,
 "machines": [
  {
   "kind": 96,
   "name": "Pressure chamber",
   "product": "sand",
   "runningKw": 10,
   "cycleSeconds": 12,
   "output": 2,
   "slots": [
    {
     "name": "Dust",
     "cargo": "Dust",
     "capacity": 20
    }
   ]
  }
 ]
}
```

### `GET /sun`

The sun: its direction, its height in degrees, the lunar day's length and the clock.

**What it's for:** Where the sun is and the time of the lunar day: plan solar panels, or time something for daylight.

**Example**

```http
GET /sun
```

**Answer**

```json
{
 "time": 1220.35,
 "lunarDaySeconds": 3600,
 "clockSpeed": 1,
 "clockOffset": 0,
 "spinAxis": [
  -0.622,
  0.736,
  0.268
 ],
 "skySun": [
  0.045,
  0.375,
  -0.926
 ],
 "sunlightDir": [
  0.045,
  0.375,
  -0.926
 ],
 "sunHeight": 22.742
}
```

**Errors**

- `{"error":"no solar system"}`

### `GET /moon`

The cleaned share of the moon, as the map screen shows it.

**What it's for:** How much of the moon is clean, as the map screen shows it: a progress number for scripts or overlays.

**Example**

```http
GET /moon
```

**Answer**

```json
{
 "labels": [
  "43.7%"
 ]
}
```

**Notes**

- `labels` is empty until the map screen has been opened once.

### `GET /dust/regions`

Every dust region not yet complete: its index, centre direction, dust left and dust it started with.

**What it's for:** Which regions of the moon still have dust, and how much: send robots or a cleaning run where it's needed. Large: filter it in your script.

**Example**

```http
GET /dust/regions
```

**Answer**

```json
{
 "ok": true,
 "count": 163842,
 "radius": 1992.13,
 "dusty": [
  [
   2,
   -0.526,
   -0.851,
   0.0,
   12.5,
   40.0
  ]
 ],
 "left": 154083
}
```

**Notes**

- **Large:** each entry is `[index, x, y, z, left, started]`, and a fresh moon has over 150,000 (about 6 MB).
- `count`: regions on the moon; `left`: regions not complete.

### `GET /dust/geometry`

Writes every region centre, and the centre of each chunk file named in `chunk_names.txt`, to `dust_geometry.json` in `BepInEx/plugins/LunarLink/`, for editing the save's dust offline.

**What it's for:** For save editing: writes the region and chunk-file centres to a file, to edit the save's dust offline.

**Example**

```http
GET /dust/geometry
```

**Answer**

```json
{
 "ok": true,
 "regions": 163842,
 "chunks": 12,
 "chunkMisses": 0,
 "chunkCount": 642
}
```

**Notes**

- A GET that writes a file (it changes nothing in the game).

## Base (LunarLink.Api)

Is a base working: production machines, capsule catchers, the solar grids and the robots.

### `GET /production`

Every production machine (pressure chambers and stone presses): cycles done, progress, power, the game's status text and what each input and output slot holds.

**What it's for:** A full report of every press and chamber: what's running, what's starved of dust or sand, what's waiting on power. Use `/base/health` first to find a problem; then this to look at the machines involved.

**Example**

```http
GET /production
```

**Answer**

```json
{
 "clock": 0.2,
 "machines": [
  {
   "id": 44430,
   "kind": 97,
   "cycles": 201,
   "progress": 0.98,
   "running": true,
   "power": 1,
   "demandKw": 18,
   "usedKw": 18,
   "lastCycle": 1207.264,
   "lastInput": 1207.365,
   "status": "",
   "flow": "",
   "powerStatus": "",
   "slots": [
    {
     "name": "Dust",
     "stored": 12,
     "capacity": 12
    }
   ]
  }
 ]
}
```

**Notes**

- `kind`: 96 pressure chamber, 97 stone press (see `/specs`).
- `status`, `flow`, `powerStatus`: the game's own text when it's waiting or stuck; empty when it's fine.
- `lastCycle`, `lastInput`: game time of the last finished cycle and the last capsule in.
- On a big base this is long (hundreds of machines): use `/base/health` to find problems.

### `GET /catchers`

Every capsule catcher: kilograms stored, whether it's full and whether its outlet works.

**What it's for:** See which capsule catchers are full and whether their outlets move capsules on: a full catcher with a dead outlet is a base that has stopped.

**Example**

```http
GET /catchers
```

**Answer**

```json
{
 "storeKg": 100,
 "catchers": [
  {
   "id": 44606,
   "kg": 215.26,
   "full": true,
   "outfeed": true
  },
  {
   "id": 44607,
   "kg": 134.568,
   "full": true,
   "outfeed": true
  }
 ]
}
```

**Notes**

- `storeKg`: what a catcher holds before it counts as full.
- `outfeed`: its outlet is connected and moving capsules on.

### `GET /power`

Power as Moon Sweepers 1.1 runs it: every solar panel kind (catalogue: peak kW; since 1.1 panels have no battery or range of their own), the battery station (its kind and kWh) and the power pole (its kind and how far it connects), and every power grid: panels, machines, poles, stations, whether it has a source, supply, demand, use, satisfaction and battery charge (since 1.1.2 a grid's batteries share one balance). `panels` keeps the three original panel types as they were before 1.1.

**What it's for:** Plan a base's power before building it (each panel's output, a battery's kWh, a pole's reach), then check each grid has enough supply for its machines and battery for the night.

**Example**

```http
GET /power
```

**Answer**

```json
{
 "panels": {
  "post": {
   "name": "Solar post",
   "peakKw": 3,
   "batteryKwh": 0,
   "range": 16
  },
  "twin": {
   "name": "Solar twin",
   "peakKw": 7.5,
   "batteryKwh": 4,
   "range": 24
  },
  "tracker": {
   "name": "Solar tracker",
   "peakKw": 16,
   "batteryKwh": 10,
   "range": 34
  }
 },
 "catalogue": [
  {
   "kind": 93,
   "name": "Solar post",
   "type": "panel",
   "peakKw": 3,
   "batteryKwh": 0,
   "range": 0,
   "tracker": true
  },
  {
   "kind": 94,
   "name": "Solar twin",
   "type": "panel",
   "peakKw": 7.5,
   "batteryKwh": 0,
   "range": 0,
   "tracker": true
  },
  {
   "kind": 95,
   "name": "Solar tracker",
   "type": "panel",
   "peakKw": 16,
   "batteryKwh": 0,
   "range": 0,
   "tracker": true
  }
 ],
 "battery": {
  "kind": 215,
  "name": "Battery station",
  "kwh": 20
 },
 "pole": {
  "kind": 214,
  "name": "Power pole",
  "range": 34
 },
 "grids": []
}
```

**Notes**

- `satisfaction`: the share of demand met (1 = all).
- `storedKwh` / `capacityKwh`: the grid's batteries.

### `GET /power/nodes`

The power network as the game builds it since Moon Sweepers 1.1: each grid (its index and anchor), its meter now and in total (generation, consumption, demand, deficit, battery), and every node in it (pole, panel, battery, station or powered machine) with a panel's spec, its cable socket and the nodes it's cabled to.

**What it's for:** Map a base's power: which poles connect what, and which grid is short. ?grid= narrows it to one grid.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `grid` | int | every grid | Only this grid's index |

**Example**

```http
GET /power/nodes
```

**Answer**

```json
[
 {
  "grid": 1,
  "anchor": 1878,
  "nodes": 159,
  "now": {
   "seconds": 0.2664,
   "generationKw": 0,
   "consumptionKw": 0,
   "demandKw": 736,
   "deficitKw": 736,
   "peakKw": 1728,
   "chargingKw": 0,
   "dischargingKw": 0,
   "storedKwh": 0,
   "capacityKwh": 0,
   "outageSeconds": 0.2664
  },
  "total": {
   "seconds": 0.4068,
   "generationKw": 0,
   "consumptionKw": 0,
   "demandKw": 299.368,
   "deficitKw": 299.368,
   "peakKw": 702.8641,
   "chargingKw": 0,
   "dischargingKw": 0,
   "storedKwh": 0,
   "capacityKwh": 0,
   "outageSeconds": 0.4068
  },
  "members": [
   {
    "id": 258,
    "kind": 97,
    "pos": [
     60.7854,
     1998.1072,
     -13.8082
    ],
    "role": "machine",
    "radius": 5.64,
    "links": [
     1880
    ]
   },
   {
    "id": 259,
    "kind": 97,
    "pos": [
     60.7859,
     1998.0499,
     -20.6125
    ],
    "role": "machine",
    "radius": 5.64,
    "links": [
     1880
    ]
   }
  ]
 }
]
```

**Notes**

- Cut to one grid and two of its nodes.

### `GET /power/history`

A grid's recent power readings, `stepSeconds` each, oldest first: generation, consumption, demand, deficit, peak, battery charging and discharging, stored and capacity, outage seconds.

**What it's for:** See a grid through the day and night: when it runs short, and how its batteries hold up.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `grid` | int | - | The grid's index (GET /power/nodes) |
| `points` | int | 60 | How many readings, newest last |

**Example**

```http
GET /power/history?grid=0&points=1
```

**Answer**

```json
{
 "grid": 0,
 "stepSeconds": 60,
 "count": 15,
 "now": {
  "seconds": 0.2665,
  "generationKw": 0,
  "consumptionKw": 0,
  "demandKw": 736,
  "deficitKw": 736,
  "peakKw": 1712,
  "chargingKw": 0,
  "dischargingKw": 0,
  "storedKwh": 0,
  "capacityKwh": 0,
  "outageSeconds": 0.2665
 },
 "points": [
  {
   "seconds": 60,
   "generationKw": 1539.2659,
   "consumptionKw": 706.4516,
   "demandKw": 706.4516,
   "deficitKw": 0,
   "peakKw": 1539.2691,
   "chargingKw": 0,
   "dischargingKw": 0,
   "storedKwh": 0,
   "capacityKwh": 0,
   "outageSeconds": 0
  }
 ]
}
```

### `GET /base/health`

Is the base round a point working? Lists only real problems: machines the game says are stuck (with its reason), catchers with a dead outlet, robots docked there that aren't cleaning, and power grids short anywhere. Idle machines are only counted.

**What it's for:** One call answers "is this base working?": it lists only real problems (stuck machines with the game's reason, catchers with a dead outlet, idle robots docked there, short power grids). Run it round a base after building or changing it, or from a script on a timer.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `x, y, z` | number | 0 | A world point (the moon's centre is 0,0,0; its surface is about 2000 m out) |
| `r` | number | 100 | Radius in metres round the point |

**Example**

```http
GET /base/health?x=0&y=1992&z=-11&r=150
```

**Answer**

```json
{
 "machines": [],
 "catchers": [],
 "robots": [],
 "shortGrids": [],
 "here": {
  "machines": 468,
  "idleMachines": 324,
  "catchers": 48,
  "robots": 0
 },
 "problems": 0,
 "ok": true
}
```

**Notes**

- Problem shapes: `machines` `{id, kind, status, flow, power}`; `catchers` `{id, kg, full, outlet}`; `robots` `{dock, number, status, kg}`; `shortGrids` `{id, machines, satisfaction, supplyKw, demandKw, storedKwh}`.
- `here`: what's within the radius. `ok` is true when `problems` is 0.

### `GET /robots`

Every J.O.O.N.A.S. robot from the game's robot map: its dock, number, owner, status text, position, kilograms carried, bin size and the dust region under it.

**What it's for:** Find where every J.O.O.N.A.S. is, what it's doing ("Cleaning Sector 14933", "No dusty sector found nearby"), and how full its bin is: robots that ran out of nearby dust need moving.

**Example**

```http
GET /robots
```

**Answer**

```json
{
 "ok": true,
 "type": "MoonCleaners.MoonWorld+MapRobot",
 "count": 120,
 "robots": [
  {
   "dock": 45964,
   "number": 1,
   "kind": "Joonas",
   "owner": "local",
   "status": "No dusty sector found nearby",
   "position": [
    -80.468,
    1993.248,
    18.3
   ],
   "near": true,
   "on": true,
   "kilograms": 16.8,
   "bin": 60,
   "region": 48003,
   "regionComplete": false
  },
  {
   "dock": 45965,
   "number": 2,
   "kind": "Joonas",
   "owner": "local",
   "status": "Cleaning Sector 14933",
   "position": [
    -1052.351,
    1694.588,
    -77.264
   ],
   "near": true,
   "on": true,
   "kilograms": 14.675,
   "bin": 60,
   "region": 14933,
   "regionComplete": false
  }
 ]
}
```

**Notes**

- `dock` is the robot's structure id. Starter robots have ids over a billion.
- `near`: close enough to the player for the game to simulate it fully.

## Build (LunarLink.Api)

Changing the world: structures and belts (check, create, remove), loose capsules, and the player's own build tool.

### `POST /structures/check`

Ask the game whether a structure could be placed: its own placement check, the one the build tool's blue preview waits for. Builds nothing.

**What it's for:** Before building anything from a script, ask the game whether it fits: the same check as the build tool's blue preview. Nothing is spent and nothing changes, so a script can try positions until one fits.

**Body (JSON)**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `kind` | int | - | The structure kind (`/kinds?all=1` lists them) |
| `pos` | [x,y,z] | - | Where it goes, in world coordinates |
| `q` | [x,y,z,w] | no rotation | Its rotation as a quaternion |
| `support` | int | -1 | The id of the structure it stands on (a floor or post); -1 for the ground |
| `raised, free, snapped` | true/false | false | The build tool's own flags: on a raised floor, free placement, snapped to a grid |
| `hint` | text | - | The build tool's placement hint, if any |

**Example**

```http
POST /structures/check
{"kind":101,"pos":[12.5,1992.1,-4],"q":[0,0,0,1],"support":-1}
```

**Answer**

```json
{
 "ok": true,
 "reason": null,
 "check": {
  "done": true,
  "valid": true,
  "reason": null
 },
 "multiLevel": true,
 "multiLevelReason": null
}
```

**Errors**

- `{"error":"no local player"}`
- `"ok": false` with the game's `reason` (for example something in the way, or too steep)

**Notes**

- A POST because it carries a body, but it changes nothing: it works without `allow-writes`.
- `multiLevel`: whether the game's stacking check accepts it (floors on posts, and so on).

### `POST /structures/create`

Build a structure with the game's own `TryBuildStructure`: the same check, then built and paid for like the build tool would.

**What it's for:** Build a structure from a script: floors, posts, machines, catchers, robots. The game checks and charges it exactly as if you'd placed it by hand. Move the player within 22 m first (`/player/modify`), then confirm with `/structures?since=`.

Changes the game: needs `allow-writes`.

**Body (JSON)**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `kind` | int | - | The structure kind (`/kinds?all=1` lists them) |
| `pos` | [x,y,z] | - | Where it goes, in world coordinates |
| `q` | [x,y,z,w] | no rotation | Its rotation as a quaternion |
| `support` | int | -1 | The id of the structure it stands on (a floor or post); -1 for the ground |
| `raised, free, snapped` | true/false | false | The build tool's own flags: on a raised floor, free placement, snapped to a grid |
| `hint` | text | - | The build tool's placement hint, if any |

**Example**

```http
POST /structures/create
{"kind":101,"pos":[12.5,1992.1,-4],"q":[0,0,0,1],"support":-1}
```

**Answer**

```json
{
 "ok": true,
 "reason": null,
 "id": 45012,
 "check": {
  "done": true,
  "valid": true,
  "reason": null
 }
}
```

**Errors**

- `{"error":"no local player"}`
- `"ok": false` with the game's `reason`; `id` is -1

**Notes**

- The player must be within about 22 m: move them first with `POST /player/modify`.
- Check with `/structures/check` first; `GET /structures?since=<id>` shows what was just built.

### `POST /structures/remove`

Take structures out of the world from anywhere, without moving the player. The game's normal refund is paid into the team's money unless `refund=0`.

**What it's for:** Take down structures from anywhere on the moon with the normal refund: clearing an old base, undoing a script's mistake. Remove one at a time, about a quarter of a second apart, or the game freezes.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `ids` | ids | - | Comma-separated structure ids |
| `refund` | 0 | pays | `0`: don't pay the refund |
| `robot` | 1 | skips robots | `1`: J.O.O.N.A.S. robots (kind 99) may be removed too |

**Example**

```http
POST /structures/remove?ids=41001
```

**Answer**

```json
{
 "ok": true,
 "removed": 1,
 "skipped": 0,
 "missing": 0,
 "left": 0,
 "refund": 12.5
}
```

**Notes**

- **Remove one at a time with about 0.25 s between.** The game's removal costs about 15 ms after a pause but 100-130 ms straight after another; a batch freezes the game.
- `skipped`: robots left because `robot=1` wasn't given. `missing`: ids that weren't there. `ok` is false when anything asked for is still standing.

### `POST /belts/check`

Ask the game whether a belt can be built between two points: whether it's routable, its length and its price. Builds nothing.

**What it's for:** Before laying a belt from a script, ask whether the game will accept that route, how long it is and what it costs. Use `/kit` for the limits (longest belt, tightest turn, steepest slope).

**Body (JSON)**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `start, end` | [x,y,z] | - | Where the belt starts and ends |
| `startDir, endDir` | [x,y,z] | forward | Its direction at each end |
| `startStructure, endStructure` | int | -1 | The machine or catcher port it connects to at each end, by structure id |
| `startBelt, endBelt` | int | -1 | The belt it continues from or into, by belt id |
| `replaces` | int | -1 | A belt this one replaces |
| `startUp, endUp` | [x,y,z] | away from the moon's centre | The up direction at each end |

**Example**

```http
POST /belts/check
{"start":[10,2000,-4],"startDir":[1,0,0],"end":[20,2000,-4],"endDir":[1,0,0]}
```

**Answer**

```json
{
 "ok": true,
 "reason": null,
 "routable": true,
 "length": 10.02,
 "price": "5.01"
}
```

**Errors**

- `{"error":"no local player"}`
- `"ok": false` with the game's `reason`

**Notes**

- Works without `allow-writes`: it changes nothing.
- `price` is a string (the game's decimal). `/kit` has the limits: length, radius, slope, height.

### `POST /belts/create`

Build a belt with the game's own `TryBuildConveyor`, paid for like the build tool would.

**What it's for:** Lay a belt between two points or two machines' ports from a script, paid for as by hand. Connect it to machines with `startStructure` / `endStructure`.

Changes the game: needs `allow-writes`.

**Body (JSON)**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `start, end` | [x,y,z] | - | Where the belt starts and ends |
| `startDir, endDir` | [x,y,z] | forward | Its direction at each end |
| `startStructure, endStructure` | int | -1 | The machine or catcher port it connects to at each end, by structure id |
| `startBelt, endBelt` | int | -1 | The belt it continues from or into, by belt id |
| `replaces` | int | -1 | A belt this one replaces |
| `startUp, endUp` | [x,y,z] | away from the moon's centre | The up direction at each end |

**Example**

```http
POST /belts/create
{"start":[10,2000,-4],"startDir":[1,0,0],"end":[20,2000,-4],"endDir":[1,0,0]}
```

**Answer**

```json
{
 "ok": true,
 "reason": null,
 "id": 25512
}
```

**Errors**

- `{"error":"no local player"}`
- `"ok": false` with the game's `reason`

**Notes**

- The player must be within about 22 m: move them first with `POST /player/modify`.

### `POST /belts/remove`

Take belts out with the game's own undo, from anywhere; the game refunds them itself.

**What it's for:** Remove belts from anywhere, refunded: rerouting a line, or clearing up after a test.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `ids` | ids | - | Comma-separated belt ids (`/belts` lists them) |

**Example**

```http
POST /belts/remove?ids=25067
```

**Answer**

```json
{
 "ok": true,
 "asked": 1,
 "missing": 0,
 "left": 0,
 "refund": 1.52
}
```

**Errors**

- `{"error":"no local player"}`

**Notes**

- `refund`: how much the team's money went up.

### `POST /canisters/remove`

Delete one loose capsule lying on the ground.

**What it's for:** Delete a stray capsule lying on the ground, for example one that fell off a belt and blocks a path.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | int | - | The capsule's id (`/canisters` lists them) |

**Example**

```http
POST /canisters/remove?id=32542640
```

**Answer**

```json
{
 "ok": true,
 "kg": 2
}
```

**Errors**

- `{"ok":false,"reason":"no such canister"}`
- `{"ok":false,"reason":"canister is riding, carried or flying"}`: only loose ones can go

### `GET /builder`

The player's own build tool: whether it's placing, the kind on it, whether the preview is valid and why not, its placement plan, and what overlaps the preview.

**What it's for:** See what the player's own build tool is showing: the piece it's placing, whether the preview is valid, and if not, the game's reason and what it overlaps. The way to understand why a placement is refused.

**Example**

```http
GET /builder
```

**Answer**

```json
{
 "placing": false,
 "ghostKind": 0,
 "valid": false,
 "reason": "",
 "plan": {},
 "overlaps": null
}
```

**Errors**

- `{"error":"no build tool"}`

**Notes**

- `overlaps`: every collider in a foundation-sized box at the preview, which is what "overlaps another tile" means.

### `POST /builder/aim`

Pick a structure kind on the real build tool and aim it along a ray, as the camera would; the game then makes its own placement preview (stacking included).

**What it's for:** Drive the real build tool from a script: choose a piece and point it, and the game makes its own preview, stacking on floors and posts included. Useful when you want exactly what a player would get, rather than `/structures/create`'s direct placement.

Changes the game: needs `allow-writes`.

**Body (JSON)**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `kind` | int | - | The structure kind to place |
| `from, to` | [x,y,z] | - | The aim ray: from a point towards another |
| `wheel` | number | 0 | The rotate wheel, as the mouse wheel turns it |
| `free` | true/false | false | Free placement |

**Example**

```http
POST /builder/aim
{"kind":101,"from":[10,2006,-4],"to":[12,1992,-4]}
```

**Answer**

```text
(the same answer as GET /builder)
```

**Errors**

- `{"error":"no build tool"}`

**Notes**

- Then `POST /builder/place` presses place; `GET /builder` shows whether the preview is valid first.

### `POST /builder/place`

Press place on the build tool, as aimed by `/builder/aim`.

**What it's for:** Press "place" on the build tool after `/builder/aim`, as a player clicking.

Changes the game: needs `allow-writes`.

**Example**

```http
POST /builder/place
```

**Answer**

```json
{
 "ok": true,
 "pressed": true
}
```

**Errors**

- `{"error":"aim first"}`

### `POST /builder/stop`

Put the build tool down and cancel any placement.

**What it's for:** Put the build tool away again after a script used it.

Changes the game: needs `allow-writes`.

**Example**

```http
POST /builder/stop
```

**Answer**

```json
{
 "ok": true
}
```

**Errors**

- `{"error":"no build tool"}`

## Player (LunarLink.Api)

The player and the screen: where the player is and moving them, the observer camera, a line of text on screen, and the game's own cleaning at a point.

### `GET /player`

The local player: position, facing, pitch, heading and where the camera looks.

**What it's for:** Where the player is and which way they look: a script's starting point for building near them, or for putting the observer camera behind them.

**Example**

```http
GET /player
```

**Answer**

```json
{
 "pos": [
  -19.063,
  1993.0,
  -26.29
 ],
 "forward": [
  0.993,
  0.008,
  -0.119
 ],
 "pitch": 20.88,
 "lookPitch": 20.88,
 "heading": [
  0.993,
  0.008,
  -0.119
 ],
 "camForward": [
  0.931,
  -0.349,
  -0.107
 ]
}
```

**Errors**

- `{"error":"no local player"}`

### `POST /player/modify`

Move the local player with the game's own teleport. They land on the surface above the point.

**What it's for:** Move the player anywhere on the moon. Scripts use it to stand within building reach (about 22 m) of where they build next; it's also a quick way to reach a far base.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `x, y, z` | number | 0 | A world point (the moon's centre is 0,0,0; its surface is about 2000 m out) |

**Example**

```http
POST /player/modify?x=10&y=2001&z=-4
```

**Answer**

```json
{
 "ok": true,
 "pos": [
  10.0,
  1992.4,
  -4.0
 ]
}
```

**Errors**

- `{"error":"no local player"}`

**Notes**

- Ignored while the player is in a vehicle.
- Building needs the player within about 22 m; removing doesn't.

### `GET /camera`

Which camera draws: the game's, or the observer camera with where it is and where it looks.

**What it's for:** Find out whether the observer camera is on and where it is.

**Example**

```http
GET /camera
```

**Answer**

```json
{
 "camera": "game"
}
```

**Notes**

- With the observer camera on: `{"camera":"observer","pos":[...],"forward":[...]}`.

### `POST /camera/modify`

Put an observer camera somewhere, looking at a point: a second camera drawn on top of the game's, which stays where it's put while the player moves (for recording). The game's look-at cards are hidden while it's on.

**What it's for:** **Film or watch from a fixed angle.** An observer camera stays where you put it while the player walks about, so a script can build a base with the player running from spot to spot and the picture stays steady: for recording a timelapse, watching a long build, or a screenshot from the sky. `hide=1` stops the game's own camera drawing underneath, which is cheaper. The game's info cards stay hidden while it's on.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `x, y, z` | number | 0 | Where the camera stands |
| `tx, ty, tz` | number | 0 | The point it looks at |
| `fov` | number | the game's | Field of view in degrees |
| `hide` | 1 | - | `1`: the game's own camera stops drawing underneath (cheaper) |

**Example**

```http
POST /camera/modify?x=40&y=2030&z=-40&tx=0&ty=1992&tz=-11&hide=1
```

**Answer**

```json
{
 "ok": true,
 "camera": "observer",
 "pos": [
  40,
  2030,
  -40
 ],
 "fov": 60
}
```

### `POST /camera/remove`

Remove the observer camera and give the view back to the game's camera.

**What it's for:** Give the view back to the game's own camera when you're done filming or watching.

Changes the game: needs `allow-writes`.

**Example**

```http
POST /camera/remove
```

**Answer**

```json
{
 "ok": true,
 "camera": "game",
 "mask": -1
}
```

### `POST /message`

Show a line of text on screen, in the game's font (for a script's status while it builds). Empty text hides it.

**What it's for:** Show a script's progress on screen in the game's own font ("Building row 3 of 12"), so you can follow a long job while playing or recording. Empty text hides it; `ttl` takes it down by itself.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `text` | text | - | The text; empty hides the message |
| `ttl` | number | 15 | Seconds it stays up; 0 until replaced |
| `y` | number | 0.5 (or the last one) | Height on screen, 0 bottom to 1 top |
| `size` | number | 20 (or the last one) | Font size |

**Example**

```http
POST /message?text=Building row 3 of 12&ttl=30
```

**Answer**

```json
{
 "ok": true,
 "copied": "Label on HUD",
 "screen": [
  2560,
  1440
 ]
}
```

**Errors**

- `{"ok":false,"reason":"no on-screen text to copy"}`

### `POST /clean`

Run the game's own `CleanAt` round a point: clears dust there, as the player's sweeping does.

**What it's for:** Clear dust round a point without walking there, exactly as the player's sweeping does: tidying a build site, or clearing a path for belts.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `x, y, z` | number | 0 | A world point (the moon's centre is 0,0,0; its surface is about 2000 m out) |
| `r` | number | 4 | Radius in metres |
| `a` | number | 1 | Amount |

**Example**

```http
POST /clean?x=12&y=1993&z=-4&r=6
```

**Answer**

```json
{
 "ok": true,
 "returned": 37
}
```

**Notes**

- `returned`: what the game's `CleanAt` returned.

## Game (LunarLink.Api)

The session itself: the team's money (read, or changed by the host), the world's play mode and difficulty (Moon Sweepers 1.1: Normal, Grind or Creative; Relaxed, Standard or Challenging prices) and the process's threads.

### `GET /game/money`

The team's money.

**What it's for:** Read the team's money from a script, for example to stop a build script before it runs out.

**Example**

```http
GET /game/money
```

**Answer**

```json
{
 "money": 1250000.5
}
```

### `GET /game/mode`

The world's play mode (Normal: everything for money; Grind: research too; Creative: free building; Legacy: a pre-1.1 world), its difficulty (Relaxed, Standard, Challenging) with the price multiplier and the material and time percentages it sets, the moon's size, whether it's the Creative workshop, and whether research is open.

**What it's for:** Know what the prices mean (Standard doubles them, Challenging quadruples them) and which kind of world a script is in.

**Example**

```http
GET /game/mode
```

**Answer**

```json
{
 "mode": "Normal",
 "difficulty": "Standard",
 "priceMultiplier": 2,
 "materialPercent": 100,
 "timePercent": 100,
 "size": "Normal",
 "creativeWorkshop": false,
 "research": true
}
```

### `POST /game/money/modify`

Change the team's money: add to it (or take from it) or set it. In a crew game only the host can. Every change is logged.

**What it's for:** Give yourself money for building on your own save, or set it back after a test.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `add` | number | - | Dollars to add; negative takes money away |
| `set` | number | - | The money to have, in dollars (give add or set, not both) |

**Example**

```http
POST /game/money/modify?add=100000
```

**Answer**

```json
{
 "ok": true,
 "before": 1250000.5,
 "after": 1350000.5,
 "change": 100000
}
```

**Errors**

- `{"ok":false,"reason":"in a crew game only the host can change the team's money"}`
- `{"ok":false,"reason":"the money would be -5 (it must stay between 0 and 1,000,000,000,000)"}`

**Notes**

- It goes through the game's own wallet, as its payments do, so the money shows at once and other mods see the change: Crew Tools logs it as the host's own (`CrewPermissions.money.log`), not as cheating.
- Each change is written to the BepInEx log and LunarLink's journal (`money changed by the API: ...`). Needs the allow-writes file.

### `GET /debug/threads`

Every thread of the game's process as the system sees it: id, state, CPU seconds used and when it started. For a game that hangs but still answers.

**What it's for:** When the game hangs but still answers, see which threads are busy and which started late: a first step in finding a freeze.

**Example**

```http
GET /debug/threads
```

**Answer**

```json
{
 "threads": [
  {
   "id": 316,
   "state": "Initialized",
   "cpu": 794.75,
   "started": "15:38:10"
  },
  {
   "id": 372,
   "state": "Initialized",
   "cpu": 0,
   "started": "15:38:10"
  }
 ],
 "count": 110
}
```

**Notes**

- Threads that started late (when quitting, say) or keep using CPU are the ones to look at.

## Host (LunarLink.Api)

Crew games: what the hosted game publishes to Steam, its name, and the players' vehicles.

### `GET /lobby`

What your hosted game publishes to Steam: whether you're in a lobby and host, the crew name, privacy, the lobby id and every lobby key.

**What it's for:** See exactly what your hosted game publishes to Steam's server list: the crew name, privacy and every lobby key.

**Example**

```http
GET /lobby
```

**Answer**

```json
{
 "inLobby": true,
 "isHost": true,
 "crewName": "Moon Crew",
 "privacy": "InviteOnly",
 "lobbyId": 109775244470000000,
 "data": {
  "game": "moonsweepers",
  "name": "Moon Crew",
  "privacy": "2",
  "state": "shift",
  "version": "1.0.5"
 }
}
```

### `POST /lobby/modify`

Set your hosted game's name in the server list (the game has no box for it), or set one lobby key directly. Host only.

**What it's for:** Give your hosted game a proper name in the server list (the game has no box to type one), or set a lobby key directly.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | - | The new crew name, 1-60 characters. Changes the game's field, every lobby key that held the old name, then refreshes the lobby |
| `key, value` | text | - | Instead of `name`: set one lobby key |

**Example**

```http
POST /lobby/modify?name=Night Shift
```

**Answer**

```json
{
 "ok": true,
 "old": "Moon Crew",
 "name": "Night Shift",
 "keysChanged": [
  "name"
 ]
}
```

**Errors**

- `{"ok":false,"reason":"host a game first"}`
- `{"ok":false,"reason":"name must be 1-60 characters"}`

### `GET /vehicles`

Every owned vehicle (storage id, owner, garage, type, whether it's out in the world, price), the garage's offers, and the team's money.

**What it's for:** See every vehicle the crew owns, who owns it, whether it's out in the world, and what each would refund.

**Example**

```http
GET /vehicles
```

**Answer**

```json
{
 "ok": true,
 "owned": [
  {
   "storage": "g2-0",
   "owner": "76561198000000000",
   "ownerName": "Crewmate",
   "garage": 2,
   "vehicle": 1,
   "inWorld": true,
   "spawned": true,
   "price": 1000
  }
 ],
 "offers": [
  {
   "vehicle": 0,
   "price": 300,
   "summary": "Walk behind it: a 1.35 m sweep and a 100 kg hopper."
  },
  {
   "vehicle": 1,
   "price": 1000,
   "summary": "Ride it, fast: a 2 m sweep and a 500 kg hopper."
  }
 ],
 "money": 1250000.5,
 "revision": 2
}
```

### `POST /vehicles/remove`

Take one owned vehicle away (out of the world if it's out); with `refund=1` its garage price is paid to the team.

**What it's for:** Take away a vehicle (a crew-mate's who left, or one stuck somewhere), optionally refunding its price to the team.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `storage` | text | - | The vehicle's storage id, as `/vehicles` lists it |
| `refund` | 1 | no refund | `1`: pay its garage price to the team |

**Example**

```http
POST /vehicles/remove?storage=g2-0&refund=1
```

**Answer**

```json
{
 "ok": true,
 "despawned": true,
 "price": 1000,
 "moneyBefore": 1250000.5,
 "moneyAfter": 1251000.5,
 "owner": "76561198000000000"
}
```

**Errors**

- `{"ok":false,"reason":"no owned vehicle with that storage id"}`

## Dev (LunarLink.Api)

Reading the game's code from inside the running game: find methods, cross-references, disassembly, fields; and calling a parameterless game method on purpose.

### `GET /dev/find`

Find game methods by name: every class in the game's code with a method of that name, whether it's static or public, its parameters and return type, and how many live objects of the class there are.

**What it's for:** For modders: find which game class has a method you've heard of, and how many live objects of it exist, before patching or calling it.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | text | - | The method's exact name |

**Example**

```http
GET /dev/find?name=StepProduction
```

**Answer**

```json
[
 {
  "type": "MoonCleaners.MoonWorld",
  "static": false,
  "public": true,
  "params": "Single",
  "returns": "Void",
  "live": 1
 }
]
```

**Notes**

- `live`: -1 for a static method or a class that isn't a Unity object.

### `GET /dev/xref`

Find game methods whose code uses a string containing some text: a cross-reference search through the game's machine code.

**What it's for:** For modders: find the code behind a message you see in the game or the log, by searching the game's code for the text ("looked clean" leads to the start-up dust check).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `find` | text | - | Text the string must contain |
| `type` | text | every class | Only this class (full name, for example `MoonCleaners.MoonWorld`) |

**Example**

```http
GET /dev/xref?find=dust&type=MoonCleaners.MoonWorld
```

**Answer**

```json
{
 "ok": true,
 "hits": [
  {
   "method": "MoonCleaners.MoonWorld::CargoShortName/1",
   "text": "\"dust\""
  },
  {
   "method": "MoonCleaners.MoonWorld::CleanLookingChecked/4",
   "text": "\"Moon section {0} looked clean in its saved cleaning, but {1:0.0}% of its dust is left ...\""
  }
 ],
 "scanned": 1244
}
```

**Notes**

- Without `type` it scans every method in the game, which takes a while.

### `GET /dev/dis`

Disassemble a game method: its machine code, with the strings it uses and the methods it calls named. Answers in plain text.

**What it's for:** For modders: read what a game method actually does, as machine code with the strings it uses and the methods it calls named. The way to understand a game system with no source.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `type` | text | - | The class's full name |
| `method` | text | - | The method's name |
| `n` | int | 0 | Which overload, when there are several |
| `bytes` | int | 8192 | How much code to read |

**Example**

```http
GET /dev/dis?type=MoonCleaners.MoonWorld&method=StepProduction
```

**Answer**

```text
== MoonCleaners.MoonWorld::StepProduction/1 @ 0x6FFFF7850D10
0000  mov rax,rsp
0003  push rbx
0004  push rsi
...
00D0  call 00006FFFF7844AC0h                          -> MoonCleaners.MoonWorld::SolvePower/1
01B6  call 00006FFFF78194D0h                          -> MoonCleaners.MoonWorld::Processor/1
...
```

**Errors**

- `{"ok":false,"reason":"no type"}`
- `{"ok":false,"reason":"no such method (2 overloads)"}`: `n` is past the last overload

### `GET /dev/fields`

A class's fields with their memory offsets, in plain text.

**What it's for:** For modders: list a class's fields with their memory offsets, to read or patch game state.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `type` | text | - | The class's full name |

**Example**

```http
GET /dev/fields?type=MoonCleaners.MoonWorld
```

**Answer**

```text
0x0  MoonWorld.BeltSpeed
0x0  MoonWorld.FarRobotStep
0x0  MoonWorld.RailSnap
...
```

**Errors**

- `{"ok":false,"reason":"no type"}`

### `GET /dev/name`

Which known game method contains a code address, for reading a crash or a stack.

**What it's for:** For modders: turn a code address from a crash or a stack trace into the game method it's in.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `addr` | hex | - | The address, with or without `0x` |

**Example**

```http
GET /dev/name?addr=0x6FFFF7850D30
```

**Answer**

```json
{
 "ok": true,
 "exact": false,
 "nearestBelow": "MoonCleaners.MoonWorld::StepProduction/1",
 "offset": 32
}
```

**Notes**

- `exact: true` with `name` when the address is a method's start.

### `POST /dev/call`

Call a game method that takes no parameters: a static one, or on every live object of its class. For the game's own developer tools; nothing runs unless asked.

**What it's for:** For modders: run one of the game's own parameterless methods on purpose, such as a developer reset hidden in the game. Use with care: it does whatever that method does.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `type` | text | - | The class's full name |
| `method` | text | - | The method's name |

**Example**

```http
POST /dev/call?type=MoonCleaners.MoonWorld&method=DevResetDust
```

**Answer**

```json
{
 "ok": true,
 "objects": 1,
 "returned": [
  "null"
 ]
}
```

**Errors**

- `{"ok":false,"reason":"no such class"}`
- `{"ok":false,"reason":"no such method without parameters"}`
- `"ok": false` with the exception it threw

**Notes**

- A static method answers `{"ok":true,"static":true,"returned":...}`.

## Help (LunarLink.Api)

Every endpoint and what it does: the core's, each module area's and each plugin's, as JSON and as a searchable page.

### `GET /help`

Every endpoint there is right now, described by whoever serves it: the core's, each module's by area, and each plugin's `HttpHelp()` lines, hot or normal. LunarLink's own come with these details.

**What it's for:** Discover what this game can do right now: every endpoint, LunarLink's and every plugin's, grouped by area. `?details=1` adds parameters, examples and these notes, so a script or tool can build itself from it.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `path` | text | - | Only endpoints whose path starts with this |

**Example**

```http
GET /help?path=/sun
```

**Answer**

```json
{
 "groups": [
  {
   "group": "World",
   "from": "LunarLink.Api",
   "endpoints": [
    {
     "method": "GET",
     "path": "/sun",
     "help": "The sun: direction, height, lunar day length, clock"
    }
   ]
  }
 ]
}
```

### `GET /help.html`

The same list as a searchable page, with these details: open it in a browser.

**What it's for:** The searchable reference with everything installed in your game, plugins' endpoints included: open it in a browser while you play.

**Example**

```http
GET /help.html
```

**Answer**

```text
(an HTML page)
```

## Storage (LunarLink.Api)

Storage (Moon Sweepers 1.1.2): silos, which hold goods and send one kind out onto a belt, sorters, which send each kind of goods out of the port its filter names, and the ground freight a vehicle carries. Changes go through the game's own calls (SetSilo, SetSorter) as the host, so a crew game hears of them as of any change the host makes.

### `GET /silos`

Every silo: kilograms held (and as the game shows them), each slot's goods (cargo, count, kg; null when empty), the goods it sends out, whether it holds them, why it's waiting (None, NoBelt, BeltFull, NoGood, CapsuleLimit), how many it has sent, and the game's activity text.

**What it's for:** See what each silo holds and whether it's sending: a silo waiting on BeltFull or NoBelt is a line that has stopped. Change one with POST /silos/set.

**Example**

```http
GET /silos
```

**Answer**

```json
[]
```

**Notes**

- The answer is from a world with no silos built yet.

### `POST /silos/set`

A silo's hold switch and the goods it sends out, through the game's own call as the host (a crew game hears of it like any change you make). Leave a parameter out to keep it.

**What it's for:** Point a silo at another kind of goods, or hold its goods back, from a script.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | int | - | The silo (GET /silos) |
| `hold` | 0\|1 | as it is | Hold its goods (1) or send them out (0) |
| `output` | text | as it is | The goods it sends out: a cargo name (Dust, Sand, Stone, Gravel, RefinedStone, LunarGlass, GlassPanels) or number |

**Example**

```http
POST /silos/set?id=1234&output=Sand&hold=0
```

**Answer**

```json
{"ok": true, "message": null, "id": 1234, "hold": false, "output": "Sand"}
```

**Errors**

- `id= must be a silo (GET /silos)`
- `output= is a cargo name (Dust, Sand, Stone...) or number`

### `GET /sorters`

Every sorter: its kind and position, the last output it used, the goods it's stuck on (or null), and each output's port and filter.

**What it's for:** See how a sorter splits goods, and which one is stuck. Change a filter with POST /sorters/set.

**Example**

```http
GET /sorters
```

**Answer**

```json
[]
```

**Notes**

- The answer is from a world with no sorters built yet.

### `GET /freight`

The ground freight being carried: the capacity and bays of a freight load, and each box in it (id, position, kg, compressed), with the total.

**What it's for:** See what a freight vehicle is carrying.

**Example**

```http
GET /freight
```

**Answer**

```json
{
 "sequence": 0,
 "capacityKg": 1800,
 "bays": 4,
 "boxes": [],
 "kg": 0
}
```

**Notes**

- The answer is from a game with no freight loaded.

### `POST /sorters/set`

The goods one output of a sorter takes, through the game's own call as the host.

**What it's for:** Re-route goods from a script: send Stone out of one port and Sand out of another.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | int | - | The sorter (GET /sorters) |
| `output` | int | - | Which output, from 0 (GET /sorters lists them) |
| `filter` | text | - | The goods it takes: a cargo name or number |

**Example**

```http
POST /sorters/set?id=1234&output=0&filter=Stone
```

**Answer**

```json
{"ok": true, "message": null, "id": 1234, "output": 0, "filter": "Stone"}
```

**Errors**

- `id= must be a sorter (GET /sorters)`
- `output= is 0 to N`
- `filter= is a cargo name (Dust, Sand, Stone...) or number`

## Machines (LunarLink.Api)

Machines (Moon Sweepers 1.1.2): each production machine's recipe and on/off setting, what it's doing, its belt speed and the minute it last finished; the recipes each kind can run; and changing a machine's setting through the game's own call (SetMachine) as the host.

### `GET /machines`

Every production machine (or one, with id=): its name, recipe and on/off setting, its condition (Producing, Input, Output, Electricity, Disabled, Changeover...), whether it's running, progress and cycle time, the game's status texts, its belt speed, the minute it last finished (cycles, kg made, seconds working of the 60 seen) and position.

**What it's for:** Find machines that are off, on the wrong recipe or starved, and how much each really makes a minute.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | int | every machine | Only this machine |

**Example**

```http
GET /machines?id=282
```

**Answer**

```json
[
 {
  "id": 282,
  "kind": 96,
  "name": "Pressure chamber",
  "off": false,
  "recipe": -1,
  "recipeName": "DUST INTO SAND",
  "condition": "Electricity",
  "running": true,
  "progress": 0,
  "cycleSeconds": 12,
  "disconnected": false,
  "status": "Night: no sunlight \u00b7 No battery.",
  "flow": "",
  "power": "Night: no sunlight \u00b7 No battery.",
  "beltSpeed": 0.375,
  "lastMinute": {
   "cycles": 0,
   "outputKg": 0,
   "effectiveSeconds": 0,
   "observedSeconds": 60
  },
  "pos": [
   82.3879,
   1996.8577,
   -45.6665
  ]
 }
]
```

**Notes**

- `recipe` is -1 for a machine that has never been given one (it runs its kind's first).

### `GET /machines/recipes`

Every machine kind's recipes from the game's catalogue, built or not (Moon Sweepers 1.1's whole chain: pressure chamber, stone press, crusher, furnace, forming press): each recipe's number (for POST /machines/set), name, seconds per cycle, and the goods and kg it takes and makes.

**What it's for:** Look up a recipe's number before changing a machine to it.

**Example**

```http
GET /machines/recipes
```

**Answer**

```json
[
 {
  "kind": 194,
  "name": "Crusher",
  "runningKw": 15,
  "recipes": [
   {
    "recipe": 0,
    "name": "Stone gravel into refined stone",
    "seconds": 8,
    "takes": [
     {
      "cargo": "Gravel",
      "kg": 2
     }
    ],
    "makes": [
     {
      "cargo": "RefinedStone",
      "kg": 2
     }
    ]
   },
   {
    "recipe": 1,
    "name": "Moon stone into stone gravel",
    "seconds": 6,
    "takes": [
     {
      "cargo": "Stone",
      "kg": 2
     }
    ],
    "makes": [
     {
      "cargo": "Gravel",
      "kg": 2
     }
    ]
   }
  ]
 },
 {
  "kind": 195,
  "name": "Furnace",
  "runningKw": 30,
  "recipes": [
   {
    "recipe": 0,
    "name": "Sand and stone into lunar glass",
    "seconds": 10,
    "takes": [
     {
      "cargo": "Sand",
      "kg": 1
     },
     {
      "cargo": "Stone",
      "kg": 2
     }
    ],
    "makes": [
     {
      "cargo": "LunarGlass",
      "kg": 2
     }
    ]
   }
  ]
 }
]
```

### `GET /machines/history`

A machine's meter, which the game keeps for every machine: its condition and rate now (and full rate), the bucket filling now, and its last closed buckets of `bucketSeconds` each, oldest first. Each sample: kg made against what it could have made, uptime and efficiency, and the seconds spent producing, short of input, blocked at its output, short of power, switched off or other.

**What it's for:** Why a machine isn't making what it should, over the last minutes: starved (input), blocked (output) or unpowered (electricity).

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | int | - | The machine (GET /machines) |
| `buckets` | int | 60 | How many closed buckets, newest last |

**Example**

```http
GET /machines/history?id=280&buckets=1
```

**Answer**

```json
{
 "id": 280,
 "name": "Pressure chamber",
 "condition": "Electricity",
 "rate": 0,
 "fullRate": 0.0833,
 "bucketSeconds": 10,
 "kept": 60,
 "now": {
  "seconds": 6.3521,
  "actualKg": 0,
  "potentialKg": 2.6467,
  "uptime": 0,
  "efficiency": 0,
  "kgPerMinute": 0,
  "potentialKgPerMinute": 25,
  "secondsBy": {
   "producing": 0,
   "input": 0,
   "output": 0,
   "electricity": 6.3521,
   "disabled": 0,
   "other": 0
  }
 },
 "buckets": [
  {
   "seconds": 10,
   "actualKg": 0,
   "potentialKg": 4.1667,
   "uptime": 0,
   "efficiency": 0,
   "kgPerMinute": 0,
   "potentialKgPerMinute": 25,
   "secondsBy": {
    "producing": 0,
    "input": 0,
    "output": 0,
    "electricity": 10,
    "disabled": 0,
    "other": 0
   }
  }
 ]
}
```

### `POST /machines/set`

Switch a production machine off or on, or change its recipe, through the game's own call as the host. Leave a parameter out to keep it.

**What it's for:** Turn a line's machines off while you rebuild it, or move machines to another recipe from a script.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `id` | int | - | The machine (GET /machines) |
| `off` | 0\|1 | as it is | Off (1) or on (0) |
| `recipe` | int | as it is | The recipe's number (GET /machines/recipes) |

**Example**

```http
POST /machines/set?id=282&off=1
```

**Answer**

```json
{"ok": true, "id": 282, "off": true, "recipe": -1}
```

**Errors**

- `id= must be a production machine (GET /machines)`
- `recipe= is 0 to N for this machine (GET /machines/recipes)`

## Progress (LunarLink.Api)

Progress (Moon Sweepers 1.1.2): research (the project running, the queue, the goods banked for it), milestones, the second phase of the game and where each player is in it, and recovery boxes (what a player dropped, waiting to be picked up).

### `GET /research`

Research: whether it's open and started, whether any is done, the project running and its seconds left, the queue, the goods banked for research (cargo, kg) and the grants.

**What it's for:** Watch research from a script or a phone: what's running, how long it has left and what's queued.

**Example**

```http
GET /research
```

**Answer**

```json
{
 "open": true,
 "started": false,
 "anyDone": false,
 "active": "",
 "secondsLeft": 0,
 "queue": [],
 "bank": [],
 "grants": [
  "transfer:1.0.7"
 ]
}
```

### `GET /research/projects`

Every research project (Moon Sweepers 1.1): id, name, tab, whether it's done, seconds, what it unlocks and what changes, the projects it needs, and the goods and kg it takes.

**What it's for:** Plan research: what each project needs and unlocks, and which are left.

**Example**

```http
GET /research/projects
```

**Answer**

```json
{
 "done": 0,
 "projects": [
  {
   "id": "brushes",
   "name": "Brushes",
   "tab": "Dust",
   "done": false,
   "seconds": 30,
   "unlocks": "tool:hand_brush",
   "change": "The hand brush at the supply wall.",
   "needs": [],
   "goods": [
    {
     "cargo": "Dust",
     "kg": 2
    }
   ]
  },
  {
   "id": "brooms",
   "name": "Brooms",
   "tab": "Dust",
   "done": false,
   "seconds": 60,
   "unlocks": "tool:angled_edge_brush tool:household_broom node:gear.belt:3 node:clean.depth:1-2 node:clean.reach:1-2",
   "change": "The Angle Vacuum and the household broom, a fourth quick slot, and deeper, longer-reaching heads.",
   "needs": [
    "brushes"
   ],
   "goods": [
    {
     "cargo": "Dust",
     "kg": 25
    }
   ]
  }
 ]
}
```

**Notes**

- Cut to two projects.

### `GET /phases`

The game's second phase: whether it has started, and each player's step in it (None, Told, ToolsBack, Relocated) and whether they declined.

**What it's for:** See who has moved on to the second phase in a crew game.

**Example**

```http
GET /phases
```

**Answer**

```json
{
 "phaseTwo": false,
 "players": []
}
```

### `GET /milestones`

Milestones: every goal in the catalogue this world uses (id, metric, target, team or yours, the dollars it pays) with your progress from the game's statistics and whether it's done; the team milestones (id, name, dollars, count, active); and the goals you pinned.

**What it's for:** Track milestones from a script or a phone, or see which team goals are left.

**Example**

```http
GET /milestones
```

**Answer**

```json
{
 "team": true,
 "goals": [
  {
   "id": "team.dust",
   "metric": "dust.kg",
   "target": 25,
   "team": true,
   "dollars": 25,
   "progress": 22481.3541,
   "done": true
  },
  {
   "id": "team.build",
   "metric": "building.placed",
   "target": 5,
   "team": true,
   "dollars": 10,
   "progress": 19,
   "done": true
  }
 ],
 "teamMilestones": [
  {
   "id": "team.dust",
   "name": "dust.kg",
   "dollars": 0,
   "count": 1344137904,
   "active": true
  },
  {
   "id": "team.build",
   "name": "building.placed",
   "dollars": 0,
   "count": 1344137904,
   "active": true
  }
 ],
 "pinned": []
}
```

**Notes**

- Cut to two goals and two team milestones.

### `GET /recovery`

Recovery boxes waiting to be picked up: id, position and the kilograms in each.

**What it's for:** Find the boxes a player's goods went into, to fetch them.

**Example**

```http
GET /recovery
```

**Answer**

```json
[]
```

**Notes**

- The answer is from a world with no recovery boxes waiting.

### `POST /recovery/remove`

Recovery boxes gone, their goods with them: what the game does when a box has been emptied (dropped from the world, and the crew told), without the goods going into anyone's pack. Nobody is paid for them.

**What it's for:** Clear the recovery boxes a teardown leaves: since Moon Sweepers 1.1.2 a removed machine's or robot's goods go into recovery boxes instead of loose capsules, hundreds after a big teardown.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `ids` | text | - | Box ids, comma-separated (GET /recovery) |
| `all` | 1 | - | Every recovery box |

**Example**

```http
POST /recovery/remove?ids=1
```

**Answer**

```json
{"ok": true, "removed": 1, "missing": 0, "kg": 40.4957, "left": 568}
```

**Errors**

- `ids= (from GET /recovery) or all=1`

## BepPlugins (LunarLink.Window)

The normal BepInEx plugins: listed, and turned on or off for the next game start.

### `GET /plugins`

The normal BepInEx plugins in `BepInEx/plugins/`: name, GUID, version, file, state and which other plugins need each one.

**What it's for:** See which normal BepInEx plugins are installed, their versions, which are on, and which depend on which: the same list as F9's BEPINEX PLUGINS tab, for a script.

**Example**

```http
GET /plugins
```

**Answer**

```json
{
 "plugins": [
  {
   "name": "LunarLink",
   "guid": "lunarlink",
   "version": "0.1.0",
   "file": "LunarLink/LunarLink.dll",
   "state": "running",
   "neededBy": []
  },
  {
   "name": "Moon Framework",
   "guid": "moonsweepers.framework",
   "version": "0.7.8",
   "file": "MoonFramework.dll",
   "state": "running",
   "neededBy": []
  }
 ]
}
```

**Notes**

- `state`: `running`, `off from next start`, `off`, or `on from next start`.
- `file` is what `/plugins/disable` and `/plugins/enable` take.

### `POST /plugins/disable`

Turn a normal BepInEx plugin off from the next game start, by renaming its DLL to `.dll.disabled`. A loaded plugin keeps running until the restart.

**What it's for:** Switch a mod off for the next game start without hunting for its DLL in the folders, for example to test whether a mod causes a problem. Restart to apply.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `file` | text | - | The plugin's file as `/plugins` lists it, for example `QuantumConveyors/QuantumConveyors.dll` |

**Example**

```http
POST /plugins/disable?file=QuantumConveyors/QuantumConveyors.dll
```

**Answer**

```json
{
 "ok": true,
 "state": "off from next start",
 "restartRequired": true,
 "note": "restart the game to apply"
}
```

**Errors**

- `{"error":"file= is required (as GET /plugins lists it)"}`
- `"ok": false` with a `reason`: no such plugin, it's already off, another plugin needs it (`... is needed by ...: turn those off first`), or it's LunarLink itself

### `POST /plugins/enable`

Turn a normal BepInEx plugin back on from the next game start (renames `.dll.disabled` back). Turning one back on before restarting needs no restart.

**What it's for:** Switch a mod back on for the next start. Turning back on one you switched off this session needs no restart at all.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `file` | text | - | The plugin's file as `/plugins` lists it |

**Example**

```http
POST /plugins/enable?file=QuantumConveyors/QuantumConveyors.dll
```

**Answer**

```json
{
 "ok": true,
 "state": "running",
 "restartRequired": false,
 "note": "back to how the game started it: no restart needed"
}
```

**Errors**

- `{"error":"file= is required (as GET /plugins lists it)"}`
- `"ok": false` with a `reason`: it's already on, or there's no `.dll.disabled` file

## Perf (LunarLink.Perf)

Measuring and fps fixes. Every Harmony patch this module makes is under an id starting with "LunarLink.Perf.", and Stop() takes them all out, so turning the module off (or reloading it) removes every timer and fix it put in. fixes: PowerFix (a faster PowerSystem.Link, and refused capsule offers backed off), AudioFix (machine sound loops off beyond a distance). Their settings: BepInEx/config/LunarLink.Perf.cfg (PerfSettings), changed live.

### `GET /perf`

fps and milliseconds per frame since the last read: of the timed systems (`msPerFrame`), and with the engine counters on, Unity's own (`engineMs`).

**What it's for:** Read where the frame time goes: fps, Unity's own counters (scripts, physics, rendering, GPU wait) and any timers you put in. Read once, wait 10-20 s, read again.

**Example**

```http
GET /perf
```

**Answer**

```json
{
 "ok": true,
 "installed": "",
 "frames": 131,
 "fps": 25.999,
 "msPerFrame": {},
 "engineMs": {
  "frames": 131,
  "main thread (whole frame)": 38.247,
  "player loop": 38.242,
  "scripts: Update": 19.521,
  "scripts: LateUpdate": 1.41,
  "scripts: FixedUpdate": 0.288,
  "physics": 1.091,
  "animation begin": 0,
  "animation end": 0,
  "rendering (main thread)": 8.498,
  "waiting on the GPU": 0.005,
  "render thread waiting on main": 0,
  "#batches": 0,
  "#setpass calls": 774,
  "#draw calls": 0,
  "#vertices": 32364393
 }
}
```

**Notes**

- Read once to start a window, wait, read again.
- `installed`: which timers are in (`/perf/timers`, `/perf/time`).

### `POST /perf/engine`

Turn Unity's own frame counters on or off: whole frame, scripts, physics, rendering, GPU wait, draw calls. They cost almost nothing.

**What it's for:** Turn on Unity's own frame counters, the lightest way to measure (almost free). Turn them off when done.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `on` | 1\|0 | - | `1` on, `0` off |

**Example**

```http
POST /perf/engine?on=1
```

**Answer**

```json
{
 "ok": true,
 "engine": true
}
```

### `POST /perf/timers`

Stopwatches on the game's and MoonFramework's main per-frame systems, read through `/perf`.

**What it's for:** Time the game's and MoonFramework's main systems each frame, to find which one is slow on a big base. They cost frame time themselves: reload the Perf module to take them out.

Changes the game: needs `allow-writes`.

**Example**

```http
POST /perf/timers
```

**Answer**

```json
{
 "ok": true,
 "installed": "MoonWorld.Update, MoonMachineBelt.LateUpdate, ..."
}
```

**Notes**

- They patch the game and cost frame time: take them out with `POST /hot/reload?name=LunarLink.Perf` (or turn the module off).

### `POST /perf/time`

A stopwatch on one method, read through `/perf`.

**What it's for:** Time one particular method you suspect (`/perf/methods` lists them), read through `/perf`.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `type` | text | - | The class's full name |
| `method` | text | - | `Name/paramCount`, as `/perf/methods` lists it |

**Example**

```http
POST /perf/time?type=MoonCleaners.MoonWorld&method=StepProduction/1
```

**Answer**

```json
{
 "ok": true,
 "timed": "MoonCleaners.MoonWorld.StepProduction/1"
}
```

**Errors**

- `"ok": false` with `no type ...` or `no method ... in it or its parents`

**Notes**

- Answers `{"ok":true,"already":true}` when it's already timed.

### `GET /perf/methods`

The methods a class declares, as `Name/paramCount`, to pick one to time.

**What it's for:** List a class's methods, to pick one for `/perf/time`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `type` | text | - | The class's full name |

**Example**

```http
GET /perf/methods?type=MoonCleaners.MoonWorld
```

**Answer**

```json
{
 "ok": true,
 "type": "MoonCleaners.MoonWorld",
 "assembly": "Assembly-CSharp",
 "methods": [
  "SnapshotDepots/1",
  "RestoreDepots/1",
  "RestoreCanisters/1"
 ]
}
```

### `GET /census`

Every component in the scene counted by class, with which classes have per-frame methods. Where the frame might be going.

**What it's for:** Count every component in the scene by class: shows what there's thousands of (belts, lights, machines) and which run code every frame.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `top` | int | 40 | How many classes to list, most common first |

**Example**

```http
GET /census?top=5
```

**Answer**

```json
{
 "ok": true,
 "components": 2914,
 "classes": 127,
 "top": [
  {
   "type": "UnityEngine.Rendering.Universal.UniversalAdditionalLightData",
   "n": 500,
   "calls": ""
  },
  {
   "type": "MoonCleaners.MoonMachineBelt",
   "n": 444,
   "calls": "LateUpdate"
  },
  {
   "type": "MoonCleaners.MoonSolarPanelView",
   "n": 324,
   "calls": "Update"
  }
 ]
}
```

### `GET /perf/fixes`

The fps fixes and their counters: power (the fast power link, and the back-off for capsule offers at full lines) and audio (machine sounds silenced beyond a distance).

**What it's for:** See whether the fps fixes are on and what they're doing (power links run, capsule offers skipped, sounds silenced).

**Example**

```http
GET /perf/fixes
```

**Answer**

```json
{
 "power": {
  "ok": true,
  "on": true,
  "installed": true,
  "fastRuns": 1192,
  "fastLastMs": 0.07,
  "fastAvgMs": 0.081,
  "modRuns": 0,
  "modAvgMs": 0,
  "offerBackoff": 4,
  "offersRun": 659588,
  "offersSkipped": 846326,
  "offersTaken": 77118,
  "reason": null
 },
 "audio": {
  "ok": true,
  "farMetres": 60,
  "installed": true,
  "silenced": 402144,
  "passed": 10851996,
  "reason": null
 }
}
```

### `POST /perf/fixes/modify`

Switch an fps fix on or off, or set its value; saved in BepInEx/config/LunarLink.Perf.cfg (the same settings F9 shows) and in use at once.

**What it's for:** Switch an fps fix on or off, or tune it, live: compare the frame rate with and without it.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `name` | power\|audio | - | Which fix |
| `on` | 1\|0 | - | With `name=power`: the fast power link on or off. With `name=audio`: silencing far machines on or off |
| `backoffOn` | 1\|0 | - | With `name=power`: the refused-offer back-off on or off |
| `backoff` | int | - | With `name=power`: frames a refused capsule waits before it's offered again (1 or less turns the back-off off) |
| `m` | number | 60 | With `name=audio`: metres beyond which machine sounds stop (0 turns it off) |

**Example**

```http
POST /perf/fixes/modify?name=audio&m=80
```

**Answer**

```json
{
 "ok": true,
 "audio": {
  "ok": true,
  "farMetres": 80,
  "installed": true,
  "silenced": 0,
  "passed": 0,
  "reason": null
 }
}
```

**Errors**

- `{"ok":false,"reason":"name=power or name=audio"}`

## Update (LunarLink.Update)

Updating LunarLink from GitHub's releases and the module channel, when asked (or at game start if chosen): check, see each module's state, install a release (a new core needs a restart) or single modules (reloaded in place).

### `GET /update`

What LunarLink's updater knows: the running version, the latest release (after `/update/check`), its notes, how far an update got, and each module in the module channel. Nothing here contacts GitHub.

**What it's for:** What's installed and what's newer: LunarLink's release, each module, each plugin with updates. For a script or an overlay that tells you when to update.

**Example**

```http
GET /update
```

**Answer**

```json
{
 "ok": true,
 "running": "0.3.0",
 "state": "up to date",
 "latest": "0.3.0",
 "page": "https://github.com/swheettaos/lunarlink/releases/tag/v0.3.0",
 "size": 132053,
 "coreChanged": null,
 "detail": "LunarLink 0.3.0 is the latest release",
 "error": null,
 "notes": "- **Module channel.** Every push to main is built on GitHub ...",
 "channel": {
  "error": null,
  "modules": [
   {
    "name": "LunarLink.Api",
    "state": "up to date",
    "note": "Api: /dev/dis reads small ?bytes= too (below 256 it read nothing)",
    "built": "2026-11-14 00:56:10 UTC",
    "commit": "83eaf7ae3a7c",
    "size": 147968,
    "error": null
   },
   {
    "name": "LunarLink.Perf",
    "state": "up to date",
    "note": "Perf: reach MoonFramework by name, so LunarLink no longer builds against it",
    "built": "2026-11-14 00:52:40 UTC",
    "commit": "5ac09763a51f",
    "size": 32768,
    "error": null
   },
   {
    "name": "LunarLink.Window",
    "state": "up to date",
    "note": "Module channel: CI publishes changed modules; F9 offers each one and reloads it in place",
    "built": "2026-11-14 00:52:40 UTC",
    "commit": "fe46c3faccb3",
    "size": 28672,
    "error": null
   }
  ]
 }
}
```

**Notes**

- `state` (the release): `idle`, `checking`, `up to date`, `available`, `downloading`, `reloading`, `done` (modules reloaded, no restart), `restart` (a new core is in place: restart the game) or `failed` (see `error`).
- `coreChanged`: known once a release is downloaded: `false` means its modules reloaded in place, `true` that the core changed and the game needs a restart.
- `channel.modules[].state`: `up to date`, `available` (a newer build from main), `needs core` (built for a newer core: install the next release first), `downloading`, `reloading`, `updated` or `failed`.
- `autoCheck`: whether it checks by itself once at every game start (`POST /update/modify?auto=`).
- `plugins`: each plugin that answers `UpdateFeed()`: `name`, `kind` (`hot` or `plugin`), `version`, `latest`, `state` (`checking`, `up to date`, `available`, `downloading`, `reloading`, `updated`, `restart`, `failed`), `from` (where it comes from), `notes`, `error`.
- The F9 window's UPDATES tab shows the same, with Check for updates and an Update button on each row.

### `POST /update/modify`

Turn "check for updates at game start" on or off: when on, LunarLink checks GitHub once by itself at every game start, after the moon loads (not on module reloads). Off by default: checking is manual. It's the checkbox on F9's UPDATES tab.

**What it's for:** Have LunarLink check for updates by itself at every game start (off by default).

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `auto` | 1\|0 | - | `1` on, `0` off |

**Example**

```http
POST /update/modify?auto=1
```

**Answer**

```json
{"ok": true, "autoCheck": true}
```

**Notes**

- Kept in `BepInEx/plugins/LunarLink/update_auto.txt`. It only checks: nothing is installed until you press Update.

### `POST /update/check`

Ask GitHub for LunarLink's latest release and the module channel's `modules.json`, in the background; read `GET /update` for the answer. LunarLink never checks by itself: only this request (or F9's button) contacts GitHub, and once after a core update you started, when the game is back.

**What it's for:** Ask GitHub for news (the latest release, module builds, plugins' feeds), then read `/update`.

**Example**

```http
POST /update/check
```

**Answer**

```json
{"ok": true, "running": "0.3.0", "state": "checking", "latest": null, "page": null, "size": 0, "coreChanged": null, "detail": null, "error": null, "notes": null, "channel": {"error": null, "modules": []}}
```

**Notes**

- A POST because it starts something, but it changes nothing in the game: it works without `allow-writes`.
- It asks `api.github.com/repos/swheettaos/lunarlink/releases/latest` and downloads the `modules` prerelease's `modules.json`, with only a generic `LunarLink-updater` user agent.

### `POST /update/apply`

Install an update. Without `module`: the latest release. Its zip is checked against the SHA-256 GitHub publishes; if the core didn't change, the modules go into `BepInEx/hot/` and reload in place, and if it did, the new core replaces the running one for the next start (the running file is renamed to `LunarLink.dll.old`) and the modules wait until then. With `module`: that module's newer build from the module channel, checked against `modules.json`'s SHA-256 and reloaded in place.

**What it's for:** Install an update from a script: a release, one module or all, or a plugin. Modules and hot plugins reload in place; only a new core needs a restart.

Changes the game: needs `allow-writes`.

**Parameters**

| Name | Type | Default | Meaning |
|---|---|---|---|
| `module` | text | - | A module's name (`LunarLink.Api`), or `all`: every module with a newer build. Only builds made for the installed core are taken |
| `plugin` | text | - | A plugin's name, as `GET /update` lists it under `plugins`: its own update, from where its `UpdateFeed()` says |
| `force` | 1 | - | Without `module`: install the latest release even when it's the version already running (a repair) |

**Example**

```http
POST /update/apply?module=LunarLink.Api
```

**Answer**

```json
{"ok": true, "running": "0.3.0", "state": "up to date", "...": "...", "channel": {"error": null, "modules": [{"name": "LunarLink.Api", "state": "downloading", "note": "Api: /structures answers kinds by name too", "built": "2026-11-14 01:02:11 UTC", "commit": "3f1c2a9d0b4e", "size": 145920, "error": null}]}}
```

**Errors**

- `{"ok":false,"reason":"check first: POST /update/check"}`
- `{"ok":false,"reason":"no newer release (force=1 reinstalls it)"}`
- `{"ok":false,"reason":"LunarLink.Api is built for a newer core: install the next LunarLink release first"}`
- `state: failed` (release) or a module's `state: failed` in `GET /update`, with the reason in `error`: the download didn't match its SHA-256, the zip didn't hold LunarLink's files, or a module failed to start. Nothing is installed when the check fails.

**Notes**

- It runs in the background: follow it with `GET /update` until the release's `state` is `done` or `restart`, or the module's is `updated`.
- Only LunarLink's own files are taken from a release zip (`BepInEx/plugins/LunarLink/*` and `BepInEx/hot/LunarLink.*.dll`).
- A module you turned off stays off; it loads the new build when you turn it on.
- After a core update, the game checks once more when it's back, so module builds newer than that release are offered.

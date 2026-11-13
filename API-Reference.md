# API Reference

Every endpoint LunarLink itself serves, by area. The [docs site](https://swheettaos.github.io/lunarlink/api.html) has
the same list as a searchable page. In the game, `GET /help` and `/help.html` also list the endpoints of any plugin
that adds its own. See [[Using the API]] for the pattern and examples.

Which module serves an area: `LunarLink` is the core; the areas in brackets come from the hot modules
`LunarLink.Api` and `LunarLink.Perf` (see [[How It Works]]).

## LunarLink (core)

The core: status, hot plugins and BepInEx plugins.

| Endpoint | What it does |
|---|---|
| `GET /status` | Is LunarLink up: its build, whether a world is loaded, game time, queue and frames |
| `GET /hot/list` | ?gc=1 : the hot plugins: state, build, newer build on disk, errors, leftovers, old copies still in memory |
| `POST /hot/reload` | ?name= : reload a hot plugin from the build on disk now (and turn it on); ?all=1 : every one with a newer build |
| `POST /hot/enable` | ?name= : load and start a hot plugin, and remember it's on |
| `POST /hot/disable` | ?name= : stop and unload a hot plugin, and remember it's off |
| `POST /hot/rescan` | Pick up DLLs added to or removed from BepInEx/hot/ |
| `GET /plugins` | The normal BepInEx plugins: name, guid, version, file, state, what needs them |
| `POST /plugins/disable` | ?file= : off from the next game start (restart required) |
| `POST /plugins/enable` | ?file= : on from the next game start (restart required) |

## World (LunarLink.Api)

What's in the world, read only: structures, belts, stations, terrain, capsules, kinds, the conveyor kit, recipes, the sun, the moon's cleaned share and where dust is left.

| Endpoint | What it does |
|---|---|
| `GET /structures` | Every structure: id, kind, pos, rotation, support. ?x=&y=&z=&r= within r m of a point; ?kind=1,2; ?since=<id> only newer |
| `GET /belts` | Every belt piece: id, start/end points and directions, length |
| `GET /stations` | The stations: index, name, pos, intake sockets |
| `GET /stations/shape` | ?index= : every collider of a station as the 8 corners of its box |
| `GET /stations/footprint` | ?index=&step= : where a station's building really is (rays down onto its colliders) |
| `GET /terrain` | ?x=&y=&z=&half=&step= : ground heights on a grid round a point |
| `GET /canisters` | ?x=&y=&z=&radius= : capsules near a point: cargo, kg, riding, carried; and the totals |
| `GET /kinds` | Structure kinds standing in the world; ?all=1 every kind the game defines: name, prefab, price, footprint, height, ports |
| `GET /kit` | The conveyor kit's limits: length, radius, slope, height, price per metre |
| `GET /specs` | Machine recipes: batch sizes, cycle times, slots, belt speed |
| `GET /sun` | The sun: direction, height, lunar day length, clock |
| `GET /moon` | The cleaned share of the moon, as the map screen shows it |
| `GET /dust/regions` | Every region not complete: index, centre, dust left, dust it started with |
| `GET /dust/geometry` | Region centres and chunk-file centres, written to dust_geometry.json for offline save editing |

## Base (LunarLink.Api)

Is a base working: production machines, capsule catchers, the solar grids and the robots.

| Endpoint | What it does |
|---|---|
| `GET /production` | Every production machine: cycles, progress, power, status, stored dust/sand/stone per slot |
| `GET /catchers` | Every capsule catcher: kg stored, full, and whether its outlet works |
| `GET /power` | The solar grids: supply, demand, use, satisfaction, battery charge; and the panel types |
| `GET /base/health` | ?x=&y=&z=&r=100 : is a base working - machines the game says are stuck (and why), catchers with a dead outlet, robots docked here not cleaning, and power grids short anywhere; idle machines are only counted |
| `GET /robots` | Every J.O.O.N.A.S.: the game's robot map (dock, state, kg carried) with the region under it |

## Build (LunarLink.Api)

Changing the world: structures and belts (check, create, remove), loose capsules, and the player's own build tool.

| Endpoint | What it does |
|---|---|
| `POST /structures/check` | Body {kind, pos:[x,y,z], q:[x,y,z,w], support, raised, free, snapped}: the game's own placement check; builds nothing (changes nothing) |
| `POST /structures/create` | Same body: build it with the game's TryBuildStructure (the player within about 22 m). Returns its id |
| `POST /structures/remove` | ?ids=1,2,3[&refund=0][&robot=1] : out of the world from anywhere, refund paid unless refund=0; robots only with robot=1. One at a time with a gap |
| `POST /belts/check` | Body {start, startDir, end, endDir, startStructure, endStructure, startBelt, endBelt}: can this belt be built, its length and price (changes nothing) |
| `POST /belts/create` | Same body: build the belt (the player within about 22 m). Returns its id |
| `POST /belts/remove` | ?ids=1,2,3 : belts out with the game's undo, from anywhere, refunded |
| `POST /canisters/remove` | ?id= : delete one loose capsule (not riding, carried or flying) |
| `GET /builder` | The player's build tool: placing, ghost kind, valid, reason, plan, what overlaps the preview |
| `POST /builder/aim` | Body {kind, from:[x,y,z], to:[x,y,z], wheel, free}: pick a kind and aim the real build tool |
| `POST /builder/place` | Press place on the aimed build tool |
| `POST /builder/stop` | Put the build tool down |

## Player (LunarLink.Api)

The player and the screen: where the player is and moving them, the observer camera, a line of text on screen, and the game's own cleaning at a point.

| Endpoint | What it does |
|---|---|
| `GET /player` | The local player: pos, forward, pitch, heading, camera forward |
| `POST /player/modify` | ?x=&y=&z= : move the player there with the game's teleport (ignored while they're in a vehicle) |
| `GET /camera` | Which camera draws: the game's or the observer camera, and where it is |
| `POST /camera/modify` | ?x=&y=&z=&tx=&ty=&tz=[&fov=][&hide=1] : the observer camera there, looking at t; hide=1 stops the game's camera drawing |
| `POST /camera/remove` | Remove the observer camera and give the game's camera back |
| `POST /message` | ?text=[&ttl=15][&y=0.5][&size=20] : a line of text on screen; empty text hides it |
| `POST /clean` | ?x=&y=&z=&r=&a= : the game's own CleanAt round a point |

## Game (LunarLink.Api)

The session itself: the team's money, the process's threads, and once the game has loaded, MoonFramework's per-save file is backed up (FrameworkBackup).

| Endpoint | What it does |
|---|---|
| `GET /game/money` | The team's money |
| `GET /debug/threads` | Every thread of the game's process: id, state, CPU seconds, when it started (for a hang) |
| `GET /game/backup` | The last MoonFramework file backup: how many save slots were copied |

## Host (LunarLink.Api)

Crew games: what the hosted game publishes to Steam, its name, and the players' vehicles.

| Endpoint | What it does |
|---|---|
| `GET /lobby` | What the hosted game publishes to Steam: the crew name and every lobby key |
| `POST /lobby/modify` | ?name= sets the hosted game's name; or ?key=&value= sets one lobby key. Host only |
| `GET /vehicles` | Every owned vehicle: storage id, owner, garage, type, in the world or stored, price |
| `POST /vehicles/remove` | ?storage=[&refund=1] : take one owned vehicle away; refund=1 pays its garage price to the team |

## Dev (LunarLink.Api)

Reading the game's code from inside the running game: find methods, cross-references, disassembly, fields; and calling a parameterless game method on purpose.

| Endpoint | What it does |
|---|---|
| `GET /dev/find` | ?name= : every game method by that name: class, static, parameters, returns, live objects |
| `GET /dev/xref` | ?find=text[&type=MoonCleaners.X] : game methods whose code uses a string containing text |
| `GET /dev/dis` | ?type=MoonCleaners.X&method=Name[&n=0][&bytes=8192] : disassembly with its strings and called methods named |
| `GET /dev/fields` | ?type=MoonCleaners.X : a class's fields with their memory offsets |
| `GET /dev/name` | ?addr=hex : which known method contains a code address |
| `POST /dev/call` | ?type=&method= : call a parameterless game method (static, or on every live object of the class) |

## Help (LunarLink.Api)

Every endpoint and what it does: the core's, each module area's and each plugin's, as JSON and as a searchable page.

| Endpoint | What it does |
|---|---|
| `GET /help` | ?path= : every endpoint and what it does (this list) |
| `GET /help.html` | The same list as a searchable page: open it in a browser |

## Perf (LunarLink.Perf)

Measuring and fps fixes. Every Harmony patch this module makes is under an id starting with "LunarLink.Perf.", and Stop() takes them all out, so turning the module off (or reloading it) removes every timer and fix it put in. fixes: PowerFix (a faster PowerSystem.Link, and refused capsule offers backed off), AudioFix (machine sound loops off beyond a distance). Their settings are files in BepInEx/plugins/LunarLink/.

| Endpoint | What it does |
|---|---|
| `GET /perf` | fps and ms per frame of the timed systems since the last read (read once, wait, read again); with the engine counters on, Unity's own (engineMs) |
| `POST /perf/engine` | ?on=1\|0 : Unity's own frame counters (frame, scripts, physics, rendering, GPU wait, draw calls) on or off |
| `POST /perf/timers` | Stopwatches on the game's and MoonFramework's main systems, read through /perf. They cost frame time: reload or disable the module to take them out |
| `POST /perf/time` | ?type=Full.Name&method=Name/paramCount : a stopwatch on one method, read through /perf |
| `GET /perf/methods` | ?type=X : the methods a class declares, to pick what to time |
| `GET /census` | ?top= : every component class counted, with which have per-frame methods |
| `GET /perf/fixes` | The fps fixes: power (fast link on, offer back-off frames) and audio (silent beyond m metres), with their counters |
| `POST /perf/fixes/modify` | ?name=power&on=1\|0 / ?name=power&backoff=N / ?name=audio&m=N (0 = off) : change a fix and keep the setting |

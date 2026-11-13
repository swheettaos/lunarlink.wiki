# LunarLink

LunarLink is a BepInEx (IL2CPP) plugin for **Moon Sweepers**. It does two things:

- **An HTTP API into the running game.** Read the world (structures, belts, terrain, capsules, production, power,
  robots), change it (build, remove, move the player and the camera), check whether a base is working, host crew games,
  measure performance and read the game's own code - from a script, a browser or another tool.
- **Plugins that reload while the game runs.** Put a DLL in `BepInEx/hot/`, rebuild it, and the game uses the new code
  within a frame - no restart. The same DLL still ships as a normal BepInEx plugin.

An in-game window (**F9**) shows the hot plugins, turns normal BepInEx plugins on or off, and lists every endpoint.

## The pieces

```mermaid
flowchart LR
  you["Your script,<br/>browser or tool"] -- "HTTP on :8765" --> core
  subgraph game["Moon Sweepers, with BepInEx"]
    core["LunarLink core<br/>server · frame pump · route table · hot loader"]
    core --> api["LunarLink.Api<br/>the endpoints"]
    core --> perf["LunarLink.Perf<br/>measuring, fps fixes"]
    core --> win["LunarLink.Window<br/>the F9 window"]
    core --> mine["Your hot plugins<br/>BepInEx/hot/"]
    api --> world[("The game: world,<br/>buildings, robots")]
    perf --> world
    mine --> world
  end
```

The core loads once, at game start. Everything to its right is a hot plugin: it reloads in place while you play.

## Your first five minutes

1. **Install it** with the game closed: `./build.sh --install` ([[Installing]]).
2. **Start the game and load a moon.** LunarLink waits until the loading screen is gone.
3. **Ask it something:** `curl -s 127.0.0.1:8765/status` answers with the build and what's loaded.
4. **Open `http://127.0.0.1:8765/help.html`** in a browser: every endpoint there is right now, searchable.
5. **Press F9** in the game: the hot plugins, your normal BepInEx plugins and the same endpoint list.
6. **Want to build or remove things?** Create the `allow-writes` file ([[Settings]]), then try
   `POST /structures/check` before `POST /structures/create`.

## Start here

| If you want to | Read |
|---|---|
| Install it | [[Installing]] |
| Change the port, open it to another machine, allow changes | [[Settings]] |
| Call the API from a script or a browser | [[Using the API]] |
| Look up an endpoint | [[API Reference]] (or the searchable page on the [docs site](https://swheettaos.github.io/lunarlink/api.html)) |
| Reload plugins without restarting | [[Hot Plugins]] |
| Write your own hot plugin | [[Writing a Hot Plugin]], with code in [[Plugin Examples]] |
| Use the in-game window | [[The F9 Window]] |
| Find out why the frame rate dropped | [[Performance Tools]] |
| Fix something that went wrong | [[Troubleshooting]] |
| Understand how it's built | [[How It Works]] |
| Report a bug or send a change | [[Contributing]] |

## At a glance

- Listens on `http://127.0.0.1:8765/` - this machine only, unless you choose an address and an access key.
- Reads are `GET`; anything that changes the game is `POST` and needs an `allow-writes` file, so nothing changes the
  game by accident.
- `GET /help` (or `/help.html` in a browser) lists every endpoint there is right now, plugins' included.
- Licensed under the [GPL-3.0](https://github.com/swheettaos/lunarlink/blob/main/LICENSE).

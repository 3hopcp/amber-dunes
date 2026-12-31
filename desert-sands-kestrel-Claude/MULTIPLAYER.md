# 2–4 players

The groundwork (v43 → v44) laid the code out for more than one player; v45 → now adds the
network itself (`NET`, see *Playing together* below). Backups: `index.v43-before-multiplayer-prep.html`,
`index.v45-before-multiplayer.html`.

## The frame

```
loop(now)
  readInput()        keyboard, mouse, touch  ->  LOCAL.input        (the only code that reads devices)
  applyInput(LOCAL)  look + queued commands (use, fire, throw, ...) applied to the player
  readMove(dt)       LOCAL.input -> how fast you want to go, crouch, run
  simulate(dt)       WORLD.step, movePlayer, other players, gliders, machines, creatures
  present(dt)        camera, sound, sky colours, HUD, drawing: reads state only
```

Below in the Archive the same split applies: `ARCHIVE.simulate` and `ARCHIVE.PRESENT`.
The world above is not stepped while you are below.

## Shared world: `WORLD`

It holds wind, weather, time of day (`WORLD.sky.hour`, `days`), gust timing,
cloud drift, the moved sand (`WORLD.sand` = SAND) and a seeded random generator
(`WORLD.seed`, `WORLD.rng`, `WORLD.rand()`).

- `WORLD.step(dt)` is the only thing that changes it during play. It advances the
  clock, weather, wind, clouds and dunes, then keeps sand off the doorways.
- `FX.hour` is a getter/setter onto `WORLD.sky.hour`, so the settings slider and
  old saves still work.
- `WORLD.save(withSand)` / `WORLD.load(data)` use plain data with the save file's
  own keys (`days, weather, wind, cloud, sand`) plus a new `world` key
  (hour, seed, rng, gusts). Saves without it still load.
- `WORLD.hash()` gives a fingerprint. Use it for the audit now, and for desync
  checks between machines later.

## Players: `class Player`

Each player has its own position, facing (yaw/pitch), feet, vertical speed, crouch,
glider flight (`fly`), slide, velocity, held item, dome state and an `input` record:
`{ix, iz, run, crouch, jump, down, lookX, lookY, cmds[]}`.

- `LOCAL` is you. `PLAYERS` lists everyone. `me` is the player being simulated
  right now (it is `LOCAL` except inside `simulatePlayer`).
- Devices only write `LOCAL.input` (`cmd('fire')` etc. queue a command).
  `applyInput(p)` turns input into changes on `p`. `COMMANDS` lists the actions.
- `simulatePlayer(p, dt)` steps a non-local player: walking, jumping, crouching
  and the surface's solids. Vehicles are left out (see below).
- `OTHERS.draw()` draws every non-local player as a simple figure.

A remote player later = a `Player` whose `input` is filled from the network
(or whose state is set directly), pushed into `PLAYERS`.

## Debug keys

- **P**: add/remove a dummy player walking a circle (radius about 3 m) in front
  of you. It runs through the same input → `applyInput` → step pipeline.
- **Shift+P**: state audit. Each step of `present()` is checked by hashing the
  world and all players before and after. A step that changes state is named in
  the console (`state audit: "<step>" changed the game state while drawing`).

## Hard to sync (still single-player)

- **Moving sand** only exists in a grid that follows the local player
  (`heightmap.follow`). Players far apart need their own regions or a
  server-side grid. It is the biggest payload too (Int16 per cell).
- **Vehicles and items**: ORNI (ornithopter), KESTREL (airship), HELD (gun/torch),
  ITEMS (inventory and loot) and the gliders (`cubes`) are modules with one rider
  or owner each, assumed to be the local player. They need an owner id and
  authority rules.
- **Creatures** (MONSTER) and a few cosmetic effects still use `Math.random`.
  The creatures will need `WORLD.rand()` or a host that owns them.
- **Clock**: `t` (frame time) is per client. The world clock (`WORLD.sky.hour`)
  is shared, but animation phases built on `t` will differ (harmless visually).
- **FX** mixes one world value (hour, `running`, `dayMin`) with personal look
  settings. Decide which settings the host owns.
- **The Archive** pauses the world above while you are below. With others on the
  surface it must keep stepping.
- **Maze**: the maze and stairwell state (`MAZE.on`) is a single global flag.

## Playing together: `NET` (PeerJS, WebRTC)

- **Host Game** (pause menu) asks the free PeerJS service for a room named
  `amber-dunes-v1-<CODE>` (5 characters, no I/O/Q/0/1) and shows the code. **Join Game** asks
  for it. PeerJS only introduces the browsers; after that they talk directly. The library
  (`unpkg.com/peerjs@1.5.4`) is fetched only when you press Host or Join.
- The host is the hub: everyone sends `{t:'p', x, z, f(feet), y(yaw), c(crouch), s(send time)}`
  15 times a second (a timer, not the frame), the host passes each on. `a:1` instead of a
  position = down in the maze or the Archive: hidden.
- Remote players are `Player`s with `remote:true` in `PLAYERS`; `simulate` skips them and
  `NET.update(dt)` places them 120 ms behind, blended between two samples (timestamps mapped
  to the local clock), so they move smoothly. `OTHERS.draw` draws them.
- World: the host sends `{t:'w', w: WORLD.save(), fx: the world settings, wind: WIND}` every
  second, with the sand every 5 s. A joiner keeps stepping clock, weather and wind in between
  (so they stay smooth) but runs no dunes (`WORLD.step` skips `dune.update` when `NET.follower`).
- A joiner's own place, world, world settings and wind are kept in memory on joining and put
  back on leaving, losing the host or the host stopping. `saveGame()` refuses while joined.
- In a shared game the pause menu does not stop the world (input is zeroed: you stand still),
  and the host's world goes on while the host is in the Archive.
- Messages: `hi` (welcome: world + sand + where the host is + slot), `w`, `p`, `left`, `end`
  (host stopped), `bye` (joiner left), `full` (4 already). Silence for 8 s = gone.
- Names and colours (v0.2.1): **Player** in the pause menu sets a name and a colour (hue, saturation,
  brightness), kept in the browser (`amberDunes.player`), not the save. They travel as `{t:'me', name, col}`;
  the host sends everyone's in `hi` (`players`) and passes changes on. The post pass has four player
  colour codes (blue over green `PCODE` = 5, 6.5, 8.5, 11): yours, then a slot 1-3 per other player.
  Others' figures are drawn in their colour with their name over their head (`#tags`); joins and leaves
  appear top left (`feedMsg`).
- The sand is only sent when it has changed (moving dunes are off for now, so after joining, rarely).
- Console: `amberDunes.debug.NET` (`host()`, `join(code)`, `leave()`, `mode`, `code`, `remotes`).

Still single-player: vehicles, items and gliders, creatures, the maze, the Archive. Sand beyond
the host's ~1.5 km grid is not shared (a joiner far from the host sees unmoved dunes there).

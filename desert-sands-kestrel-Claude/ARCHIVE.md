# EXP-000 · The Archive

A permanent underground laboratory under the shelter: museum, warehouse, laboratory and airship hangar in one.
Everything we try in Amber Dunes can live down here, side by side. You can reset it, break it on purpose, and keep it after a better version arrives.

All the code is in `index.html`. Search for `EXP-000 · THE ARCHIVE`. The backup from just before the Archive was added is `index.v41-before-archive.html`.

## Getting there

- **The hatch.** A steel floor hatch in the front right of the shelter floor, toward the doorway. Its lid lifts as you come near. Press **E** beside it to climb down.
- **The way back.** You arrive at the foot of a ladder in **00 Reception**. Look at the ladder and press **E** to climb back up. You come out beside the hatch, facing into the shelter.
- **The directory (developer).** **T** opens the Archive directory anywhere, on the surface or below. It lets you jump to any department or experiment, reset an experiment, or turn its fault on and off. **Shift+T** turns developer access off or on; the setting is remembered.
- From the browser console: `amberDunes.debug.ARCHIVE.teleport('04')`, `.reset('ENG-000')`, `.setFault('ENG-000', true)`.

## Scooters

Four electric kick scooters stand in a painted bay by the ladder in **00 Reception** (west side, under the **SCOOTERS** sign). Backup from just before: `index.v46-before-scooters.html`.

- Look at one and press **E** to step on; **E** again steps off. It stays wherever you leave it, and every time you come down the ladder the ones not in use are back in the bay.
- **W** speeds up (15 m/s, about 54 km/h), **Shift** flat out (21 m/s, about 76 km/h), **S** brakes and then backs up slowly. The scooter turns toward where you look; **A/D** steer too. **Space** hops.
- Walls stop you head-on and let you scrape along at an angle; the seam of the Long Gallery works on wheels too. The prompt shows your speed. You lean into turns, and the motor hums higher as you go faster.
- Code: search `scooters:` inside the Archive (`SCOOT` holds the speeds, `makeScooter` the model). `ARCHIVE.SCOOTERS`, `ARCHIVE.riding`, `ARCHIVE.speed` in the console.

## How it fits into the game

| Concern | How the Archive handles it |
|---|---|
| Space | Its own `THREE.Scene` (`ARCHIVE.S`). The floor sits at world height `Y = -3000`, its own coordinates are x/z as laid out below, and nothing in it touches the terrain, the heightmap or the moving sand. |
| Time | While you are below, the main loop runs `ARCHIVE.frame()` and does not step the world. Sky, wind, sand, creatures, gliders and machines are held, and carry on from the same moment when you come up. |
| Sound | World buses (`sfxBus`, `musicBus`) are muted while below (`applyVol` respects this). The Archive has its own bus with a large-hall reverb, room tone, footsteps and an occasional distant clank. |
| Drawing | `drawWorld()` hands over to `ARCHIVE.draw()`: its scene, then the usual post pass, set to black and amber with nearby outlines only. |
| Saving | `saveGame()` stores your **surface** position as `player`, plus `arc: {in, x, z, yaw, pitch}` if you were below. Loading puts you back where you were. |
| The surface | The hatch (collar, lid, a mask over the opening like the maze's stairwell) is the only thing added up there. The sand is kept off it, and the shelter, its furniture and the landscape are unchanged. |

## Layout

North is −z. The concourse runs north from Reception.

```
            (the concourse continues: see "The Long Gallery")
   z −288 ┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄  ← the seam (a faint cyan ring)
  09 sealed bay │                  │ 08 Unassigned Experimental Chamber
  07 Environmental Simulator       │ 06 Construction Laboratory
  05 Physics Laboratory            │
  03 Airship Hangar A (80×84×32 m) │ 04 Airship Hangar B (130×136×52 m)
  01 Engineering Laboratory        │ 02 Navigation Laboratory
   z 0 ─────────────── passage ─────────────
                 00 Reception (the ladder shaft, the directory board, the clock)
```

- **Concourse:** 24 m wide, 18 m high, 288 m long. Concrete ribs every 12 m, pendant lamps every 24 m, and a dashed centre line.
- **Departments:** 4 m passages lead off the concourse on both sides. Each has a big number stencilled on its far wall and a sign over its door.
- **Free room to grow:** `09` is a sealed bay in the concourse wall waiting for a department. More bays can be added anywhere along either wall (z −6 to −282). Each department's interior can also grow away from the concourse.

## Adding a department

Register it before the Archive is first built, beside the others (search `THE ARCHIVE · departments`):

```js
ARCHIVE.department({
  id:'10', name:'Acoustics Laboratory',
  side:-1,              // -1 west wall, 1 east wall
  z0:-268, z1:-284,     // its span along the concourse (keep clear of the others; a warning is logged if they overlap)
  depth:30, h:14,       // how far it goes back from the concourse, and how high
  door:{c:-276, w:8, h:7},
  lampSp:12,            // lamp grid spacing (optional), lampK: brightness (optional)
  build(a){             // furnish it. Coordinates are u (metres back from the door wall) and z
    a.bench(6,-272,3);  a.platform(18,-276,8,8,.4,'BAY 10-1');
    a.box(u0,u1,y0,y1,z0,z1); a.solid(u0,u1,z0,z1,top); a.lamp(u,y,z,{r,k});
    a.sign([{t:'TEXT',s:60,y:.5}],u,y,z,w,h,{flat:true,yaw});
    a.bay(u0,u1,z0,z1,'label'); a.mast(u,z,height); a.crane(z,y); a.catwalk(y);
    a.k.drum(...); a.k.lattice(...); a.k.ring(...);   // the raw kit, in world x/z (use a.X(u) for x)
  }});
```

To open up a sealed bay, remove its `sealed:true` entry (or reuse its `door.c`) and register a full department in that span.

## Adding an experiment

Each experiment is independent. It gets its own group inside its department, its own console (placard, a cyan **reset** button and a **fault** switch), its own sounds, hot spots and solids, and its own reset. Search `THE ARCHIVE · experiments`; `ENG-000` (the reference flywheel) is the worked example.

```js
ARCHIVE.experiment({
  id:'ENG-001', dept:'01', title:'Twin-cylinder boiler',
  console:{u:19, z:-47.5},          // where the console stands (department u, z)
  view:{u:16.8, z:-47.5},           // optional: where "go" in the directory puts you
  make(x){                          // x is the experiment's context:
    // x.g            its THREE.Group (everything in it is disposed on reset)
    // x.kit()        a new Kit; x.finish(kit) puts it in x.g
    // x.X(u)         department u -> world x;   x.Y the floor height
    // x.hot({x,y,z,r,say:()=>'E  open the valve',use:()=>{...}})   something to use with E
    // x.solid(x0,x1,z0,z1,top,stand)   something you walk round (or onto)
    // x.lamp(x,y,z,{r,k})              a light of its own
    // x.voice(x,y,z,r) -> GainNode     a sound source that fades with distance and when you are elsewhere
    // x.tone(...), x.burst(...), x.clank(v)   one-shot sounds
    // x.faulted       is the fault switch on?
    return {
      update(dt,t){},               // only called while its department is drawn
      status(){return 'IDLE'},      // shown on the placard and in the directory
      fault(on){},                  // the fault switch was flipped
      dispose(){},                  // stop oscillators etc. (the group, hot spots, solids, lamps and voices are removed for you)
    };
  }});
```

Rules of thumb:

- **Keep the old versions.** A better boiler is a new id (`ENG-002`), with its own console beside the old one. Never replace the earlier one.
- **Make reset complete.** Reset calls `dispose()`, removes everything the experiment registered, and calls `make()` again. Keep all state inside `make`'s closure, never in globals.
- **Faults are deliberate.** Implement `fault(on)` to wear, jam, leak or overload something, and show it in `status()`.
- **Physics in a moving frame** (airships you can walk on, for example) can reuse the Kestrel's pattern: a local frame, `toLocal`/`toWorld`, standing heights in local space.

## Drawing and performance

- **Zones.** Reception, the concourse, its echo and each department are separate groups. Each frame only the zone you are in and the ones visible from it are drawn: departments within about 110 m of you along the concourse, or the one you are in. Experiments only update while their department is drawn.
- **Lights.** The 16 nearest lamps in drawn zones light everything (no shadows). Lamps show as dots that stay visible far into the dark, with a stippled cone of lit dust under each.
- **Settings.** In the settings menu, **Dithering** (pattern, intensity, pixel size, dissolve) and **The Archive (below the shelter)** affect the vault. The Archive section has lamp brightness, darkness reach, ambient light, structure lines, lamp dust cones and outlines. They're read every drawn frame, so they work while paused. The other sections (sand, sky, sun and moons, lighting, weather, dust, clouds, sand layers) only control the surface.
- **Materials.** Every material lives in `ARCHIVE.MAT` (face, edge, paint, cyanFace, cyanEdge, dim). Signs are canvas textures painted white and lit like everything else. The colour codes are the world's: amber is 1, cyan is .2.

## The surprise: the Long Gallery

The concourse has no far end. Its last pillar is followed by its first. Past the faint cyan seam at z −288 the hall goes on, because it is the same hall again. Walk through the seam and you are at the beginning of the concourse with Reception behind you, as if you had just come in. (Technically: an echo of the concourse, made from the same meshes, sits beyond the seam, and crossing it moves you back 288 m. Everything is built on a 12/24 m rhythm, so the join can't be seen.)

Two smaller touches go with it. The ladder shaft rises about 180 m into darkness above Reception, though the climb down from the hatch is a few rungs. And the clock in Reception shows the surface's time, held where you left it.

# Redline Rising: Eclipse

HTML/JS top-down shooter. Can be run without dependencies. No image or audio assets; everything is drawn procedurally and synthesized at runtime. Open `Redline Rising Eclipse.html` in a browser and play.

## Controls

Desktop:
- WASD: move
- Mouse or arrow keys: aim / fire
- R: reset
- M or Escape: menu

Touch:
- Left stick: move
- Right stick: aim / fire
- RESET button: restart current map
- MENU button: pick a map, threat level, squad doctrine, or director toggle

## Current status

Playable demo. Three maps, three threat levels, two squad doctrines, an arcade score system, and an optional director.

Threat levels:
- EASY: 140 HP player, slower and weaker stalkers, score x0.6.
- NORMAL: the original balance.
- MASOCHIST: 60 HP player, faster stalkers and bullets, faster fire, longer sight, slower ammo. Killed stalkers return from a finite pool of 6. Score x3.

Doctrines:
- CLASSIC: the original soft roles.
- STRIKE TEAM: fixed roles. BREACHER has 160 HP and 20% armor. FLANKER holds a wider angle, then snaps out for quick peek shots. It uses cover when it can and a sidestep when it cannot. It drops a magenta smoke cloud when the player gets very close. OVERWATCH holds long range and fires heavy, fast rounds. When the breacher is hurt, the flanker closes in and the overwatch fires faster.

Scoring rewards kills, chains, range, close calls, and joke awards. The best score is saved in the browser.

The menu pauses the game. The director is experimental and off by default.

## Maps

Three maps: WAREHOUSE, CROSSROADS, BUNKER. Each defines its own walls, player spawn, enemy spawns, patrol points, and sweep targets. Map mode is either fixed (pick one) or random (reroll on reset).

## Enemy AI

Enemies ("Stalkers") run a simple state machine: `sweep` -> `patrol` -> `engage` / `search`, with transitions based on line-of-sight checks to the player. Pathfinding is A* over a navigation grid built from each map's wall layout, with path smoothing and periodic recalculation (faster while engaging, slower while searching/patrolling).

In STRIKE TEAM mode the three spawns get fixed roles on top of that state machine. CLASSIC leaves the state machine as it was.

Enemies share a basic comms system (`commsMessages`), broadcasting known player position to squadmates with a short delay, simulating radio callouts.

AI are not omniscient and don't automatically know what the others know (calculated separately and they have to communicate).

## Audio

All sound effects (shots, etc.) are synthesized at runtime via the Web Audio API. No audio files.

## Visuals

Screen cracks/impact decals and blood drips are procedurally generated per match.

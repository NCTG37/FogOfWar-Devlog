# Fog of War

A turn-based, hex-grid tank battle game for up to six players, being built in **Unity 6 (C#)**. It is adapted from a tabletop board game that our team designed at university.

> 🚧 **Status:** early prototype. Grid movement is in place. Combat, fog and the hot zone are next.

![Early prototype in the Unity editor](docs/prototype-editor.png)
*Early prototype in the Unity editor. Placeholder white materials; the final art and colour scheme are not applied yet.*

## The game

Players start on the six corners of a hexagonal map. On your turn you roll an eight-sided die (six faces show 2, one shows 1 and one shows 3). The result is your action points for the turn. You spend all of them moving or shooting in any of the six hex directions.

- **Hidden walls.** Walls are invisible until a tank or a shell runs into one. The wall is then revealed and stops whatever hit it.
- **Shooting.** A shell flies in a straight line until it hits a player, which eliminates them, hits a wall, or leaves the board.
- **The fog.** Every three rounds the fog closes in by one ring, from the outside of the map inward. Anyone caught in it is eliminated.
- **The hot zone.** Hold the centre zone alone for three full rounds to win. The first player to enter it gets a random one-time buff: a shield, a shell that passes through a wall, moving through a wall, or 4 action points for that turn.
- **Procedural maps.** Walls are placed at random each game, within per-ring rules that keep the map fair.

The game ends when one player is left, when the fog eliminates everyone remaining, or when someone holds the hot zone.

## What's implemented so far

| System | Details |
|---|---|
| Hex grid | Offset hex coordinates, world-to-hex conversion, cached neighbour lookup |
| Movement range | Breadth-first search over the grid with per-tile movement costs and obstacles |
| Pathing | Path reconstruction from the search result, with a path preview on the tiles |
| Selection & input | Unit and tile selection, tile highlighting, movement along the chosen path |
| Turn handling | Player-turn gating for unit actions |

The game's source code is kept in a private repository because we plan to release the game commercially. This repo is the public showcase: progress notes, screenshots and the roadmap. Follow along in the [devlog](DEVLOG.md).

## Roadmap

- [ ] Action-point dice roll and turn order for 2–6 players
- [ ] Shooting and elimination
- [ ] Hidden walls revealed on contact
- [ ] Procedural wall placement
- [ ] Fog rings closing in every three rounds
- [ ] Hot zone capture and buffs
- [ ] Menus (play, tank customisation, settings, credits)

## Tech

- Unity 6 (6000.4)
- C#
- Art: KayKit Medieval Hexagon Pack (free asset pack, licence included in the project)

## Team

- **Fahrettin Uğur Altun** ([@NCTG37](https://github.com/NCTG37)): game design (original tabletop version) and all programming in this Unity version
- **[@mertsakir](https://github.com/mertsakir)**: game design

The original tabletop game was designed by a team of four students in the Digital Game Design programme at Bahçeşehir University. Development started in Unreal Engine 5. We then moved to Unity because it gave us more hands-on control and had better learning resources for a turn-based hex game.

## Credits

The hex-grid movement system is based on the hexagonal grid tutorial series by **Sunny Valley Studio** (YouTube). I adapted it for this project.

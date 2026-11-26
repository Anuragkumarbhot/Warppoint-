# WARPPOINT

**Third-person sci-fi survival shooter · Design and technical specification**

WARPPOINT is a third-person sci-fi survival shooter set on a hostile alien world after a catastrophic warp event. The project is organized around a modular vertical slice, with desktop and mobile input considered from the beginning.

> **Repository status:** This repository currently contains the game's design and technical documentation. The v0.1 playable vertical slice is a roadmap target, not a claim that all listed systems are already implemented.

## Core gameplay loop

**Explore → Loot → Combat → Survive → Extract**

The v0.1 mission starts at a crash site. The player explores alien terrain, finds a Pulse Rifle, encounters a Xeno Stalker, collects a resource, and reaches the Warp Extraction Point.

## Vertical slice scope

- Third-person movement and camera
- Health and stamina foundation
- Pulse Rifle weapon handling
- Xeno Stalker enemy state machine: patrol, detect, chase, attack, recover, and dead
- Basic loot and resource collection
- Mission objective and extraction flow
- Minimal HUD for health, stamina, ammunition, weapon state, and objective
- Desktop and touch-equivalent mobile controls

## World landmarks

| Location | Purpose |
|---|---|
| Crash Site | Player start and first navigation landmark |
| Alien Wilderness | Main exploration and combat space |
| Research Facility | Future story and mission location |
| Warp Extraction Point | Visible destination and mission endpoint |

## Technical direction

The prototype is designed around modular systems so weapons, enemies, missions, and environments can expand without rewriting the foundation.

- Player controller and third-person camera
- Health/stamina and damage systems
- Weapon and projectile/hit-detection pipeline
- Enemy AI state machine
- Loot/resource and mission/objective systems
- Extraction, HUD/UI, and save/progression foundations
- Virtual movement stick, touch camera area, and contextual mobile actions

**Performance target:** design for a stable 30 FPS or better on supported mobile hardware, with scalable visual quality.

## Documentation

- [Game Design Document](docs/GDD.md)
- [Technical Design Document](docs/TDD.md)
- [Gameplay](docs/GAMEPLAY.md)
- [Controls](docs/CONTROLS.md)
- [World Specification](docs/WORLD.md)
- [Roadmap](docs/ROADMAP.md)

## Roadmap

| Version | Focus |
|---|---|
| v0.1 | Playable survival-shooter vertical slice |
| v0.2 | Inventory, crafting, more weapons/enemies, save progression |
| v0.3 | Research facility, larger biome, environmental storytelling |
| v0.4 | Advanced enemy behavior, upgrades, VFX/audio |
| v0.5 | Multiplayer technical prototype |
| v1.0 | Content completion, performance, mobile verification, QA |

See [docs/ROADMAP.md](docs/ROADMAP.md) for the task checklist.

## Project principles

- Teach through level design, environmental cues, and feedback before adding HUD instructions.
- Keep enemy behavior readable and combat responsive.
- Treat mobile controls as a first-class input mode.
- Keep systems modular as the game expands.

---

**WARPPOINT** · Game design and technical planning by [Anuragkumarbhot](https://github.com/Anuragkumarbhot).

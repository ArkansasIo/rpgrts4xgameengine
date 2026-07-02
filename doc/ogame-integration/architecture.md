# Architecture

## Layering

```text
RPGRTS4XGameEngine
  Editor / Mod Tools / Asset Browser
  UI Framework
  Lua Modding API
  C++ Gameplay API

RTS Simulation Engine
  ECS
  Physics
  AI
  Navigation
  Combat
  Multiplayer
  Save/Load

4X Gameplay Module
  Galaxy Generator
  Planet Simulation
  Economy
  Diplomacy
  Empire Management
  Fleet Manager
  Research
  Colonization

OGame Compatibility Layer
  Buildings
  Ships
  Defense
  Resources
  Missions
  Expeditions
  Alliances
  Messages
  Officers
  Marketplace

Platform Services
  Database
  Asset Pipeline
  Renderer
  Audio
  Networking
```

## Boundary Rules

- The engine owns process lifetime, frame timing, rendering, input, audio, networking, Lua state management, save/load, and tools.
- The 4X module owns persistent gameplay state: galaxies, systems, empires, colonies, resources, fleets, research, diplomacy, and events.
- The OGame compatibility layer owns rule translation: building costs, fleet missions, research prerequisites, combat formulas, debris, espionage, marketplace rules, and message templates.
- UI consumes module view models. It should not mutate simulation state directly.
- Lua scripts call module commands. Commands validate ownership, resources, timing, and prerequisites before changing state.

## Package Diagram

```text
+--------------------+
| Engine Core        |
| Graphics           |
| Audio              |
| Physics            |
| Input              |
| ECS                |
| Networking         |
| Lua                |
| AI                 |
| Modding            |
+---------+----------+
          |
          v
+--------------------+
| RTS Framework      |
| Unit System        |
| Squad System       |
| Building System    |
| Resource System    |
| Technology Tree    |
| Combat             |
| Diplomacy          |
+---------+----------+
          |
          v
+--------------------+
| OGame Module       |
| Galaxy             |
| Planet             |
| Moon               |
| Fleet              |
| Research           |
| Buildings          |
| Defense            |
| Missions           |
| Alliance           |
| Espionage          |
| Marketplace        |
| Officers           |
| Messages           |
+--------------------+
```

## Runtime Flow

1. Engine boots and loads module data definitions.
2. OGame module registers C++ services and Lua bindings.
3. Save/load restores galaxy, empire, planet, fleet, event, and message state.
4. Simulation ticks process production, construction, research, fleet travel, combat, diplomacy, and timed events.
5. UI presents read-only views and submits commands.
6. Commands produce events, state deltas, logs, and network replication messages.


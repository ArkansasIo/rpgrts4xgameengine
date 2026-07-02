# Roadmap

## Phase 1: Design Contract

- Add module documentation and diagrams.
- Define C++ ownership boundaries.
- Define Lua command/query surface.
- Define deterministic simulation requirements.
- Decide save format for galaxy, empire, planet, fleet, event, and message state.

## Phase 2: Data-Only Prototype

- Add data definitions for resources, buildings, ships, defense, research, and missions.
- Implement formula evaluation for costs, production, travel time, fuel, and build time.
- Add validation tests for OGame-style prerequisite chains.

## Phase 3: Core Simulation

- Implement galaxy, sector, solar system, planet, moon, empire, and colony state.
- Implement resource production and storage.
- Implement construction, shipyard, defense, and research queues.
- Implement fleet launch, travel, arrival, recall, and return.

## Phase 4: Combat And Events

- Implement deterministic battle resolution.
- Implement rapid fire, shields, armor, debris, moon chance, and combat reports.
- Implement espionage, expeditions, harvesting, ACS, and patrol missions.
- Add event log and message persistence.

## Phase 5: UI And Tooling

- Build galaxy map, planet view, fleet manager, research, construction, diplomacy, alliance, marketplace, and event log screens.
- Add editor support for galaxy seeds, balancing tables, mission rules, and localization.
- Add import tools for compatible data where licensing permits.

## Phase 6: Multiplayer And Persistence

- Wire command replication through the engine network layer.
- Add authoritative server validation.
- Add save migration and versioned schema support.
- Add replay support using deterministic command logs.

## Acceptance Criteria

- `spring.exe` can load the module and start a galaxy.
- A player can create an empire, colonize a planet, generate resources, build structures, research technologies, launch fleets, resolve combat, and receive reports.
- Simulation results are deterministic across two machines given the same seed and command log.
- Lua mods can add or override buildings, ships, missions, and balancing formulas without changing engine source.


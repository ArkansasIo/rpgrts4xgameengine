# Lua API

The Lua API should expose commands and read-only queries. Direct mutation of module state should stay in C++ so validation, replication, and save/load remain consistent.

## Namespaces

```lua
ogame.galaxy
ogame.empire
ogame.planet
ogame.fleet
ogame.research
ogame.economy
ogame.diplomacy
ogame.combat
ogame.messages
```

## Queries

```lua
local empire = ogame.empire.get(empireId)
local planets = ogame.empire.planets(empireId)
local planet = ogame.planet.get(planetId)
local queue = ogame.planet.construction_queue(planetId)
local fleets = ogame.fleet.in_flight(empireId)
local tech = ogame.research.levels(empireId)
```

## Commands

```lua
ogame.planet.enqueue_building({
  empire = empireId,
  planet = planetId,
  building = "metal_mine",
  level = 12,
})

ogame.research.start({
  empire = empireId,
  topic = "hyperspace",
})

ogame.fleet.launch({
  empire = empireId,
  origin = planetId,
  destination = targetCoordinates,
  mission = "attack",
  ships = {
    light_fighter = 100,
    cruiser = 15,
  },
  cargo = {
    metal = 0,
    crystal = 0,
    deuterium = 0,
  },
})
```

## Command Result Shape

```lua
{
  ok = true,
  event_id = "evt_000001",
  state_version = 42,
}
```

Failed commands should return structured errors:

```lua
{
  ok = false,
  code = "insufficient_resources",
  message = "Not enough crystal to start hyperspace research.",
  details = {
    required = 40000,
    available = 12500,
  },
}
```

## Data Definition Files

Rules should be loaded from data files so mods can override them:

```text
Game/OGame/Data/buildings.lua
Game/OGame/Data/ships.lua
Game/OGame/Data/defense.lua
Game/OGame/Data/research.lua
Game/OGame/Data/missions.lua
Game/OGame/Data/combat.lua
```

Each definition should include id, display name, prerequisites, base cost, cost growth, build time formula, effects, and localization keys.


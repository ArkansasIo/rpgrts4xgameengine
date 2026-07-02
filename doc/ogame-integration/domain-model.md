# Domain Model

## Main Class Diagram

```text
GameEngine
|-- Engine
|   |-- Renderer
|   |-- Physics
|   |-- Audio
|   |-- Input
|   |-- ECS
|   |-- Network
|   `-- LuaSystem
|
|-- GameSimulation
|   |-- Galaxy
|   |-- Empire
|   |-- Planet
|   |-- Fleet
|   |-- Combat
|   |-- Research
|   |-- Economy
|   `-- Diplomacy
|
`-- UIManager
    |-- GalaxyMap
    |-- PlanetView
    |-- FleetWindow
    |-- ResearchWindow
    |-- DiplomacyWindow
    |-- Marketplace
    |-- AllianceWindow
    `-- EventLog
```

## Galaxy

```text
Galaxy
  + GenerateGalaxy(seed, options)
  + LoadGalaxy(save)
  + SaveGalaxy()
  + FindSystem(coordinates)

Sector
  id
  position

SolarSystem
  sun
  planets[]
  ownerInfluence[]

Planet
  buildings
  defense
  population
  resources
  shipyard
  researchContributions
  surface
  owner
```

## Empire

```text
Empire
  leader
  government
  treasury
  researchTree
  fleetManager
  colonies
  diplomacy
  trade
  espionage
  military
```

## Fleet

```text
Fleet
  owner
  ships[]
  cargo
  fuel
  mission
  origin
  destination
  departureTime
  arrivalTime
  combatPower

Mission
  Attack
  Transport
  Colonize
  Deploy
  Harvest
  Espionage
  ACS
  Expedition
  Patrol
```

## Research

```text
ResearchTree
  energy
  laser
  ion
  hyperspace
  weapons
  shield
  armor
  warpDrive
  quantumDrive
  ai
  nanotechnology
  terraforming
```

## Resources

```text
ResourceManager
  metal
  crystal
  deuterium
  darkMatter
  credits
  influence
  food
  energy

Planet
  Mine
  Reactor
  Refinery
```

## Combat

```text
CombatManager
  + ResolveBattle(attackerFleet, defenderState, ruleset)

BattleSimulator
  round
  rapidFire
  shield
  armor
  damage
  debris
  moonChance
```

Combat should be deterministic for multiplayer and replay support. All random values need to come from an engine-provided seeded RNG.


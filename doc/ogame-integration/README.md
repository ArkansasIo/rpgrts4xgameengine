# RPGRTS4X OGame Integration

This package describes how to merge OGame-style 4X browser-game mechanics into the engine without embedding the original PHP application directly into the C++ runtime.

The integration model is:

- Keep the engine reusable.
- Treat OGame mechanics as a gameplay module.
- Port rules and data into C++/Lua systems.
- Use existing engine services for simulation, rendering, UI, networking, persistence, assets, and tooling.

## Documents

- [Architecture](architecture.md): layers, ownership, and runtime boundaries.
- [Domain Model](domain-model.md): galaxy, empire, fleet, economy, research, combat, and diplomacy types.
- [Lua API](lua-api.md): script-facing gameplay API shape.
- [Roadmap](roadmap.md): practical implementation phases.

## Recommended Module Layout

```text
Game/
  OGame/
    Galaxy/
    Planet/
    Empire/
    Fleet/
    Combat/
    Economy/
    Research/
    Diplomacy/
    Data/
    Lua/
    UI/
```

The module should consume engine services through narrow interfaces instead of depending on renderer, networking, or storage internals.


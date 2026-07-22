# Design Notes

This file is a living document for early design decisions and experiments.

Ideas and constraints
- Core loop: place towers between path segments; enemies follow path to reach base; towers consume currency to build/upgrade.
- Targeting strategies: nearest to exit, highest HP, lowest HP, highest DPS, flying-only, ground-only.
- Data-driven prototypes: towers/enemies/waves defined in JSON/YAML so gameplay can be tuned without code changes.

Prototype experiments
- Prototype 1: single path, grid-based placement, 1 tower, 1 enemy type.
- Prototype 2: add projectiles and collision calculations; test performance with many projectiles.

File formats
- /levels/*.json — list of waves and path waypoints
- /data/towers/*.json — tower stats and upgrade paths

Notes for future
- Keep the core game loop engine-agnostic where possible (separate pure logic from rendering/input).
- Favor deterministic simulation for easier testing.

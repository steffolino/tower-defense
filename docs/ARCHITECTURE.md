# Architecture (high-level)

Layers
- Engine layer
  - Main loop / framework glue (engine-dependent)
  - Rendering, input, time
- Core systems
  - Wave manager / spawner
  - Pathfinding (grid or navmesh)
  - Collision / projectile system
  - Game state manager (lives, currency)
- Gameplay modules
  - Towers module: tower base class, behaviors, targeting strategies
  - Enemies module: enemy types, stats, death effects
  - UI module: HUD, menus, debug overlay
  - Level data: declarative JSON/YAML for waves, paths, placements
- Data & assets
  - Asset pipeline (source -> runtime)
  - Versioning for art/audio
- Tools
  - Level editor (optional)
  - Export scripts to pack assets

Data formats
- Level definition (example YAML/JSON)
- Tower/enemy prototypes (data-driven, not hard-coded)
- Save format (simple JSON for player progress)

Testing
- Unit tests for core logic (economy, wave progression, targeting)
- Integration tests for pathfinding and wave systems

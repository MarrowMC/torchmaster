# Torchmaster (Unofficial Marrow Port)

Unofficial [Marrow](https://marrowmc.com) port of [Xalcon/TorchMaster](https://github.com/Xalcon/TorchMaster) (MIT, `v21.1.14`, commit `a11226c866bf4e9f0695621db5971418dffe3014`), written in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with Xalcon.

## Status

**In progress (blocked on Marrow core primitives; not yet tagged `v0.0.1`).**

See [`PARITY.md`](PARITY.md) for the full feature-by-feature matrix.

### Working and live-verified on Minecraft `26.4.1`
- **Mega Torch (`torchmaster:megatorch`)** and **Dread Lamp (`torchmaster:dreadlamp`)**: exact `VoxelShape`s, light level `15`, map colors, transparent Dread Lamp glass, `SimpleWaterloggedBlock` waterlogging and draining with buckets, per-dimension SoA registry, and rate-limited stale-torch self-healing.
- **Volume Range Display GUI & 3D Overlay**: right-click a Mega Torch or Dread Lamp to toggle its per-client, per-dimension 3D scrolling forcefield boundary and 1x1x1 marker cube, and cycle through all 12 upstream colors.
- **Feral Flare Lantern (`torchmaster:feral_flare_lantern`)**: 6-way face-attached `multipart` stand (floor, wall, ceiling), gradual placement of real `invisible_light` blocks in dark spaces respecting radius, tick rate, minimum block light, `WORLD_SURFACE + 4`, build-height bounds, hardcap (`0` disables), and optional line of sight (`COLLIDER` + fluids), plus right-click GUI with server-authoritative `NetC2s` toggle, 100-tick cooldown, and cleanup on break (preserving lights also tracked by another lantern).
- **Invisible Light (`torchmaster:invisible_light`)**: light level `15`, invisible, non-colliding, non-selectable (`Shapes.empty()`), replaceable by blocks and fluids, zero drop, hidden from the creative tab.
- **Frozen Pearl (`torchmaster:frozen_pearl`)**: right-click to clear all `invisible_light` blocks in `[-15..=15]^3` around the player and play `minecraft:block.lava.extinguish` (clean-room 16x16 texture).
- **Persistence**: checksummed `TMS1` v1 world save blob (`xxh64`), fail-closed on corruption or truncation, zero persisted UI state.
- **Recipes, tags, loot tables, creative tab, and 12 locales**: migrated to Minecraft `26.4.1`.
- **Commands**: `/torchmaster torchdump`, `/torchmaster entitydump`, and `/torchmaster try_setup_siege` enforcing `perm_level >= 2`.
- **Zero-allocation spawn evaluator**: `evaluate_spawn_event` (all 19 `EntitySpawnReason` and 8 `MobCategory` variants, `+`/`-` overrides, `blockOnlyNaturalSpawns`, `blockVillageSieges`, `aggressiveSpawnChecks`, phantoms, patrols, and village sieges) guarded by `@budget(max_heap_allocs: 0)` and ready to wire once `HOOK_ENTITY_SPAWN` lands.

### Awaiting Marrow core primitives
- `HOOK_ENTITY_SPAWN` (live spawn cancellation for Mega Torch and Dread Lamp)
- `Data.entity_type_categories` (automatic `MobCategory` filter population and full `/torchmaster entitydump`)
- `BLK_AIR` (`isAir()` / `RenderShape.INVISIBLE` on `invisible_light`) and `MarrowBlock.onPlace` (non-player `/setblock` registration)
- `GPU_MAT_VFX_XRAY` (see-through-blocks 1x1x1 torch-location marker)
- Non-reflective `VillageSiege` trigger for `/torchmaster try_setup_siege`
- Shared core pillars: `HOOK_ITEM_TOOLTIP`, Brigadier command registration, `WorldWrite.spawn_particle` (flame/smoke), `WorldWrite.send_player_message`, and `BlockDef` `BlockSoundSet` (`WOOD`, `LANTERN`)

## License

- Port code and clean-room replacements: [MIT](LICENSE) (`Copyright (c) 2026 MarrowMC contributors`).
- Upstream Torchmaster assets and design: [MIT](LICENSE-UPSTREAM) (`Copyright (c) 2024 Xalcon`).
- Full provenance and exclusions: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

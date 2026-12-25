# Torchmaster (Unofficial Marrow Port)

![Torchmaster showcase at dusk on Minecraft 26.4.1](docs/cover.webp)

Unofficial [Marrow](https://marrowmc.com) port of [Xalcon/TorchMaster](https://github.com/Xalcon/TorchMaster) (MIT, `v21.1.14`, commit `a11226c866bf4e9f0695621db5971418dffe3014`), written in Blood for standalone vanilla Minecraft `26.4.1`.

> Not made by, endorsed by, or affiliated with Xalcon or Mojang/Microsoft.

## Features

- **Mega Torch (`torchmaster:megatorch`)**: Blocks hostile mob spawns (`!isFriendly()`, plus `+`/`-` entity overrides) inside a configurable cubic radius (default `64` blocks in each direction). Covers natural spawns, chunk generation, phantoms (checked at the target player's position), patrols, village sieges, and optionally spawners/reinforcements when `blockOnlyNaturalSpawns` is `false`. Intentional spawns such as spawn eggs are always allowed. Emits light `15`, ambient flame and smoke particles, uses wood block sounds, and supports bucket waterlogging.
- **Dread Lamp (`torchmaster:dreadlamp`)**: Blocks passive and ambient mob spawns (`cat != MISC && isFriendly()`, such as bats, squid, and animals, plus `+`/`-` overrides) inside a configurable cubic radius (default `64` blocks). Features transparent cutout glass, ambient flame and smoke particles inside the cage, wood block sounds, and bucket waterlogging.
- **Volume Range Display & 3D X-Ray Overlay**: Right-click any Mega Torch or Dread Lamp to open the native dark-slate range screen, toggle a per-client, per-dimension scrolling 3D forcefield boundary, and cycle through all 12 upstream colors. The 1x1x1 torch-location marker renders through solid walls so you can spot hidden torches.
- **Feral Flare Lantern (`torchmaster:feral_flare_lantern`)**: 6-way face-attached `multipart` stand (floor, wall, ceiling) with lantern block sounds. Gradually places invisible light blocks in dark spaces respecting radius, tick rate, minimum block light, `WORLD_SURFACE + 4`, build-height bounds, hardcap (`0` disables), and optional line of sight (`COLLIDER` + fluids). Right-click to toggle line of sight in a classic light-stone screen (server-authoritative, 100-tick cooldown, clears and rebuilds child lights). Breaking a lantern cleans up its child lights while keeping lights also tracked by another lantern.
- **Invisible Light (`torchmaster:invisible_light`)**: Light level `15`, invisible, non-colliding, non-selectable, replaceable by blocks and fluids, zero drop, hidden from the creative tab, and preserved inside all-air chunk sections (matching vanilla `Blocks.LIGHT`).
- **Frozen Pearl (`torchmaster:frozen_pearl`)**: Reusable item (matching upstream `v21.1.14`). Right-click to clear all `invisible_light` blocks in `[-15..=15]^3` around you and play `minecraft:block.lava.extinguish`. Uses an original clean-room 16x16 texture.
- **Tooltips, Recipes, Tags, & Locales**: Localized hover tooltips on all 4 items (gated by `beginnerTooltips`), dedicated `Torchmaster` creative tab, 4 shaped crafting recipes, 7 `c:*` conventional item tags, mineable axe/pickaxe tags, loot tables, and all 12 upstream locales.
- **Persistence & Self-Healing**: Checksummed `TMS1` v1 world save blob (`xxh64`) that fails closed on corruption or truncation. Non-player placement (`/setblock`, `/fill`, structures) auto-registers, and removed torches or lanterns are pruned automatically.

## Commands

Registered through Brigadier with permission level `2` (op-only; supports tab completion and `/execute as @p run ...`):

- `/torchmaster torchdump`: Logs all registered Mega Torches and Dread Lamps per dimension, plus Feral Flare Lantern, child-light, and cancelled-spawn counts.
- `/torchmaster entitydump`: Logs all registered `ENTITY_TYPE` IDs alongside the active Dread Lamp and Mega Torch filter lists (chunked to fit Marrow's per-second log-line budget).
- `/torchmaster try_setup_siege`: Documented `n/a` (core ABI boundary). Upstream triggers vanilla's private `VillageSiege.State` state machine through reflection; Marrow keeps that internal state machine out of the SDK v3 ABI, so this debug-only subcommand prints an informative message to op callers. Automatic village siege spawn blocking still works.

## Configuration

All 15 upstream options are read under `torchmaster.<key>` and reload live on config reload (see [`PARITY.md`](PARITY.md) for exact ranges and defaults):

- `beginnerTooltips` (`true`), `blockOnlyNaturalSpawns` (`true`), `blockVillageSieges` (`true`), `aggressiveSpawnChecks` (`false`), `lycanitesMobsBlockAll` (`true`, legacy no-op), `enableDebugLogging` (`false`)
- `megaTorchRadius` (`64`), `dreadLampRadius` (`64`)
- `feralFlareRadius` (`16`), `feralFlareTickRate` (`5`), `feralFlareMinLightLevel` (`10`), `feralFlareLanternLightCountHardcap` (`255`), `frozenPearlDurability` (`1024`, unused in upstream `v21.1.14`)
- `megaTorchEntityBlockListOverrides` (`[]`), `dreadLampEntityBlockListOverrides` (`[]`) using exact `[+-]<namespace>:<path>` entries (for example `["-minecraft:zombie", "+minecraft:pig"]`)

## Compatibility & Verification

- **Minecraft:** `26.4.1` (standalone vanilla, no Forge/NeoForge/Fabric/Quilt).
- **Marrow:** `sdk: "^0.3.7"` (requires Marrow `v0.3.8+` / post-`v0.3.7` runtime `42f2c509+`, `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`).
- **Parity matrix:** [`PARITY.md`](PARITY.md) (`58` `done`, `1` documented `n/a`).
- **Tests:** `12/12` `marrow test` unit and `SimHost` tests; `706/706` live E2E checks across `tests/e2e/01_smoke.json` (`366/366`, including save/quit/relaunch), `02_ultrawide.json` (`101/101` at `3440x1440`), `03_spawn_blocking.json` (`221/221`), and `04_nonop.json` (`18/18`).

## License

- Port code and clean-room replacements: [MIT](LICENSE) (`Copyright (c) 2026 MarrowMC contributors`).
- Upstream Torchmaster assets and design: [MIT](LICENSE-UPSTREAM) (`Copyright (c) 2024 Xalcon`).
- Full provenance and exclusions: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

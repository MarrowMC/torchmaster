# Changelog

All notable changes to the unofficial Marrow port of Torchmaster are documented here.

## 2026-12-25 v0.0.1

### Highlights

- **Live Mob Spawn Blocking**: You can now place a Mega Torch or Dread Lamp to block hostile or passive/ambient mob spawns in a configurable cubic radius on standalone Minecraft `26.4.1`, with live `+`/`-` entity overrides and optional spawner blocking via `torchmaster.blockOnlyNaturalSpawns`. ([#1](https://github.com/MarrowMC/torchmaster/pull/1))
- **3D Range Overlay With X-Ray Marker**: Right-click any Mega Torch or Dread Lamp to toggle its scrolling 3D forcefield boundary, cycle through 12 colors, and spot the 1x1x1 torch marker directly through solid walls. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9), [#1](https://github.com/MarrowMC/torchmaster/pull/1))
- **Feral Flare Lantern & Frozen Pearl**: Light up large dark rooms with replaceable, non-selectable invisible light blocks, toggle line-of-sight placement from the lantern's right-click screen, and clear residual lights in a `31x31x31` cube with the reusable Frozen Pearl. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9), [#1](https://github.com/MarrowMC/torchmaster/pull/1))
- **Brigadier `/torchmaster` Commands**: Operators (`perm_level >= 2`) get tab completion, `/execute` compatibility, and localized chat feedback for `/torchmaster torchdump` and `/torchmaster entitydump`, while non-op players are denied. ([#1](https://github.com/MarrowMC/torchmaster/pull/1))

### Core & Runtime

#### Improvements

- Added the initial unofficial Marrow port of [Xalcon/TorchMaster](https://github.com/Xalcon/TorchMaster) `v21.1.14` (`a11226c8`, MIT) written in Blood for standalone vanilla Minecraft `26.4.1` (not made by, endorsed by, or affiliated with Xalcon). ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9))
- Wired `HOOK_ENTITY_SPAWN` and `Data.entity_type_categories` for zero-allocation SoA spawn blocking across natural spawns, chunk generation, phantoms (at the target player's position), patrols, village sieges, and spawners/reinforcements when `blockOnlyNaturalSpawns` is `false`, while always allowing intentional spawns such as spawn eggs. ([#1](https://github.com/MarrowMC/torchmaster/pull/1))
- Added `torchmaster:megatorch`, `torchmaster:dreadlamp`, `torchmaster:feral_flare_lantern` (6-way `multipart` stand), `torchmaster:invisible_light` (`BLK_AIR`, preserved in all-air chunk sections, replaceable, non-selectable, zero drop), and `torchmaster:frozen_pearl` (reusable, clean-room 16x16 texture). ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9), [#1](https://github.com/MarrowMC/torchmaster/pull/1))
- Added non-player `onPlace` auto-registration (for `/setblock`, `/fill`, and structures), bucket waterlogging for Mega Torch and Dread Lamp, wood and lantern block sound groups, and checksummed `TMS1` v1 (`xxh64`) world persistence with fail-closed decoding. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9), [#1](https://github.com/MarrowMC/torchmaster/pull/1))
- Added all 15 `torchmaster.*` config options with live reload, 4 shaped crafting recipes, 7 `c:*` item tags, mineable axe/pickaxe tags, 4 block loot tables, the `Torchmaster` creative tab, and all 12 upstream locales. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9))
- Registered declarative Brigadier `/torchmaster` (`torchdump`, `entitydump`, `try_setup_siege`) at `perm_level: 2` with localized chat replies via `WorldWrite.send_player_message` and chunked log output so all 163 entity IDs and both filter registries print without rate-limit truncation. `/torchmaster try_setup_siege` returns an informative message because vanilla's private `VillageSiege.State` state machine stays outside the Marrow SDK v3 ABI; automatic village siege blocking remains active. ([#1](https://github.com/MarrowMC/torchmaster/pull/1))

#### Bug fixes

- Fixed upstream's empty `torchdump` listing so `/torchmaster torchdump` prints every registered blocking light per dimension along with lantern, child-light, and cancelled-spawn counts. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9))
- Fixed upstream's `feralFlareLanternLightCountHardcap` off-by-one check (`>=` instead of `>`) so `0` cleanly disables new light placement, and fixed stale-torch cleanup so removed torches and lanterns are actually pruned. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9))
- Added missing `torchmaster.command.torch_dump.completed`, `torchmaster.command.entity_dump.completed`, and `itemGroup.torchmaster.torchmaster` translation key aliases across locales. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9))

### Renderer

#### Improvements

- Added the per-client, per-dimension 3D scrolling forcefield overlay (12 colors, clean-room 16x16 tile) and depth-test-disabled 1x1x1 X-Ray torch marker (`GPU_MAT_VFX_XRAY` and `BEAM_NO_DEPTH`). ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9), [#1](https://github.com/MarrowMC/torchmaster/pull/1))
- Added native `kit_vanilla` 9-slice screens for the Volume Range Display (dark slate) and Feral Flare Lantern line-of-sight toggle (classic light stone, Eye of Ender icon, server-authoritative `NetC2s` toggle, button click sounds), plus localized hover tooltips on all 4 items gated by `beginnerTooltips`. ([`837ad23`](https://github.com/MarrowMC/torchmaster/commit/837ad23ee2b9a1f2e542db2e6836526815d863a9), [#1](https://github.com/MarrowMC/torchmaster/pull/1))
- Added ambient `minecraft:flame` and `minecraft:smoke` particles on Mega Torch and inside Dread Lamp within 32 blocks of a player. ([#1](https://github.com/MarrowMC/torchmaster/pull/1))

### Compatibility

- Requires standalone Minecraft `26.4.1` and Marrow `v0.3.8+` (post-`v0.3.7` runtime `42f2c509+`, `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`).

**Full Changelog**: https://github.com/MarrowMC/torchmaster/commits/v0.0.1

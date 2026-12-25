# Torchmaster Parity Manifest (`PARITY.md`)

- **Mod ID / namespace:** `torchmaster`
- **Upstream repository:** `https://github.com/Xalcon/TorchMaster` (MIT, `Copyright (c) 2024 Xalcon`)
- **Primary pinned ref:** `mc/1.21.1` (default branch, `v21.1.14`), commit `a11226c866bf4e9f0695621db5971418dffe3014` (2026-10-13)
- **Secondary reference ref:** `mc/1.21.11`, commit `e1d5fb173c13048ff1cb7fc346c779d147d5a331` (2026-01-18) for `PatrolSpawner`, `EntitySpawnReason`, and `1.21.2+` recipe/item-def format
- **Target Minecraft:** `26.4.1` (standalone vanilla + Marrow `snap-83aa8ee9`, `SDK_SCHEMA_HASH = 0x5FFF3E4893EE68DA`)
- **Overall status:** **Working slice complete and live-verified; blocked on Marrow core primitives (not yet released as `v0.0.1`).**

## 1. Blocks (4 / 4 registered)

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `BLK-MT-DEF` | `torchmaster:megatorch` | `strength(1.0, 1.0)`, light `15`, `MapColor.COLOR_YELLOW` (`0xE5E533`), `box(6,0,6,10,16,10)`, no required tool, axe-mineable, `WATERLOGGED` default `false`, `SimpleWaterloggedBlock`, `propagatesSkylightDown = true` | `done` | Live-verified placement, `waterlogged: false -> true -> false` via buckets. |
| `BLK-MT-SPAWN` | Mega Torch spawn blocking | Blocks `!isFriendly()` (+ overrides) in cubic `[x-r, x+r+1]^3` (default `r=64`) | `blocked:TM-GAP-01` | Zero-alloc SoA evaluator (`evaluate_spawn_event`) implemented & unit-tested; awaits `HOOK_ENTITY_SPAWN`. |
| `BLK-MT-PARTICLE` | Mega Torch `animateTick` | `minecraft:smoke` + `minecraft:flame` at `(x+0.5, y+1.0, z+0.5)` | `blocked:TM-REF-D1` | `flame_offset` ready; awaits Pillar D `spawn_particle` / ambient block particles. |
| `BLK-MT-SOUND` | Mega Torch sound group | `BlockSoundSets.WOOD` | `blocked:TM-REF-E` | Awaits Pillar E `BlockDef` `BlockSoundSet`. |
| `BLK-MT-ONPLACE` | Mega Torch non-player `onPlace` | Registers when placed via `/setblock`, `/fill`, structure, or piston | `blocked:TM-GAP-03` | Player placement (`setPlacedBy`) and right-click register; awaits `MarrowBlock.onPlace` event. |
| `BLK-DL-DEF` | `torchmaster:dreadlamp` | `strength(1.0, 1.0)`, light `15`, `MapColor.COLOR_BLACK` (`0x191919`), `box(1,1,1,15,15,15)`, no required tool, pickaxe-mineable, cutout glass, `WATERLOGGED` default `false`, `SimpleWaterloggedBlock` | `done` | Live-verified placement and transparent inner glass panes on `26.4.1`. |
| `BLK-DL-SPAWN` | Dread Lamp spawn blocking | Blocks `cat != MISC && isFriendly()` (+ overrides) in cubic `[x-r, x+r+1]^3` (default `r=64`); does not block village sieges | `blocked:TM-GAP-01` | Zero-alloc SoA evaluator implemented & unit-tested; awaits `HOOK_ENTITY_SPAWN`. |
| `BLK-DL-PARTICLE` | Dread Lamp `animateTick` | `minecraft:smoke` + `minecraft:flame` at `(x+0.5, y+0.3, z+0.5)` | `blocked:TM-REF-D1` | `flame_offset` ready; awaits Pillar D. |
| `BLK-DL-SOUND` | Dread Lamp sound group | `BlockSoundSets.WOOD` | `blocked:TM-REF-E` | Awaits Pillar E. |
| `BLK-DL-ONPLACE` | Dread Lamp non-player `onPlace` | Registers when placed via `/setblock`, `/fill`, structure, or piston | `blocked:TM-GAP-03` | Awaits `MarrowBlock.onPlace` event. |
| `BLK-FL-DEF` | `torchmaster:feral_flare_lantern` | `strength(1.0, 1.0)`, light `15`, `MapColor.COLOR_YELLOW`, `box(4,0,4,12,16,12)`, pickaxe-mineable, 6-way `facing = clickedFace.getOpposite()`, immovable by pistons (`EntityBlock`) | `done` | `STATE_FACING_6` + `BLK_FACE_CLICKED`, non-tickless (`IMMOVEABLE`). Live-verified floor/wall/ceiling `multipart` stand. |
| `BLK-FL-TICK` | Feral Flare Lantern logic | Random sample `(r - nextInt(2r)) + pos`, `WORLD_SURFACE + 4` cap, build-height clamp, `is_loaded`, `block_light < minLight`, optional LoS raycast (`COLLIDER` + `FLUID.ANY`), hardcap (`>=`, so `0` disables), gradual `checkNextChildLight`, 100-tick cooldown + clear on LoS toggle, cleanup on break (preserving lights also tracked by another lantern) | `done` | Live-verified lighting a sealed 23x7x23 dark chamber and clearing on LoS toggle & break; unit-tested LoS wall blocking, cooldown, hardcap, `minLight`, and shared ownership. |
| `BLK-FL-SOUND` | Feral Flare Lantern sound group | `BlockSoundSets.LANTERN` | `blocked:TM-REF-E` | Awaits Pillar E. |
| `BLK-FL-ONPLACE` | Feral Flare Lantern non-player `onPlace` | Registers when placed via `/setblock` / structure | `blocked:TM-GAP-03` | Awaits `MarrowBlock.onPlace` event. |
| `BLK-IL-DEF` | `torchmaster:invisible_light` | Light `15`, non-colliding, non-selectable (`Shapes.empty()`), replaceable by blocks and fluids, invisible, no item, not in creative tab, zero drop | `done` | Live-verified light emission, invisibility, and real right-click replacement with cobblestone. |
| `BLK-IL-AIR` | Invisible Light `isAir()` / `RenderShape.INVISIBLE` | `AirBlock` + `Properties.air()`, `noLootTable()`, `noSound()` | `blocked:TM-GAP-03` | Awaits `BLK_AIR` with `ChunkIngest` preservation of `MarrowBlockRef` IDs. |

*(Note: `terrain_lighter` is not present in upstream `mc/1.21.1` or `mc/1.21.11`.)*

## 2. Items & Creative Tab (4 / 4 items, 1 / 1 tab)

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `ITM-BLOCKS` | `megatorch`, `dreadlamp`, `feral_flare_lantern` | `BlockItem`, max stack `64`, common rarity | `done` | Paired via `MCNT` ID match and `ITEM_BLOCK_ITEM`. |
| `ITM-PEARL` | `torchmaster:frozen_pearl` | Max stack `64`, reusable (not consumed in upstream `v21.1.14`), `use()` clears `invisible_light` in `[-15..=15]^3` around `player.blockPosition()`, plays `minecraft:block.lava.extinguish` (`BLOCKS`, vol `0.7`, pitch `0.6`) | `done` | Live-verified exact `+15` cleared / `+16` preserved and dark room going pitch black. Clean-room 16x16 texture replaces upstream's Mojang-derived recolor. |
| `TAB-MAIN` | `torchmaster:torchmaster` | Title `itemGroup.torchmaster`, icon `torchmaster:megatorch`, 4 items (excludes `invisible_light`) | `done` | Linked by `id_hash`; live-verified on creative page `2 / 2`. |
| `TIP-ALL` | Item hover tooltips | `*.tooltip` translatable line on all 4 items | `blocked:TM-REF-B` | `tooltip_key_for_item` ready; awaits Pillar B `HOOK_ITEM_TOOLTIP`. |

## 3. Spawn Interception & Entity Filters

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `SPAWN-REASONS` | `EntitySpawnReason` mapping | All 19 `26.4.1` ordinals (`is_intentional_spawn`, `is_natural_spawn`) | `done` | Unit-tested in `tests.blood`. |
| `SPAWN-PHANTOM` | `PhantomSpawner` insomnia | Evaluated at target player's position with `minecraft:phantom` | `blocked:TM-GAP-01` | Logic done; awaits `HOOK_ENTITY_SPAWN` (`SPAWN_KIND_PHANTOM`). |
| `SPAWN-PATROL` | `PatrolSpawner` (`mc/1.21.11`) | Evaluated at `pos.getBottomCenter()` | `blocked:TM-GAP-01` | Logic done; awaits `HOOK_ENTITY_SPAWN` (`SPAWN_KIND_PATROL`). |
| `SPAWN-SIEGE` | `VillageSiege` | Blocked by Mega Torch only when `blockVillageSieges = true` | `blocked:TM-GAP-01` | Logic done; awaits `HOOK_ENTITY_SPAWN` (`SPAWN_KIND_VILLAGE_SIEGE`). |
| `SPAWN-CHUNKGEN` | Chunk-gen spawning | Blocked when `CHUNK_GENERATION` | `blocked:TM-GAP-01` | Logic done; awaits `HOOK_ENTITY_SPAWN`. |
| `SPAWN-SPAWNER` | `BaseSpawner` / `SpawnUtil` / `Zombie` reinforcement | Blocked when `blockOnlyNaturalSpawns = false` | `blocked:TM-GAP-01` | Logic done; awaits `HOOK_ENTITY_SPAWN`. |
| `FILT-MT` | `MegaTorchFilterRegistry` | `!cat.isFriendly()` + `+`/`-` overrides (`[+-][a-z0-9_-]+:[a-z0-9_-]+`, validated against `ENTITY_TYPE`) | `blocked:TM-GAP-02` | Override parser, registry-ID validation, and O(log N) zero-alloc lookup done; awaits `Data.entity_type_categories`. |
| `FILT-DL` | `DreadLampFilterRegistry` | `cat != MISC && cat.isFriendly()` + `+`/`-` overrides | `blocked:TM-GAP-02` | Same as `FILT-MT`. |

## 4. Recipes, Tags, Loot Tables, Advancements, Worldgen

| ID | Surface | Count | Status | Notes |
| --- | --- | --- | --- | --- |
| `REC-ALL` | Shaped crafting recipes | 4 / 4 | `done` | `megatorch`, `dreadlamp`, `feral_flare_lantern`, `frozen_pearl` migrated to `26.4.1` `data/torchmaster/recipe/`; all 4 verified via `/recipe give`. |
| `TAG-MINE` | Mineable block tags | 2 / 2 | `done` | Migrated from plural `tags/blocks/` to singular `data/minecraft/tags/block/mineable/{axe,pickaxe}.json`. |
| `TAG-C` | Conventional `c:*` item tags | 7 / 7 | `done` | `gems/diamond`, `storage_blocks/gold`, `dyes/black`, `ingots/gold`, `dusts/glowstone`, `glass_panes`, `glass_blocks` (`replace: false`). |
| `LOOT-ALL` | Block loot tables | 4 / 4 | `done` | Self-drop with `survives_explosion` for 3 blocks + empty `pools: []` for `invisible_light`. |
| `ADV-WG` | Advancements / worldgen / entities / effects / fluids / keybinds | 0 | `done` | None in upstream. |

## 5. GUIs, 3D Rendering, Networking, and Persistence

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `GUI-VOL` | `EntityBlockingLightSettingsScreen` | Title, green range subtitle, toggle button, 20x20 12-color swatch cycler, `Done`, `Escape` close, non-pausing | `done` | Native dark-slate 9-slice panel (`kit_vanilla`), live-verified at `1280x720` and `3440x1440`. |
| `GUI-FL` | `FeralFlareLanternScreen` | 176x90 classic light-stone panel, title, `Light placement`, 24x24 `minecraft:ender_eye` button with red diagonal slash when off, 2-line hover tooltip, `Escape`/`E` close | `done` | Native `kit_vanilla` light-stone panel (excludes `panel.png`); `LoS: ON/OFF` placed cleanly above button with zero tooltip overlap. |
| `RND-VOL` | `VolumeRendererOverlay` | 12 exact colors, per-client, per-dimension (no cross-dim ghosts), auto-prune on break, clear on world load/shutdown, scrolling diagonal forcefield cube (3000 ms) + wireframe + 1x1x1 marker | `done` | Clean-room 16x16 repeating RGBA8 texture + `Gpu.vfx_draw` + `Gpu.line_draw`; live-verified in red and cyan. |
| `RND-VOL-XRAY` | 1x1x1 marker through walls | `disableDepthTest()` on 1x1x1 torch-location cube | `blocked:TM-GAP-04` | Currently uses depth-tested `GPU_MAT_VFX_ADDITIVE`; awaits `GPU_MAT_VFX_XRAY` (+ `BEAM_NO_DEPTH`). |
| `NET-ALL` | `NetC2s` / `NetS2c` | Server-authoritative LoS toggle (session + alive + non-spectator + dim + `dist_sq <= 64.0` + block + rate limit 16/20t), config sync, screen open/close, overlay removal | `done` | Versioned exact-length binary codecs; anti-exploit tested in `sim_tests.blood` and live-verified. |
| `SAVE-ALL` | World persistence & self-healing | Per-dimension blocking lights + Feral Flare Lanterns (`ticks`, `cooldown`, `useLoS`, full `i32` child coords) | `done` | `TMS1` v1 with trailing `xxh64` digest, fail-closed on corruption/truncation/trailing bytes, rate-limited stale-torch & stale-lantern cleanup (fixes upstream's unremoved `cleanupCheck`!). |

## 6. Commands (3 / 3 subcommands)

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `CMD-TORCHDUMP` | `/torchmaster torchdump` | `perm_level >= 2`, dumps registered torches/lamps per dimension | `done` | Actually lists all registered entries (fixes upstream's empty `getEntries()` stub) plus lantern/child counts. |
| `CMD-ENTITYDUMP` | `/torchmaster entitydump` | `perm_level >= 2`, dumps `ENTITY_TYPE` + Dread Lamp + Mega Torch lists | `blocked:TM-GAP-02` | Lists all `ENTITY_TYPE` IDs and override entries; full default category lists await `TM-GAP-02`. |
| `CMD-SIEGE` | `/torchmaster try_setup_siege` | `perm_level >= 2`, triggers `VillageSiege` setup (reflection upstream) | `blocked:TM-GAP-05` | Enforces `perm_level >= 2` and reports unavailable honestly; no reflection. |
| `CMD-BRIGADIER` | Brigadier tree / tab-complete | Server command registration | `blocked:TM-REF-C1` | Awaits Pillar C1. |
| `CMD-FEEDBACK` | Per-player chat response | `source.sendSuccess` / `sendSystemMessage` | `blocked:TM-REF-D2` | Logged via `Core.log` and recorded in `last_notice`; awaits Pillar D `send_player_message`. |

## 7. Config (15 / 15 options) & Localization (12 / 12 locales)

| Key (`torchmaster.<key>`) | Type | Default (NeoForge / Fabric) | Range | Status |
| --- | --- | --- | --- | --- |
| `beginnerTooltips` | `bool` | `true` | - | `blocked:TM-REF-B` (parsed, awaits tooltip hook) |
| `blockOnlyNaturalSpawns` | `bool` | `true` | - | `done` (parsed + evaluated) |
| `blockVillageSieges` | `bool` | `true` | - | `done` (parsed + evaluated) |
| `aggressiveSpawnChecks` | `bool` | `false` | - | `blocked:TM-GAP-01` (parsed + evaluated; awaits `SPAWN_FLAG_ALLOWED`) |
| `lycanitesMobsBlockAll` | `bool` | `true` | - | `done` (legacy parity key, no-op) |
| `megaTorchRadius` | `i32` | `64` | `0..=2147483647` | `done` |
| `dreadLampRadius` | `i32` | `64` | `0..=2147483647` | `done` |
| `feralFlareRadius` | `i32` | `16` (Fabric: `24`) | `1..=127` | `done` |
| `feralFlareTickRate` | `i32` | `5` (Fabric: `2`) | `1..=2147483647` | `done` |
| `feralFlareMinLightLevel` | `i32` | `10` (Fabric: `7`) | `0..=15` | `done` |
| `feralFlareLanternLightCountHardcap` | `i32` | `255` | `0..=32767` | `done` (`0` disables, fixing upstream `>` off-by-one) |
| `frozenPearlDurability` | `i32` | `1024` | `0..=32767` | `done` (unused by upstream `v21.1.14` `FrozenPearlItem`) |
| `enableDebugLogging` | `bool` | `false` | - | `done` (replaces `-Dtorchmaster.enableDebugLogging=1`) |
| `megaTorchEntityBlockListOverrides` | `list<str>` | `[]` | `<= 1024` entries | `done` (bracketed quoted or CSV) |
| `dreadLampEntityBlockListOverrides` | `list<str>` | `[]` | `<= 1024` entries | `done` (bracketed quoted or CSV) |

- **Locales (12 / 12, `done`):** `cs_cz`, `en_us`, `fr_fr`, `it_it`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_tw`. Added `torchmaster.command.torch_dump.completed`, `torchmaster.command.entity_dump.completed`, and `itemGroup.torchmaster.torchmaster` aliases to fix upstream's `CommandTorchmaster` vs `en_us.json` key mismatch.

# Torchmaster Parity Manifest (`PARITY.md`)

- **Mod ID / namespace:** `torchmaster`
- **Release:** `v0.0.1` (2026-12-25)
- **Upstream repository:** `https://github.com/Xalcon/TorchMaster` (MIT, `Copyright (c) 2024 Xalcon`)
- **Primary pinned ref:** `mc/1.21.1` (default branch, `v21.1.14`), commit `a11226c866bf4e9f0695621db5971418dffe3014` (2026-10-13)
- **Secondary reference ref:** `mc/1.21.11`, commit `e1d5fb173c13048ff1cb7fc346c779d147d5a331` (2026-01-18) for `PatrolSpawner`, `EntitySpawnReason`, and `1.21.2+` recipe/item-def format
- **Target Minecraft:** `26.4.1` (standalone vanilla + Marrow `snap-42f2c509`, `marrow 0.3.7` / `v0.3.8` SDK, `SDK_SCHEMA_HASH = 0x0B4908A82CFC5FD9`, `ABI_SCHEMA_HASH = 0x85489C13272F9C82`)
- **Overall status:** **Complete and live-verified for `v0.0.1` (`58` `done`, `1` `n/a (core ABI boundary, documented)`, `0` remaining, `0` unimplemented).**
- **Verification totals:** `12/12` `marrow test` unit/SimHost tests; `706/706` live E2E checks across `01_smoke` (`366/366`, `1280x720`, `guiScale: 2`, `relaunch=true`), `02_ultrawide` (`101/101`, `3440x1440`, `guiScale: 3`), `03_spawn_blocking` (`221/221`, `1280x720`), and `04_nonop` (`18/18`, `cheats=false`); silent OpenAL Soft wave capture verified (`mean_volume: -42.9 dB`, `max_volume: -7.8 dB`, zero missing-sound errors).

## 1. Blocks (4 / 4 registered)

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `BLK-MT-DEF` | `torchmaster:megatorch` | `strength(1.0, 1.0)`, light `15`, `MapColor.COLOR_YELLOW` (`0xE5E533`), `box(6,0,6,10,16,10)`, no required tool, axe-mineable, `WATERLOGGED` default `false`, `SimpleWaterloggedBlock`, `propagatesSkylightDown = true` | `done` | Live-verified placement, Survival 1-consume and exact self-drop, and `waterlogged: false -> true -> false` via buckets. |
| `BLK-MT-SPAWN` | Mega Torch spawn blocking | Blocks `!isFriendly()` (+ overrides) in cubic `[x-r, x+r+1]^3` (default `r=64`) | `done` | Wired to `HOOK_ENTITY_SPAWN` (bit 54) with zero-alloc SoA evaluator (`@budget(max_heap_allocs: 0)`). Live-verified `0` hostile mobs inside vs `72` outside on midnight superflat (`r=40`, `13` natural attempts cancelled). |
| `BLK-MT-PARTICLE` | Mega Torch `animateTick` | `minecraft:smoke` + `minecraft:flame` at `(x+0.5, y+1.0, z+0.5)` | `done` | Emitted via `emit_ambient_torch_particles` (`count=0`, 32-block player radius); live-verified in `01_smoke`, `02_ultrawide`, and demo video. |
| `BLK-MT-SOUND` | Mega Torch sound group | `BlockSoundSets.WOOD` | `done` | Wired via `BlockSound.Wood`; unit-tested and captured in silent `--audio-wav` pass. |
| `BLK-MT-ONPLACE` | Mega Torch non-player `onPlace` | Registers when placed via `/setblock`, `/fill`, structure, or piston | `done` | Live-verified `/setblock 6 64 0 torchmaster:megatorch` auto-registers (`2 -> 3` lights) and `/setblock air` removes it (`3 -> 2` lights). |
| `BLK-DL-DEF` | `torchmaster:dreadlamp` | `strength(1.0, 1.0)`, light `15`, `MapColor.COLOR_BLACK` (`0x191919`), `box(1,1,1,15,15,15)`, no required tool, pickaxe-mineable, cutout glass, `WATERLOGGED` default `false`, `SimpleWaterloggedBlock` | `done` | Live-verified placement, transparent inner glass panes, and bucket waterlogging/draining on `26.4.1`. |
| `BLK-DL-SPAWN` | Dread Lamp spawn blocking | Blocks `cat != MISC && isFriendly()` (+ overrides) in cubic `[x-r, x+r+1]^3` (default `r=64`); does not block village sieges | `done` | Wired to `HOOK_ENTITY_SPAWN`. Live-verified `0` natural bats inside dark cave A vs `16` outside in identical cave B (`56` attempts cancelled), plus cow spawner blocking and `-minecraft:cow` override. |
| `BLK-DL-PARTICLE` | Dread Lamp `animateTick` | `minecraft:smoke` + `minecraft:flame` at `(x+0.5, y+0.3, z+0.5)` | `done` | Emitted via `emit_ambient_torch_particles` inside the glass cage; live-verified at `1280x720` and `3440x1440`. |
| `BLK-DL-SOUND` | Dread Lamp sound group | `BlockSoundSets.WOOD` | `done` | Wired via `BlockSound.Wood`; unit-tested and captured in silent `--audio-wav` pass. |
| `BLK-DL-ONPLACE` | Dread Lamp non-player `onPlace` | Registers when placed via `/setblock`, `/fill`, structure, or piston | `done` | Live-verified via `/setblock` in `03_spawn_blocking` and auto-removal on `/setblock air`. |
| `BLK-FL-DEF` | `torchmaster:feral_flare_lantern` | `strength(1.0, 1.0)`, light `15`, `MapColor.COLOR_YELLOW`, `box(4,0,4,12,16,12)`, pickaxe-mineable, 6-way `facing = clickedFace.getOpposite()`, immovable by pistons (`EntityBlock`) | `done` | `STATE_FACING_6` + `BLK_FACE_CLICKED`, non-tickless (`IMMOVEABLE`). Live-verified floor, wall, and ceiling `multipart` stands. |
| `BLK-FL-TICK` | Feral Flare Lantern logic | Random sample `(r - nextInt(2r)) + pos`, `WORLD_SURFACE + 4` cap, build-height clamp, `is_loaded`, `block_light < minLight`, optional LoS raycast (`COLLIDER` + `FLUID.ANY`), hardcap (`>=`, so `0` disables), gradual `checkNextChildLight`, 100-tick cooldown + clear on LoS toggle, cleanup on break (preserving lights also tracked by another lantern) | `done` | Live-verified lighting a sealed dark chamber, clearing on LoS toggle, and multi-lantern break cleanup; unit-tested LoS wall occlusion, cooldown, hardcap, `minLight`, and shared ownership. |
| `BLK-FL-SOUND` | Feral Flare Lantern sound group | `BlockSoundSets.LANTERN` | `done` | Wired via `BlockSound.Lantern`; unit-tested and captured in silent `--audio-wav` pass. |
| `BLK-FL-ONPLACE` | Feral Flare Lantern non-player `onPlace` | Registers when placed via `/setblock` / structure | `done` | Live-verified via `/setblock` for `facing=up`, `facing=east`, and `facing=down` in `01_smoke`. |
| `BLK-IL-DEF` | `torchmaster:invisible_light` | Light `15`, non-colliding, non-selectable (`Shapes.empty()`), replaceable by blocks and fluids, invisible, no item, not in creative tab, zero drop | `done` | Live-verified light emission, invisibility, all-air chunk section placement (`[0, 120, 0]`), and real right-click replacement with cobblestone. |
| `BLK-IL-AIR` | Invisible Light `BLK_AIR` / `RenderShape.INVISIBLE` | Invisible, replaceable, `noLootTable()`, `noSound()`, survives all-air chunk sections | `done` | Wired with `content.BLK_AIR` (intentionally omits `Properties.air()`, matching vanilla `Blocks.LIGHT`, so it survives all-air chunk sections and stays distinct from `0` in `ChunkIngest`). |

*(Note: `terrain_lighter` is not present in upstream `mc/1.21.1` or `mc/1.21.11`.)*

## 2. Items & Creative Tab (4 / 4 items, 1 / 1 tab)

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `ITM-BLOCKS` | `megatorch`, `dreadlamp`, `feral_flare_lantern` | `BlockItem`, max stack `64`, common rarity | `done` | Paired via `MCNT` ID match and `ITEM_BLOCK_ITEM`. |
| `ITM-PEARL` | `torchmaster:frozen_pearl` | Max stack `64`, reusable (not consumed in upstream `v21.1.14`), `use()` clears `invisible_light` in `[-15..=15]^3` around `player.blockPosition()`, plays `minecraft:block.lava.extinguish` (`BLOCKS`, vol `0.7`, pitch `0.6`) | `done` | Live-verified exact `+15` cleared / `+16` preserved and dark room going pitch black. Clean-room 16x16 texture replaces upstream's Mojang-derived recolor. |
| `TAB-MAIN` | `torchmaster:torchmaster` | Title `itemGroup.torchmaster`, icon `torchmaster:megatorch`, 4 items (excludes `invisible_light`) | `done` | Linked by `id_hash`; live-verified on creative page `2 / 2`. |
| `TIP-ALL` | Item hover tooltips | `*.tooltip` translatable line on all 4 items | `done` | Wired via `on_item_tooltip` (`TOOLTIP_STYLE_TRANSLATABLE | TOOLTIP_STYLE_AFTER_TITLE`, `0xAAAAAAFF`, gated on `beginnerTooltips`). All 4 live-verified and visually inspected. |

## 3. Spawn Interception & Entity Filters

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `SPAWN-REASONS` | `EntitySpawnReason` mapping | All 19 `26.4.1` ordinals (`is_intentional_spawn`, `is_natural_spawn`) | `done` | Unit-tested in `tests.blood`; `SPAWN_ITEM_USE` (zombie spawn egg) live-verified allowed even with `blockOnlyNaturalSpawns=false`. |
| `SPAWN-PHANTOM` | `PhantomSpawner` insomnia | Evaluated at target player's position with `minecraft:phantom` | `done` | Wired to `HOOK_ENTITY_SPAWN` (`SPAWN_KIND_PHANTOM`), checked at `player_pose`; verified in `sim_tests.blood`. |
| `SPAWN-PATROL` | `PatrolSpawner` (`mc/1.21.11`) | Evaluated at `pos.getBottomCenter()` | `done` | Wired to `HOOK_ENTITY_SPAWN` (`SPAWN_KIND_PATROL`); verified in `sim_tests.blood`. |
| `SPAWN-SIEGE` | `VillageSiege` | Blocked by Mega Torch only when `blockVillageSieges = true` | `done` | Wired to `HOOK_ENTITY_SPAWN` (`SPAWN_KIND_VILLAGE_SIEGE`); verified in `sim_tests.blood`. |
| `SPAWN-CHUNKGEN` | Chunk-gen spawning | Blocked when `CHUNK_GENERATION` | `done` | Wired to `HOOK_ENTITY_SPAWN` (`onChunkGenCheckSpawnRules`); verified in `sim_tests.blood`. |
| `SPAWN-SPAWNER` | `BaseSpawner` / `SpawnUtil` / `Zombie` reinforcement | Blocked when `blockOnlyNaturalSpawns = false` | `done` | Live-verified in `03_spawn_blocking`: zombie spawner allowed when `true`, cancelled when `false` (`304` spawner attempts cancelled across zombie/pig/cow checks). |
| `FILT-MT` | `MegaTorchFilterRegistry` | `!cat.isFriendly()` + `+`/`-` overrides (`[+-][a-z0-9_-]+:[a-z0-9_-]+`, validated against `ENTITY_TYPE`) | `done` | Populated live from `Data.entity_type_categories` (`46` vanilla hostile types on `26.4.1`). Live-verified `-minecraft:zombie` and `+minecraft:pig` overrides. |
| `FILT-DL` | `DreadLampFilterRegistry` | `cat != MISC && cat.isFriendly()` + `+`/`-` overrides | `done` | Populated live from `Data.entity_type_categories` (`41` vanilla friendly types on `26.4.1`). Live-verified `-minecraft:cow` override. |

## 4. Recipes, Tags, Loot Tables, Advancements, Worldgen

| ID | Surface | Count | Status | Notes |
| --- | --- | --- | --- | --- |
| `REC-ALL` | Shaped crafting recipes | 4 / 4 | `done` | `megatorch`, `dreadlamp`, `feral_flare_lantern`, `frozen_pearl` migrated to `26.4.1` `data/torchmaster/recipe/`; all 4 live-crafted via vanilla crafters in `01_smoke`. |
| `TAG-MINE` | Mineable block tags | 2 / 2 | `done` | Migrated from plural `tags/blocks/` to singular `data/minecraft/tags/block/mineable/{axe,pickaxe}.json`. |
| `TAG-C` | Conventional `c:*` item tags | 7 / 7 | `done` | `gems/diamond`, `storage_blocks/gold`, `dyes/black`, `ingots/gold`, `dusts/glowstone`, `glass_panes`, `glass_blocks` (`replace: false`). |
| `LOOT-ALL` | Block loot tables | 4 / 4 | `done` | Self-drop with `survives_explosion` for 3 blocks + empty `pools: []` for `invisible_light`; Survival drop live-verified. |
| `ADV-WG` | Advancements / worldgen / entities / effects / fluids / keybinds | 0 | `done` | None in upstream. |

## 5. GUIs, 3D Rendering, Networking, and Persistence

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `GUI-VOL` | `EntityBlockingLightSettingsScreen` | Title, green range subtitle, toggle button, 20x20 12-color swatch cycler, `Done`, `Escape` close, non-pausing | `done` | Native dark-slate 9-slice panel (`kit_vanilla`) with `Ui.play_client_sound` click feedback; live-verified at `1280x720` and `3440x1440`. |
| `GUI-FL` | `FeralFlareLanternScreen` | 176x90 classic light-stone panel, title, `Light placement`, 24x24 `minecraft:ender_eye` button with red diagonal slash when off, 2-line hover tooltip, `Escape`/`E` close | `done` | Native `kit_vanilla` light-stone panel (excludes `panel.png`) with `Ui.play_client_sound`; `LoS: ON/OFF` placed cleanly above button with zero tooltip overlap. |
| `RND-VOL` | `VolumeRendererOverlay` | 12 exact colors, per-client, per-dimension (no cross-dim ghosts), auto-prune on break, clear on world load/shutdown, scrolling diagonal forcefield cube (3000 ms) + wireframe + 1x1x1 marker | `done` | Clean-room 16x16 repeating RGBA8 texture + `Gpu.vfx_draw` + `Gpu.line_draw`; live-verified in orange and cyan at `1280x720` and `3440x1440`. |
| `RND-VOL-XRAY` | 1x1x1 marker through walls | `disableDepthTest()` on 1x1x1 torch-location cube | `done` | Wired with `GPU_MAT_VFX_XRAY` + `BEAM_NO_DEPTH`; live-verified rendering through a solid 5x4 stone-brick wall at `1280x720` and `3440x1440`. |
| `NET-ALL` | `NetC2s` / `NetS2c` | Server-authoritative LoS toggle (session + alive + non-spectator + dim + `dist_sq <= 64.0` + block + rate limit 16/20t), config sync, screen open/close, overlay removal | `done` | Versioned exact-length binary codecs; anti-exploit tested in `sim_tests.blood` and live-verified. |
| `SAVE-ALL` | World persistence & self-healing | Per-dimension blocking lights + Feral Flare Lanterns (`ticks`, `cooldown`, `useLoS`, full `i32` child coords) | `done` | `TMS1` v1 with trailing `xxh64` digest, fail-closed on corruption/truncation/trailing bytes, rate-limited stale-torch and stale-lantern cleanup (fixes upstream's unremoved `cleanupCheck`). Live-verified across save, exit `0`, and relaunch (`2` blocking lights, `3` lanterns, `83` child lights, `LoS: ON` preserved, no ghost screen). |

## 6. Commands (3 / 3 subcommands)

| ID | Surface | Upstream spec | Status | Notes |
| --- | --- | --- | --- | --- |
| `CMD-TORCHDUMP` | `/torchmaster torchdump` | `perm_level >= 2`, dumps registered torches/lamps per dimension | `done` | Lists all registered entries (fixes upstream's empty `getEntries()` stub) plus lantern, child-light, and cancelled-spawn counts, chunked under Marrow's per-second log-line budget. |
| `CMD-ENTITYDUMP` | `/torchmaster entitydump` | `perm_level >= 2`, dumps `ENTITY_TYPE` + Dread Lamp + Mega Torch lists | `done` | Dumps all `163` registered entities, `41` Dread Lamp entries, and `46` Mega Torch entries in `<= 900 B` chunked lines with zero suppressed lines. |
| `CMD-SIEGE` | `/torchmaster try_setup_siege` | `perm_level >= 2`, triggers `VillageSiege` setup (reflection upstream) | `n/a (core ABI boundary, documented)` | Marrow intentionally keeps vanilla's private `VillageSiege.State` FSM out of the SDK v3 ABI (no reflection). The subcommand enforces `perm_level >= 2` and sends an informative chat message; automatic `SPAWN_KIND_VILLAGE_SIEGE` blocking is active. |
| `CMD-BRIGADIER` | Brigadier tree / tab-complete | Server command registration | `done` | Declared in `marrow.blood` `commands` (`perm_level: 2`). Live-verified non-red syntax, tab-complete popup, `/execute as @p run torchmaster ...`, and non-op denial (`04_nonop`, `cheats=false`). |
| `CMD-FEEDBACK` | Per-player chat response | `source.sendSuccess` / `sendSystemMessage` | `done` | Wired via `WorldWrite.send_player_message` (`MSG_FLAG_TRANSLATABLE`); live-verified in `01_smoke`. |

## 7. Config (15 / 15 options) & Localization (12 / 12 locales)

| Key (`torchmaster.<key>`) | Type | Default (NeoForge / Fabric) | Range | Status |
| --- | --- | --- | --- | --- |
| `beginnerTooltips` | `bool` | `true` | - | `done` (gates `on_item_tooltip`) |
| `blockOnlyNaturalSpawns` | `bool` | `true` | - | `done` (live-verified `true` vs `false` on spawners) |
| `blockVillageSieges` | `bool` | `true` | - | `done` (parsed + evaluated on `SPAWN_KIND_VILLAGE_SIEGE`) |
| `aggressiveSpawnChecks` | `bool` | `false` | - | `done` (parsed + evaluated with `SPAWN_FLAG_ALLOWED`) |
| `lycanitesMobsBlockAll` | `bool` | `true` | - | `done` (legacy parity key, no-op) |
| `megaTorchRadius` | `i32` | `64` | `0..=2147483647` | `done` |
| `dreadLampRadius` | `i32` | `64` | `0..=2147483647` | `done` |
| `feralFlareRadius` | `i32` | `16` (Fabric: `24`) | `1..=127` | `done` |
| `feralFlareTickRate` | `i32` | `5` (Fabric: `2`) | `1..=2147483647` | `done` |
| `feralFlareMinLightLevel` | `i32` | `10` (Fabric: `7`) | `0..=15` | `done` |
| `feralFlareLanternLightCountHardcap` | `i32` | `255` | `0..=32767` | `done` (`0` disables, fixing upstream `>` off-by-one) |
| `frozenPearlDurability` | `i32` | `1024` | `0..=32767` | `done` (unused by upstream `v21.1.14` `FrozenPearlItem`) |
| `enableDebugLogging` | `bool` | `false` | - | `done` (replaces `-Dtorchmaster.enableDebugLogging=1`) |
| `megaTorchEntityBlockListOverrides` | `list<str>` | `[]` | `<= 1024` entries | `done` (bracketed quoted or CSV; live-verified) |
| `dreadLampEntityBlockListOverrides` | `list<str>` | `[]` | `<= 1024` entries | `done` (bracketed quoted or CSV; live-verified) |

- **Locales (12 / 12, `done`):** `cs_cz`, `en_us`, `fr_fr`, `it_it`, `ja_jp`, `ko_kr`, `pl_pl`, `pt_br`, `ru_ru`, `uk_ua`, `zh_cn`, `zh_tw`. Added `torchmaster.command.torch_dump.completed`, `torchmaster.command.entity_dump.completed`, and `itemGroup.torchmaster.torchmaster` aliases to fix upstream's `CommandTorchmaster` vs `en_us.json` key mismatch.

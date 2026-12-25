# Third-Party Notices and Asset Provenance

This repository is an **unofficial Marrow port** of **Torchmaster** written from scratch in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Xalcon or Mojang/Microsoft.

## Upstream Project

- **Name:** Torchmaster
- **Author:** Xalcon
- **Repository:** `https://github.com/Xalcon/TorchMaster`
- **Primary pinned branch / version:** `mc/1.21.1` (`v21.1.14`)
- **Primary pinned commit SHA:** `a11226c866bf4e9f0695621db5971418dffe3014`
- **Secondary reference branch / commit SHA:** `mc/1.21.11` (`e1d5fb173c13048ff1cb7fc346c779d147d5a331`)
- **License:** MIT License (`Copyright (c) 2024 Xalcon`), preserved verbatim in `LICENSE-UPSTREAM`
- **License blob SHA:** `b2b678ffeaaf22bba48548908ef038d764e69e30` (identical on both branches)
- **Nested license audit:** Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, or asset-credit files exist in the upstream tree.

## Included Upstream Assets (MIT)

- Mod icon (original Xalcon artwork, copied from upstream `torchmaster.png`):
  - `assets/torchmaster/icon.png`
- Block textures (original Xalcon pixel art):
  - `assets/torchmaster/textures/block/megatorch.png`
  - `assets/torchmaster/textures/block/megatorch_top.png`
  - `assets/torchmaster/textures/block/feral_flare_lantern.png`
- Blockstates, block models, and item models (migrated to Minecraft `26.4.1` format; `dreadlamp.json` references vanilla `minecraft:block/obsidian` and `minecraft:block/glass` without bundling them; `invisible_light.json` references vanilla `minecraft:item/light_15` without bundling it).
- All 12 localization files under `assets/torchmaster/lang/` (with added `torchmaster.command.*` and `itemGroup.torchmaster.torchmaster` key aliases).
- Recipes, block loot tables, and mineable block tags (migrated to Minecraft `26.4.1` singular directory layout and ingredient syntax).

## Excluded Upstream Files and Clean-Room Replacements

- `assets/torchmaster/textures/item/frozen_pearl.png` (upstream): **Excluded.** Audit showed a 256/256 identical alpha mask (121/121 opaque pixels) matching vanilla Minecraft's `ender_pearl.png` (blue recolor). Replaced with an original clean-room 16x16 faceted crystalline frost-pearl texture (128 opaque pixels, MIT, `Copyright (c) 2026 MarrowMC contributors`).
- `assets/torchmaster/textures/gui/panel.png` (upstream): **Excluded.** Replaced with Marrow's native `kit_vanilla` integer-pixel 9-slice stone panel rendering.
- `assets/torchmaster/textures/block/*.psd` (`feral_flare_lantern.psd`, `mega_torch.psd`, `mega_torch_top.psd`): **Excluded** (source-only Photoshop files not needed at runtime).
- `minecraft:textures/misc/forcefield.png`: **Not bundled.** The 3D volume range overlay synthesizes a clean-room 16x16 repeating diagonal-stripe RGBA8 tile at runtime in `render.blood`.

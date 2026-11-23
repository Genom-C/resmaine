# Resmaine - PvP Resource Pack (Minecraft Bedrock, ARM-safe 32x)

A minimal PvP resource pack for Minecraft Bedrock Edition built around a custom
sunset sky. Optimized for clarity: every HUD element, icon and effect stays
readable on any background.

**Version 1.0.0 (complete) - License: CC BY-NC-ND 4.0** (see `LICENSE`).

## Features

- **Custom Sky** - the original `Custom Sky.png` artwork as a true 6-face cubemap
  (`textures/environment/overworld_cubemap/cubemap_0..5.png`).
- **Modular sky** - two selectable subpacks: *Sunset Sky* (default) and
  *Night Starfield Sky* (full night cubemap + galaxy zenith, built from the
  `moon_night.png` atlas). Switch in: Pack settings -> Subpacks.
- **Full HUD** - complete themed icon set: hearts (normal / half / flash / blink /
  absorption / freeze / horse), hunger, armor, breath bubbles, XP bar, hotbar,
  touch buttons. `gui/icons.png` rebuilt on the vanilla atlas so every icon
  renders correctly (v1 hearts bug fixed).
- **Complete item set** - all 7 tool tiers (sword / pickaxe / shovel / axe / hoe,
  short-sword restyle), all armor icons (leather..netherite + copper + turtle)
  plus matching on-body armor layers for every material (leather/cloth, chain,
  iron, gold, diamond, netherite - including a baked leather tint with overlay),
  bow (4 states), crossbow (6 states), arrow + tipped arrow, trident, custom
  shield entity sheet, totem, ender pearl, elytra, shears, flint & steel,
  golden apple, bread, potions, horse armor, fishing rod and more - all in a
  clean minimal style.
- **Mining progress bar** - `destroy_stage_0..9` redesigned from cracks into a
  rounded rectangle with a bar that fills as you break a block (shipped in both
  `textures/blocks/` and `textures/environment/`).
- **Hit feedback** - custom `textures/entity/guardian_beam.png` glow beam.
- **Custom moon** - `textures/environment/moon_phases.png` with 8 phases built
  from the `moon_night.png` atlas; square pixel `sun.png`; faint flat clouds.
- **Readable UI theme** - dark hotbar with bright accent selection, clean
  crosshair (both `cross_hair.png` and the `gui/icons.png` cell), sunset XP bar,
  dark panels and buttons - text always readable.
- **Minimal 32x blocks** - low-noise block palette with matching colormap,
  animated water/lava/fire (flipbook) and break particles.
- **Menu panorama** - title screen rebuilt from the `panorama.png` sunset atlas.
- **PvP QoL** - transparent pumpkin overlay, light underwater tint, subtle
  enchant glint, soft vignette.

## Install

1. Download `resmaine.mcpack`.
2. Open it with Minecraft Bedrock (double-click on Windows, "Open with
   Minecraft" on mobile).
3. Activate the pack in world / global resource packs.
4. Optional: open the pack settings and pick the **Night Starfield Sky** subpack.

Requires Minecraft Bedrock 1.21.0 or newer.

## Structure

```
resmaine/
  manifest.json            (v1.0.0, 2 sky subpacks)
  pack_icon.png
  subpacks/
    sunset_default/        default - base sunset cubemap
    night_starfield/       night cubemap built from moon_night.png
  textures/
    blocks/                minimal blocks + flipbook water/lava/fire + progress destroy stages
    colormap/              grass + foliage tint
    entity/                guardian beam, shield
    environment/           cubemap (custom sky), moon phases, sun, clouds, destroy stages
    items/                 full minimal item set (tools, armor, PvP items)
    models/armor/          on-body armor layers (7 materials)
    ui/                    full themed HUD: hearts, hunger, armor, bubbles, XP, hotbar, buttons
    gui/                   icons.png (vanilla atlas + themed cells + custom crosshair)
    misc/                  vignette, underwater tint, pumpkin blur, enchant glint
    particle/              break particles
    flipbook_textures.json
LICENSE                    CC BY-NC-ND 4.0
```

## Credits

- Sky atlases (`Custom Sky.png`, `panorama.png`, `moon_night.png`) and pack by **Genom-C**
- UI, HUD, items, sky conversion and packaging: resmaine project
- License: CC BY-NC-ND 4.0 - credit required, no commercial use, no derivatives

## Changelog

### 1.0.0 (current)

- Restyled every sword, tool, bow / crossbow state, arrow, trident, shears,
  bread and the shield entity sheet with lightly retouched artwork.
- Replaced all on-body armor layers with the new material set (iron, gold,
  diamond, netherite, chain; leather shipped as both `leather_*` and `cloth_*`
  with a baked tint so it renders brown on every engine version).
- Composition fix: Bedrock item names are used throughout (`wood_sword`,
  `gold_pickaxe`, `bow_standby`, `apple_golden`), so every override is picked
  up by the game.

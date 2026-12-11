# MHGU — Enhanced Textures (Texturas Aprimoradas)

Texture pack for **Monster Hunter Generations Ultimate** (Switch, version **1.4.0**), made for playing on an emulator
(tested on **Eden**). Sharper maps, monsters, villages, equipment and NPCs, with the game's original colors preserved.

## What changes

- **Maps:** ground, walls and rocks upscaled; **plants and foliage redrawn with AI** with clean leaf cutouts (foliage the AI made
  blurrier was left on the regular upscale); **relief** (normal maps) of ground, sand, snow, water and lava at twice the
  resolution; snow with a fine powder grain; fog and dust effects at 2x. Sky, fog and distant scenery stay as in the game
  (upscaling gains nothing there).
- **Monsters:** a method per skin type (scales, fur, feathers, shell, rock, insect, smooth skin), without blotches and without
  changing colors.
- **Villages, weapons, armor, Palicoes and NPCs:** AI-upscaled, colors faithful to the original.
- No content from other packs: every texture was generated with the author's own tools and the local AI
  [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) (x4plus model), and checked one by one (format and image) before release.

## Requirements

- MHGU **1.4.0** (base game + update), dumped from **your own** console. This repository does not contain the game.
- An emulator that supports file-replacement mods (LayeredFS): tested on **Eden**. Others from the same family should work,
  but were not tested.
- About 18 GB of free space.

## Full pack or separate packs

Get the **full pack**, or only the parts of the game you want. The separate packs together are exactly the full pack, so you
can install one, two or all three, and they never conflict.

| Pack | Files to download | Size |
|---|---|---|
| **Full** (everything below) | `MHGU-Texturas-Aprimoradas-parte01..10` | ~17 GB |
| Maps, villages and NPCs | `MHGU-Texturas-Mapas-Vilas-parte01..07` | ~12.8 GB |
| Monsters | `MHGU-Texturas-Monstros-parte01-de-01` | ~1.7 GB |
| Palicoes, weapons and armor (plus Astrea and hunter effects) | `MHGU-Texturas-Equipamentos-parte01..02` | ~2.7 GB |

## How to install

1. Download **all** the parts of the pack you chose from the Releases page.
2. (Optional) Verify the files against the matching `SHA256SUMS` file.
3. Extract **all the parts of that pack into the same folder**. Each part is a piece of the same folder tree; at the end there
   is a single folder (for example `Texturas - Aprimoradas` or `Texturas - Aprimoradas (Monstros)`) with `romfs` inside.
4. In the emulator, right-click the game → **Open Mod Data Location** and put that folder there
   (`...\load\0100770008DD8000\<folder>\romfs\...`).
5. Make sure the mod is enabled in the game's properties (add-ons/mods tab) and start the game.

**With other mods:** when two mods replace the same file, the one whose folder name comes **first alphabetically** wins.
A weapon/armor mod that should take priority over these textures needs a folder name that sorts before "Texturas - Aprimoradas".

**Uninstall:** delete the pack's folder.

Also by the same author: [MHGU Overlay](https://github.com/20Anomaly/MHGU-Overlay) (monster HP + Discord) and
[Guild Palace Gunlance](https://github.com/20Anomaly/MHGU-Guild-Palace-Gunlance) (the MH World gunlance, ported to MHGU).

## Optional: ReShade looks

`ReShade-Bherna-opcional.zip` contains four original looks for [ReShade](https://reshade.me) (not included):
Bherna, Atmosfera, **Claro** and **Claro Menos Névoa** ("Clear" and "Clear, less fog": cleaner fog and natural light; in dark
places such as caves it opens up the mid-tones without turning blacks grey). Put the files in your ReShade effects folder and
pick the preset.

## Notes

- Fan project, non-commercial, not affiliated with Capcom. Monster Hunter and its assets belong to Capcom.
- The game's `.arc` packages must be complete to work, so the mod files also carry the original parts that were not changed.
  Use only with a copy of the game you own.
- Tested on the author's PC (Eden, Windows). If something looks wrong, open an *issue* with the map/area or monster name and a
  screenshot.

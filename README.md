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

## How to install

1. Download **all** the `MHGU-Texturas-Aprimoradas-parteXX-de-YY.zip` parts from the Releases page.
2. (Optional) Verify the files against `SHA256SUMS.txt`.
3. Extract **all the parts into the same folder**. Each part is a piece of the same folder tree; at the end there is a single
   folder, `Texturas - Aprimoradas`, with `romfs` inside.
4. In the emulator, right-click the game → **Open Mod Data Location** and put the `Texturas - Aprimoradas` folder there
   (`...\load\0100770008DD8000\Texturas - Aprimoradas\romfs\...`).
5. Make sure the mod is enabled in the game's properties (add-ons/mods tab) and start the game.

**With other mods:** when two mods replace the same file, the one whose folder name comes **first alphabetically** wins.
A weapon/armor mod that should take priority over these textures needs a folder name that sorts before "Texturas - Aprimoradas".

**Uninstall:** delete the `Texturas - Aprimoradas` folder.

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

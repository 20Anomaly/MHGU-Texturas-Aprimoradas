# MHGU — Enhanced Textures (Texturas Aprimoradas)

Texture pack for **Monster Hunter Generations Ultimate** (Switch, version **1.4.0**), made for playing on an emulator
(tested on **Eden**). Sharper maps, monsters, villages, equipment and NPCs, with the game's original colors preserved.

> **⚠️ Photosensitivity warning:** emulators can occasionally show graphical glitches, including rapid flashing of
> bright colors. If you have photosensitive epilepsy or are sensitive to flashing lights, play with care. If the screen
> starts flashing, look away and close the emulator; restarting it usually clears the glitch.
>
> **No warranty:** this pack is free and provided "as is", without warranty of any kind. You install and use it at your
> own risk. The author is not liable for any damage or harm arising from its use.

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

## Pick ONE option (file names are in Portuguese, here is what they mean)

| Option | Download **all** of these files | What it covers | Size |
|---|---|---|---|
| **A. Full pack** (recommended) | `MHGU-Texturas-Aprimoradas-parte01-de-10.zip` … `parte10-de-10.zip` (10 files) + `SHA256SUMS.txt` | Everything below | ~17 GB |
| **B. Maps & villages** (*Mapas-Vilas*) | `MHGU-Texturas-Mapas-Vilas-parte01-de-07.zip` … `parte07-de-07.zip` (7 files) + `MHGU-Texturas-Mapas-Vilas-SHA256SUMS.txt` | All hunting maps, villages and NPCs | ~12.8 GB |
| **C. Monsters** (*Monstros*) | `MHGU-Texturas-Monstros-parte01-de-01.zip` (1 file) + `MHGU-Texturas-Monstros-SHA256SUMS.txt` | Large monsters (and their variants) | ~1.7 GB |
| **D. Equipment** (*Equipamentos*) | `MHGU-Texturas-Equipamentos-parte01-de-02.zip` and `parte02-de-02.zip` (2 files) + `MHGU-Texturas-Equipamentos-SHA256SUMS.txt` | Weapons, armor, Palicoes and hunter attack effects | ~2.7 GB |

- **A = B + C + D.** Take the full pack, **or** any mix of B, C and D. Don't take A together with B/C/D (it works, but it's the same files twice).
- *parte01-de-07* means "part 1 of 7". Each option's parts are pieces of one folder: extract **all parts of that option into the same folder**.
- `ReShade-Bherna-opcional.zip` is optional: four original ReShade looks (ReShade itself not included).
- `SHA256SUMS` files are only for checking the downloads; you don't need to install them.

## Install

1. Extract all parts of your option into one folder. You get one folder per option:
   - A → `Texturas - Aprimoradas`
   - B → `Texturas - Aprimoradas (Mapas e Vilas)`
   - C → `Texturas - Aprimoradas (Monstros)`
   - D → `Texturas - Aprimoradas (Equipamentos)`
2. In Eden: right-click the game → **Open Mod Data Location**, and put that folder (or folders) there.
3. Make sure it's ticked in the game's **Add-Ons** list and start the game.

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

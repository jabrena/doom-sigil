# DOOM SIGIL

This repository keeps an unmodified copy of **SIGIL v1.23**, John Romero's free, unofficial fifth episode for the original DOOM (1993). It was released for DOOM's 25th anniversary.

SIGIL adds nine new levels (E5M1–E5M9), each with its own deathmatch area. It uses the original DOOM textures and a new sky.

## Contents

| File | Description |
|---|---|
| [sigil/SIGIL_V1_23.wad](sigil/SIGIL_V1_23.wad) | The main WAD: maps E5M1–E5M9 with MIDI music |
| [sigil/SIGIL_COMPAT_V1_23.wad](sigil/SIGIL_COMPAT_V1_23.wad) | A version for strict source ports (such as Chocolate Doom) that don't support an episode 5; its maps replace E3M1–E3M9 |
| [sigil/SIGIL_V1_23.txt](sigil/SIGIL_V1_23.txt) | The info file: credits, map names and the licence |
| [sigil/SIGIL_README_V1_23.txt](sigil/SIGIL_README_V1_23.txt) | The author's install, multiplayer and compatibility instructions |

All four files came from the official release archive, https://romero.com/s/SIGIL_V1_23-8fh4.zip, and are stored exactly as released.

## Requirements

You need `DOOM.WAD` from the original DOOM or The Ultimate DOOM, which you can buy on Steam or GOG. This repository doesn't include it, and you shouldn't add it: DOOM is a commercial game.

You also need a source port such as [GZDoom](https://zdoom.org).

## Playing

With GZDoom, run:

```sh
gzdoom -iwad /path/to/DOOM.WAD -file sigil/SIGIL_V1_23.wad
```

In the game, choose **New Game**, then the SIGIL episode, then a skill level.

Strict source ports that don't support episode 5 should load the compatibility WAD instead:

```sh
chocolate-doom -iwad /path/to/DOOM.WAD -file sigil/SIGIL_COMPAT_V1_23.wad
```

[SIGIL_README_V1_23.txt](sigil/SIGIL_README_V1_23.txt) gives full instructions for Windows and macOS, along with co-op and deathmatch setup.

## Licence

SIGIL is © John Romero / Romero Games Ltd. The terms are in the "Copyright / Permissions" section of [SIGIL_V1_23.txt](sigil/SIGIL_V1_23.txt):

- You **may** redistribute SIGIL as long as `SIGIL_V1_23.txt` goes with it, unmodified.
- You **may not** use its contents as a base for modification or reuse without the authors' explicit permission.

For this repository, that means:

- Keep everything in `sigil/` exactly as released.
- Never edit `SIGIL_V1_23.txt`.
- Never commit modified WADs.

The paid Buckethead soundtrack edition (`SIGIL_V1_23_REG.wad`) isn't free to share and must not be added. You can buy it at https://si6il.com.

DOOM® is a registered trademark of ZeniMax Media Inc. SIGIL and this repository aren't affiliated with or approved by ZeniMax Media Inc. or id Software.

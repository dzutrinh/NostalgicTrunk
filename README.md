# Nostalgic Trunk

Games, apps and utilities for MS-DOS, all built on **MOSAIC**, a game engine and library written in
32-bit Pascal and assembler. Everything here draws on a canvas of just 160 x 100 pixels, in up to
15-bit colour, and runs on a real DOS PC or in DOSBox.

![Duskwing](GAMES/DUSKWING/SCREENS/SCREEN05.GIF)

## What's in the trunk

| Program | Kind | Version | What it is | Download |
| --- | --- | --- | --- | --- |
| [2048](#2048) | Game | 2.6 | Slide the tiles and merge pairs until one reaches the goal, then play on. | [2048.zip](GAMES/2048/2048.zip) (2.3 MB) |
| [Duskwing](#duskwing) | Game | 1.1 | Fly a glider through the rings of ten valleys before the light goes, in real-time 3D. | [DUSKWING.zip](GAMES/DUSKWING/DUSKWING.zip) (2.6 MB) |
| [Gomoku](#gomoku) | Game | 2.2 | Five in a row, with five rule sets and boards of 9 to 19 lines. | [GOMOKU.zip](GAMES/GOMOKU/GOMOKU.zip) (2.2 MB) |
| [Jewels](#jewels) | Game | 2.5 | Swap neighbouring gems to line up three or more. | [JEWELS.zip](GAMES/JEWELS/JEWELS.zip) (2.4 MB) |
| [Rollaway](#rollaway) | Game | 1.1 | Roll a marble over twelve islands in the sky, in real-time 3D. | [ROLLAWAY.zip](GAMES/ROLLAWAY/ROLLAWAY.zip) (2.4 MB) |
| [Tetris](#tetris) | Game | 1.13 | Falling pieces, modern rules and a sky that changes as you go. | [TETRIS.zip](GAMES/TETRIS/TETRIS.zip) (2.1 MB) |
| [Wound Up](#wound-up) | Game | 1.1 | A girl is locked in a toy shop after closing, and somebody in there is awake. | [WOUNDUP.zip](GAMES/WOUNDUP/WOUNDUP.zip) (5.3 MB) |
| [JukeBox](#jukebox) | App | 3.8 | A music player whose songs move one of 28 visualizers, with the controls on liquid glass. | [JUKEBOX.zip](APPS/JukeBox/JUKEBOX.zip) (13.6 MB) |
| [Setup](#setup) | Utility | 1.14 | Sets up sound, joystick and video for the programs in this trunk. | [SETUP.zip](UTILITIES/SETUP/SETUP.zip) (0.2 MB) |

## Before you start: DOS4GW.EXE

**`DOS4GW.EXE` is not included, and no program here starts without it.** Download it from the
[Open Watcom project](https://github.com/open-watcom/open-watcom-v2/blob/master/bld/redist/dos4gw/dos4gw.exe) (the "Download raw file" button) and put it beside the program, or in a
folder on your `PATH`. Without it you get the message `Can't run DOS/4G(W)`. DOS/32A does not work in its place.

## How to run

1. Download a zip and unpack it into a folder of its own, for example `C:\JEWELS`.
2. Copy `DOS4GW.EXE` into that folder.
3. Start the `.EXE` from DOS. Keep the `.PCK` file beside it: the pictures, music and sounds are in there.

In DOSBox:

```
mount c ~/dosgames
c:
cd \JEWELS
JEWELS
```

For the 3D games and 15-bit colour, give DOSBox a fast Pentium (`cputype = pentium`, or `pentium_mmx` in
DOSBox Staging, and `cycles = max`).

### Colour modes

The best mode is chosen for you. A switch on the command line asks for another:

| Switch | Colours | Programs |
| --- | --- | --- |
| `/VESA` | 15-bit, on a VESA card and a 486 or better | Duskwing, Rollaway, Wound Up, JukeBox |
| `/VGA` | 8-bit (256 colours) | all |
| `/EGA` | 4-bit (16 colours) | all but Duskwing, Rollaway, Wound Up |
| `/CGA4` | 2-bit (4 colours) | 2048, Gomoku, Jewels, Tetris, JukeBox |

## Games

### 2048

Slide the tiles and merge pairs until one reaches the goal, then play on.

- Boards from 3 x 3 to 6 x 6, goals from 512 to 8192
- Three moves back a game, a hint arrow, high scores for each size
- A dithered galaxy behind a title made of the tiles themselves

**Needs:** 386, CGA, EGA or VGA.

| | | |
| --- | --- | --- |
| ![2048 1](GAMES/2048/SCREENS/SCREEN01.GIF) | ![2048 2](GAMES/2048/SCREENS/SCREEN04.GIF) | ![2048 3](GAMES/2048/SCREENS/SCREEN06.GIF) |

[Download 2048.zip](GAMES/2048/2048.zip) · [All screenshots](GAMES/2048/SCREENS)

### Duskwing

Fly a glider through the rings of ten valleys before the light goes, in real-time 3D.

- Dive for speed, climb on warm air, use a gust to go faster
- Sunset, violet and night skies
- 8-bit or 15-bit colour

**Needs:** 486 with FPU, VGA, 8 MB (a Pentium is best).

| | | |
| --- | --- | --- |
| ![Duskwing 1](GAMES/DUSKWING/SCREENS/SCREEN01.GIF) | ![Duskwing 2](GAMES/DUSKWING/SCREENS/SCREEN05.GIF) | ![Duskwing 3](GAMES/DUSKWING/SCREENS/SCREEN09.GIF) |

[Download DUSKWING.zip](GAMES/DUSKWING/DUSKWING.zip) · [All screenshots](GAMES/DUSKWING/SCREENS)

### Gomoku

Five in a row, with five rule sets and boards of 9 to 19 lines.

- Three computer players: greedy, alpha-beta and Monte Carlo, each from easy to hard
- Shows what the computer is thinking, right on the board
- Hints, threats, a review of every stone after the game, and puzzles

**Needs:** 386, CGA, EGA or VGA.

| | | |
| --- | --- | --- |
| ![Gomoku 1](GAMES/GOMOKU/SCREENS/SCREEN01.GIF) | ![Gomoku 2](GAMES/GOMOKU/SCREENS/SCREEN02.GIF) | ![Gomoku 3](GAMES/GOMOKU/SCREENS/SCREEN07.GIF) |

[Download GOMOKU.zip](GAMES/GOMOKU/GOMOKU.zip) · [All screenshots](GAMES/GOMOKU/SCREENS)

### Jewels

Swap neighbouring gems to line up three or more.

- Six modes: Classic, Timed, Blitz, Moves, Zen and a Quest of 34 stages
- Flame, cross, nova and star gems that set each other off
- 22 medals and a page of statistics

**Needs:** 386, CGA, EGA or VGA.

| | | |
| --- | --- | --- |
| ![Jewels 1](GAMES/JEWELS/SCREENS/SCREEN01.GIF) | ![Jewels 2](GAMES/JEWELS/SCREENS/SCREEN04.GIF) | ![Jewels 3](GAMES/JEWELS/SCREENS/SCREEN08.GIF) |

[Download JEWELS.zip](GAMES/JEWELS/JEWELS.zip) · [All screenshots](GAMES/JEWELS/SCREENS)

### Rollaway

Roll a marble over twelve islands in the sky, in real-time 3D.

- Ramps, springs, ice, belts, bumpers and tiles that fall away
- Steer with the mouse, the keys or a joystick
- 8-bit or 15-bit colour

**Needs:** 486 with FPU, VGA, 8 MB (a Pentium is best).

| | | |
| --- | --- | --- |
| ![Rollaway 1](GAMES/ROLLAWAY/SCREENS/SCREEN01.GIF) | ![Rollaway 2](GAMES/ROLLAWAY/SCREENS/SCREEN02.GIF) | ![Rollaway 3](GAMES/ROLLAWAY/SCREENS/SCREEN07.GIF) |

[Download ROLLAWAY.zip](GAMES/ROLLAWAY/ROLLAWAY.zip) · [All screenshots](GAMES/ROLLAWAY/SCREENS)

### Tetris

Falling pieces, modern rules and a sky that changes as you go.

- Marathon, Sprint, Ultra, Zen and Classic modes
- T-spins, combos, back-to-back and all-clear bonuses
- Colour-blind bricks, statistics, save and continue

**Needs:** 386, CGA, EGA or VGA.

| | | |
| --- | --- | --- |
| ![Tetris 1](GAMES/TETRIS/SCREENS/SCREEN01.GIF) | ![Tetris 2](GAMES/TETRIS/SCREENS/SCREEN06.GIF) | ![Tetris 3](GAMES/TETRIS/SCREENS/SCREEN08.GIF) |

[Download TETRIS.zip](GAMES/TETRIS/TETRIS.zip) · [All screenshots](GAMES/TETRIS/SCREENS)

### Wound Up

A girl is locked in a toy shop after closing, and somebody in there is awake.

- A stealth adventure: five painted rooms, 3D figures, real shadows
- Point and click, keyboard or joystick
- 8-bit or 15-bit colour

**Needs:** 486 with FPU, VGA, 8 MB (a Pentium is best).

| | | |
| --- | --- | --- |
| ![Wound Up 1](GAMES/WOUNDUP/SCREENS/SCREEN01.GIF) | ![Wound Up 2](GAMES/WOUNDUP/SCREENS/SCREEN04.GIF) | ![Wound Up 3](GAMES/WOUNDUP/SCREENS/SCREEN11.GIF) |

[Download WOUNDUP.zip](GAMES/WOUNDUP/WOUNDUP.zip) · [All screenshots](GAMES/WOUNDUP/SCREENS)

## Apps

### JukeBox

A music player whose songs move one of 28 visualizers, with the controls on liquid glass.

- Plays MP3, WAV, VOC, MID and MUS, and M3U playlists
- Equalizer, crossfade, lyrics, album art, favourites, sleep timer
- Nine themes; 15-bit, 8-bit, 4-bit and 2-bit colour
- Three songs included

**Needs:** 386, CGA, EGA or VGA; 15-bit colour needs a 486 and a VESA card.

| | | |
| --- | --- | --- |
| ![JukeBox 1](APPS/JukeBox/SCREENS/SCREEN01.GIF) | ![JukeBox 2](APPS/JukeBox/SCREENS/SCREEN04.GIF) | ![JukeBox 3](APPS/JukeBox/SCREENS/SCREEN05.GIF) |

[Download JUKEBOX.zip](APPS/JukeBox/JUKEBOX.zip) · [All screenshots](APPS/JukeBox/SCREENS)

## Utilities

### Setup

Sets up sound, joystick and video for the programs in this trunk.

- Picks and tests the sound device, sets the volumes
- Calibrates and tests the joystick
- Colour mode, vsync and the look of the liquid glass

**Needs:** 386, CGA, EGA or VGA.

Put `SETUP.EXE` in the same folder as a program: it saves its settings there, and every MOSAIC program in
that folder reads them.

| | | |
| --- | --- | --- |
| ![Setup 1](UTILITIES/SETUP/SCREENS/SCREEN01.GIF) | ![Setup 2](UTILITIES/SETUP/SCREENS/SCREEN02.GIF) | ![Setup 3](UTILITIES/SETUP/SCREENS/SCREEN06.GIF) |

[Download SETUP.zip](UTILITIES/SETUP/SETUP.zip) · [All screenshots](UTILITIES/SETUP/SCREENS)

## How the folders are laid out

Each program has its own folder under `GAMES`, `APPS` or `UTILITIES`, with a zip (the program and its
resource pack, `.PCK`, where it has one) and a `SCREENS` folder.

## Licence

[MIT](LICENSE).

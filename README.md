# DiRT 3 on PS5

DiRT 3 Complete Edition (PC, Steam) running natively on a jailbroken PS5. The game's own executable is
statically recompiled to C (the DiRT 3 recompilation, built on
[XITRIX's DiRT 2 recompilation](https://github.com/XITRIX/Dirt-2-Recomp)) and runs on
[mihawk-99's PS5 Vulkan stack](https://github.com/mihawk-99/PS5_Vulkan) with DXVK. It follows the DiRT 2 PS5
port step for step.

**You bring your own game files. Nothing from the game is in this repository.** The build recompiles your
`dirt3_game.exe` on your own computer and packages the result as a PS5 title (`PPSA99778`).

## Status

It runs on a console: the front end, races and the way back to the menu work, rendering at 2560x1440. What
the PS5 port adds on top of the recompilation:

- **Full-screen output** in 1080p, 1440p or 2160p (`output` switch), scaled once by the console.
- **PlayStation button glyphs** in the menus (Cross, Circle, Square, Triangle, L1/R1/L2/R2, Options,
  touch pad, L/R).
- **Profile name entry** with an on-screen keyboard (the game's Games for Windows Live keyboard is replaced).
- **A performance panel**, on L3 + R3 (both sticks together) or the **STATS row in Graphics** (under Multisampling):
  frame rate, frame time, CPU and GPU time and their graphs over the last 10 s. CPU is the game's presenting thread; GPU is the part of each frame in which DXVK's GPU queue had work. The row does not
  follow what L3 + R3 does.
- **First start without a crash:** the settings files the game writes on its first run are seeded for the
  console's GPU, at the native 2560x1440.
- **No Steam Cloud:** the game's cloud upload code (it crashed after a race) is switched off.
- **A short log:** only errors and crash reports, see below.

Not available: online play and the Steam features (the game runs offline). The shader cache that avoids
stutter on a first start is a separate download, see [cache/README.md](cache/README.md).

## What you need

- A PS5 with homebrew enabled and a way to launch titles from `/data/homebrew` (tested with ShadowMountPlus),
  and FTP access to the console.
- A computer with **Docker**, about **60 GB** free disk space and 16 GB of memory.
- **DiRT 3 Complete Edition**, PC (Steam): the folder that holds `dirt3_game.exe`
  (SHA-256 `92fa8ab2…`, the file the recompiler was fitted to).
- The **DiRT 3 recompilation source tree** next to this folder as `../dirt3-recomp-src` (or set `DIRT3_SRC`).
  It is not part of this repository and has no public home yet; see [docs/SOURCE-TREE.md](docs/SOURCE-TREE.md)
  for what it is and which of its changes the port relies on.

## Build

```bash
GAME_DIR=/path/to/Dirt3 ./build.sh
```

Or copy the game folder to `gamedata/Dirt3/` and run `./build.sh`.

By default the build uses the Docker volume `dirt2ps5-build-data` for the PS5 toolchain, so a machine that
already built the DiRT 2 port skips the 1 to 2 hour toolchain step. On a new machine the first run builds the
toolchain; set `BUILD_VOLUME=<name>` to keep it under another name. DiRT 3 builds in its own folders inside
the volume (`tree-dirt3`, `game-dirt3`).

The result is `dist/PPSA99778/`. Steps can also be run alone: `./build.sh toolchain`, `./build.sh lift`
(needed again whenever `cfg3` in the source tree changes), `./build.sh title`. `NO_GAME=1` leaves the game
files (14 GB) out of `dist/`.

## Install on the console

1. Copy `dist/PPSA99778` to `/data/homebrew/PPSA99778` with FTP.
2. If you built with `NO_GAME=1`, also copy your game folder (the one with `dirt3_game.exe`, any folder
   name) into `/data/homebrew/PPSA99778/`, for example `/data/homebrew/PPSA99778/Dirt3/`.
3. Let ShadowMountPlus rescan, then start **DiRT 3 Recompiled** from the home screen.

The first start compiles shaders while it runs, so expect some stutter until the game has seen them.

Everything the port writes goes in `/data/homebrew/PPSA99778/data/`, beside the game folder (which is never
touched): `boot.txt` (start-up steps, written first), `dirt3.log`, your profile and your settings (under
`C/Users/Player/Documents/My Games/DiRT3/`). If the game does not start, `boot.txt` says why (for example
"game folder not found"). To reset the settings, delete the two files in
`C/Users/Player/Documents/My Games/DiRT3/hardwaresettings/`; they are written again on the next start.

### Switch files

Empty files, or one-line files, in the `data` folder:

| File | Effect |
|---|---|
| `novsync` | turn vertical sync off |
| `fpscap` | frame cap, the number inside the file (for example `30`) |
| `output` | output height: `1080`, `1440` or `2160` |
| `verbose` | keep the whole log (by default `dirt3.log` holds errors, crash reports and the game folder line only) |
| `bench` | log extra frame-time detail |
| `profile` | write a CPU profile to the log |
| `compilethreads` | number of shader-compiler threads (default 4) |

The log, crash reports and how to name a crash are in [docs/DEBUGGING.md](docs/DEBUGGING.md).

## How it is built

`build.sh` runs a Fedora container: it reuses (or builds) the PS5 toolchain from pinned revisions
(`tools/pins.env`), copies the DiRT 3 source tree and applies the PS5 port (`ps5/patches/dirt3`,
`ps5/overlay`), recompiles your executable, builds SDL3, OpenAL Soft, FFmpeg and DXVK 3.1.1
(`ps5/patches/dxvk`) for the console and links everything with RADV into a signed title.

```
build.sh                 entry point (host side)
tools/                   pinned revisions and the container steps (toolchain, lift, sources, title)
ps5/patches/dirt3/       the port's changes to the DiRT 3 source tree, applied in file-name order
ps5/patches/dxvk/        the port's changes to DXVK
ps5/overlay/             new files the port adds to the tree (platform layer, glyph patch, keyboard)
ps5/title/               the title's metadata (param.json)
art/                     your own home screen art (optional, ignored by git)
cache/                   the shader cache (optional, ignored by git)
docs/                    the source tree and debugging notes
```

## Licences and credits

See [NOTICE.md](NOTICE.md). DiRT 3 is the property of Codemasters; this project is not affiliated with or
endorsed by Codemasters, Electronic Arts or Sony.

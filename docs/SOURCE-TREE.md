# The DiRT 3 recompilation source tree

This repository holds only what the PS5 port adds: the build scripts, the patches in `ps5/patches`
and the new files in `ps5/overlay`. The recompilation itself (lifter, runtime, Win32/D3D9 shims) is
the DiRT 3 source tree, which `build.sh` reads from `DIRT3_SRC` (default `../dirt3-recomp-src`). It is
based on [XITRIX/Dirt-2-Recomp](https://github.com/XITRIX/Dirt-2-Recomp), which has no licence file, so
it is not copied here (see [NOTICE.md](../NOTICE.md)).

`build.sh` copies the tree, applies `ps5/patches/dirt3/*.patch` in file-name order to the copy, adds
`ps5/overlay`, and lifts and builds the result. The tree itself is never modified by the build.

## Changes the PS5 port expects in the tree

These live in the tree, not in a patch, because they are not PS5-specific code paths of their own (they
fix DiRT 3 behaviour for every platform, or are guarded by `__PROSPERO__` inside shared files). A tree
without them builds, but the matching feature is missing:

| File | Change |
|---|---|
| `shims/d3d9/bridge.cpp` | `dirt3_ps5_set_output` call in `CreateDevice`; on PS5 `present_window()` keeps the SDL window at the size of the output surface (`dirt3_ps5_output_size`, `platform/ps5/ps5_vulkan.cpp`) instead of letting it go fullscreen at the dummy display's 1080p, which put the picture in a corner of the screen |
| `shims/steam/steam_offline.cpp` | `f_006D2600` and `f_006D2800` stubs: the game's Steam Cloud uploads call `SteamRemoteStorage()` unchecked, and the offline shim returns NULL there; the post-race replay upload crashed |
| `shims/xlive/xlive.cpp` | `f_00401070` and `f_00401080`: the Steam executable carries its own xlive stubs (`>>> NOT IMPLEMENTED: …`) that replaced the shim's keyboard, so the profile name could not be changed |
| `cfg3/hooks.txt` | the four hooked addresses above (`006D2600`, `006D2800`, `00401070`, `00401080`) |
| `shims/frontend/menu_patch.cpp` | the graphics-menu patch understands DiRT 3's `fe_graphics_options` screen, its space-separated pad order and rows without `IBGlyphLink` (the PS5 STATS row) |
| `platform/sdl/sdl_main.cpp` | first start: a missing config is seeded (on PS5 `ps5_seed_settings`) before the resolution check |

The lifter needs a re-lift (`./build.sh lift`) whenever `cfg3` changes.

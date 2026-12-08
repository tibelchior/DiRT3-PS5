# Notices

This repository contains only the changes and build scripts for the PS5 port. It contains no game
data, no Sony software and no keys.

- **DiRT 3 recompilation** (runtime, recompiler, shims): the local DiRT 3 source tree, based on
  XITRIX/Dirt-2-Recomp. That repository had no licence file, so this repository does not copy its
  code: `build.sh` reads the tree from `DIRT3_SRC`, and only our PS5 changes are included (the
  patch in `ps5/patches/dirt3` and the new files in `ps5/overlay`). Ask its author before
  redistributing built binaries.
- **PS5 toolchain, payload SDK and Vulkan driver**: mihawk-99/PS5_Vulkan, PS5_PayloadSDK and
  PS5_Mesa, fetched at pinned commits (GPL-3.0 and Mesa's licences). A finished title links their
  code, so share built titles only together with the source obligations those licences require.
- **DXVK** (zlib licence), **SDL3** (zlib), **OpenAL Soft** (LGPL), **FFmpeg** (LGPL),
  **Ogg/Vorbis** (BSD): fetched during the build and linked statically.
- **DiRT 3** is the property of Codemasters. This project is not affiliated with or
  endorsed by Codemasters, Electronic Arts or Sony. You need your own legal copy of the game.
- The shader cache, if you download it, was generated from the game's own shaders.

## Performance panel (outrun2-decomp)

The performance panel (L3+R3), in `ps5/overlay/Dirt3/platform/ps5/perf_panel.h`, takes its look and its 10-second history from the performance overlay of
[r4dius/outrun2-decomp](https://github.com/r4dius/outrun2-decomp) (commit 260995b) by r4dius and contributors. Its
README releases it under the MIT License and asks that reuse keeps a reference to the project and its contributors.
The `LICENSE` file that README mentions was not in the repository at that commit, so the standard MIT text follows.

Copyright (c) r4dius and contributors (outrun2-decomp)

> Permission is hereby granted, free of charge, to any person obtaining a copy of this
> software and associated documentation files (the "Software"), to deal in the Software
> without restriction, including without limitation the rights to use, copy, modify,
> merge, publish, distribute, sublicense, and/or sell copies of the Software, and to
> permit persons to whom the Software is furnished to do so, subject to the following
> conditions:
>
> The above copyright notice and this permission notice shall be included in all copies
> or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED,
> INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A
> PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT
> HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF
> CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE
> OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

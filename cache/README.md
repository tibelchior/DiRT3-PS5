# Shader cache (optional)

Without these files the game still runs. It builds its shader cache while you play, so the
first races stutter a little until it has seen every shader.

The three files here were recorded on a PS5 while playing and are copied next to `eboot.bin`
by `build.sh` when present:

- `dirt3.dxvk.bin` and `dirt3.dxvk.lut`: DXVK's shader cache
- `dirt3.pipelines`: the list of graphics pipelines to prepare while the game loads

They are generated from DiRT 3's own shaders and only fit DiRT 3 Complete Edition on this build. They are
published as a separate download next to the release, not inside this repository, and are
listed in `.gitignore`.

To make your own: play for a while, copy the three files from
`/data/homebrew/PPSA99778/data/` on the console into a folder, then run
`ps5/make_shipped_cache.sh <folder>` and copy the result back into this folder.

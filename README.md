# audio-forge

Free in-browser audio converter and stem splitter. Your audio never leaves your device. We never store or log IP addresses.

Try it: <https://audio-forge.havv-tools.workers.dev>

- Converts to WAV, FLAC, Opus and MP3.
- Splits a song into 2 stems (vocals, instrumental) or 4 (vocals, drums, bass, other) with HTDemucs, on your GPU or, on a desktop, your CPU.

This repository only groups the two projects as Git submodules, with the same layout as the owner's workspace. The code lives in the submodule repositories:

| Path | Repository | What it is |
|---|---|---|
| `rust/apps/audio-forge` | [havv-workspaces/rust-audio-forge](https://github.com/havv-workspaces/rust-audio-forge) | Rust core (probe, decode, resample, encode), WebAssembly bindings, the MP3 encoder, and the Cloudflare Worker for anonymous format counters |
| `react/apps/audio-forge` | [havv-workspaces/react-audio-forge](https://github.com/havv-workspaces/react-audio-forge) | React UI: conversion and stem splitting in Web Workers |

The submodule pointers here are updated by hand, so they can lag behind the `dev` branch of each repository.

[Tiếng Việt](README.vi.md)

## Clone

```sh
git clone --recurse-submodules https://github.com/havv-workspaces/audio-forge.git
# already cloned without submodules:
git submodule update --init
```

The Rust part builds on its own. The UI also needs a private shared library, so it cannot be built from these repositories alone. Details, formats and limits: see each repository's README.

## License

MIT for the code here and in both repositories. The model and the MP3 encoder have their own licenses (HTDemucs: MIT; LAME: GNU LGPL).

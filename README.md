# atlas-138-basic-sampler-vst

**Eight pads** · Trigger slices or a multisample kit from eight pads.

![Atlas 138 Eight pads CLAP editor with Bank, Tune, Choke and Velocity controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [codenamegary/basic-sampler-vst](https://github.com/codenamegary/basic-sampler-vst) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 8-pad polyphonic VST3 sampler written from scratch with hand-rolled COM vtables — no JUCE, no SDK, no nih-plug

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-138-basic-sampler-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-138-basic-sampler-vst-linux-x86_64.clap.tar.gz` — extract `atlas-138-basic-sampler-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-138-basic-sampler-vst-macos-arm64.clap.tar.gz` — extract `atlas-138-basic-sampler-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=138 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_138_basic_sampler_vst.so` to `atlas-138-basic-sampler-vst.clap`.
On macOS, package `target/release/libatlas_138_basic_sampler_vst.dylib` into `atlas-138-basic-sampler-vst.clap/Contents/MacOS/atlas-138-basic-sampler-vst`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

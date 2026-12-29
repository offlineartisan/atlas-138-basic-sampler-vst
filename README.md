# atlas-138-basic-sampler-vst

**Eight pads** · Trigger slices or a multisample kit from eight pads.

![Atlas 138 Eight pads Scandinavian Portable CLAP editor with Bank, Tune, Choke and Velocity controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [codenamegary/basic-sampler-vst](https://github.com/codenamegary/basic-sampler-vst) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Scandinavian Portable UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — 8-pad polyphonic VST3 sampler written from scratch with hand-rolled COM vtables — no JUCE, no SDK, no nih-plug

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-138-basic-sampler-vst/releases) page:

- **Linux (`x86_64`)**: `atlas-138-basic-sampler-vst-linux-x86_64.clap.tar.gz` — extract `atlas-138-basic-sampler-vst.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-138-basic-sampler-vst-macos-arm64.clap.tar.gz` — extract `atlas-138-basic-sampler-vst.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Scandinavian Portable** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

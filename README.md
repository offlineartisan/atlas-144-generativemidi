# atlas-144-generativemidi

**Orbit generator** · Generate patterns with evolving musical rules.

![Atlas 144 Orbit generator CLAP editor with Pulses, Chaos, Span and Seed controls](docs/screenshot.png)

[More in MIDI and tuning](https://github.com/offlineartisan/gedk-atlas#midi-and-tuning) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [joshband/GenerativeMIDI](https://github.com/joshband/GenerativeMIDI) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Euclidean + Markov + cellular automata + Lorenz/Brownian/Perlin + L-system MIDI generator

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-144-generativemidi/releases) page:

- **Linux (`x86_64`)**: `atlas-144-generativemidi-linux-x86_64.clap.tar.gz` — extract `atlas-144-generativemidi.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-144-generativemidi-macos-arm64.clap.tar.gz` — extract `atlas-144-generativemidi.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=144 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_144_generativemidi.so` to `atlas-144-generativemidi.clap`.
On macOS, package `target/release/libatlas_144_generativemidi.dylib` into `atlas-144-generativemidi.clap/Contents/MacOS/atlas-144-generativemidi`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

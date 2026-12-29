# atlas-063-transformant

**Vowel crusher** · Push a sound through comb and vowel filters.

![Atlas 063 Vowel crusher CLAP editor with Vowel, Throat, Grind and Bits controls](docs/screenshot.png)

[More in Modulation and pitch](https://github.com/offlineartisan/gedk-atlas#modulation-and-pitch) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [igorski/transformant](https://github.com/igorski/transformant) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Multichannel formant filter crushed with distortion/bitcrush

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-063-transformant/releases) page:

- **Linux (`x86_64`)**: `atlas-063-transformant-linux-x86_64.clap.tar.gz` — extract `atlas-063-transformant.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-063-transformant-macos-arm64.clap.tar.gz` — extract `atlas-063-transformant.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=63 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_063_transformant.so` to `atlas-063-transformant.clap`.
On macOS, package `target/release/libatlas_063_transformant.dylib` into `atlas-063-transformant.clap/Contents/MacOS/atlas-063-transformant`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)

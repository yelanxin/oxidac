<div align="center">

<img src="assets/logo.png" alt="Oxidac" width="128" height="128">

# Oxidac

**High-resolution music player for Linux, macOS and Windows, written in Rust.**

</div>

- **Bit-perfect playback** — ALSA and USB (Rawlink) on Linux, CoreAudio
  exclusive/integer mode on macOS
- **Media source plugins** — TIDAL streaming and a local music library
- **CUE sheet support** — whole-image rips split into tracks (GBK cue files welcome)
- **Integrated DSP** — PEQ, convolution, tube/tape color, widener, limiter, resampler
- Spectrum visualizer, LUFS/DR metering, synced lyrics, MPRIS, Last.fm/ListenBrainz

Every platform shares one audio engine and application layer; only the user
interface differs — GTK4/libadwaita on Linux, SwiftUI on macOS, WinUI on
Windows.

## Platform support

The macOS build is newer and still catching up: playback quality is on par,
the browsing surface is not yet. A Windows build is in progress — WASAPI
exclusive mode is where its bit-perfect output will come from.

| | Linux | macOS | Windows |
|---|:---:|:---:|:---:|
| **Media sources** | | | |
| Local library (FLAC / APE / WAV / CUE …) | ✅ | ✅ | 🚧 |
| TIDAL streaming | ✅ | — | 🚧 |
| **Playback** | | | |
| Bit-perfect output | ✅ ALSA / USB Rawlink | ✅ CoreAudio | 🚧 WASAPI |
| Exclusive device access | ✅ | ✅ hog mode | 🚧 |
| Integer mode (no float conversion) | ✅ | ✅ non-mixable | 🚧 |
| Automatic sample-rate switching | ✅ | ✅ | 🚧 |
| Hardware volume (DAC feature unit) | ✅ | ✅ | 🚧 |
| Gapless | — | — | — |
| **Library & browsing** | | | |
| Tracks / Albums / Artists | ✅ | ✅ | 🚧 |
| Playlists, Mixes, History, Search | ✅ | — | 🚧 |
| Cover art | ✅ | — | 🚧 |
| **Features** | | | |
| DSP chain (PEQ, convolver, tape, tube, …) | ✅ | — | 🚧 |
| Spectrum visualizer, LUFS / DR metering | ✅ | — | 🚧 |
| Synced lyrics | ✅ | — | 🚧 |
| MPRIS / media keys | ✅ | — | 🚧 |
| Last.fm / ListenBrainz scrobbling | ✅ | — | 🚧 |
| Remote control (HTTP/JSON-RPC) | ✅ | — | 🚧 |

✅ available &nbsp;·&nbsp; — not yet on this platform &nbsp;·&nbsp; 🚧 coming

## Install

Grab the build for your platform from
[Releases](https://github.com/yelanxin/oxidac/releases).

**Linux** — `chmod +x` the binary and run.
Requires x86_64, GTK 4.14+, libadwaita 1.5+, WebKitGTK 6.0 (for TIDAL browser
login), ALSA.

**Windows** — not released yet.

**macOS** — unzip and drag `Oxidac.app` to Applications.
Requires macOS 14+ on Apple silicon. The app is ad-hoc signed rather than
notarised, so the first launch needs Control-click → Open, or
`xattr -dr com.apple.quarantine /Applications/Oxidac.app`.

## License

Proprietary freeware. Binaries are free to use; the source repository is private.
Monkey's Audio decoding © Matthew T. Ashland (see THIRD-PARTY notices in the About dialog).

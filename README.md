# Oxidac

High-resolution music player for Linux, written in Rust.

- **Bit-perfect playback** — direct ALSA and USB (Rawlink) output, RT-scheduled
- **Media source plugins** — TIDAL streaming and a local music library, switchable live
- **Zero-copy decode paths** for FLAC / APE / WAV, plus MP3 / AAC / ALAC / Vorbis / AIFF
- **CUE sheet support** — whole-image rips split into tracks (GBK cue files welcome)
- **Integrated DSP** — PEQ, convolution, tube/tape color, widener, limiter, resampler
- Spectrum visualizer, LUFS/DR metering, synced lyrics, MPRIS, Last.fm/ListenBrainz

## Install

Grab the binary from [Releases](https://github.com/yelanxin/oxidac/releases),
`chmod +x` and run.

Runtime requirements: Linux x86_64, GTK 4.14+, libadwaita 1.5+, WebKitGTK 6.0
(for TIDAL browser login), ALSA.

## License

Proprietary freeware. Binaries are free to use; the source repository is private.
Monkey's Audio decoding © Matthew T. Ashland (see THIRD-PARTY notices in the About dialog).

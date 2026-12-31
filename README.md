# Bloom Studio (Local) — Offline Chord Lab + FL Studio Export

**Bloom Studio** is a local-first, offline Windows companion for generating chord progressions and exporting producer-ready assets for FL Studio.  
It bundles the Bloom Create experience into a standalone app with **no telemetry, no external links, and no network access**.

> Built for speed: pick a preset + timbre, audition chords, and export MIDI/WAV/key sheets straight into an FL Studio workflow.

## Why this exists

Most chord tools slow you down with logins, paywalls, web requests, or exports that don't match what you heard. Bloom Studio keeps the creative loop local and immediate:

- **Offline by default** (works with no internet)
- **What-you-hear exports** (rendered WAV matches the selected timbre/preset)
- **FL Studio-friendly output** (MIDI + key sheet + folder-per-preset)
- **Zero setup friction** (single `.exe`, no installer)

## Features

- **Standalone Windows app** (`BloomStudio.exe`, WebView2-based)
- **Create-focused UI** (distraction-free Bloom Create workspace)
- **Timbres / samples:** Supersaw, Strings, Organ, Glass
- **FL Studio export bar** with one-click actions:
  - Export Chords + Sample -> Folder
  - Export Chords (.mid + .txt)
  - Export Sample (.wav)
  - Choose output folder / open last export folder
- **Per-preset export folders** with clean naming
- **Light/Dark mode** follows Windows theme (including live changes)
- **Local privacy posture:** no analytics, no telemetry, no external network calls

## Export output (per preset)

Each export creates a folder named after the preset:

```text
<Parent>\<Preset Name>\
  <preset>.mid                # chords (120 BPM), FL Studio importable
  <preset>-keys.txt           # keys/notes/MIDI numbers/bars/hold+glide timing
  <preset>-<timbre>.wav       # 44.1kHz 16-bit stereo render (includes glides/tail)
  <preset>-info.txt           # summary: preset, timbre, tempo, duration, files
```

### FL Studio import tips

- Drag the `.wav` directly into the **Playlist** for the exact rendered sound.
- Import the `.mid` via **Channel Rack -> File -> Import MIDI** (or drag onto Channel Rack).
- Use `-keys.txt` for manual layering, notation, or quick chord reference.
- Note: standard MIDI cannot encode Bloom's pitch glides, so the WAV is the faithful audio reference.

## Quick start

1. Download/clone this repo.
2. Double-click `BloomStudio.exe` (Windows 11 recommended; WebView2 runtime required).
3. Pick a preset and timbre in the Create UI.
4. Click **Export Chords + Sample -> Folder** and choose a parent folder.
5. Drag the exported `.wav` / `.mid` into FL Studio.

## Repo contents

- `BloomStudio.exe` - standalone Windows app
- `BloomStudio-README.txt` - original local release notes
- `bloom-local/` - offline Bloom page/assets used by the local build
  - `index.html` (embedded offline app page)
  - fonts/audio/images/_astro assets

## "1000x better" roadmap (the farm)

The goal is to turn Bloom Studio into a producer-grade local chord factory. High-impact next upgrades:

### Export & DAW workflow
- Batch export **all presets** (and/or all timbres) in one click
- Export stems/layers (chords pad, bass root, plucks, arp) as separate WAVs
- WAV bit-depth/sample-rate options (24-bit, 48kHz) + normalize/trim controls
- MIDI variants: chords-only, melody guide, bassline, arp pattern
- FL Studio project template / Patcher preset companion exports
- Drag-and-drop export targets and "last used preset" session restore

### Music intelligence
- Scale lock + key transpose across the whole progression
- Humanize timing/velocity and swing controls
- Chord inversion/voicing editor (open/closed/drop-2/spread)
- Rhythm presets (1/4, 1/8, sidechain pump patterns, syncopation)
- Progression generator modes (dark, uplifting, jazzy, phonk, lo-fi, cinematic)

### Sound & preview
- More timbres + macro controls (filter, attack/release, width, reverb)
- Real-time waveform/spectrum preview and loudness meter
- Preset audition browser with tags/favorites/search

### Productization
- Reproducible build script for the `.exe` (source + packaging pipeline)
- Signed releases + checksums
- Plugin-ready architecture (VST/AU bridge later, local-first)
- Test harness for export correctness (MIDI note/timing snapshots)

## Privacy / security notes

- Designed for local/offline use.
- The local Bloom copy removes analytics/pixels/remote API endpoints.
- The Windows app is intended to restrict navigation to local/data/blob/about URIs.

## Contributing

Ideas and PRs welcome. High-value contributions:
- export format improvements
- FL Studio workflow integrations
- preset/music theory features
- reproducible build tooling
- bug reports with preset + export details

## License

MIT (for this repository's packaging/docs/scripts). See `LICENSE`.

If you redistribute third-party assets/binaries, ensure you have the rights to do so and keep their notices.

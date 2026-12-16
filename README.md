<div align="center">

# ComfyPads

**A 64-pad drum workstation in a single HTML file.**

Play the built-in synthesized kit, load your own samples, record from the
microphone, build a pattern on the 16-step sequencer, and export it as WAV.
No account, no install, and no server holding your music.

[![Version](https://img.shields.io/badge/version-v2.0-blue)](https://github.com/TheComfyProject/ComfyPads/releases/tag/v2.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyPads/)

### **[TRY IT ONLINE](https://thecomfyproject.github.io/ComfyPads/) · [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyPads/releases/latest)**

![ComfyPads](docs/screenshots/comfypads.png)


</div>

## Highlights

- **Single file**: the whole app is one self-contained HTML file (about 123 KB) with no CDN dependencies; it runs offline from a local file
- **64 velocity pads, 4 banks (A–D)**: hit position sets velocity (center is hardest, or use FULL LEVEL), pads light up yellow to red with velocity, multi-touch and keyboard playing included. Bank A holds the built-in kit; B–D start empty for your own samples
- **Rebuilt synthesized kit**: layered classic analog-style kick, snare, hats, clap and toms with transient clicks, time-varying filters, saturation and stereo width, rendered once at startup. A zero-latency soft limiter on the master keeps the mix together, in playback and export alike
- **Performance tools**: NOTE REPEAT (1/4 to 1/32, triplets included, synced to the transport), 16 LEVELS (velocity or tune), choke groups (hats choke each other by default), hold ERASE + pad to clear a pad, and UNDO for pattern edits
- **Pad knobs and data dial**: drag or scroll six rotary knobs (tune, volume, pan, filter, attack, decay) and the tempo dial; double-click a knob to reset it. The color display shows an RGB waveform (low = red, mid = green, high = blue) with draggable trim handles
- **Your own sounds**: load an audio file onto any pad, drag and drop onto a pad, or record up to 30 seconds from the microphone
- **Per-pad shaping**: pitch, volume, pan, low-pass filter, attack, decay, reverse, mute, solo, choke group and waveform trim for every one of the 64 pads
- **Step sequencer**: classic 4-color 16-step strip with per-step velocity (wheel or Shift+click), a full pattern grid per bank, BPM with tap tempo, swing slider (50–75%), input quantize (off, 1/8 or 1/16), metronome, and REC / OVERDUB live recording that layers hits over the existing pattern
- **WAV export**: render 1, 2, 4 or 8 loops offline to a 16-bit stereo WAV file, with every bank, velocity, choke, swing, pan, trim and pad setting applied, through the same master limiter you hear
- **Saved locally**: pattern, tempo, swing, quantize, pad settings, trims and your loaded or recorded samples are stored in IndexedDB and restored on reload. Data saved by v1.0 migrates automatically into bank A
- **English-only UI**

## Getting Started

### Option 1: Use it online

Open the [live demo](https://thecomfyproject.github.io/ComfyPads/) in a modern browser.

### Option 2: Download and run locally

Download `ComfyPads.html` from the [latest release](https://github.com/TheComfyProject/ComfyPads/releases/latest) and open it in a modern browser. Everything except the update check works offline, including from a local file.

### Making a beat

1. Hit pads (center = harder), or use the keyboard rows shown under the pad grid. Space starts and stops the sequencer, Shift+1–4 switches pad banks.
2. Select a pad and toggle steps in the 4-color strip, or open the 16x16 GRID to edit a whole bank at once. Wheel or Shift+click on a step sets its velocity.
3. Press REC (or OVERDUB while playing) and hit pads to layer them into the pattern with the quantize setting you picked. Hold ERASE and hit a pad to clear it; UNDO takes back pattern edits.
4. Turn on NOTE REPEAT and hold a pad for synced rolls, or 16 LEVELS to play one pad across all 16 pads at graded velocity or tune.
5. To use your own sound, select a pad (empty banks B–D are ready) and choose LOAD SAMPLE, drop an audio file on the pad, or use REC MIC. RESET PAD restores the built-in sound on bank A and clears pads on other banks.
6. Choose EXPORT AUDIO, pick the number of loops, and download the WAV.

## How It Works and Privacy

All audio is synthesized, decoded, recorded and rendered inside your browser. Loaded files and microphone recordings are never uploaded.

Your pattern and samples are stored only in your browser's IndexedDB storage on your device. Anyone with access to that browser profile can play them back, and clearing site data deletes them. If saving fails, for example because the browser storage quota is full, ComfyPads says so in the footer and keeps your work for the current session only.

The microphone is only used while you are recording a pad, and the microphone stream is stopped as soon as recording ends. Browsers may require a secure context (HTTPS or a local file) before allowing microphone access.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. That version file is the only network request the app makes.

## Known Limitations

- Export is WAV only. There is no MP3 or FLAC export.
- The sequencer holds one 16-step pattern (across all 64 pads). There are no multiple patterns or song mode.
- 16 LEVELS in tune mode plays graded pitch live, but recording it stores velocity only; the per-hit pitch is not saved in the pattern.
- Loaded samples are limited to 25 MB and 120 seconds each; microphone recordings stop automatically at 30 seconds.
- Which audio formats can be loaded depends on what your browser can decode. WAV works everywhere; other formats vary.
- Pad decay is an amplitude envelope of at most 10 seconds. At its maximum the full sample plays; lower settings shape the tail and can cut long samples short.
- Export is peak-normalized only when the mix would otherwise clip, so the exported level can differ slightly from what you hear.
- Saved data is tied to one browser profile on one device. There is no sync and no project file export.
- Microphone recording on real hardware, multi-touch pad playing on real devices, and Safari have not been verified yet.

## Version

- v2.0 (current)

## Third-Party Software

None. ComfyPads uses no libraries, fonts or other third-party assets; the interface, synthesized kit and WAV encoder are all contained in the single HTML file.

## License

MIT. See [LICENSE](LICENSE).

<div align="center">

# ComfyMusic

**English** · [日本語](README.ja.md)

**A 16-pad drum workstation in a single HTML file.**

Play the built-in synthesized kit, load your own samples, record from the
microphone, build a pattern on the 16-step sequencer, and export it as WAV.
No account, no install, and no server holding your music.

[![Version](https://img.shields.io/badge/version-v1.0-blue)](https://github.com/TheComfyProject/ComfyMusic/releases/tag/v1.0)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://thecomfyproject.github.io/ComfyMusic/)

### **[TRY IT ONLINE](https://thecomfyproject.github.io/ComfyMusic/) · [DOWNLOAD THE RELEASE](https://github.com/TheComfyProject/ComfyMusic/releases/latest)**

![ComfyMusic](docs/screenshots/comfymusic.png)

</div>

## Highlights

- **Single file**: the whole app is one self-contained HTML file (about 98 KB) with no CDN dependencies; it runs offline from a local file
- **16 pads, synthesized kit**: kick, snare, hats, toms, clap and more are generated with the Web Audio API, so there are no sample downloads
- **Your own sounds**: load an audio file onto a pad, drag and drop onto a pad, or record up to 30 seconds from the microphone
- **Per-pad shaping**: pitch, volume, pan, low-pass filter, attack, decay, reverse, mute, solo and waveform trim for every pad
- **Step sequencer**: 16 steps per pad, a full 16x16 grid view, BPM with tap tempo, swing, input quantize (off, 1/8 or 1/16), metronome and live recording into the pattern
- **WAV export**: render 1, 2, 4 or 8 loops offline to a 16-bit stereo WAV file, with swing, pan, trim and every pad setting applied
- **Saved locally**: pattern, tempo, swing, quantize, pad settings, trims and your loaded or recorded samples are stored in IndexedDB and restored on reload
- **English and Japanese UI**: switch with the EN / JP buttons; the choice is saved too

## Getting Started

### Option 1: Use it online

Open the [live demo](https://thecomfyproject.github.io/ComfyMusic/) in a modern browser.

### Option 2: Download and run locally

Download `ComfyMusic.html` from the [latest release](https://github.com/TheComfyProject/ComfyMusic/releases/latest) and open it in a modern browser. Everything except the update check works offline, including from a local file.

### Making a beat

1. Click pads, or use the keyboard rows shown under the pad grid, to play sounds. Space starts and stops the sequencer.
2. Select a pad and toggle steps in the strip under the waveform, or open the 16x16 grid to edit every pad at once.
3. Press REC, then PLAY, and hit pads to record them into the pattern with the quantize setting you picked.
4. To use your own sound, select a pad and choose LOAD SAMPLE, drop an audio file on the pad, or use REC MIC. RESET PAD restores the built-in sound and settings.
5. Choose EXPORT AUDIO, pick the number of loops, and download the WAV.

## How It Works and Privacy

All audio is synthesized, decoded, recorded and rendered inside your browser. Loaded files and microphone recordings are never uploaded.

Your pattern and samples are stored only in your browser's IndexedDB storage on your device. Anyone with access to that browser profile can play them back, and clearing site data deletes them. If saving fails, for example because the browser storage quota is full, ComfyMusic says so in the footer and keeps your work for the current session only.

The microphone is only used while you are recording a pad, and the microphone stream is stopped as soon as recording ends. Browsers may require a secure context (HTTPS or a local file) before allowing microphone access.

## Updates

On startup, the app checks `version.json` in this repository. If a newer version is available, a notice appears with a link to the release. When offline or the check fails, it shows that updates could not be checked. That version file is the only network request the app makes.

## Known Limitations

- Export is WAV only. There is no MP3 or FLAC export.
- The sequencer holds one 16-step pattern. There are no multiple patterns, song mode or per-step velocity.
- Loaded samples are limited to 25 MB and 120 seconds each; microphone recordings stop automatically at 30 seconds.
- Which audio formats can be loaded depends on what your browser can decode. WAV works everywhere; other formats vary.
- Pad decay is an amplitude envelope of at most 10 seconds, so very long samples can be cut short unless decay is raised.
- Export is peak-normalized only when the mix would otherwise clip, so the exported level can differ slightly from what you hear.
- Saved data is tied to one browser profile on one device. There is no sync and no project file export.

## Third-Party Software

None. ComfyMusic uses no libraries, fonts or other third-party assets; the interface, synthesized kit and WAV encoder are all contained in the single HTML file.

## License

MIT. See [LICENSE](LICENSE).

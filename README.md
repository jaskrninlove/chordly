# 🎵 Chordly

> **Play any chord. Sing anything.**  
> A beautiful, browser-based ambient chord pad for musicians, singers, and creators — no instrument required.

![Chordly](https://img.shields.io/badge/version-1.0.0-a78bfa?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-38bdf8?style=flat-square)
![No Dependencies](https://img.shields.io/badge/dependencies-zero-22c55e?style=flat-square)
![Browser](https://img.shields.io/badge/runs%20in-any%20browser-f8fafc?style=flat-square)

---

## What is Chordly?

Chordly is an **omnichord-style web app** that lets you tap any chord and hear it play as a continuous, lush ambient pad — so you can sing over it, practice, compose, or just vibe. Inspired by instruments like the omnichord, but built with a modern Apple-inspired glass UI and a fully synthesized sound engine.

No plugins. No sign-up. No downloads. Just open and play.

---

## Features

- **Infinite ambient pad** — chords sustain forever until you switch or stop
- **3 beautiful sound presets**
  - `Strings` — warm violin/cello pad with additive harmonics and body resonance
  - `Choir` — vocal "aah" formant synthesis with breath modulation
  - `Glass` — crystal-clear sine harmonic shimmer
- **Full chord library** — Major, Minor, Dom7, Maj7, m7, Sus2, Sus4, Add9, Maj9, Aug, Dim, Power, 6th, m6, m9
- **All 12 root keys** — instant transposition, no music theory needed
- **Smooth crossfade** — tap a new chord and it glides in over 1.8 seconds
- **Hall reverb** — 4-second convolution reverb baked in
- **Live waveform visualizer** — see your sound in real time
- **Attack & Tremolo controls** — shape the swell and breathe of the pad
- **Apple-inspired glass UI** — dark glass morphism, ambient blobs, Inter typography
- **Zero dependencies** — pure HTML + CSS + Web Audio API, one file

---

## Getting Started

### Option 1 — Just open it
Download `chord-player.html` and open it in any modern browser. That's it.

```bash
open chord-player.html
```

### Option 2 — Serve locally
```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080/chord-player.html`

### Option 3 — Deploy to the web
Drop `chord-player.html` onto any static host:

| Platform | Command |
|----------|---------|
| **Netlify** | Drag & drop the file at netlify.com/drop |
| **Vercel** | `vercel --prod` |
| **GitHub Pages** | Push to `gh-pages` branch |
| **Surge** | `surge chord-player.html` |

---

## How to Use

1. **Pick a key** — tap any of the 12 root keys at the top (C, C#, D…)
2. **Tap a chord** — the pad starts playing immediately, sustained forever
3. **Sing** — use your voice, hum, or play another instrument on top
4. **Switch chords** — tap another card and it crossfades smoothly
5. **Stop** — hit the Stop button for a graceful fade-out

### Sound Controls

| Control | What it does |
|---------|-------------|
| **Volume** | Master output level |
| **Octave** | Shifts all chords up or down (2–5) |
| **Attack** | How slowly the pad swells in (0.2s snap → 6s cinematic) |
| **Tremolo** | LFO rate — slow dreamy pulse to fast vibrato |
| **Strings / Choir / Glass** | Switch sound preset live |

---

## Sound Engine

Chordly uses the **Web Audio API** with a custom additive synthesis engine — no audio samples required.

```
Oscillator bank (7 harmonics per note)
    └── Per-harmonic vibrato LFO
    └── Body resonance filter (strings: 250Hz bandpass)
    └── Formant filters (choir: F1 800Hz, F2 1200Hz, F3 2700Hz)
        └── Voice gain (slow attack envelope)
            └── Master gain
                └── Low-pass filter (3800Hz, silky highs)
                    └── High shelf (+3dB air at 5000Hz)
                        ├── Dry path
                        └── Convolution reverb (4.2s hall)
                            └── Analyser → Output
```

Each chord voice is doubled with a slightly detuned layer for stereo width. The root note gets a sub-octave sine for warmth.

---

## Browser Support

| Browser | Support |
|---------|---------|
| Chrome / Edge | Full |
| Firefox | Full |
| Safari | Full (iOS too) |
| Opera | Full |

Requires Web Audio API — supported in all modern browsers since 2014.

---

## Project Structure

```
chordly/
├── chord-player.html     # The entire app (self-contained)
├── README.md             # You are here
├── CHANGELOG.md          # Version history
├── CONTRIBUTING.md       # How to contribute
├── LICENSE               # MIT License
└── .github/
    └── ISSUE_TEMPLATE/
        ├── bug_report.md
        └── feature_request.md
```

---

## Roadmap

- [ ] MIDI keyboard input support
- [ ] Record & export loops as WAV
- [ ] Custom chord builder (pick your own intervals)
- [ ] More presets: Piano, Flute, Cello solo, Pad synth
- [ ] Mobile touch optimizations (multi-touch chord switching)
- [ ] Chord progression sequencer / loop mode
- [ ] Share a progression via URL

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) first.

```bash
# Fork the repo, then:
git clone https://github.com/jaskrninlove/chordly.git
cd chordly

# Make your changes to chord-player.html
# Test in at least Chrome and Firefox
# Submit a pull request
```

---

## License

MIT — see [LICENSE](LICENSE) for details.  
Free to use, modify, and ship in your own projects.

---

## Acknowledgements

- Web Audio API by the W3C Audio Working Group
- Typography: [Inter](https://rsms.me/inter/) by Rasmus Andersson
- Sound design philosophy: additive synthesis, formant theory

---

<div align="center">
  <strong>Made with love for musicians everywhere.</strong><br>
  <sub>Tap a chord. Sing your heart out.</sub>
</div>
# Changelog

All notable changes to Chordly will be documented here.  
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).  
Versioning follows [Semantic Versioning](https://semver.org/).

---

## [1.0.0] — 2026-05-11

### Added
- Initial release of Chordly
- Full chord library: Major, Minor, Dom7, Maj7, m7, Sus2, Sus4, Add9, Maj9, Augmented, Diminished, Power, 6th, m6, m9
- All 12 root keys with instant transposition
- **Strings preset** — 7-harmonic additive synthesis with vibrato and 250Hz body resonance filter
- **Choir preset** — formant-shaped sawtooth synthesis with F1/F2/F3 resonances and breath LFO
- **Glass preset** — pure sine octave harmonic shimmer
- Infinite ambient pad sustain (chords play forever until switched or stopped)
- Smooth 1.8s crossfade between chord switches
- Sub-octave root note layer for warmth
- Stereo width via dual-layer detuned voices
- Convolution hall reverb with 4.2s tail and early reflections
- Low-pass filter (3800Hz) + high-shelf (+3dB, 5000Hz) master chain
- Slow attack envelope (0.2s to 6s, configurable)
- Per-voice LFO tremolo with configurable rate
- Graceful fade-out on Stop (2.5s release)
- Live waveform visualizer (time-domain canvas)
- Volume, Octave, Attack, Tremolo controls
- All-12-keys major chord row for quick access
- Scale degree Roman numeral labels on chord cards
- Ripple click effect on chord cards
- Ambient blob background with CSS animation
- Apple-inspired glass morphism UI
- Inter font, dark theme, fully responsive
- Zero external dependencies — single HTML file

---

## [Unreleased]

### Planned
- MIDI keyboard input
- WAV export / loop recording
- Custom chord interval builder
- Additional presets: Piano, Flute, Cello, Synth
- Multi-touch chord switching on mobile
- Chord progression sequencer
- Shareable URL state

---

[1.0.0]: https://github.com/jaskrninlove/chordly/releases/tag/v1.0.0
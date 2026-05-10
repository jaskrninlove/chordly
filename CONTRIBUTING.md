# Contributing to Chordly

First off — thank you for taking the time to contribute! Chordly is a passion project for musicians and it gets better with every idea, bug report, and PR.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Setup](#development-setup)
- [Pull Request Process](#pull-request-process)
- [Sound Design Guidelines](#sound-design-guidelines)
- [Style Guide](#style-guide)

---

## Code of Conduct

Be kind. Be constructive. We're all here because we love music and good software.

- Welcoming and inclusive language
- Respectful of differing viewpoints
- Accepting constructive criticism gracefully
- No harassment, trolling, or personal attacks

---

## How Can I Contribute?

### Reporting Bugs

Before filing a bug, please check existing issues. When reporting:

- **Browser & version** (e.g. Chrome 124, Safari 17)
- **OS** (Windows / macOS / iOS / Android)
- **Steps to reproduce**
- **Expected vs actual behavior**
- **Console errors** (open DevTools > Console and paste any red errors)

### Suggesting Features

Open a GitHub Issue with the `enhancement` label. Describe:

- What problem does this solve for musicians?
- How would it work from a user perspective?
- Any technical approach you have in mind?

### Your First Code Contribution

Look for issues labeled `good first issue` — these are well-scoped and beginner-friendly.

---

## Development Setup

Chordly is intentionally a **single HTML file with zero build tools**. This keeps the barrier to contribution as low as possible.

```bash
# 1. Fork the repo on GitHub, then clone your fork
git clone https://github.com/jaskrninlove/chordly.git
cd chordly

# 2. Open in your editor
code chord-player.html

# 3. Serve locally (pick any)
python3 -m http.server 8080
# or
npx serve .

# 4. Open http://localhost:8080/chord-player.html
```

No npm install. No webpack. No transpiler. Just edit and reload.

### Testing

Test your changes in at least **two browsers** before submitting:

- Chrome or Edge (Chromium)
- Firefox
- Safari (if you have a Mac)

Key things to verify:

- [ ] Chords play correctly with no console errors
- [ ] Crossfade sounds smooth when switching chords
- [ ] Stop button fades out gracefully
- [ ] UI looks correct at 1280px and 375px (mobile)
- [ ] No memory leaks (oscillators properly stopped)

---

## Pull Request Process

1. **Branch** from `main`
   ```bash
   git checkout -b feature/my-new-preset
   ```

2. **Keep changes focused** — one feature or fix per PR

3. **Test** in Chrome and Firefox

4. **Update CHANGELOG.md** under `[Unreleased]`

5. **Open a PR** with:
   - What changed and why
   - Screenshots / screen recording if UI changed
   - Any audio design decisions explained

6. A maintainer will review within a few days

---

## Sound Design Guidelines

If you're adding a new sound preset, please follow these principles:

**Do:**
- Use additive synthesis (layer multiple oscillators at harmonic ratios)
- Add slow envelopes — pads should breathe, not snap
- Include subtle modulation (LFO vibrato, tremolo, or filter movement)
- Route through the existing master chain (reverb + filters)
- Test across octaves 2–5

**Don't:**
- Use audio samples or external files (keep it self-contained)
- Add presets that distort or clip at max volume
- Hardcode frequencies — always derive from the chord's intervals

**Harmonic series reference (intervals above fundamental):**
```
Harmonic 1: f     (fundamental)
Harmonic 2: f*2   (octave)
Harmonic 3: f*3   (octave + fifth)
Harmonic 4: f*4   (two octaves)
Harmonic 5: f*5   (two octaves + major third)
Harmonic 6: f*6   (two octaves + fifth)
Harmonic 7: f*7   (two octaves + minor seventh — slightly flat)
```

---

## Style Guide

### JavaScript
- Vanilla JS only — no frameworks, no build tools
- `const`/`let`, no `var`
- Arrow functions for callbacks
- Compact style is fine — this is a single-file app, not an enterprise codebase
- Comment audio signal chain decisions — future contributors need context

### CSS
- Use CSS custom properties (`var(--accent)`) for all colors
- Glass morphism pattern: `backdrop-filter: blur()` + low-opacity background
- Transitions: prefer `0.18s` for snappy UI, `0.3s+` for ambient animations
- Mobile: test at 375px width

### HTML
- Semantic where practical
- `id` for JS hooks, `class` for styling
- Keep the file self-contained — no external JS files

---

Thank you for contributing to Chordly. Every improvement helps a musician somewhere find their sound.
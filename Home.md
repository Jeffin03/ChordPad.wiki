# ChordPad Wiki

Central reference for architecture, design decisions, and feature documentation.

---

## Pages

- [Project Structure](./Project-Structure) — folder architecture and module responsibilities
- [Feature Breakdown](./Feature-Breakdown) — detailed breakdown of every feature and how it works
- [Music Theory Engine](./Music-Theory-Engine) — how scales, chords, voicings and variations are generated
- [Audio Engine](./Audio-Engine) — how Tone.js is configured and how chords are triggered
- [State Management](./State-Management) — Zustand store structure and localStorage persistence
- [Preset System](./Preset-System) — how song presets are saved, loaded, exported and imported

---

## Quick Summary

ChordPad is a React PWA chord pad app for choir practice. A music theory engine generates two-hand piano voicings from a selected key and scale. Chord slots are fully configurable per song, session setups are saved as presets, and a global transpose feature makes real-time key changes effortless during practice.
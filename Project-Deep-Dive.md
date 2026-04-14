# Project Deep Dive

## The Problem

Getting to the instrument room, logging the keyboard out, bringing it across campus for a 45 minute practice session, and returning it — for a choir that practices a few days before a performance, that overhead adds up fast. ChordPad removes that dependency entirely.

---

## What It's Not

Not a full piano app. Not a DAW. Not a music theory textbook. It's a focused tool for one specific job — running chord progressions in a choir practice session.

---

## Feature Breakdown

### The Pad
Seven chord slots mapped to the scale degrees of the selected key (I through VII). Each slot is a button — tap for staccato, hold for sustain. The layout is song-specific, configured before a session and loadable via presets.

### Chord Slot Configuration
Each slot has an edit panel where you can set:
- Scale degree (I–VII)
- Variation — triad, 7th, sus2, sus4, inversion
- Right hand voicing — octave and note selection via mini piano
- Left hand voicing — mirrored chord, bass note, or independent voicing
- Preview button to hear the full two-hand sound before saving

The music theory engine suggests a default two-hand voicing automatically. You only tweak when the default isn't quite right.

### Two-Hand Voicing System
Every chord slot triggers two independent layers simultaneously:
- **Right hand** — primary chord voicing in a mid-to-high octave
- **Left hand** — configurable independently; can be a mirrored chord, a single bass note, a slash chord bass, or a completely different voicing

This produces the fuller sound of an actual keyboard performance rather than a thin single-octave trigger.

### Global Key and Transpose
A key selector at the top of the app sets the root note and scale (major or minor). All chord slots generate relative to this. The transpose control shifts the key up or down by semitone — critical for finding the comfortable singing range for the choir in a live practice session. All voicings shift proportionally when transposed, including any custom tweaks made to individual slots.

### Velocity Modes
Since the app uses buttons rather than pressure-sensitive keys, velocity is set as a global mode:
- **Soft** — gentle, low velocity
- **Medium** — natural, moderate velocity
- **Hard** — full, intense velocity
- **Fixed** — consistent output regardless of feel

Switch modes in real time depending on the intensity of the section being practiced.

### Sustain and Staccato
Simulates sustain pedal behavior through touch interaction:
- **Tap and release** — staccato, short envelope release
- **Press and hold** — sustain, note rings out until you lift

### Song Presets
A full session configuration — key, scale, all slot voicings, transpose offset — saved under a song name. Load a preset and the pad is immediately ready for that song. Presets are stored as JSON and can be exported and shared with other users.

---

## Audio Engine

Tone.js powers all audio. A `Tone.Sampler` instance is loaded with real piano samples labeled by note. Tone.js handles interpolation between sampled notes, so a full 88-note sound is achievable without 88 audio files. Envelope parameters on the sampler control the sustain and staccato behavior. Velocity is passed as a gain value per trigger.

---

## Music Theory Engine

A self-contained module that takes four inputs:
- Root note
- Scale (major or minor)
- Degree (I–VII)
- Variation (triad, 7th, sus2, sus4, inversion)

And outputs a suggested two-hand voicing as a set of note names with octave numbers (e.g. `["C4", "E4", "G4"]` for right hand, `["C3", "E3", "G3"]` for left hand). This suggestion is the default loaded into the edit panel for any slot. The user can override any part of it.

---

## Stack

| Layer | Choice |
|---|---|
| Framework | React PWA |
| Audio | Tone.js |
| Styling | Tailwind CSS |
| State | Zustand |
| Storage | localStorage (presets) |
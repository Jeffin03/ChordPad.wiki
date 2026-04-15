# Feature Breakdown

## The Pad

Seven chord slots arranged for comfortable thumb reach on mobile. Each slot maps to a scale degree (I through VII) relative to the global key. The layout is song-specific — configured before a session and loadable instantly via presets.

**Interaction:**
- Tap — staccato, short envelope release
- Hold — sustain, note rings until released

---

## Chord Slot Configuration

Each slot has an edit panel with full control over what it plays:

- Scale degree (I–VII)
- Variation — triad, 7th, sus2, sus4, inversion
- Right hand voicing — octave and note selection via mini piano
- Left hand voicing — independently configurable; mirrored chord, bass note, slash chord, or custom voicing
- Preview — hear the full two-hand sound before saving

The theory engine suggests a default two-hand voicing automatically when a degree and variation are selected. Any part of the suggestion can be overridden.

---

## Two-Hand Voicing System

Every chord slot triggers two independent audio layers simultaneously:

- **Right hand** — primary chord voicing in a mid-to-high octave
- **Left hand** — configurable independently

Left hand options:
- Mirrored chord (same voicing, lower octave) — default suggestion
- Single bass note
- Slash chord bass (e.g. F/A — F major right hand, A bass left hand)
- Fully custom note selection

---

## Global Key and Transpose

A key selector at the top sets the root note and scale (major or minor). All chord slots generate relative to this key.

Transpose shifts the key up or down by semitone in real time. All voicings — including custom tweaks — shift proportionally. Critical for finding the comfortable singing range for the choir mid-session.

---

## Velocity Modes

Since buttons replace pressure-sensitive keys, velocity is a global mode selector:

- **Soft** — low velocity, gentle attack
- **Medium** — moderate velocity, natural feel
- **Hard** — high velocity, full intense sound
- **Fixed** — consistent output regardless of feel

Switch modes in real time depending on the section being practiced.

---

## Song Presets

A full session configuration saved under a song name:
- Root key and scale
- All slot configurations — degree, variation, right and left hand voicings
- Transpose offset

Load a preset and the pad is immediately ready. Presets are stored in localStorage and can be exported as JSON and shared with other users.

---

## PWA

Installable on Android and iOS via "Add to Home Screen." Works offline after first load. Behaves like a native app — no browser chrome, full screen, home screen icon.
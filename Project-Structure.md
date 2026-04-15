# Project Structure

## Folder Architecture

<pre><code>chordpad/
├── public/
│   ├── manifest.json          # PWA manifest
│   ├── icons/                 # App icons for PWA install
│   └── samples/               # Piano sample audio files
│       ├── A0.mp3
│       ├── C1.mp3
│       └── ...                # Spread across octaves, Tone.js interpolates
│
├── src/
│   ├── main.jsx               # Entry point
│   ├── App.jsx                # Root component
│   │
│   ├── audio/
│   │   ├── sampler.js         # Tone.js sampler setup and initialization
│   │   └── player.js          # Chord trigger, velocity, sustain logic
│   │
│   ├── theory/
│   │   ├── notes.js           # Note names, octaves, semitone math
│   │   ├── scales.js          # Major and minor scale definitions
│   │   ├── chords.js          # Chord construction from scale degrees
│   │   ├── variations.js      # 7th, sus2, sus4, inversions, slash chords
│   │   └── voicing.js         # Two hand voicing generator
│   │
│   ├── store/
│   │   └── index.js           # Zustand store
│   │
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.jsx     # Key selector, transpose, velocity mode
│   │   │   └── Footer.jsx
│   │   │
│   │   ├── pad/
│   │   │   ├── Pad.jsx        # Main chord pad container
│   │   │   ├── ChordSlot.jsx  # Individual chord button
│   │   │   └── SlotEditor.jsx # Edit panel for a slot
│   │   │
│   │   ├── editor/
│   │   │   ├── MiniPiano.jsx        # Visual piano for note selection
│   │   │   ├── VariationPicker.jsx  # Variation selector
│   │   │   └── VoicingPreview.jsx   # Preview before saving
│   │   │
│   │   └── presets/
│   │       ├── PresetBar.jsx        # Song preset selector
│   │       └── PresetEditor.jsx     # Save and name presets
│   │
│   └── hooks/
│       ├── useSustain.js      # Hold detection logic
│       └── useTranspose.js    # Transpose logic
│
├── index.html
├── vite.config.js
├── tailwind.config.js
├── CHANGELOG.md
└── package.json
</code></pre>

---

## Module Responsibilities

### audio/
Everything related to sound. The sampler loads and manages the audio files. The player handles how and when chords are triggered — velocity, sustain, staccato. Nothing outside this folder should know how sound works internally.

### theory/
Pure logic, no audio, no UI. Takes musical inputs and returns note data. The voicing generator is the most important module here — it's what the rest of the app depends on for its default suggestions.

### store/
Single source of truth for all global state. Key, scale, transpose offset, velocity mode, all slot configurations, and presets all live here.

### components/
UI only. Components read from the store and dispatch actions. They don't contain music theory logic or audio logic directly — they call into the theory and audio modules.

### hooks/
Reusable interaction logic that doesn't belong in a single component. Hold detection and transpose calculations live here.
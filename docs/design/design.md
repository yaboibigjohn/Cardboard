<!-- DRAFT: Claude, John to rewrite -->
# Cardboard design

Living design document. Update it as decisions are made, and move items out of Open questions when settled. Claude drafts the text as a working draft; John rewrites it in his own prose before it counts as final.

Status tags below: unmarked = decided; **Proposed** = suggested default, not settled; see Open questions.

## Core idea: everything is a device

| Term | Meaning |
|---|---|
| Module | Lowest level users reach (oscillator, filter, all-pass, delay, envelope, VCA, mixer, LFO, math). Sealed C++. |
| Patch | Modules and devices wired together. |
| Panel | Friendly UI over a patch; each control links to something inside. |
| Device | Patch + panel. Can contain devices. |
| Wire / Cable | One signal / the standard group of wires between devices. |

- **Device view:** serial path, devices joined by cables. **Grid view:** expanded patch with individual wires. Both edit the same saved data; any device expands to grid, any grid condenses to one device (a branching patch is one device).
- **Parallel routing** = a device with a blank panel; user patches branches inside.
- Outside the model: app shell (files, undo, sample library, hardware I/O). Third-party plugins are sealed modules.

## Signal rules

- One signal type: every wire is audio-rate, any output can feed any input.
- Cable wires: pitch, gate, trigger, velocity, pressure, audio L, audio R. Trigger is separate from gate so repeated notes restart cleanly.
- Every device has an input and output for every wire; using inputs is optional; unsent output = 0.
- **Proposed:** new devices wire every input to its matching output; a full cable into a single module input sends pitch.
- **Proposed ranges:** audio about -1..1; gate on above 0.5; pitch 1.0/octave, 0 = middle C (open, see Pitch and FM).
- Voices: a cable carries parallel lanes (chord = several lanes). Audio sources default to one instance per voice; FX default to one instance. Users can change either. **Proposed:** voices mix at the first single-instance device, which sees the newest note's pitch; a single-voice signal applies to every lane.
- **Proposed safety:** feedback loops must include a delay; a limiter and bad-value check guard the final output.
- **Proposed:** editing a device changes only that copy; can be saved as a new device.

## Bigger features

- Sequencers: patches driven by a song-position wire. Samplers: player and recorder modules share the sample library; resampling = recorder at the end of a cable. Clips are saved data; a clip-player device turns them into cables. Automation = a wire into a control. Tracks, mixer and song are devices containing devices.
- Plugin export (long term). Rule that keeps it possible: **the engine never owns the clock or the audio output; a host supplies both.** Hardest part is likely React Native UI in a plugin window (deferred).

## Tech stack

| Layer | Choice |
|---|---|
| Engine | C++20, no React Native or platform code, shared by all targets |
| Bridge | C++ TurboModule (JSI); UI sends commands via lock-free queue, reads meters and position |
| UI | React Native / Expo, TypeScript; Skia for grid, waveforms, timeline; Reanimated |
| Android native | Kotlin + Oboe (audio, controllers, second screen) |
| iOS native | Swift + Core Audio, built via EAS (no Mac) |
| Desktop player | SDL3 (audio, gamepads); permanent test rig |
| Web demo (later) | Engine compiled to WASM |

Not JUCE (sidelines existing React skills). Not `react-native-audio-api` (Web Audio spec; this needs its own patch engine). Plugins: build on AAP (https://github.com/atsushieno/aap-core) and UAPMD. **Proposed:** small CLAP-like interface at the plugin boundary, adapted to AAP and AUv3; MIDI/MPE and plugin note events convert to/from cables at the edges.

## Engine rules (Proposed)

- The audio callback never allocates, locks, touches files or logs.
- Live edits are prepared off the audio thread, then swapped in.
- Parameters have permanent IDs and one shared way of changing (knob, stick, automation, plugin).
- Save files are versioned from the first release.
- Correct first, fast second; if a patch is too slow, add a fused C++ version and test it matches.

## Version 1: a playable sine wave

Controls: left stick = octave; right stick direction = scale degree; leaving center starts the note, returning stops it; shoulders/triggers = mode (assumed Ionian, Dorian, etc.). Stick Notes can output flick speed as velocity and distance from center as pressure; distance comes first (a fast flick gives few readings). Watch for false notes when the stick snaps back past center, and jitter near the dead zone. Platforms report raw stick/button values; all note logic is in C++.

Chain: **Stick Notes → Transpose → Sine → Gain** (note generator → note FX → audio source → FX). Sine = oscillator + envelope + VCA; short envelope fades prevent clicks.

### Build order
1. Project setup: repo, build, tests, sanitizers, CI.
2. First modules (oscillator, envelope, VCA), tested by rendering to a buffer with no sound hardware.
3. Device contract and patch engine: modules, wires, cables, nesting. Single voice, lanes in the design.
4. Desktop player: hear it, play it with a gamepad.
5. Full chain.
6. Thor: Oboe, controller input, React Native bridge; measure latency and CPU.
7. Second screen.

### Done when
Full chain playable with the Thor's sticks; both screens show UI from the same app; desktop player and Thor run the same engine code; button-to-sound latency and CPU measured and written down; engine tests and sanitizers pass.

Not in v1: grid UI, polyphony, sequencing, sampling, timeline, plugins, chords, iOS, web demo.

## Risks to test early

- One React Native app driving both Thor screens (unconfirmed; Android treats the top screen as primary) → small test app drawing to both.
- Audio latency on the Thor → measure button-to-sound.
- CPU cost of audio-rate everything → benchmark many voices on the Thor.
- iOS audio/AUv3 without a Mac → Android first.
- Reviewing C++ while learning it → sanitizers, small PRs, the "can explain it" rule.

## Open questions

- **Pitch and FM (settle before writing the oscillator):** octave-based pitch makes transposing addition but deep FM drifts out of tune; Hz-based suits FM but transposing becomes multiplication. Suggestion: octave-based plus a separate FM input on oscillators that accepts any wire.
- Does moving the held right stick to a new degree restart the note or glide?
- How do four shoulder/trigger buttons map to modes? What root note does v1 use, and how does it change?
- Should Stick Notes open into smaller modules in v1, or start as one sealed module?
- Does an audio source replace incoming audio or add to it?
- Does the cable need another expression wire (e.g. MPE timbre)?

## Later ideas and portfolio notes

- Later: HiChord-style chords as a note FX device; MPE controller support; more ways to play the device.
- Portfolio: shows C++/real-time audio, custom graphics, native modules, cross-platform architecture, mobile depth. Add to resume once v1 runs on the Thor. Keep a record of design decisions, benchmarks and who wrote what.

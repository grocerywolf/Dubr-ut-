# Dubräut

A drum machine and synth workstation that runs in the browser. One HTML file, no dependencies, no build step. Built with the Web Audio API and works on desktop and Android (iOS Safari is untested).

## Run it

Open `index.html` in Chrome, Edge or Firefox, or serve the folder (GitHub Pages works out of the box). Press **Play** or **Space**.

Everything is saved in your browser (IndexedDB), including loaded samples. Use **Song > Save backup** to keep a copy as a file.

## What's in it

- **Motion sequencing:** with Rec armed, turn any acid, poly or mono knob while the pattern plays and the move is stored per step and replayed (red ring on knobs that have motion; Clear motion wipes the pattern's).
- **Clear pattern / Clear song:** Song tab, under Copy/Paste. Clear pattern empties the current pattern (all drum hits including kick, acid/poly/mono notes, velocities, step lengths, motion). Clear song empties all four patterns and resets the song to one 4-bar section A. Both are undoable; sounds, samples and mixer are untouched.
- **Layout:** eight tabs: Drums, Acid, Poly, Mono, Wave, Mix, Song (arrangement, copy, clear), Setup (MIDI, exports, audio check, backup). The synth tabs show the essentials; the Advanced button reveals oscillator 3, LFO 2, sample and hold, the mod matrix, delay and reverb (folded until you open them). One keyboard bar sits at the bottom of the screen for Acid, Poly, Mono and Wave, with a Hide keys button. The ? button shows tips for the current tab.
- **MIDI controllers:** Setup tab, MIDI controller. Enable MIDI, pick an input and channel. Notes play the current instrument (drum pads on notes 36 to 47, or General MIDI drum notes), with velocity, and record when Rec is armed. MIDI learn maps any knob or slider to a CC (saved with the project). Start/Stop messages and program change 1 to 4 (patterns A to D) work too. Needs Chrome or Edge on Android or desktop, Web MIDI is not in iOS Safari.
- **MIDI file export:** Setup tab. Export song or the current pattern as a type 1 .mid file with tracks for Drums (channel 10, General MIDI notes), Acid, Poly, Mono and Wave. Swing, flams, arps and velocities are included. Muted tracks are skipped.
- **Poly synth:** three oscillators (saw, square, triangle, sine), low, high and band pass filter, random LFO wave, and a matrix where each slot has a scale-by source and two destinations.
- **Performance:** tap tempo, Rec button for finger drumming (hits snap to the nearest step), metronome click, on-screen keyboards for acid, poly and mono.
- **Arpeggiators** on poly and mono (up, down, up/down, random, as played; 1-3 octaves; 1/8 to 1/32), for sequenced chords and held keys.
- **Sample and hold** as a poly mod-matrix source.
- **Flam** per step (with a per-track flam time) and **reverse** per sample track.
- **12 drum tracks:** 8 sample tracks (load your own audio, edit start, length and pitch) and 4 synthesized drums (sub kick, snare, hat, zap).
- **Acid synth:** 303-style monophonic line with accent, slide, per-step note length and velocity, and its own delay.
- **Poly synth:** 4 voices, 2 tunable oscillators plus noise, 4-pole low-pass filter, filter envelope, 2 LFOs, 4-slot modulation matrix, delay and reverb.
- **Mono synth** (Minimoog style): two oscillators plus a sub oscillator, noise, low, high and band pass 24 dB filter with its own envelope, drive, key tracking, glide, two LFOs (including a random wave), sample and hold and a 4-slot modulation matrix.
- **Wave synth** (wavetable, 4-note poly): two wavetable oscillators with Position knobs, a sub oscillator, noise, low, high and band pass filter with its own envelope, two LFOs (including random), sample and hold, arp and the 4-slot matrix (Position is a destination). It starts with a tiny 4-frame table (sine, triangle, saw, square), and a Built-in tables menu adds 12 generated ones: Pulse width, Saw to square, Filter sweep, Organ, Vocal, Glass, Bell, Hollow, Growl, Digital, Hard sync and Noisy. Load your own in the Wavetable section: any audio file becomes a table. Frame size defaults to Auto (2048, 1024, 512, 256 samples per frame), or use From drum sample. Tables are saved with the project and in backups; Reset returns to the built-in one. The smooth Position sweep uses an AudioWorklet; if the browser blocks it, the synth falls back to picking a frame per note.
- **Sequencer:** 4 patterns (A to D), up to 64 steps per instrument with a separate length for each (polymeter), swing, per-step velocity.
- **Mixer:** level, mute and solo per channel, plus delay (tempo-synced rate and feedback), reverb, distortion and chorus sends.
- **Song mode:** chain patterns into sections.
- **Export:** WAV (zipped) for the song or a 4-bar pattern, and full project backup and restore.
- Every knob resets to its default on double tap. Sections fold to declutter the screen.

## Keyboard

| Key | Action |
| --- | --- |
| Space | Play / stop |
| 1 to 4 | Select pattern |
| Q W E R / A S D F / Z X C V | Hit the 12 drum tracks (Drums tab) |
| A to ; | Play notes (Acid, Poly, Mono tabs) |
| Z / X | Octave down / up (synth tabs) |
| Shift | Accent (Acid) |

## Notes

- Audio only starts after a tap or key press (browser rule). On iPhone, turn off silent mode.
- If sound stops, **Song > Check audio** reports what the audio device is doing; **Restart audio** recovers it.
- The Save and Export buttons use the page's own download handler when run inside Claude and a normal download otherwise.

## Install as an app (PWA)

Once the site is served over HTTPS (GitHub Pages does this), it can be installed:

- **Android / Chrome:** menu > Install app.
- **Windows, Mac, Linux / Chrome or Edge:** install icon in the address bar.
- **iPhone / Safari:** Share > Add to Home Screen.

The app then opens in its own window and works offline. The service worker (`sw.js`) loads the network copy first, so updates appear on the next load, and falls back to its cache when offline.

## Hosting on GitHub Pages

Settings > Pages > Deploy from a branch > `main` / root. The app will be at `https://<user>.github.io/<repo>/`.

## License

MIT, see `LICENSE`.

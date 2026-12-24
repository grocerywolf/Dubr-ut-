# Dubräut

A drum machine and synth workstation that runs in the browser. One HTML file, no dependencies, no build step. Built with the Web Audio API and works on desktop and Android (iOS Safari is untested).

## Run it

Open `index.html` in Chrome, Edge or Firefox, or serve the folder (GitHub Pages works out of the box). Press the play/stop button (▶■) or **Space**.

Everything is saved in your browser (IndexedDB), including loaded samples. Use **Song > Save backup** to keep a copy as a file.

## What's in it

- **Piano roll:** a Piano roll button on every instrument's steps opens a full-screen grid of the current pattern (drum rows for Drums, pitches C1 to C6 for the synths). Draw adds a note (drag right to set its length) or removes one; Select taps or drags a box to pick notes (Add to selection keeps adding); Scroll pans. Copy, Paste (at the teal cursor; tap the ruler to move it), Duplicate, Delete, All, semitone and octave moves, step nudges, drag to move, length and velocity, zoom and Undo. Keys: Ctrl+C, V, D, A, Z, Delete, arrows (Shift for octaves), Esc. Notes on one step share its length and velocity, and Poly, FM and Wave hold up to 4 notes a step, Acid one.
- **Time signature:** Song tab. 2/4, 3/4, 4/4, 5/4, 6/8, 7/8, 9/8 or 12/8. A bar is that many sixteenth steps, the click follows the beat, song sections count in these bars, synced LFO bar values and the MIDI file follow it, and lanes that were whole bars stay whole bars.
- **Motion sequencing:** with Rec armed, turn any acid, poly, FM or wave knob while the pattern plays and the move is stored per step and replayed (red ring on knobs that have motion; Clear motion wipes the pattern's). In song mode the moves are recorded along the whole song instead, as a performance, and win over pattern motion when the song plays; Clear motion in song mode wipes the song's.
- **Clear pattern / Clear song:** Song tab, under Copy/Paste. Clear pattern empties the current pattern (all drum hits including kick, acid/poly/mono notes, velocities, step lengths, motion). Clear song empties all four patterns and resets the song to one 4-bar section A. Both are undoable; sounds, samples and mixer are untouched.
- **Layout:** eight tabs: Drums, Acid, Poly, FM, Wave, Tape hiss, Mix, Song (arrangement, copy, clear), Setup (MIDI, exports, audio check, backup). The synth tabs show the essentials; the Advanced button reveals LFO 2, sample and hold and the mod matrix (folded until you open them). One keyboard bar sits at the bottom of the screen for Acid, Poly, FM and Wave, with a Hide keys button. The ? button shows tips for the current tab.
- **Audio buffer:** Setup tab. Stable (default on Android) uses bigger buffers so playback doesn't crackle on slower phones; Low latency makes keys respond faster. Switching reloads the page.
- **MIDI controllers:** Setup tab, MIDI controller. Enable MIDI, pick an input and channel. Notes play the current instrument (drum pads on notes 36 to 47, or General MIDI drum notes), with velocity, and record when Rec is armed. MIDI learn maps any knob or slider to a CC (saved with the project). Start/Stop messages and program change 1 to 4 (patterns A to D) work too. Needs Chrome or Edge on Android or desktop, Web MIDI is not in iOS Safari.
- **MIDI file export:** Setup tab. Export song or the current pattern as a type 1 .mid file with tracks for Drums (channel 10, General MIDI notes), Acid, Poly, FM and Wave. Swing, flams, arps and velocities are included. Muted tracks are skipped.
- **Poly synth:** three oscillators (saw, square, triangle, sine), low, high and band pass filter, random LFO wave, and a matrix where each slot has a scale-by source and two destinations.
- **Top bar:** play/stop (▶■), patterns A to D, tap tempo, record (⏺) for finger drumming (hits snap to the nearest step), metronome click, Clear motion, a live spectrum meter (turn it off in Setup) and the tabs. It stays at the top while you scroll; ▴ collapses it to just the play and pattern row, which still stays on top.
- **Performance:** on-screen keyboards for acid, poly, FM and wave.
- **Arpeggiators** on poly and mono (up, down, up/down, random, as played; 1-3 octaves; 1/8 to 1/32), for sequenced chords and held keys.
- **Sample and hold** as a poly mod-matrix source.
- **Flam** per step (with a per-track flam time) and **reverse** per sample track.
- **12 drum tracks:** 8 sample tracks (load your own audio, edit start, length and pitch) and 4 synthesized drums (sub kick, snare, hat, zap).
- **Acid synth:** 303-style monophonic line with accent, slide, per-step note length and velocity.
- **Poly synth:** 4 voices, 3 tunable oscillators plus noise, 4-pole low/high/band-pass filter, filter envelope, 2 LFOs, sample and hold, arp and a 4-slot modulation matrix.
- **FM synth** (4-note poly): six sine operators and eight algorithms. Each operator has ratio, fine tune, level and its own attack, decay and sustain; an FM amount knob scales all modulation. Also a volume envelope, two LFOs, sample and hold, arp and a 4-slot matrix (FM amount and each operator's level are destinations). Saves from the old Mono synth keep their notes and start on the default FM sound.
- **Wave synth** (wavetable, 4-note poly): two wavetable oscillators with Position knobs, each with Unison (1 to 7 voices, Detune, Blend) and Warp (Sync, Bend, Mirror, and FM from osc 2 on osc 1) with an amount; Drive (tanh saturation before the filter); a sub oscillator, noise, low, high and band pass filter with its own envelope, two LFOs (including random), sample and hold, arp and the 4-slot matrix (Position and Warp are destinations). It starts with a tiny 4-frame table (sine, triangle, saw, square), and a Built-in tables menu adds 14 generated ones: Pulse width, Saw to square, Filter sweep, Organ, Vocal, Glass, Bell, Hollow, Growl, Digital, Hard sync, Noisy, Wavefold and Formant. Load your own in the Wavetable section: any audio file becomes a table. Frame size defaults to Auto (2048, 1024, 512, 256 samples per frame), or use From drum sample. Tables are saved with the project and in backups; Reset returns to the built-in one. The Wavetable section shows Smooth sweep on or off: on means an AudioWorklet moves Position and Warp while a note plays; off means the browser blocked it, so each note picks its frame and warp when it starts (FM still moves).
- **Sequencer:** 4 patterns (A to D), up to 64 steps per instrument with a separate length for each (polymeter), swing, per-step velocity.
- **Mute and solo:** on every synth page, under every drum pad, and per channel on Mix.
- **LFOs:** every synth LFO can sync to tempo (4 bars down to 1/32, with dotted and triplet values) and retrigger at each note.
- **Patches and kits:** every synth tab (Acid, Poly, FM, Wave, Tape hiss) has a Patches section: type a name, Save, then pick one and Load or Delete (Undo is offered). A patch keeps the sound, not the notes or mute; a Wave patch keeps its wavetable. The Drums tab has Kits, which keep all 12 tracks' settings and the loaded samples. Saved on this device and included in backups (restoring adds them; same names are replaced).
- **Mixer:** Mute all (tap again to unmute all) and Solo all off at the top; level, mute and solo per channel, plus Space echo (SE), distortion and Grains sends, including a Tape hiss channel.
- **Grains** (Mix tab, send effect, in the spirit of a Microcosm pedal): keeps the last few seconds of whatever channels send to it and plays small pieces back. Modes: Mosaic (rhythmic pieces on the beat, often an octave away), Haze (dense soft cloud), Tunnel (drone), Blocks (tempo-locked stutters), Glide (pitch-sliding grains) and Reverse. Knobs: Activity, Time (how far back it reaches, 50 ms to 4 s), Pitch, Shape (soft to choppy), Filter (low pass left, high pass right), Space (its own reverb) and Level. Hold freezes what it has captured so it keeps playing. Needs AudioWorklet; it sleeps when nothing is coming in. The chorus send was removed.
- **Tape hiss:** its own tab and Mix channel. An on/off button, Volume, Pitch (±24 semitones) and Fine (±100 cents); an LFO to pitch (wave, rate, sync to tempo, depth up to an octave) and an envelope to pitch (attack, decay, amount up to ±2 octaves) that starts again every beat, bar, 2 bars or 4 bars. It plays while the song plays and goes through the sidechain duck and master compressor.
- **Sidechain duck:** Mix tab. On or off, Light or Heavy. Each kick (track 1 and the sub kick) dips everything else, effects included, then it swells back in time with the tempo for a pumping feel.
- **Light engine:** Setup > Sound engine. Light runs the live sound at 24 kHz, about half the processing, for fewer crackles on phones with many parts playing; very high treble is cut. Audio exports stay full quality. The timing stays steady when the phone is overloaded: steps it couldn't play on time are skipped rather than rushed.
- **Saving files:** in the installed app or a browser, exports and backups open a sheet at the bottom of the screen: it shows progress, then Download saves the file to your Downloads folder and Share (on phones) sends it to Files, Drive or another app.
- **Space echo:** a tape echo after the Roland RE-201 with a spring reverb. 12 modes pick which of three playback heads repeat (at 1×, 2× and 3× the repeat time) and whether the reverb is on. Repeat time syncs to tempo (1/16 gives the classic 1/16, 1/8, 3/16) or runs free with Repeat rate. Intensity sets the repeats and runs away past about 90; Echo and Reverb volume, Input (tape drive), Bass, Treble and Wow (tape wobble). The synths no longer have their own delay or reverb; saved projects move those amounts to the SE send.
- **Song mode:** chain patterns into sections.
- **Export:** WAV (zipped) for the song or a 4-bar pattern, and full project backup and restore.
- Every knob resets to its default on double tap. Sections fold to declutter the screen.

## Keyboard

| Key | Action |
| --- | --- |
| Space | Play / stop |
| 1 to 4 | Select pattern |
| Q W E R / A S D F / Z X C V | Hit the 12 drum tracks (Drums tab) |
| A to ; | Play notes (Acid, Poly, FM, Wave tabs) |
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

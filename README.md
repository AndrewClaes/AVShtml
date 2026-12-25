# AVShtml
html app for brain entrainment

> a browser app for building brain-entrainment sessions: binaural beats from a 48-harmonic oscillator bank, with a full-screen light flicker locked to the beat, automation over time, and export to WAV or MP4.

> WARNING a note on light
> flicker stimulation is not suitable for people with photosensitive epilepsy. The warning stays visible in the app, and every video export can start with a 5-second warning screen.

## live link
https://andrewclaes.net/attachments/AVShtml_v0.9.html

## what
- **sound** · a bank of 48 harmonic pairs. Every pair beats at exactly the same rate (right minus left = the beat frequency) and all pairs share one beat phase, so the whole spectrum pulses together instead of smearing.
- **light** · a full-screen flicker that is phase-locked to that beat: at 0° phase the screen is brightest at the moment left and right are in phase.
- **time** · a session timeline where almost every parameter can follow an envelope, an LFO or a MIDI controller.

Everything lives in **one HTML file**. No installation, no internet connection, nothing leaves the computer. It is made for Google Chrome on macOS; other Chromium browsers should work.

I'm using a technique I dubbed "HyperHarmonic". With this option enabled, the base frequency is derived from the binaural beat frequency. Furthermore, all harmonics are calculated from the left frequency, adding the beat frequency to its counterpart in the right channel. This renders the resulting sound structure as a "HyperHarmonic" whole, where the everything is pulsing on the beat frequency, resulting in a very powerful binaural beat experience.

The harmonics can fade in and out the spectrum with dedicated LFO signals which have the option to either run free, in sync with the beat frequency or presets are made to reflect the motion of heavenly bodies such as the planets and the moon. The method of calculating the specific frequencies are taken from Hans Cousto's "Cosmic Octave", updated with NASA's latest data.

Sessions can be saved and exported in both 24 bit WAV files (audio) and hi res MP4 video formats.

## where it's used
- [[AVS and trance modulation]] · the research it was built for
- [[Plant Based Music]] · [[Antenna]] · [[InnerOort]] · sessions and lying-down concerts built on binaural beats

## user guide

### getting started

1. Click **▶ Start audio**. Browsers only allow sound after a click, and MIDI cannot do this click for you.
2. Use headphones. Binaural beats only work when each ear gets its own signal.
3. Click **⛶ Flicker fullscreen** for the light, and press `Esc` to leave it. **◐ Flicker** turns the light on or off without stopping the sound.

If the status line mentions *compatibility mode*, the app is running its engine on the main thread. It sounds the same, but is more sensitive to a busy computer. Use the localhost route to avoid it.

### beat & tuning
- **Beat frequency** · 0–40 Hz, in Hz or in BPM (toggle next to the number box). Quick buttons: Sleep 0.5 · Delta 4 · Theta 8 · Alpha 10 · Beta 18 · Gamma 40 Hz.
- **HyperHarmonic OFF** · you choose the **left base frequency** (20–1000 Hz). The left ear gets `h × base`, the right ear `h × base + beat`.
- **HyperHarmonic ON** · the carrier is derived from the beat itself, centred around it (`h × A ± beat/2`). Two **tuning curves**:
  - *continuous rise* · the carrier rises smoothly with the beat (**Rise** 0–10, above the **audibility threshold**). No jumps while you slide.
  - *octave steps* · the carrier is the beat doubled until it is audible. When the octave changes, two oscillator banks crossfade (**crossfade time**), so you never hear a click.

### mixer
- 48 faders, one per harmonic, in three rows of 16. Fader 100 = 0 dB, 50 = −20 dB, 0 = off.
- **Harmonic roll-off** · tilts the spectrum in dB per octave (6 dB/oct sounds like a sawtooth).
- Quick mixes: *Fundamental only* · *All harmonics* · *Odd harmonics* · *H1–H8*. **Show all frequencies** lists the actual left and right frequency of every harmonic.
- **Master volume**. The output is normalised and runs through a soft limiter, so it does not clip.
- **8 preset slots** · *Store*, recall by clicking, *✎* to rename. A preset holds the harmonic faders and the roll-off, never the master level or the noise. Recalling a preset **morphs** to it over the **preset morph time** (0–30 s, 0 = instant). Touching a fader during a morph takes that fader out of the morph.

### noise
A noise bed on top of the harmonics, locked to the same beat.
- **Colour** · white, pink, brown, blue, violet, grey. **Level**, and **width (L/R)** from identical in both ears (0 %) to fully independent (100 %).
- **High-pass** and **low-pass** filters (12 dB/oct) with shared **resonance (Q)**.
- **AM** · amplitude modulation from the beat phase: **depth**, **phase**, **shape** (sine, triangle, square with soft edges), **mode** (mono, stereo with an L/R offset, ping-pong).
- **Pan** and **autopan** (depth, phase, rate). Autopan rates can be divided down from the beat (½ … 1/64), so slow movements stay in step with the flicker.

### reverb
- A stereo convolution reverb. **Impulse response**: the built-in *Room*, *Hall* or *Cathedral* (with **size**, **decay (RT60)** and **damping**), or **Load IR file…** for your own WAV, AIFF or FLAC.
- **Reverb mix** and **pre-delay**.
- **Crossfeed** is off by default on purpose. It lets each ear's tone leak into the other ear, which weakens the binaural effect. Turn it on only when you want that.
- Loaded IR files are saved inside session files, so a session travels with its own room.

### flicker
- **Style** · sine (soft) or square (hard). **Intensity**, **phase offset** and **colour**.
- **AV correction** (−200 … +200 ms) · a one-time calibration for the delay of your screen and audio interface. Adjust it until light and sound feel locked together. It is not automatable on purpose.
- Above 30 Hz the light holds at 50 % brightness, for safety and because most screens can't follow. The audio keeps going.

### LFOs
- Up to 32 LFOs, each driving one parameter. **Waveform** (including sample & hold and smooth random, both reproducible), **amount**, bipolar or unipolar, **delay** and **fade-in**.
- **Rate**, in three ways:
  - *free* · 0.0001–40 Hz
  - *beat sync* · 4× to 1/64× of the beat, so the LFO stays locked to the flicker
  - *planet* · the orbital frequency of a planet, transposed up by octaves into a slow 4–8 minute cycle (after Hans Cousto's *cosmic octave*)
- An LFO's rate and amount are parameters themselves, so they can have an envelope or a MIDI controller too.

### session
- **▶ Play session** / **⏮** rewind. Set the session **length**, and choose whether it loops.
- **Add an envelope lane** for any parameter. On a lane:
  - click to add a point, drag to move it
  - double-click or right-click to delete it
  - drag the diamond in the middle of a segment to bend the curve
- The colour lane blends colours smoothly (in the OKLab colour space).
- Zoom: **− / + / Fit**, `Ctrl`/`⌘` + scroll wheel or pinch. `Shift` + scroll moves through time. The view follows the playhead.
- When you stop, or the session ends, every parameter keeps the value it had at that moment. Moving the playhead while stopped applies the values at the new position.
- Automation runs inside the audio engine, so it keeps going when the tab is in the background.
- **Save session… / Load session…** · JSON files with everything: settings, envelopes, LFOs, presets and an embedded IR. The app also autosaves in the browser.

### export
- **⬇ WAV audio** · 48 kHz, 24 or 16 bit.
- **⬇ MP4 video** · 60 fps, H.264 + AAC (falls back to VP9 + Opus), with the flicker as picture, optionally starting with the 5-second photosensitivity warning.
- Export renders the session with the same engine, faster than real time, so the file sounds exactly like playback. The reverb tail can be added at the end. Long exports are written straight to disk. **Cancel** stops an export.

### MIDI
- **Enable MIDI**, choose an input port and a channel.
- Map any parameter to a CC with **Learn**: click Learn, move a knob. Set **min/max** per mapping. `Esc` cancels learning.
- Switches respond to CC values ≥ 64: HyperHarmonic, flicker on/off, play, rewind, and recall of presets 1–8.
- MIDI settings are stored separately from sessions, so your controller layout stays when you load another session.

## version
**0.9** (2026). Released as a single file, `AVShtml_v0.9.html`.
[[4_vaults/hybridsax/Software]] · [[tools]]


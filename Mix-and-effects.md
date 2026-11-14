[Versión en español](Mix-and-effects-ES) · [Illustrated manual](https://ghillermo.github.io/CIRCUIT-REMIX/en.html) · Alpha 0.15

# 5. Mix and effects

> ⚠️ **Alpha 0.15 is experimental:** the FX sequencer and the looper (Alpha 0.13) have been tried on the device; most other things since Alpha 0.04 mostly in emulation. **Back up your SD card.**

- [5.1 Mixer](#mixer)
- [5.2 FX and Sidechain](#fx)
- [5.3 Grid FX: the FX sequencer and the looper](#gridfx)

<a id="mixer"></a>

## 5.1 Mixer

*How to get there:* the Mixer button

| Gesture | What it does |
|---|---|
| **Shift + track pad** (row 1) | mutes that track at the next bar (the pad blinks; again = cancel; stopped, at once) *(since Alpha 0.0)* |
| **Shift + knob** (levels page) | right = level 100; left = 0 (while recording, it stays as automation) *(since Alpha 0.0)* |
| **Shift + pads 9-16** | the current scene repeats 1-8 times; playing, with Shift, the pass now playing in white *(since Alpha 0.0)* |
| **Pan page, Shift + knob** right / left | ★ **cue mode** on / off (button 19 pink): the mix on the left output, the cue on the right *(since Alpha 0.04)* |
| **Cue mode, knob** | its track's cue send (knobs pink, brightness = send); a muted track with a send plays only in the cue; Clear + knob = 0 |

Pad 9 without Shift is still the original's Mute Recall. Cue mode isn't saved.

The Grid FX view (Shift + Mixer): see [Grid FX](#gridfx) *(Alpha 0.13)*. Slots latched with pad 16 show bright, as in the original.

<a id="fx"></a>

## 5.2 FX and Sidechain

*How to get there:* the FX button; Sidechain = Shift + FX

| View | Gesture | What it does |
|---|---|---|
| FX | **▼ / ▲** | the knobs become the 8 tracks' **reverb** (▼, cream) / **delay** (▲, peach) sends *(since Alpha 0.0)* |
| FX | **Shift + knob** | delay: K1 time, K2 sync, K3 feedback, K4 width, K5 ratio, K6 slew; reverb: K1 type, K2 decay, K3 damping |
| FX | **Shift + ▲ / ▼** | master filter resonance ±16 (global, the device's) |
| FX | **Duplicate** | reset: sends to 0, master filter to the centre |
| FX | **Clear + knob** | that track's send to 0 |
| Sidechain | **K1-K4** | the selected track's sidechain attack, hold, decay and depth *(since Alpha 0.0)* |
| Sidechain | **K5** | master compressor threshold (fully up = the original's) *(since Alpha 0.01)* |
| Sidechain | **K6 / K7 / K8** | master compressor soft clip / attack / release |
| Sidechain | **Clear + knob** | K1-K4: its preset's value; K6-K8: the factory one; K5: the original threshold |

With Shift, each knob's brightness shows its value. Reverb, delay and sidechain are saved with the project; resonance and the compressor belong to the device. The compressor is only heard when switched on (Advanced Setup).

<a id="gridfx"></a>

## 5.3 Grid FX: the FX sequencer and the looper

*How to get there:* Shift + Mixer (the Grid FX view); Sample mode, selector, pad 21

**FX sequencer** *(Alpha 0.13)*: a track plays the Grid FX instead of samples.

| Gesture | What it does |
|---|---|
| **Sample mode, selector (pad 8), pad 21** | the chosen track is an **FX track** (blue; again = off) |
| In its view: **pads 17-32** | the 16 Grid FX slots, each dim in its effect's colour; bright = the one playing |
| **A step** | turns on its sample's slot (flip) for its note's length |
| **Hold a step** (rows 1-2) | turns its effect on until you let go |
| **Octave ▼ + step / Octave ▲ + step** | that step: a random effect / repeat the last one |
| The FX track's **K1-K8** | how much of each track goes through the Grid FX (all at first); automatable |
| **Grid FX view: slot held + K2** *(Alpha 0.14)* | the type while held, as in the original: Beat Repeat, Reverser, Gater, **Auto-Filter**, Phaser, Vinyl, **Digitiser** *(Alpha 0.15)* and the new **delay throw** (peach: every track's delay) and **reverb throw** (cream); let go, the slot is back to its saved type. No more Shift + K1 |
| **Throw slot held: K1 / K3** *(Alpha 0.15)* | K1 = the sends' level (100 when picked), K3 = the delay's feedback / the reverb's decay; lit in its colour, brightness = value |
| **Pad 15 (the original's assign mode) + slot held + K2 / K1 / K3** *(Alpha 0.15)* | saves it on the slot: a saved throw fires with its level every time it is pressed |

**Looper / live sampler** *(Alpha 0.13)*, in the Grid FX view (Shift + Mixer):

| Pad | Tap | Hold | Shift + pad |
|---|---|---|---|
| **9** (records the line input) | N bars | while held | armed: starts at the next bar; stopped, when it starts |
| **10** (resamples the mix after the Grid FX, without the loops) | N bars | while held | the same |
| **11-14** (the 4 loops) | once from the start | loops until let go | loop at the tempo on / off |

- Records into the loop of the last pad 11-14 touched: **overdub** if that pad is held or its loop is looping; otherwise it replaces.
- **Shift + K8** = N: ½, 1, 2 or 4 bars (a quarter turn per step; K8 yellow, orange, red-orange or salmon). **Clear + pad 11-14** = empty.
- LEDs: 9 / 10 dim red, bright red recording, amber armed; 11-14 dark empty, dim amber with audio, medium the chosen one, bright playing.
- Up to ≈ 6.7 s per loop, stereo. Loops aren't saved.

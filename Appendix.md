[Versión en español](Appendix-ES) · [Illustrated manual](https://ghillermo.github.io/CIRCUIT-REMIX/en.html) · Alpha 0.15

# A. Appendix

> ⚠️ **Alpha 0.15 is experimental:** the FX sequencer and the looper (Alpha 0.13) have been tried on the device; most other things since Alpha 0.04 mostly in emulation. **Back up your SD card.**

- [A.1 What is saved and where](#guardado)
- [A.2 MIDI](#midi)
- [A.3 Arrhythmia modules (proof of concept)](#modulos)

<a id="guardado"></a>

## A.1 What is saved and where

| Where | What |
|---|---|
| **With the project** | the matrix, the lanes and the Non-sequenceable page, the arpeggio modifiers, Stock+, Granular, Synth (settings and tracks), Envelope, the input's source, line input, stereo link (with the second track's offsets), per-track de-clicker, own scale, chain rules, per-step dynamics / mutation / frequency, Velocity marks, Micro Step, GM mode, reverb / delay / sidechain |
| **On the card, with the project** *(Alpha 0.12)* | the pack's patch bank (`Patches/NN_PATCHBANK.cpb`): each track's 8-operator FM, the voice modes, the unison detune, the VA's OSC 1 tune / fine and envelope depths. Not on the internal pack nor in the S builds |
| **Device settings** | Program Change channels, Thru mode, keyboard into the arpeggiator, USB merge, save on stop, velocity curve, master filter resonance, compressor |
| **Until power-off** | each track's knob page, Project init (what was loaded or saved), cue mode, metronome / count-in, Sample Rec pads 23 / 24 |

The mod's own data goes in a part of the project file the original doesn't use. A project from an earlier version loads without what that version lacked. **Keep copies of your projects.**

<a id="midi"></a>

## A.2 MIDI

The new knobs move the original's parameters with their usual MIDI (Circuit Rhythm programmer's guide): sidechain NRPN 1:1-1:4 (the track's channel); reverb NRPN 1:18-1:20; delay NRPN 1:6-1:11; master resonance CC 71; compressor NRPN 1:22-1:26. The Stock+, Granular and Synth pages have no MIDI yet.

<a id="modulos"></a>

## A.3 Arrhythmia modules (proof of concept)

*How to get there:* from the computer, over USB

★ *(Alpha 0.11)* **A proof of concept, only in Alpha 0.11 and 0.11S.** Not in Alpha 0.10 / 0.10S, the earlier ones or the official firmware: with those the app gets no answer. Circuit Remix runs **[Arrhythmia](https://github.com/llcoolkm/arrhythmia)'s modules** (by llcoolkm, MIT licence): small programs (`.mod`) that take over the lights, pads and buttons and can play notes, move parameters and send MIDI. The modules, their interface and its documentation are Arrhythmia's; Circuit Remix brings its own code for that interface, so the same file works on both firmwares. The modules are not in this repository: **download them from [Arrhythmia's releases](https://github.com/llcoolkm/arrhythmia/releases)** and see their controls in [its modules guide](https://github.com/llcoolkm/arrhythmia/blob/main/docs/user/modules.md).

- **Upload and start:** in the [Hacks + Remix app](https://ghillermo.github.io/CIRCUIT-HACKS-RC/hr_app.zip) (`hr_app.html`, **Remix** view), button **Modules (proof of concept)…**: pick the `.mod`, the app checks it (header and CRC), uploads it, reads it back and starts it.
- **While it runs:** a module with an input takes the pads and buttons; **Shift** and the knobs stay the original's, **Play** still drives the transport. **Shift + Sample Rec** stops it and gives everything back.
- **Lost at power-off** (it lives in the processor's fast RAM). It does not read the card: no Arrhythmia module picker.
- A module is code that runs on the device: **only use modules you trust.**

[Versión en español](Introduction-ES) · [Illustrated manual](https://ghillermo.github.io/CIRCUIT-REMIX/en.html) · Alpha 0.15

# 0. Introduction

> ⚠️ **Alpha 0.15 is experimental:** the FX sequencer and the looper (Alpha 0.13) have been tried on the device; most other things since Alpha 0.04 mostly in emulation. **Back up your SD card.**

- [0.1 How to read this manual](#leer)
- [0.2 The colour code](#colores)
- [0.3 Install and go back to the original](#instalar)

<a id="leer"></a>

## 0.1 How to read this manual

Each chapter is a view of the device: how you get there, and what its pads, knobs and buttons do with Circuit Remix. Everything else works as in Novation's original firmware (see its manual); the new gestures are combinations that did nothing in the original or repeated the plain gesture.

- **Pads 1-32** left to right, top to bottom: row 1 = 1-8, row 2 = 9-16, row 3 = 17-24, row 4 = 25-32.
- **K1-K8** = the 8 knobs. **▲ / ▼** = the arrow buttons.
- **Hold** a button = press it and keep it down; **A + B** = B with A held.
- **★** = exclusive to Circuit Remix (not in CIRCUIT-HACKS).
- **(since Alpha 0.0x)** = the release that brought the function. Marked *(Alpha 0.15)*, *(Alpha 0.14)* or *(Alpha 0.13)*: new or changed in these releases; *(Alpha 0.11)* = 0.10 + Arrhythmia's modules (0.11 only).
- At the end, the **[glossary](Glossary)**: one entry per function, with its view and its gesture.

<a id="colores"></a>

## 0.2 The colour code

![The knob pages in the track menu: bright = the one shown.](img/colores-1-en.svg)

*The knob pages in the track menu: bright = the one shown.*

Since Alpha 0.05 everything new follows fixed rules *(since Alpha 0.05)*:

| Rule | What you see |
|---|---|
| Brightness is the value | on a knob page every knob has the same colour; the brighter, the higher |
| Knobs with a centre | the centre (zero) dark; brighter towards both ends |
| Frequencies (LFO, scan) | centre = stopped; right = free running, faster towards the end; left = synced to the tempo, faster divisions towards the end |
| Forward / backward (the granular scan) | centre = stopped; right forward, left backward, faster towards the ends |
| On / off | the same colour, bright / dim |
| Modes | a colour per mode (the synth's waveforms, Stock+'s filter and waveshaper types, the metronome) |
| Options you pick one of | on the same row; the chosen one bright, the others dim |
| Opening a menu or a page | a tap keeps it open; holding shows it until you let go |

Each knob page of a track has its own colour, the same on its knobs and on its pad in the menu (the track's button no longer blinks *(Alpha 0.09)*):

| Page | Colour |
|---|---|
| stock (the original firmware's) | white in the menu; the knobs, the original's |
| Stock+ | sky blue |
| Granular | lilac |
| Synth | mint |
| Envelope | rose |

<a id="instalar"></a>

## 0.3 Install and go back to the original

1. Download the Hacks + Remix app ([`hr_app.zip`](https://ghillermo.github.io/CIRCUIT-HACKS-RC/hr_app.zip)), unzip it, open `hr_app.html` in Chrome or Edge and go to the **Firmware** view → **Circuit Rhythm · Remix** (the same app's **Remix** view manages the card and uploads the modules).
2. Provide the official Circuit Rhythm firmware 2.0.1 (build 5706): the installer checks its SHA-256 and patches it on your computer.
3. Pick the version and send it to the device over USB.

**S versions** (A0.11S, A0.10S): without the functions that create, change or delete files on the card by themselves (project copy, pack delete, sample copy). The safest for your SD.

**Alpha 0.10 / 0.10S** = Alpha 0.11 / 0.11S without the [Arrhythmia modules](Appendix#modulos).

**Back to the official firmware:** hold **Sample Rec + Samples + Note** while powering on (Novation's bootloader mode) and send the official one with the app's Firmware view ("Official") or with Novation Components. Always back up your SD card.

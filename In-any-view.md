[Versión en español](In-any-view-ES) · [Illustrated manual](https://ghillermo.github.io/CIRCUIT-REMIX/en.html) · Alpha 0.15

# 1. In any view

> ⚠️ **Alpha 0.15 is experimental:** the FX sequencer and the looper (Alpha 0.13) have been tried on the device; most other things since Alpha 0.04 mostly in emulation. **Back up your SD card.**

- [1.1 Transport, metronome and quantize](#transporte)

<a id="transporte"></a>

## 1.1 Transport, metronome and quantize

*How to get there:* in any view

![Shift + Clear: the Clear LED shows the metronome's state.](img/transporte-1-en.svg)

*Shift + Clear: the Clear LED shows the metronome's state.*

| Gesture | What it does |
|---|---|
| **Shift + Clear** | metronome in four states; with Shift, the Clear LED: red = no metronome, green = metronome, magenta = count-in only, cyan = both *(since Alpha 0.0)* |
| **Record armed + Play** (stopped, with count-in) | one bar of clicks at the tempo, then recording starts (Record blinks); Play during the count cancels it |
| **Shift + Play** (stopped) | the original's: carry on from where it stopped; with count-in, the count and then carry on |
| **Tempo / Swing view K5 at 0** (click muted) | visual metronome: Clear flashes for 100 ms on each click of the count and, while playing with the metronome, on each beat, in orange (unlike the metronome colours Clear shows with Shift); not while Shift or Clear is held *(Alpha 0.08)* |
| **Shift + Play** (playing) | quantizes the selected track's pattern: micro steps 2-3 to the start of their step, 4-6 to the next one; rolls stay. Play LED with Shift: yellow; green after quantizing; red = nothing to quantize *(since Alpha 0.0)* |

The count-in isn't saved: at power-on it goes back to "no count-in".

**The count on the music's clock** *(Alpha 0.08)* (contributed by mefisme):
- The clicks follow the music's clock: the project's tempo, or the external MIDI clock when the Rhythm is a slave. Before, the LED task timed them, 0 to 10 ms late.
- Play goes through at the start of the count and the clock waits until the 1: Play's work runs during the count and the 1 is on time.
- During the count nothing records, the Play LED shows stopped and Record flashes red on each click.
- As a slave, the first click comes on the master's next bar if the Rhythm knows its position (it received its Start or Song Position); otherwise on the first pulse after Play. A Start from the master during the count stops it.
- Play loads the steps faster (the same result with a quarter of the calls).
- **Error light:** if Clear blinks red (¼ s on, ¼ s off) without you pressing anything, these features have switched themselves off because the firmware isn't the expected one. It should never show: if you see it, tell us on GitHub.

**Fixes to the original** (since Alpha 0.04): playback starts sooner (≈ 10 ms from Play to the first sound; the original ≈ 18 ms), the notes of one step sound together, no notes get lost with many tracks on the same step, and the clock no longer stumbles while a sample is saved.

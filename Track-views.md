[Versión en español](Track-views-ES) · [Illustrated manual](https://ghillermo.github.io/CIRCUIT-REMIX/en.html) · Alpha 0.15

# 2. Track views

> ⚠️ **Alpha 0.15 is experimental:** the FX sequencer and the looper (Alpha 0.13) have been tried on the device; most other things since Alpha 0.04 mostly in emulation. **Back up your SD card.**

- [2.1 The track button](#pista)
- [2.2 The track menu](#menu)
- [2.3 Stock+ page](#stockplus)
- [2.4 Granular page](#granular)
- [2.5 OSC 1 / OSC 2 pages (the VA)](#sinte)
- [2.6 Filter / VCA and Envelope + LFO pages](#filtro)
- [2.7 8-operator FM](#fm)
- [2.8 Voice: modes, polyphony and unison](#voces)
- [2.9 Envelope page](#envolvente)
- [2.10 Matrix, Sequenceable and Non-sequenceable](#matriz)
- [2.11 Line input and stereo link](#entrada)
- [2.12 Note view](#note)

<a id="pista"></a>

## 2.1 The track button

*How to get there:* the track views (Samples, Note, Velocity, Gate, Pattern Settings…)

| Gesture | What it does |
|---|---|
| **Clear + the track's button** | ★ its knobs to their defaults and their automation cleared; the rest (level, pan, sends, sidechain, sample) as when the project was loaded *(since Alpha 0.0)* |
| **Duplicate + track A, then track B** | ★ B gets A's parameters and sample; with Duplicate held, more tracks *(since Alpha 0.0)* |
| **Hold the track's button** (¼ s) | opens the [track menu](#menu) on the pads *(since Alpha 0.04)* |
| **Shift held** (in any view) | ★ each track's button flashes white for 100 ms each time it plays *(Alpha 0.10)* |
| **Sample pads held** (arpeggiator on) | ★ arpeggio of the held samples (one also works): each hit changes the sample, with its pad's velocity; recorded with Record and Play *(since Alpha 0.0)* |

Pressing the button without holding selects the track, as in the original. From the Mixer, Clear + track does the original's. The arpeggiator is switched on in [Pattern Settings](Steps-and-pattern#patternsettings) (Shift + pad 25).

<a id="menu"></a>

## 2.2 The track menu

*How to get there:* tap the selected track's button (the menu stays open until you pick something or tap again), or hold any track's button (the menu only while held)

![The menu of a VA track, on OSC 1.](img/menu-1-en.svg)

*The menu of a VA track, on OSC 1.*

The pads become that track's menu. Since *(Alpha 0.12)* it is **CIRCUIT-HACKS' row 1**, views only: the track's engine and voice are picked in [Sample mode](Samples#samplemode).

| Pad | What it opens |
|---|---|
| **1** | ★ **[Sequenceable](#matriz)**; **Shift + 1**: ★ **[Non-sequenceable](#matriz)** |
| **2** | the **sound's** page: sample or input → the stock page; granular → **[Granular](#granular)**; VA → **[OSC 1](#sinte)**; FM → its **[operators](#fm)** |
| **3** | VA → **[OSC 2](#sinte)**; FM → its **[pitch envelope](#fm)**; dark with the other sounds |
| **4** | ★ **[Filter / VCA](#filtro)** (lime) |
| **5** | ★ **[Envelope + LFO](#filtro)** (rose) |
| **6** | ★ **[Matrix](#matriz)** |
| **9** | the **stock** page (the original's) |
| **10** | **[Stock+](#stockplus)** |
| **16** | ★ **Project init** (red): the track's voice back to how the project was last loaded or saved (K1-K8 and the rest of the voice; level, pan, sends and sidechain are left alone); Stock+, Granular, Synth and Envelope back to factory values |

The other pads dark. Bright = the page shown.

- **Opening it:** a tap on the button of the track already selected leaves it open; it closes when you let go of a menu pad, tap the button again or press any other button. Holding a track's button (¼ s) opens it only while held, like the original's view buttons.
- **Holding** a page pad (½ s or more) shows it only until you let go.
- Up to Alpha 0.11 the menu was: 1 stock, 2 Stock+, 3 Granular, 4 Synth, 5 Envelope, 6 Matrix, 7 Sequenceable, 8 Project init, 16 Non-sequenceable.

*(Alpha 0.13)*: with the FM, the menu's **row 3** = operators 1-8. The sticky menu no longer closes when you pick a page, nor with Shift, Clear or Duplicate.

<a id="stockplus"></a>

## 2.3 Stock+ page

*How to get there:* track menu, pad 2, on a track with a sample, the granular or the synth

![Stock+ page: knobs in sky blue; K6 in its filter type's colour.](img/stockplus-1-en.svg)

*Stock+ page: knobs in sky blue; K6 in its filter type's colour.*

![Stock+ page of a synth track: K7, the waveshaper in its type's colour (soft, gold); K8, the FM's LFO.](img/stockplus-2-en.svg)

*Stock+ page of a synth track: K7, the waveshaper in its type's colour (soft, gold); K8, the FM's LFO.*

The Stock+ page is per track and stays until power-off *(since Alpha 0.01; K5-K8 since Alpha 0.02)*. It acts on the track's sample; with the granular or the synth, on them *(Alpha 0.07)*.

| Knob | Alone | With Shift |
|---|---|---|
| K1 | ★ pitch envelope: centre = none; right = each hit starts higher, left lower (up to ±24 semitones) | fine |
| K2 | ★ how long it takes to return to the note (5 ms - 4 s) | fine |
| K3 | ★ pitch LFO rate: centre = off; right = free (0.05-30 Hz); left = synced, from 8 bars by the centre to 1/16T at the end *(since Alpha 0.05)* | fine |
| K4 | ★ pitch LFO depth (0-24 semitones) | fine |
| K5 | ★ ring mod amount | ★ its frequency (20 Hz-5 kHz) |
| K6 | ★ pitch follow: the low-pass cutoff follows the note | ★ filter type over the original's filter knobs: **stock** (white), **24 dB** (orange), **comb** (lavender) |
| K7 | ★ **stretch**: slower (left, down to 0.25×) or faster (right, up to 4×) without changing pitch; centre = the original | ★ bitcrush |
| K8 | ★ scan rate (moves each note's start; on a loop, the loop's start on every pass): centre = still; right = free (0.05-20 Hz); left = synced, faster towards the end *(since Alpha 0.05)* | ★ its depth |

- **LEDs:** sky blue with the value as brightness (K1, K3, K7 and K8: the distance from the centre); K6 in its filter type's colour. With Shift, K5-K8 show their second layer.
- **Clear + knob:** its default (on K5-K8, both layers).
- **Saved with the project.** In Alpha 0.04 projects, the synced half of K3 and K8 now runs the other way.
- **The stretch** splits the sample into ~43 ms grains kept in phase (WSOLA): at 0.5× it sounds very good; at 0.25× drums may click.

**With the granular or the synth** *(Alpha 0.07)*: the track's same values, on its sound.

| Knob | Granular | Synth |
|---|---|---|
| K1-K4 | the pitch envelope and LFO, on each new grain's pitch | the pitch envelope and LFO, on both oscillators |
| K5, K6 | ring, pitch follow and the filter type, on its filter | the same |
| K7 | ★ **waveshaper**: amount (0 = off; the gain from ×1 to ×16; for bitcrush, the bits). Shift: its **type**, **soft** (gold), **hard** (red-orange), **fold** (teal), **bitcrush** (lime) | the same |
| K8 | ★ an LFO on the grains' **position** (Shift: its depth) | ★ an LFO on the **FM amount** (Shift: its depth) |

- **Filter type** (Shift + K6): with **24 dB** its filter runs twice; with **comb** its filters open and a comb plays, tuned by the track's low-pass knob (plus the follow; on the synth, plus envelope → filter), with the resonance as feedback.
- K7's LED is in the type's colour, as bright as the amount; with Shift, fully. Clear + K7: off and soft.
- The waveshaper is saved with the project and goes along with Clear + the track's button and Duplicate.

<a id="granular"></a>

## 2.4 Granular page

*How to get there:* Sample mode, pad 6 (puts the granular on, with its page), or track menu, pad 3 (its page)

![Granular page: knobs in lilac.](img/granular-1-en.svg)

*Granular page: knobs in lilac.*

The CIRCUIT-HACKS granular engine on the track's sample, on the master DSP *(since Alpha 0.04)*. It follows the note (Note view, keyboard and MIDI). The track's filter knobs (high-pass, low-pass, resonance) and envelope act on it; the distortion too *(Alpha 0.07)*. **Up to 4 granular tracks**, each with its own settings; the 16 grains are shared (16 with one track, 7 each with two, 4 with three, 2 with four).

| Knob | Alone | With Shift |
|---|---|---|
| K1 | grain size (5-500 ms) | fine |
| K2 | density (1-16 grains) | ★ stereo spread (0 = mono) |
| K3 | position in the sample | fine |
| K4 | scan: centre = still; right forward, left backward | fine |
| K5 | pitch (centre = the note; ±24 semitones) | fine pitch |
| K6 | position spray | zone (which part of the sample) |
| K7 | pitch spray | reverse chance |
| K8 | window (rectangle → triangle → percussive) | gate, on / off: dim = always sounds (drone), bright = opened by the notes *(since Alpha 0.05)* |

Lilac with the value as brightness (K4, K5 and Shift + K5: the distance from the centre). Clear + knob = default. Saved with the project.

**The original's start and length** *(Alpha 0.09)* (stock page, K2 / K3): the start adds to the position (this page's K3), up to the sample's end; the length narrows the zone (fully up, its default, changes nothing).

<a id="sinte"></a>

## 2.5 OSC 1 / OSC 2 pages (the VA)

*How to get there:* Sample mode, selector (pad 8), pad 20 (puts the VA on); track menu, pads 2 / 3

![The VA's OSC 1.](img/sinte-1-en.svg)

*The VA's OSC 1.*

★ CIRCUIT-HACKS' VA oscillators as any track's sound *(Alpha 0.12)*: two oscillators with a sine → triangle → saw → square morph, a shape per wave (fold, curve, 5-saw supersaw or pulse width), FM both ways, ring, sync and bitwise modes. Up to 4 synth slots (VA or [FM](#fm)) across all tracks, shared with the [polyphony](#voces). It gets its notes like a sample does (pads, Note view, sequence, MIDI).

**OSC 1** (menu, pad 2; a VA's Synth page):

| Knob | Alone | With Shift |
|---|---|---|
| K1 | tune (±24 semitones) | envelope → pitch |
| K2 | fine | glide |
| K3 | wave (morph; its LED in the nearest wave's colour: sine white, triangle green, saw red, square yellow) | octave |
| K4 | shape | envelope → shape |
| K5 | envelope → FM (from the centre) | — |
| K6 | envelope → ring (from the centre) | — |
| K7 | envelope → morph (from the centre) | — |
| K8 | envelope → mix (from the centre) | — |

**OSC 2** (menu, pad 3):

| Knob | What it does |
|---|---|
| K1 | OSC 2 tune (±24 semitones) |
| K2 | OSC 2 fine |
| K3 | OSC 2 wave |
| K4 | OSC 2 shape |
| K5 | FM: nothing in the centre; right OSC 2 → OSC 1, left OSC 1 → OSC 2 |
| K6 | ring |
| K7 | sync and bitwise modes, by zones: none, sync, xor, or, nor, and, nand (each zone in its colour) |
| K8 | mix OSC 1 ↔ OSC 2 |

- **The envelope** is the [Envelope](#envolvente) page's (its K2 = the release). Glide and octave also on the [voice dropdown](#voces).
- **The original's knobs** of the track still act: filter, envelope, pitch, distortion, level… (stock page or [Filter / VCA](#filtro)).
- **LEDs:** mint, brightness = the value; the bipolar ones dark in the centre and lighter to the left *(Alpha 0.12)*.
- Clear + knob = default. **Saved with the project**; OSC 1's tune and fine and the three envelope depths go to the card with the [project's sound](Appendix#guardado).
- Up to Alpha 0.11 the synth was another one (two classic oscillators with SUB and noise, one page).

*(Alpha 0.13)*: **OSC 2 follows OSC 1** as a harmonic ratio (OSC 2's K5: 0.25 … 31; its fine ±50 cents), as in CIRCUIT-HACKS. Fixed: K6 (FM) did nothing and RING also set the FM. **2× oversampling** (Sample mode, selector, pad 4 on a VA track): less aliasing in the high notes with FM and sync, when the DSP has room. Choke (pad 29) on a synth switches the voice mode's side; reverse flips the Envelope.

<a id="filtro"></a>

## 2.6 Filter / VCA and Envelope + LFO pages

*How to get there:* track menu, pads 4 and 5 (any track)

![Filter / VCA.](img/filtro-1-en.svg)

*Filter / VCA.*

★ Two pages gathering knobs from others *(Alpha 0.12)*. Each knob moves the usual value (the original's, the Envelope's or Stock+'s), with its steps and its Clear, and the matrix's lanes record it the same way.

**Filter / VCA** (pad 4, lime):

| Knob | What it does |
|---|---|
| K1 | the track's **level** (the Mixer's) |
| K4 | the original's envelope |
| K5 | envelope → low-pass (granular and synth; from the centre) |
| K6 / K7 / K8 | the original's high-pass, low-pass and resonance |
| K2 / K3 | nothing (dark) |

**Envelope + LFO** (pad 5):

| Knob | What it does |
|---|---|
| K1-K4 | the [Envelope](#envolvente) page's: start, length, slope, → filter (granular and synth; rose) |
| K5 | [Stock+](#stockplus)'s LFO rate (from the centre: right free, left synced; sky blue) |
| K6 | Stock+'s LFO depth (sky blue) |
| K7 / K8 | nothing |

Both stay until you pick another page or change the track's engine.

<a id="fm"></a>

## 2.7 8-operator FM

*How to get there:* Sample mode, selector (pad 8), pad 24 (puts the FM on; one more tap: the FM page)

★ CIRCUIT-HACKS' 8-operator FM, with DX7 envelopes and 56 algorithms, as any track's sound *(Alpha 0.12)*. It shares the 4 synth slots with the [VA](#sinte).

**The FM page** (Sample mode, a tap on pad 24 of a track with FM; all 32 pads are its own):

| Pad | What it does |
|---|---|
| **9-16** | the operator 1-8 to edit (carriers green, modulators blue, the chosen one bright; those the algorithm does not use, off) |
| **3** | the pitch envelope (lavender) |
| **7 held** | the 56 algorithms on pads 9-32, in three pages with ▼ / ▲ (the 4-operator ones green, the 8-operator ones amber, the DX7's white); one pressed = that algorithm |
| **Clear + 7** | a playable voicing of the algorithm (every ratio 1) |
| **8 held** | the 24 starting instruments (in their family's colour); one pressed = loaded |
| **7 (tap)** | closes the page |

**The knobs** (on the FM page and on the Synth page of a track with FM: menu, pad 2 = the operator, pad 3 = the pitch envelope):

| Knob | Operator | With Shift |
|---|---|---|
| K1 | ratio | algorithm |
| K2 | fine | feedback |
| K3 | output level | rate scaling |
| K4 | velocity sensitivity | level scaling |
| K5-K8 | its envelope's R1-R4 | L1-L4 |

With the pitch envelope: K1 transpose, K3 noise, K4 its operator, K5-K8 R1-R4 (Shift: L1-L4). Lavender, brightness = the value. Clear + knob = the initial value.

- **Sample mode, pad 24 held:** the 24 instruments on rows 1, 2 and 4, without opening the page.
- **Polyphony and voice modes:** [Voice](#voces).
- **Saved with the project on the card** (the pack's patch bank) *(Alpha 0.12)*; not on the internal pack nor in the S builds.

<a id="voces"></a>

## 2.8 Voice: modes, polyphony and unison

*How to get there:* Sample mode, selector (pad 8), pad 16 (VA and FM)

★ CIRCUIT-HACKS' voice modes for the VA and the FM *(Alpha 0.12)*. There are **4 synth slots** across all tracks; polyphony and unison take the free ones.

- **A tap on pad 16:** polyphony on / off (back to the last mono mode). With little DSP left, a new note takes the oldest voice.
- **Pad 16 held:** the modes on pads 17-24 (the current one bright; pad 16 shows in the mode's colour), and the knobs:

| Pad | Mode |
|---|---|
| 17 (green) | **retrigger**: every note retriggers the envelope |
| 18 (yellow) | **legato**: a note overlapping the previous one only changes the pitch (no envelope or FM operator retrigger) |
| 19 (teal) | **glide**: like legato, and the pitch slides; a detached note starts at its own pitch |
| 20 (green) | **uni retrig**: all the track's voices on the same note, detuned with K2 |
| 21 (yellow) | **uni legato** |
| 22 (teal) | **uni glide** |
| 23 (violet) | **uni always-glide**: always slides, also after a release |
| 24 (magenta) | **poly**: up to 4 notes at once |

| Knob (pad 16 held) | What it does |
|---|---|
| K1 (teal) | glide |
| K2 (blue) | unison detune (up to ±50 cents on the outer voices) |

- With 3 or 4 voices in unison the level drops (0.82 / 0.71) so it does not clip.
- A track that never picked a mode sounds as up to Alpha 0.11.
- **Saved with the project on the card** *(Alpha 0.12)* (not in the S builds).

<a id="envolvente"></a>

## 2.9 Envelope page

*How to get there:* track menu, pad 5, on a synth or granular track

![Envelope page: K1-K4 in rose, K5-K8 off.](img/envolvente-1-en.svg)

*Envelope page: K1-K4 in rose, K5-K8 off.*

★ The synth's and the granular's envelope, by the track's **play mode** (Sample mode, pads 25 / 26 / 27) *(Alpha 0.06)*:

| Knob | What it does |
|---|---|
| K1 | **start**: the attack, from instant to 2 s |
| K2 | **length**: in **one-shot**, the decay (percussive; letting go of the note doesn't count); in **gated**, the release when you let go (at the top while the note lasts); in **loop**, how long it holds (the note or this time, whichever is longer; then a short release). From 5 ms to 8 s |
| K3 | **slope**, from the centre: centre = linear; right = exponential (drops sooner); left = rounder (holds) |
| K4 | **envelope → low-pass**, from the centre |
| K5-K8 | nothing (dark) |

- **The synth:** K1, K2 and K4 are its usual values (K2 = the release on Shift + K6, K4 = Shift + K7 on its page).
- **The granular:** with its gate on (Shift + K8), the notes open and close the envelope, which is its VCA; the grains run all the time. With the gate off, it always sounds, as before.
- Rose with the value as brightness (K3 / K4: the distance from the centre). Clear + knob = default. **Saved with the project.**

<a id="matriz"></a>

## 2.10 Matrix, Sequenceable and Non-sequenceable

*How to get there:* track menu, pads 6, 7 and 16 (any track)

★ Three pages to modulate and automate *(Alpha 0.10)*. A tap latches the page, holding lasts until you let go, and again removes it.

**Destinations (32 per track):** row 1 = the original's K1-K8; row 2 = Stock+'s K1-K8 (K7: stretch on a sample, the waveshaper on the granular and the synth); rows 3-4 = the sound's page (synth 16 values, granular 13, sample Stock+'s Shift + K5-K8). An input track only has the original's. When you pick one, the pads show where it is for 1.5 s, in its page's colour.

**Matrix (pad 6):** K1-K8 are the sources.

| Knob | Source | With Shift |
|---|---|---|
| K1 | velocity | |
| K2 | note | |
| K3 | random per note | |
| K4 | LFO 2 | 4 zones (triangle, saw, square, sample & hold), each with 32 rates: first half synced, second half free, dark at the centre |
| K5 | envelope 2 | attack (4, a colour each) and decay (32) |
| K6 | a track's hit | the track and the decay |
| K7 | position in the pattern | |
| K8 | random by steps | steps per value: 1, 2, 4, 8 |

The knob's position is destination + amount: off at the start, then 16 clicks per destination. Its LED takes the destination page's colour, with brightness = the amount. Clear + knob turns it off; Clear + Shift + knob resets the source's parameter.

**Sequenceable (pad 7):** K1-K8 are the 8 automation lanes. The knob moves its lane's destination and records into it. Shift + knob picks the destination (4 clicks each). Clear + knob erases the lane in all 8 patterns and gives it back to the original's K.

**Non-sequenceable (pad 16):** K1-K8 move their destination (Stock+ K1-K8 from the factory) and are never recorded, not even with Record. Shift + knob picks the destination; Clear + knob, the factory one.

**Automatic lanes:** with Record, a Stock+, Granular or Synth knob is recorded too: into that destination's lane or, if it has none, into the highest free lane, which adopts it. So the Sequenceable page fills itself.

**Extra lane:** a ninth automation per track, one value per step. The first destination that finds no lane takes it; with no lanes left, other destinations are not recorded. Clear + Shift + any Sequenceable knob erases it in all 8 patterns.

The menu's pad 8 also brings the matrix and the Non-sequenceable page back to factory values; lanes keep their destination and data.

*(Alpha 0.13)*: **every parameter** (but the FM's operators) is a destination, in the order of the track's views and only those its engine has: OSC 1's extras, the Envelope, the waveshaper type, Stock+'s Shift layer, level, pan and sends.

<a id="entrada"></a>

## 2.11 Line input and stereo link

*How to get there:* Sample mode, pads 8 / 15 / 16 and 14

Since Alpha 0.12 they are [Sample mode](Samples#samplemode)'s engine selector (pad 8); in Alpha 0.09-0.11, Sample mode's pads 8 (input), 15 (source) and 16 (gate); up to Alpha 0.08, the track menu (input 13, gate 14, source 15, link 9).

**Line input** (selector, pads 18 / 19; since Alpha 0.04): the audio input plays as the track's sound, with its level, pan, sends, filter and envelope.
- One input track: L + R. Two: the lower-numbered one is L, the higher R. Setting a third removes the first one set.
- **The gate: pad 18 = no gate** (always sounds, straight to the mix); **pad 19 = gated**: only while its notes play, through the track's VCA and filter (low-pass, high-pass, resonance; the filter since Alpha 0.06).
- **The source** (Alpha 0.06; pad 2 with 18, pad 3 with 19): the inputs (dim amber, no FX; up to Alpha 0.07, amber) → the **reverb return** (cream) → the **delay return** (peach), in turn; each input track its own. The return arrives a block late (0.67 ms).
- **An FX into an input** *(Alpha 0.09)*: the return an input track takes no longer goes to the master; it only sounds through the track. That track's send into its own effect is at three quarters *(Alpha 0.10)* (the full knob = three quarters of a send; half in Alpha 0.09), so the feedback stays contained; its send into the other effect is whole. Up to Alpha 0.08 the return also sounded through the master and the send into its own effect fed back.

**Stereo link** (pad 14; since Alpha 0.04): the track (left) and the next one (right) play together with the first one's notes. Pad 14 on either = undo. Dark on track 8 alone. Not linked: Stock+'s free LFO and scan, and the stretch's WSOLA.
- **The second track, as offsets** *(Alpha 0.09)*: its K1-K8 (stock page) are offsets from the first one's: centre = the same, right adds, left subtracts. Its LEDs steel blue, dark at the centre. Clear + knob = the centre.
- **Its sample** = the first one's + the gap between their pads: by default the next one; picking another pad on the second changes the gap, and moving the first one's moves both *(Alpha 0.09)*.
- **Its own steps play too** *(Alpha 0.09)*: the second plays the first one's notes and its own as well.
- Linking puts the second's knobs at the centre (it sounds the same); unlinking leaves them where they sounded. An Alpha 0.04-0.08 project with a link loads as it sounded.

Both are saved with the project.

<a id="note"></a>

## 2.12 Note view

*How to get there:* the Note button

| Gesture | What it does |
|---|---|
| **Keys held** (arpeggiator on) | ★ arpeggio of the held notes on the track's sample; recorded with Record and Play *(since Alpha 0.0)* |
| **Shift + key** | ★ **latch** *(Alpha 0.12)*: the note goes into or out of the track's chord (up to 6; ice blue). Then every note you play or sequence sounds the chord moved to it (the root = the lowest note): a moving chord. With the arpeggio, the arpeggio plays the chord. A mono track plays the root; chords need [polyphony](#voces) |
| **Clear + Note** | ★ empties the latch's chord *(Alpha 0.12)* |
| **Shift + Note** in the expanded Note view (Note twice) | ★ the track's **own scale** editor (up to 0.11: Shift held in the Note view) *(since Alpha 0.0)* |

**The editor:** the 32 pads are two piano octaves from the tonic (row 4 = the white keys of the lower octave, pad 25 = the tonic; row 3 = its black keys; rows 2 / 1 = the upper octave). Each key switches its degree on or off (7 at most); the highest is the **period**: the next iteration's tonic (the octave or another, up to 24 semitones). Tonic white, degrees green, period blue.

When the editor closes, the keyboard plays the scale: one iteration per row (two if it has 4 notes or fewer); ▲ / ▼ move a row. With no keys, the original piano returns. Saved with the project.

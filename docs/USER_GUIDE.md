# Juwen: User Guide

A friendly tour of Juwen, from first sound to deeper sound design.

---

## 1. What Juwen is

Juwen is a recreation of the 1982 Roland Juno-6. The top row of the
window is the Juno-6 panel, laid out in the original order, with the
original colours, legends and controls. The second row, **Extensions**,
holds the things the hardware couldn't do. If you leave the
extensions at their defaults, Juwen behaves like the original:
velocity-insensitive, six-voice-style polyphony per layer, one patch.

Each part is modelled on the original circuit:

| Block | How it's modelled |
|---|---|
| DCO | One per voice, with the hardware's saw/pulse/sub derivation. |
| Filter | The IR3109 4-pole filter, which self-oscillates and thins the bass as resonance rises. |
| Envelopes | Their curves follow measurements of the real thing. |
| Chorus | Simulated at the bucket-brigade clock level, the way the twin MN3009 chips actually work. |

---

## 2. The first five minutes

1. Open Juwen (Standalone or in your DAW) and play. The default patch is a
   simple saw through the filter with **Chorus I** on.
2. Click the preset name at the top and pick **Pad → Juno Pad**. Toggle
   **CHORUS** between **OFF**, **I** and **II** to hear what made the Juno famous.
3. Try **Strings → Ensemble Strings**: it presses **I** and **II**
   together (I+II), the fast, warbling setting.
4. Pull **VCF FREQ** down and push **RES** up. At the top of RES the
   filter sings on its own; **Lead → Filter Whistle** plays it as an
   instrument.
5. Load **Bass → Sub Bass**, then flip **RANGE** from 16' down to 32' and 64'.

**Using a MIDI keyboard:**
* **Standalone:** connected MIDI inputs are enabled automatically.
* **In a DAW:** route a MIDI track to Juwen.
* **No keyboard:** the on-screen keyboard works with the mouse.

---

## 3. The interface

```
┌────────────────────────────────────────────────────────────────────────────┐
│ JUWEN │ ◀ Preset ▾ ▶  Save  Init │ A  B  … │ MIDI │ readout │ voices │ meter │ TOP BAR
├────────────────────────────────────────────────────────────────────────────┤
│ KEY TR·HOLD │ ARPEGGIO │ LFO │ DCO │ HPF │ VCF │ VCA │ ENV │ CHORUS           │ JUNO-6 PANEL
├────────────────────────────────────────────────────────────────────────────┤
│ VOICE │ TUNE │ VELOCITY │ AFTERTOUCH │ BENDER │ CHORUS+ │ ARP+ │ KEY MODE │ OUT │ EXTENSIONS
├────────────────────────────────────────────────────────────────────────────┤
│                              keyboard                                       │
└────────────────────────────────────────────────────────────────────────────┘
```

### Top bar

| Control | What it does |
|---|---|
| **◀ ▶** | Step through the factory presets (wraps around). |
| **Preset name ▾** | Opens the preset menu: factory categories, your **User** presets and **Reveal folder**. |
| **Save** | Saves the current sound as a user preset (asks before overwriting). |
| **Init** | Loads a blank starting patch. |
| **A / B** | Chooses which layer the panel edits (see §5). B is dimmed when Key Mode is Whole. |
| **…** | Copy layer A to B, or B to A. |
| **MIDI** | The MIDI CC map (see §6). |
| **Readout** | Shows the full name and real value of whatever you touch: Hz, ms, octaves, dB. |
| **Voices** | Voices sounding / 12, and the key mode. Shows **KEY +n** while Key Transpose is active. |
| **Out / CPU** | Output meter, and CPU use (mint under 5%, amber under 15%, pink above). |

### Controls

* **Faders and knobs:** drag to change, double-click to reset. Every fader
  uses the hardware's 0–10 scale, and the value underneath shows the panel number.
* **Preset reference marks:** after you load a preset, moving a fader
  or knob leaves a small coloured mark where the preset had it. Move back
  to it and the mark disappears.
* **Switches:** click a position, or drag the lever.
* **Buttons:** the red LED above each one shows it's on.
* **Right-click** anything for MIDI Learn, Reset to default, or Return to preset value.

---

## 4. The Juno-6 panel

### Key Transpose · Hold (cream)
* **KEY TRANSPOSE:** press it, then press a key. That key becomes C, and
  the keyboard is transposed until you press KEY TRANSPOSE again. The
  key you press to set it doesn't sound.
* **HOLD:** keeps notes sounding after you let go. With the arpeggiator
  on, a fresh chord (after lifting all keys) replaces the held one. The
  sustain pedal does the same.

### Arpeggio (blue)
ON/OFF, **MODE** (Up, Up & Down, Down), **RANGE** (1–3 octaves) and **RATE**.
In Split mode the arpeggio plays the lower part.

### LFO (red)
One triangle LFO, 0.3–20 Hz, as on the Juno-6.
* **DELAY:** holds the LFO back after you start playing, then fades it in.
* **TRIG:**
  * **AUTO:** the delay restarts whenever you play after all keys were up.
  * **MAN:** the mod wheel brings the LFO in, like the Juno's LFO trigger
    on the bender lever.

### DCO (red)
* **RANGE:** 64' to 2'. The original had 16', 8' and 4'.
* **LFO:** vibrato depth.
* **PWM** and its switch:
  * **MAN:** PWM sets the pulse width.
  * **LFO / ENV:** PWM sets how far the width is modulated. ENV mode is a
    Juno-6 feature the later Juno-60 dropped.
* **Waveform buttons:** pulse (cream), saw (yellow) and sub (orange).
  **SUB** sets the sub level; **NOISE** adds noise.

### HPF (red)
A continuous high-pass slider, as on the Juno-6, from flat up to about 1.6 kHz.

### VCF (red)
* **FREQ** and **RES**: at the top of RES the filter self-oscillates.
* **ENV:** envelope amount. Its switch sets polarity: normal or inverted.
* **LFO:** filter modulation depth.
* **KYBD:** how much the cutoff follows the keyboard.

### VCA (red)
**ENV** shapes the volume with the envelope. **GATE** gives a plain
on/off with a tiny de-click, while the envelope still moves the filter.
**LEVEL** sets the volume.

### ENV (red)
A / D / S / R, from 1 ms to several seconds, with the hardware's curved
analogue shapes. Retriggering a note continues from the current level,
so it never clicks.

### Chorus (blue)
**OFF**, **I** or **II**; press **I** and **II** together for **I+II**.
I and II are the classic slow sweeps; I+II is fast and Leslie-like. The
chorus hisses slightly, as the real one does (see Chorus+ below).

---

## 5. The extensions

| Section | Controls |
|---|---|
| **Voice** | **MODE:** Poly, Unison (stacks 2–12 voices on one note, with **DETUNE**) or Mono. **PORTA** glide time; **GLIDE** Always or Legato only. **DRIFT** adds tiny analogue pitch/filter variation. |
| **Tune** | **XPOSE** ±24 semitones, **FINE** ±50 cents. |
| **Velocity** | How much softer playing lowers volume (**VCA**) and brightness (**VCF**). At 0 Juwen is velocity-insensitive like the original. |
| **Aftertouch** | Channel or polyphonic pressure opens the filter (**VCF**) and adds vibrato (**VIB**). |
| **Bender** | Pitch-bend range (**DCO**, up to ±12 st), bend to filter (**VCF**), and mod-wheel vibrato depth (**MOD LFO**). |
| **Chorus+** | **VOICING:** chorus rates from the Juno-6 service notes or as measured on a Juno-60. **HISS:** BBD noise level. |
| **Arp+** | **SYNC** locks the arpeggio to the host tempo; **DIV** picks the note length. |
| **Key Mode** | **WHOLE:** one patch, 12 voices. **DUAL:** layers A and B together, 6 voices each. **SPLIT:** B below the **SPLIT** note, A above. **A/B BAL** balances the layers. |
| **Output** | **NOISE FLR:** the constant analogue background hiss of the unit (0 = silent). **VOLUME:** master level. |

### Working with layers
In Dual or Split, use **A** / **B** in the top bar to choose which layer the
panel shows. Each layer is a full patch with its own LFO, HPF and chorus.
**…** → *Copy A to B* is the quickest way to start a layered sound.

---

## 6. MIDI learn and the CC map

* **Learn:** right-click any control → **MIDI Learn**, then move a knob or
  fader on your controller. The control shows its CC number in blue.
* **Clear:** right-click → **Clear mapping**.
* **MIDI** button:
  * clear all mappings;
  * load the factory map;
  * save your current map as the default for new instances;
  * see every current mapping.

Mappings are saved with your project.

Factory CC map:

| CC | Control |
|---|---|
| 7 | Volume |
| 70 | DCO PWM |
| 71 | VCF Res |
| 72 | Release |
| 73 | Attack |
| 74 | VCF Freq |
| 75 | Decay |
| 76 | LFO Rate |
| 77 | DCO LFO |
| 78 | LFO Delay |
| 79 | Sustain |
| 80 | VCF Env |
| 81 | HPF |
| 82 | Sub |
| 83 | Noise |
| 93 | Chorus |

These controllers keep their usual jobs:
* **CC1 (mod wheel):** vibrato, and the LFO trigger in MAN mode;
* **CC64:** sustain;
* **pitch bend**;
* **channel and polyphonic aftertouch.**

---

## 7. Presets

51 factory presets:

| Category | Count |
|---|---|
| Bass | 6 |
| Pad | 13 |
| Strings | 11 |
| Lead | 5 |
| Brass | 3 |
| Keys | 5 |
| Arp | 2 |
| FX | 2 |
| Dual | 2 |
| Split | 2 |

They're written in panel numbers like a Juno patch sheet, so you can
recreate them on hardware. Your own presets save to
`~/Library/Application Support/Juwen/Presets/`. Host program lists show
the factory presets too.

---

## 8. Troubleshooting

- **The plug-in doesn't appear in my DAW:** run the `xattr` commands from
  the README, then rescan plug-ins. For Logic, clearing
  `~/Library/Caches/AudioUnitCache/` and reopening Logic helps.
- **No sound in the Standalone:** check **Options → Audio/MIDI Settings**
  for the output device.
- **My keyboard does nothing in the Standalone:** check that its MIDI
  input is ticked in **Options → Audio/MIDI Settings**.
- **There's hiss when nothing is playing:** that's the modelled analogue
  noise. Turn **HISS** (Chorus+) and **NOISE FLR** (Output) to 0 for
  silence.
- **The Standalone opens with an odd sound:** it remembers its last
  state. Pick a preset or press **Init**.

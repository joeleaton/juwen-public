# Juwen: Reference

Every parameter, how the circuits are modelled, the factory presets, and
the changelog. For a friendly tour, read the [User Guide](USER_GUIDE.md) first.

---

## 1. Parameters

All parameters can be automated from your host and mapped to a MIDI CC.

**How values are shown:**
* **Panel faders** use the hardware's 0–10 scale. The readout and your
  host also show the real value: Hz, ms, octaves, dB.
* **Display strings** are calculated by the same functions the sound
  engine uses, so what you read is what you hear.

### Layer parameters

There are two complete layers. IDs start `a_` for layer A and `b_` for
layer B. Layer B is heard in Dual and Split modes.

| ID | Name | Range | Default (panel · real value) |
|---|---|---|---|
| `a_lfo_rate` | LFO Rate | 0.0 to 10.0 | 4.0 · 1.61 Hz |
| `a_lfo_delay` | LFO Delay | 0.0 to 10.0 | 0.0 · 0.0 ms |
| `a_lfo_trig` | LFO Trigger | AUTO / MAN | AUTO |
| `a_dco_range` | DCO Range | 64' / 32' / 16' / 8' / 4' / 2' | 8' |
| `a_dco_lfo` | DCO LFO | 0.0 to 10.0 | 0.0 · +/-0.00 st |
| `a_dco_pwm` | DCO PWM | 0.0 to 10.0 | 0.0 · 50.0% width |
| `a_dco_pwm_mode` | PWM Mode | LFO / MAN / ENV | MAN |
| `a_dco_pulse` | Pulse | off / on | Off |
| `a_dco_saw` | Saw | off / on | On |
| `a_dco_sub` | Sub Osc | 0.0 to 10.0 | 0.0 |
| `a_dco_noise` | Noise | 0.0 to 10.0 | 0.0 |
| `a_hpf` | HPF | 0.0 to 10.0 | 0.0 · flat |
| `a_vcf_freq` | VCF Freq | 0.0 to 10.0 | 7.0 · 2.12 kHz |
| `a_vcf_res` | VCF Res | 0.0 to 10.0 | 0.0 · k=0.00 |
| `a_vcf_env_pol` | VCF Env Polarity | NORM / INV | NORM |
| `a_vcf_env` | VCF Env | 0.0 to 10.0 | 0.0 · 0.0 oct |
| `a_vcf_lfo` | VCF LFO | 0.0 to 10.0 | 0.0 · +/-0.0 oct |
| `a_vcf_kybd` | VCF Kybd | 0.0 to 10.0 | 0.0 · 0% |
| `a_vca_mode` | VCA Mode | ENV / GATE | ENV |
| `a_vca_level` | VCA Level | 0.0 to 10.0 | 6.0 · -2.9 dB |
| `a_env_a` | Attack | 0.0 to 10.0 | 0.0 · 1.0 ms |
| `a_env_d` | Decay | 0.0 to 10.0 | 4.0 · 517 ms |
| `a_env_s` | Sustain | 0.0 to 10.0 | 6.0 · 60% |
| `a_env_r` | Release | 0.0 to 10.0 | 3.0 · 229 ms |
| `a_chorus` | Chorus | OFF / I / II / I+II | I |
| `a_tune_coarse` | Transpose | -24 st to +24 st | 0 st |
| `a_tune_fine` | Fine Tune | -50 ct to +50 ct | 0 ct |
| `a_vel_vca` | Velocity > VCA | 0.0 to 10.0 | 0.0 |
| `a_vel_vcf` | Velocity > VCF | 0.0 to 10.0 | 0.0 |
| `a_at_vcf` | Aftertouch > VCF | 0.0 to 10.0 | 0.0 |
| `a_at_vib` | Aftertouch > Vibrato | 0.0 to 10.0 | 0.0 |
| `a_voice_mode` | Voice Mode | POLY / UNISON / MONO | POLY |
| `a_uni_voices` | Unison Voices | 2 voices to 12 voices | 6 voices |
| `a_uni_detune` | Unison Detune | 0.0 to 10.0 | 3.0 · +/-4.5 ct |
| `a_porta` | Portamento | 0.0 to 10.0 | 0.0 · off |
| `a_porta_mode` | Portamento Mode | ALWAYS / LEGATO | ALWAYS |
| `a_drift` | Analog Drift | 0.0 to 10.0 | 2.0 |
| `a_dco_sub_on` | Sub On | off / on | On |

### Global parameters

| ID | Name | Range | Default (panel · real value) |
|---|---|---|---|
| `key_mode` | Key Mode | WHOLE / DUAL / SPLIT | WHOLE |
| `split_note` | Split Point | C1 to C7 | C4 |
| `layer_balance` | Layer Balance | A +100% to B +100% | A = B |
| `bender_dco` | Bender DCO | 0.0 to 10.0 | 2.0 · +/-2 st |
| `bender_vcf` | Bender VCF | 0.0 to 10.0 | 0.0 · +/-0.0 oct |
| `lfo_mod` | Mod Wheel LFO | 0.0 to 10.0 | 3.0 · +/-1.08 st |
| `arp_on` | Arpeggio | off / on | Off |
| `arp_mode` | Arp Mode | UP / U&D / DOWN | UP |
| `arp_range` | Arp Range | 1 / 2 / 3 | 1 |
| `arp_rate` | Arp Rate | 0.0 to 10.0 | 5.0 · 4.92 Hz |
| `arp_sync` | Arp Host Sync | off / on | Off |
| `arp_div` | Arp Division | 1/4 / 1/8 / 1/8T / 1/16 / 1/16T / 1/32 | 1/16 |
| `hold` | Hold | off / on | Off |
| `chorus_voicing` | Chorus Voicing | JUNO-6 / JUNO-60 | JUNO-6 |
| `chorus_hiss` | Chorus Hiss | 0.0 to 10.0 | 5.0 · -68 dBFS |
| `unit_noise` | Unit Noise | 0.0 to 10.0 | 5.0 · -76 dBFS |
| `master_vol` | Master Volume | -36.0 dB to 6.0 dB | 0.0 dB |
| `key_transpose` | Key Transpose | off / on | Off |

---

## 2. How Juwen is modelled

### Signal flow (per layer)

```
LFO (one per layer, triangle) ──┐
                                ▼
voice × 6/12:  DCO (saw · pulse/PWM · sub · noise) → IR3109 4-pole LPF → VCA
                                                      ▲            ▲
                                              ENV ────┴────────────┘
Σ voices → 2:1 decimator → HPF (1-pole) → BBD chorus (stereo) → layer out
```

Voices run at 2× oversampling below 60 kHz sample rates.

### Blocks

| Block | Model | Source of the numbers |
|---|---|---|
| **DCO** | One ramp per voice. Pulse comes from a comparator on the ramp; sub is a flip-flop toggled each cycle (one octave down). All edges are band-limited (PolyBLEP, more than 100 dB alias rejection at 5 kHz). | Juno-6 design. Measured in the test suite. |
| **PWM** | Width runs from 50% to about 4%. Sources: LFO, manual, envelope. | The Juno-6 switch has an ENV position; the Juno-60 dropped it. |
| **Noise** | White noise, gently band-limited. At 10 it's about 3 dB above a single saw. | Hardware behaviour. |
| **VCF** | Four OTA one-pole stages with global feedback, solved without delay, with saturation at the input. It self-oscillates and tracks the keyboard exactly. The bass drops as resonance rises, with partial makeup. | 24 dB/oct, verified in tests. |
| **ENV** | Analogue-style curves: the attack charges toward 1/0.632, and decay/release fall exponentially. Retriggering continues from the current level. | Fitted to measurements of a real Juno-60, which has the same spec as the Juno-6: A 1 ms–3 s, D/R 2 ms–12 s. |
| **VCA GATE** | 3 ms attack, 6 ms release. | Measured. |
| **LFO** | Triangle, 0.3–20 Hz. Delay is a silent period, then a fade-in. | Juno-6 service notes; delay measured. |
| **HPF** | Continuous one-pole high-pass on the voice sum, about 5 Hz to 1.6 kHz. | The Juno-6 slider is continuous (the Juno-60 has 4 steps). The range is an estimate. |

### The chorus

The Juno-6 chorus has:
* two MN3009 256-stage bucket-brigade delays (BBDs), clocked by one triangle LFO;
* the right channel's modulation inverted;
* each wet signal added to the dry signal: left = dry + wetL, right = dry + wetR;
* a 12 dB/oct filter before the BBDs and a reconstruction filter after;
* no compander.

| Mode | Delay sweep | Rate (Juno-6 voicing) | Rate (Juno-60 voicing) |
|---|---|---|---|
| I | 1.66–5.35 ms | 0.40 Hz | 0.513 Hz |
| II | 1.66–5.35 ms | 0.67 Hz | 0.863 Hz |
| I+II | 3.3–3.7 ms, sine-like, mono | 9.75 Hz | 9.75 Hz |

**How the BBD is simulated.** Juwen models it at the clock level rather
than as a digital delay:
* 256 stages hold 128 samples, at a clock rate of 128 ÷ delay
  (24 kHz at the longest delay, 77 kHz at the shortest).
* The input is upsampled to about 192 kHz and sampled at each exact
  clock tick. The output steps from tick to tick.
* That staircase is integrated, then reconstruction-filtered.

This reproduces the BBD's moving sample rate, so the wet signal is a little
darker and grainier at the long end of each sweep.

**Noise floors.** Both are calibrated per output channel:

| Control | Default | Max | Character |
|---|---|---|---|
| Chorus HISS | −68 dBFS | −48 dBFS | BBD/op-amp hiss, independent left and right, present only while the chorus is on |
| NOISE FLR | −76 dBFS | −56 dBFS | constant hiss of the voice boards and output stage, present whenever the synth runs |

### Voices and keys

* **Allocation:** voices rotate as on the Juno, so release tails keep ringing.
  When all are busy, the oldest released voice is reused, then the oldest held one.
* **Unison:** up to 12 stacked voices, with last-note priority and a legato return.
* **Key Transpose:** press KEY TRANSPOSE, then a key; that key becomes C.
  The shift is folded into ±12 semitones.
* **Hold** and the **sustain pedal** behave alike. With the arpeggiator on,
  a fresh chord replaces the held one.

---

## 3. Factory presets

**Bass** (6): Sub Bass, Pluck Bass, Unison Saw Bass, Rubber Bass, Deep 32' Bass, Resonant Mono Bass

**Pad** (13): Juno Pad, Dark Pad, Glass Pad, Sweep Pad, Wind Noise, Velvet Pad, Warm Blanket, Slow PWM Pad, Breathing Pad, Crystal Pad, Night Drive Pad, Dream Unison Pad, Sub Pad

**Strings** (11): Juno Strings, String Machine, Slow Strings, Pizzicato, Ensemble Strings, Chamber Strings, Disco Strings, Bowed Swell, Tape Strings, Octave Strings, Arctic Strings

**Lead** (5): Juno Lead, Unison Lead, Square Lead, Resonant Lead, Filter Whistle

**Brass** (3): Juno Brass, Soft Horns, Stab Brass

**Keys** (5): Poly Pluck, Electric Keys, Combo Organ, Clav, Bell

**Arp** (2): Arp Pluck, Arp Bass Sequence

**FX** (2): Laser Zap, PWM Swirl

**Dual** (2): Dual: Strings + Brass, Dual: Octave Pad

**Split** (2): Split: Bass / Pad, Split: Arp Bass / Lead

Presets are written in panel numbers (0–10), so you can copy them to a
Juno-6 like a patch sheet. Anything a preset doesn't set is reset to its
default. User presets are `.juwen` files in
`~/Library/Application Support/Juwen/Presets/`.

---

## 4. Files and paths

| What | Where |
|---|---|
| Audio Unit | `~/Library/Audio/Plug-Ins/Components/Juwen.component` |
| VST3 | `~/Library/Audio/Plug-Ins/VST3/Juwen.vst3` |
| User presets | `~/Library/Application Support/Juwen/Presets/` |
| Your default MIDI map | `~/Library/Application Support/Juwen/DefaultMidiMap.xml` |
| Standalone state | `~/Library/Application Support/Juwen.settings` |
| AU cache (if a rescan is stubborn) | `~/Library/Caches/AudioUnitCache/` |

**Technical**
- Audio Unit (`aumu Jwn1 Joel`), VST3 and Standalone, for macOS 11 and later (universal binary).
- Built with JUCE 8 / C++20.

---

## 5. Changelog

### 1.0.1
* Fixed: the unison DETUNE knob now works on held and legato notes, not
  just newly struck ones.
* New striped JUWEN lettering in the top bar.

### 1.0
First public release.

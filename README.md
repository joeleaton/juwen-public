<img src="resources/icon-1024.png" width="128" alt="Juwen icon">

# Juwen

A digital recreation of my old Roland Juno-6 analogue synthesiser: a
12-voice polysynth modelled closely on the original, with the modern
playability it never had.

* Single DCO per voice: saw, pulse with PWM (LFO / MAN / ENV), sub, noise
* 24 dB resonant low-pass and continuous HPF
* One envelope and one LFO
* **The chorus:** a clock-level model of the twin MN3009 BBD chorus, with I, II and I+II

On top of the original, Juwen adds:
* 12 voices and a wide octave range
* velocity and aftertouch
* unison, mono and portamento
* Dual and Split layers
* an arpeggiator with host sync
* MIDI learn on every control

By Joel Eaton.

macOS 11 or later, Apple Silicon and Intel.
Ships as **Audio Unit**, **VST3** and **Standalone**.

![Juwen](docs/screenshot.png)

---

## Download

Grab the latest build from **[Releases](https://github.com/joeleaton/juwen-public/releases/latest)**.

Direct link to the current version:
**[Juwen-1.0.1.zip](https://github.com/joeleaton/juwen-public/releases/download/v1.0.1/Juwen-1.0.1.zip)**

Unzip it and follow the install steps below (they're also in the bundled README).

---

## Documentation

- **[User Guide](docs/USER_GUIDE.md):** first five minutes, the panel
  section by section, the extensions, layers, MIDI learn, presets,
  troubleshooting.
- **[Reference](docs/REFERENCE.md):** every parameter with ranges and
  defaults, how the analogue circuits are modelled, factory presets,
  changelog.

---

## Install (short version)

Unzip `Juwen-1.0.1.zip` and drag from its `Plug-ins/` folder:

- `Juwen.component` → `~/Library/Audio/Plug-Ins/Components/` (Logic, MainStage, GarageBand)
- `Juwen.vst3` → `~/Library/Audio/Plug-Ins/VST3/` (Ableton Live, Cubase, Reaper, Bitwig, Studio One, …)
- `Juwen.app` → `/Applications` (Standalone, no DAW needed)

### First-run gotcha (important)

Juwen is ad-hoc signed, so macOS marks it as quarantined. **The
plug-ins will silently fail to load in your DAW** until you remove the
quarantine flag. In Terminal, after copying the files into place:

```
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/Components/Juwen.component
xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Juwen.vst3
xattr -dr com.apple.quarantine /Applications/Juwen.app
```

For the Standalone you can instead use
**System Settings → Privacy & Security → Open Anyway** after the first
launch attempt is refused. Plug-in bundles don't get that prompt, so
the `xattr` command is the only fix for those.

---

## Credits

- DSP, UI, plug-in: Joel Eaton.
- Juno-60 circuit measurements: Andy Harman's
  [Juno60 analysis](https://github.com/pendragon-andyh/Juno60) (MIT).
  Juno-6 ranges from the Roland service notes.
- Built with [JUCE](https://juce.com).

## Licence

Juwen is **freeware**: free to download and use, including for commercial
music, but not open source and not for redistribution or resale. See
[LICENSE](LICENSE).

Roland and Juno are trademarks of Roland Corporation. Juwen is an
independent project and is not affiliated with or endorsed by Roland.

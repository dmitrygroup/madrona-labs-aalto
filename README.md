<h1 align="center">Madrona Labs Aalto - Semi-Modular Software Synthesizer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0891b2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Madrona Labs Aalto - semi-modular synthesizer, complex oscillator, lowpass gate, modulation matrix</i></p>

<p align="center"><img src="./assets/cover.png" alt="Madrona Labs Aalto on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Install on Windows 10/11</h2>

<p align="center">
  <a href="https://dmitrygroup.github.io/madrona-labs-aalto/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Madrona Labs Aalto
​
Madrona Labs Aalto is a semi-modular software synthesizer plugin from Madrona Labs, built around a complex oscillator with waveshaping, a lowpass gate, and a patchable modulation matrix. It runs as a VST3 instrument inside a Windows DAW or host.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB |
| GPU or network | No GPU requirement | No GPU requirement |
| Storage | 200 MB free | 500 MB free |
| Host | VST3-compatible DAW | VST3-compatible DAW with MIDI learn |

## Recipes

### Recipe 1: Load Aalto and start a patch from the default

Get a playable sound running before touching the modulation matrix.

1. Open your DAW and add Aalto as a VST3 instrument on a new MIDI track.
2. Arm the track and play a few notes to confirm the default patch sounds.
3. Click the oscillator waveform selector and choose a shape to taste.
4. Sweep the lowpass gate's frequency control to hear the filter respond.

**Gotcha:** If the track stays silent, check that your DAW's MIDI input is routed to the Aalto instance, not just to the track.

### Recipe 2: Patch an LFO into oscillator pitch

Route a slow modulation source to pitch for vibrato or drift.

1. In the modulation matrix, pick a free row and set its source to an LFO.
2. Set the destination for that row to the oscillator's pitch or frequency input.
3. Raise the row's amount knob until you hear the pitch move.
4. Slow the LFO rate down to a subtle drift or speed it up for vibrato.

**Gotcha:** Very high modulation amounts into pitch can push the oscillator past its stable range and produce harsh aliasing.

### Recipe 3: Shape the complex oscillator with waveshaping

Dial in harmonic content beyond the raw waveform.
​
1. Select the oscillator and locate the waveshaping control.
2. Play a sustained note and turn the waveshaping amount up gradually.
3. Adjust the oscillator's tuning or ratio to hear how shaping interacts with pitch.
4. Save the patch with File > Save As in your DAW's plugin preset menu.

**Gotcha:** Waveshaping can raise output level noticeably, so trim the VCA or mixer afterward to avoid clipping your DAW channel.

### Recipe 4: Set up a lowpass gate for plucked tones

Use the lowpass gate to get percussive, natural-sounding decays.

1. Route an envelope from the modulation matrix to the lowpass gate's control input.
2. Set the envelope's attack short and decay medium for a pluck.
3. Play repeated notes and adjust the gate's frequency range until it opens fully.
4. Add a small amount of modulation to the gate from velocity if your host supports it.

**Gotcha:** The lowpass gate responds nonlinearly, so a long envelope decay can sound like the filter is closing faster than expected at the low end.

### Recipe 5: Save and reload a preset in your DAW

Keep a patch you like and bring it back identically.

1. Open your DAW's plugin preset or state menu and choose Save Preset.
2. Give the preset a name and confirm the location your host uses for VST3 presets.
3. Load a different Aalto instance and open the preset from the host menu.
4. Compare against the original to confirm the patch state restored.

**Gotcha:** Preset storage lives in the host, so switching DAWs means copying Aalto presets into the new host's preset folder manually.

### Recipe 6: Build a self-modulating drone

Use the matrix to feed Aalto's own output back into modulation for movement.

1. Assign a free matrix row so a modulation source follows the oscillator output or an envelope.
2. Point that row at the oscillator's pitch or waveshaping amount.
3. Hold a long note and fine-tune the amount until the sound evolves on its own.
4. Adjust the LFO or envelope timing in the same matrix to change the drift speed.

**Gotcha:** Feedback rows can push the patch into runaway volume, so lower the main output before experimenting.

## FAQ

### Does Aalto run as a VST3 plugin on Windows?
​
Yes, Aalto installs as a VST3 instrument plugin and loads inside any VST3-compatible Windows DAW. There is no standalone application.

### Can Aalto's modulation matrix route multiple sources to one destination?

The matrix has separate rows, and several rows can target the same destination. Their amounts sum, so balance them against each other.

### How do I find Aalto's presets inside my DAW?

Presets are stored through your host's plugin preset system. Check the host's VST3 preset folder or the plugin preset browser in your DAW.

### Does Aalto support MIDI learn for hardware controllers?

MIDI learn depends on your DAW's mapping features. Assign controllers through the host's MIDI mapping to Aalto parameters, not inside Aalto itself.

## Notes

Madrona Labs Aalto is a product of Madrona Labs. Windows, VST3, and DAW names are trademarks of their respective owners. Feature sets and preset behavior can change between Aalto releases.

<!-- m:4d16636bb2 -->


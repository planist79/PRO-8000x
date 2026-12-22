# PRO-8000 / PRO-8000x panel and parameter reference

Quick reference for the combined PRO-8000x 0.12.2 firmware. Klaine's original PRO-8000 supplies the underlying panel
and engine; the entries below include this fork's additions. The [manual](MANUAL.md) explains the lineage.

## PRO-8000x additions

- Round Robin voice allocation, editing displayed switches with VALUE, and display timing fixes.
- Fixed-time glide, direct editing of existing mod routes, waveform-combination cycling, and patch-stored envelope
  time scaling.
- Patch-stored oscillator variation (`OvAr`) and bounded per-note random offsets (`OrAn`), with panel shortcuts,
  settings access and modulation destinations.
- A 10-step shared display/LED brightness setting and shorter mod-route number display.
- Adjustable per-layer Note Number center, optional linked filter and envelope variation, and panel access to
  Both/Via route editing, individual LFO/envelope copying, scale, morph, note priority and unison voices.
- System-wide Variation scale (0-100%, default 50%), VALUE adjustment for Shift secondary parameters, and patch
  browsing only while the patch number or its preview is displayed.

See [release notes](RELEASE-NOTES.md) for the version-by-version history.
Use the [PRO-8000x WebMIDI editor](https://planist79.github.io/PRO-8000x/editor/) or
[browser installer](https://planist79.github.io/PRO-8000x/editor/install.html). The
[additions and compatibility guide](PRO-8000X-ADDITIONS.md) distinguishes fork behavior from Klaine's original firmware.

## Combined panel controls

| Control | Function |
|---|---|
| ADSR knobs | Edit the selected layer's amp and filter envelopes; with Shift held, edit Env 4 and Env 3. |
| FREQ A / FREQ B | Oscillator pitch. Hold Seq 1 or Seq 2 while moving either knob to choose its tuning mode: Semitones, Octave, Free or Fixed. Shift + FREQ A edits patch oscillator variation (`OvAr`); Shift + FREQ B edits patch oscillator random amount (`OrAn`). Neither shortcut changes oscillator pitch. |
| FINE | Oscillator B fine tune, ±100 cents. Shift + FINE sets pitch-bend range. |
| LFO FREQ / AMOUNT | Rate and depth for the selected LFO. Shift selects its delay and fade-in. |
| GLIDE | Glide time. Shift selects per-voice Drift. |
| M TUNE | Macro 1. Shift selects Unison detune. |
| CUTOFF / RESONANCE | Filter controls. Shift selects Macro 1 / Macro 2 offsets. |
| A LEVEL / B LEVEL | Oscillator levels. Shift selects CC A / CC B controller numbers. |
| NOISE | Noise level. Shift selects the MIDI receive channel (`ALL` or 1-16). |
| PMOD FIL ENV | Poly-mod filter-envelope amount. Shift toggles knob pickup. |
| M VOL / FIL ENV AMT | Main volume / filter-envelope amount. Shift edits the selected layer's Velocity-to-VCA / Velocity-to-Cutoff route. |
| VALUE | Changes a menu value, patch number, shape, switch or displayed knob value. On a waveform switch it cycles Saw, Triangle, Square, Saw+Triangle, Saw+Square, Triangle+Square, Saw+Triangle+Square, Off, then repeats. On keyboard tracking it cycles Off, Half and Full. Shift + VALUE moves through patches by tens in preset mode and uses the long-step behavior in menus. |
| Sync Source | Shift: hold while using another control, or double-press quickly to latch/unlatch. |
| Sync Clock | Tap to set tempo; hold to restart the bar. Shift + Sync Clock changes the clock source. |
| LFO Shape | Steps through the selected LFO's shapes: Triangle, Square, Ramp Up, Ramp Down, Sine, Sample & Hold, Drift, Steps and Noise. |
| Arp Up-Dn | Selects LFO 1 or LFO 2. In some menu pages it advances a sub-page. |
| Arp Assign | Short press opens MOD ASSIGN; hold browses existing routes. A short press while browsing edits the selected route. Shift + 1 toggles Both; Shift + 2 selects Via number, Via source or depth, with VALUE adjusting Via. Press Arp Assign to accept or Preset to cancel. |
| Seq 1 / Seq 2 | Select the layer being edited. Hold one while turning FREQ A or FREQ B to choose that oscillator's tuning mode. |
| Preset | Switches between preset and manual-panel mode. |
| Rec | Starts a patch save; press again to save to the selected slot. |
| Perf | Hold to load the configured init sound. |
| Settings | Opens or closes the Settings menu. Hold to open the System menu. |
| Tune | Autotunes the oscillators and filters. |

Knobs in pickup wait for the stored value before taking over. When the display is showing a knob value, VALUE
fine-adjusts it in tenths; System menu page 9 controls how long edits remain visible.

## Shift + knob shortcuts

Hold Sync Source (Shift), then move the listed knob. Patch values use the usual pickup behavior; system values
survive patch changes.

| Knob | Display | Function | Range |
|---|---|---|---|
| Filter ATT / DEC / SUS / REL | `E3-A` … | Env 3 stages | As the envelope knobs |
| Amp ATT / DEC / SUS / REL | `E4-A` … | Env 4 stages | As the envelope knobs |
| FREQ A | `OvAr` | Deterministic oscillator variation per patch | 0-99; 0 preserves calibrated tuning, 99 reaches up to ±20 cents |
| FREQ B | `OrAn` | Random per-note oscillator offsets per patch | 0-99; 0 preserves the sound, 99 reaches up to ±4 cents |
| LFO FREQ | `dLY` | Selected LFO delay | 0-99 |
| LFO AMOUNT | `FAdE` | Selected LFO fade-in | 0-99 |
| GLIDE | `drFt` | Per-voice pitch and cutoff drift | 0-99 |
| M TUNE | `dEtU` | Unison detune | 0-100 cents |
| FINE | `bEnd` | Pitch-bend range | 1-12 semitones |
| CUTOFF / RESONANCE | `nAC1` / `nAC2` | Macro 1 / Macro 2 offset | -99 to 99 |
| A LEVEL / B LEVEL | `CC.A` / `CC.b` | Assignable CC source numbers | 1-127 |
| NOISE | `CHnL` | MIDI receive channel | `ALL`, 1-16 |
| PMOD FIL ENV | `P.UP` | Knob pickup | On / Off |
| M VOL / FIL ENV AMT | `VE.A` / `VE.F` | Velocity to VCA / cutoff route depth | 0-99 / -99 to 99 |

## Button combinations

| Combination | Function |
|---|---|
| Hold Sync Source | Hold Shift for secondary knob and button actions. Double-press Sync Source to latch Shift; double-press again or hold and release to unlatch. |
| Shift + FREQ A | Set patch oscillator variation, 0-99. The display shows `OvAr`; the normal FREQ A pitch remains unchanged. |
| Shift + FREQ B | Set patch oscillator random amount, 0-99. The display shows `OrAn`; each note holds its sampled offsets. |
| Shift + Settings | Open the System menu. If a menu is already open, close it. |
| Hold Settings (about 0.6 s) | Open the System menu. |
| Shift + 1-9 | Open the corresponding Settings page directly. |
| Shift + 0 | Panic: stop notes and the sequence, and clear sustain. |
| Shift + Rec | Compare with the saved patch while Rec is held. |
| Shift + Perf | Undo the last patch load or initialization; press again to redo. |
| Shift + Preset | Save the current edit into the current patch slot. |
| Shift + Seq 1 / Seq 2 | Copy the currently edited layer to the selected layer; on Settings key 1, 2 or 6, copy only the selected LFO or envelope. |
| Seq 1 / Seq 2 + FREQ A / FREQ B | Change that oscillator's tuning mode for the selected layer: Semitones, Octave, Free or Fixed. |
| Rec + Seq 1 | Start or stop recording sequence steps from incoming MIDI. |
| Arp Assign short press | Enter MOD ASSIGN. Touch a source, touch a destination, then use VALUE for depth; press Arp Assign to finish. |
| Hold Arp Assign | Browse the existing mod routes. Turn VALUE to select; short-press Arp Assign to edit. |
| Shift + Sync Clock | Cycle the clock source: MIDI, Internal or SYNC IN. |
| Shift + NOISE / PMOD FIL ENV / A LEVEL / B LEVEL | Set MIDI channel / pickup / CC A number / CC B number. These correspond to System menu pages 1-4. |
| Hold Perf | Load the configured init patch, or the built-in init sound if none is configured. |

## Settings menu

Press Settings, then a number key. VALUE changes the selected value; Shift makes ten-step changes on long-value
pages. Press Settings to close the menu.
With Settings key 1 or 2 open, Shift + Seq 1/2 copies the selected LFO from the edit layer to that layer; with key 6
open it copies the selected envelope. `FULL` means the LFO's routes would not fit and nothing was copied.

| Key | Page | Available functions and values |
|---|---|---|
| 1 | LFO sync | Selected LFO: Free or Clock sync. |
| 2 | LFO trigger | Free, First key, Every key, Per voice, One shot or One-shot per voice. Press 2 again for one-shot cycle count, 1-99. |
| 3 | Layers | Off, Split, Stack, Channel, 8CH or MPE. Arp Up-Dn selects automatic or manual voice allocation between layers. |
| 4 | Split, scale and morph | Press 4 repeatedly for `SPLt`, per-layer Note Number center `n.Ct`, `SCAL`, `root`, morph target `norP` and source `n.Sr`. Play a key to select split, center or root. Changing morph source replaces the edit layer's Morph routes with one at depth 99. |
| 5 | Keytrack | Off, Half or Full. |
| 6 | Envelopes | Select Amp, Filter, Env 3 or Env 4. Set ADSR, DAHDSR or free/synced cycling; Arp Up-Dn accesses trigger, seconds/note timing, curve and cycle count. ATT/DEC become delay/hold controls in DAHDSR mode. |
| 7 | Bend | Pitch-bend range, 1-12 semitones. |
| 8 | Detune | Unison spread, 0-100 cents. |
| 9 | Voice | Cycle voice mode (`UOIC`), stealing (`StAL`), `OvAr`, `OrAn`, note priority (`PrIo`), unison voices (`UnIS`), filter variation (`FL2O`) and envelope variation (`EN2O`). The last two are patch-wide and off by default; see the manual for their bounds. |
| 0 | Drift | Per-voice Drift, 0-99. Arp Up-Dn switches to Glide mode: Fixed Rate or Fixed Time. |

## System menu

Hold Settings for about 0.6 seconds or press Shift + Settings. The Settings LED blinks while the System menu is open.

| Key | Page | Available functions and values |
|---|---|---|
| 1 | MIDI channel | All channels or 1-16. |
| 2 | Pickup | On or Off. |
| 3 | CC A | Controller number, 1-127. |
| 4 | CC B | Controller number, 1-127. |
| 5 | Clock source | MIDI, Internal or SYNC IN. |
| 6 | Tempo | Internal clock, 30-300 BPM. Tap Sync Clock to set tempo directly. |
| 7 | Init patch | Built-in sound or patch P1-P128, loaded by holding Perf. |
| 8 | MIDI out | Arp Up-Dn steps through THRU socket mode, notes out, output channel, clock out, knob CC out and program-change out. See [MIDI out](MANUAL.md#midi-out-0100) for values. |
| 9 | Display / brightness / variation | Repeated presses cycle `diSP` display hold (Auto, Stay, 2-20 seconds), `dBrt` shared display/LED brightness (0-9), and `vArS` system-wide variation scale (0-100%, default 50%), then return to `diSP`. |
| 0 | Beat LED | Enable or disable the Sync Clock beat indicator. |

The display and LEDs share the HT16K33 hardware brightness level and cannot be adjusted independently. System settings
are saved automatically; patch settings must be saved with the patch. See [MANUAL.md](MANUAL.md)
for complete parameter behavior, MIDI details, and recovery instructions.

## NRPN parameters

Every available parameter is listed below by its fixed NRPN ID (the LSB). The NRPN MSB selects the layer:
`0` edits the layer selected on the panel (or the channel's layer in channel mode), `1` means layer 1, `2`
means layer 2, and `3` means both. Patch-wide, shared and panel parameters ignore the layer selection. IDs are
append-only. Knobs accept 0-16383 over their full travel (CC 6 alone accepts 0-127); other values use the ranges
shown. ID 20 is reserved for Master Volume, which is panel-only and is not an NRPN parameter.

<!-- BEGIN PARAMS (tools/gen_params.py) -->

| Id | Name | What | Values | Display |
|---|---|---|---|---|
| 0 | `amp-rel` | Amp release (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 1 | `amp-sus` | Amp sustain (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 2 | `amp-dec` | Amp decay (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 3 | `amp-att` | Amp attack (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 4 | `fil-rel` | Filter release (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 5 | `fil-sus` | Filter sustain (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 6 | `fil-dec` | Filter decay (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 7 | `fil-att` | Filter attack (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 8 | `resonance` | Resonance (both layers) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 9 | `fil-env-amt` | Filter env amount (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 10 | `freq-a` | Freq A (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 11 | `freq-b` | Freq B (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 12 | `fine` | Fine (B) (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 13 | `a-pw` | PW A (both layers) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 14 | `b-pw` | PW B (both layers) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 15 | `a-level` | Level A (both layers) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 16 | `glide` | Glide (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 17 | `lfo-freq` | LFO 1 rate (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 18 | `lfo-amount` | LFO 1 amount (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 19 | `macro1` | Macro 1 (M TUNE) (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 21 | `b-level` | Level B (both layers) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 22 | `pmod-osc-b` | Poly-mod osc B (both layers) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 23 | `pmod-fil-env` | Poly-mod filter env (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 24 | `cutoff` | Cutoff (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 25 | `noise` | Noise (both layers) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 26 | `env3-att` | Env 3 attack (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 27 | `env3-dec` | Env 3 decay (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 28 | `env3-sus` | Env 3 sustain (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 29 | `env3-rel` | Env 3 release (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 30 | `env4-att` | Env 4 attack (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 31 | `env4-dec` | Env 4 decay (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 32 | `env4-sus` | Env 4 sustain (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 33 | `env4-rel` | Env 4 release (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 34 | `lfo2-rate` | LFO 2 rate (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 35 | `lfo2-amount` | LFO 2 amount (per layer) | 0-16383 (CC 6 alone: 0-127) | as its knob |
| 36 | `button a-saw` | Osc A saw (both layers) | 0 off, 1 on | `A.SA` |
| 37 | `button a-tri` | Osc A triangle (both layers) | 0 off, 1 on | `A.tr` |
| 38 | `button a-square` | Osc A square (both layers) | 0 off, 1 on | `A.SQ` |
| 39 | `button b-saw` | Osc B saw (both layers) | 0 off, 1 on | `b.SA` |
| 40 | `button b-tri` | Osc B triangle (both layers) | 0 off, 1 on | `b.tr` |
| 41 | `button b-square` | Osc B square (both layers) | 0 off, 1 on | `b.SQ` |
| 42 | `button lfo-pw` | LFO 1 to PW (both layers) | 0 off, 1 on | `L.PU` |
| 43 | `button lfo-freq` | LFO 1 to pitch (both layers) | 0 off, 1 on | `L.Fr` |
| 44 | `button pmod-freq-a` | Poly-mod to freq A (both layers) | 0 off, 1 on | `P.FA` |
| 46 | `button lfo-filter` | LFO 1 to filter (both layers) | 0 off, 1 on | `L.FL` |
| 47 | `button pmod-filter` | Poly-mod to filter (both layers) | 0 off, 1 on | `P.FL` |
| 48 | `button unison` | Unison (both layers) | 0 off, 1 on | `UnI` |
| 51 | `button sync` | Sync (both layers) | 0 off, 1 on | `SYnC` |
| 52 | `layers` | Layer mode (the patch) | 0 off, 1 split, 2 stack, 3 channel, 4 8ch, 5 mpe | `LAYr` |
| 53 | `split` | Split note (the patch) | 0 to 127 | `SPLt` |
| 54 | `layer-voices` | Layer 1's voices (the patch) | 0 to 7 | `Lr.Uo` |
| 55 | `keytrack` | Filter keytracking (the patch) | 0 off, 1 half, 2 full | `trAC` |
| 56 | `lfo-sync` | LFO 1 sync (the patch) | 0 free, 1 clock | `L1.SY` |
| 57 | `lfo-trigger` | LFO 1 retrigger (the patch) | 0 free, 1 first, 2 every, 3 voice, 4 one-shot, 5 one-shot-voice | `L1.tr` |
| 58 | `lfo-delay 1` | LFO 1 delay (the patch) | 0 to 99 | `L1.dL` |
| 59 | `lfo-fade 1` | LFO 1 fade (the patch) | 0 to 99 | `L1.FA` |
| 60 | `lfo-cycles` | LFO 1 one shot's cycles (the patch) | 1 to 99 | `L1.Cn` |
| 61 | `lfo2-sync` | LFO 2 sync (the patch) | 0 free, 1 clock | `L2.SY` |
| 62 | `lfo2-trigger` | LFO 2 retrigger (the patch) | 0 free, 1 first, 2 every, 3 voice, 4 one-shot, 5 one-shot-voice | `L2.tr` |
| 63 | `lfo-delay 2` | LFO 2 delay (the patch) | 0 to 99 | `L2.dL` |
| 64 | `lfo-fade 2` | LFO 2 fade (the patch) | 0 to 99 | `L2.FA` |
| 65 | `lfo2-cycles` | LFO 2 one shot's cycles (the patch) | 1 to 99 | `L2.Cn` |
| 66 | `lfo-restart` | A sequence's LFO restarts (the patch) | 0 steps, 1 keys | `L.rS` |
| 67 | `bend` | Bend range (the patch) | 1 to 12 | `bEnd` |
| 68 | `detune` | Unison detune (the patch) | 0 to 100 | `dEtU` |
| 69 | `unison-voices` | Unison voices (the patch) | 2 to 8 | `Un.Uo` |
| 70 | `drift` | Drift (the patch) | 0 to 99 | `drFt` |
| 71 | `scale` | Scale (the patch) | 0 off, 1 major, 2 minor, 3 dorian, 4 phrygian, 5 lydian, 6 mixolydian, 7 harmonic-minor, 8 pentatonic-major, 9 pentatonic-minor, 10 blues, 11 whole-tone, 12 chromatic | `SCAL` |
| 72 | `root` | Scale root (the patch) | 0 C, 1 C#, 2 D, 3 D#, 4 E, 5 F, 6 F#, 7 G, 8 G#, 9 A, 10 A#, 11 B | `root` |
| 73 | `link amp-env` | Layer 2 takes the amp envelope from layer 1 (the patch) | 0 off, 1 on | `Ln.EA` |
| 74 | `link filter-env` | Layer 2 takes the filter envelope from layer 1 (the patch) | 0 off, 1 on | `Ln.EF` |
| 75 | `link env3` | Layer 2 takes Env 3 from layer 1 (the patch) | 0 off, 1 on | `Ln.E3` |
| 76 | `link env4` | Layer 2 takes Env 4 from layer 1 (the patch) | 0 off, 1 on | `Ln.E4` |
| 77 | `link lfo1` | Layer 2 takes LFO 1 from layer 1 (the patch) | 0 off, 1 on | `Ln.L1` |
| 78 | `link lfo2` | Layer 2 takes LFO 2 from layer 1 (the patch) | 0 off, 1 on | `Ln.L2` |
| 79 | `link filter` | Layer 2 takes the filter from layer 1 (the patch) | 0 off, 1 on | `Ln.FL` |
| 80 | `arp-range` | Arp range (octaves above) (the patch) | 0 1, 1 2, 2 3 | `Ar.rA` |
| 81 | `arp-extend` | Arp added notes (the patch) | 0 none, 1 octave, 2 fifth, 3 seventh, 4 ninth | `Ar.Ad` |
| 82 | `arp-chaos` | Arp Chaos (the patch) | 0 to 99 | `CHAo` |
| 83 | `shape 1` | LFO 1 shape (per layer) | 0 tri, 1 square, 2 ramp-up, 3 ramp-down, 4 sine, 5 sh, 6 drift, 7 steps, 8 noise | `SH.L1` |
| 84 | `shape 2` | LFO 2 shape (per layer) | 0 tri, 1 square, 2 ramp-up, 3 ramp-down, 4 sine, 5 sh, 6 drift, 7 steps, 8 noise | `SH.L2` |
| 85 | `lfo2-dests pitch` | LFO 2 to pitch (per layer) | 0 off, 1 on | `L2.Fr` |
| 86 | `lfo2-dests filter` | LFO 2 to filter (per layer) | 0 off, 1 on | `L2.FL` |
| 87 | `lfo2-dests pw` | LFO 2 to PW (per layer) | 0 off, 1 on | `L2.PU` |
| 88 | `voice` | Voice mode (per layer) | 0 poly, 1 mono, 2 legato, 3 round-robin | `UOIC` |
| 89 | `priority` | Note priority (per layer) | 0 last, 1 low, 2 high | `PrIO` |
| 90 | `macro 1` | Macro 1 offset (per layer) | -99 to 99 | `nAC1` |
| 91 | `macro 2` | Macro 2 offset (per layer) | -99 to 99 | `nAC2` |
| 92 | `osc-tune a` | Freq A's tuning (per layer) | 0 semitones, 1 octave, 2 free, 3 fixed | `tU.A` |
| 93 | `osc-tune b` | Freq B's tuning (per layer) | 0 semitones, 1 octave, 2 free, 3 fixed | `tU.b` |
| 94 | `env-mode amp` | Amp envelope mode (per layer) | 0 adsr, 1 dahdsr, 2 cycle, 3 cycle 8bar, 4 cycle 4bar, 5 cycle 2bar, 6 cycle 1bar, 7 cycle 1/2, 8 cycle 1/4., 9 cycle 1/4, 10 cycle 1/4T, 11 cycle 1/8., 12 cycle 1/8, 13 cycle 1/8T, 14 cycle 1/16., 15 cycle 1/16, 16 cycle 1/16T, 17 cycle 1/32 | `En.A` |
| 95 | `env-up amp` | Amp envelope key-up trigger (per layer) | 0 off, 1 on | `tr.A` |
| 96 | `env-tempo amp` | Amp envelope times in note values (per layer) | 0 off, 1 on | `tI.A` |
| 97 | `env-curve amp` | Amp envelope curve (per layer) | 0 analog, 1 linear, 2 swell | `CU.A` |
| 98 | `env-count amp` | Amp envelope cycles (0 endless) (per layer) | 0 to 99 | `Cn.A` |
| 99 | `env-delay amp` | Amp envelope delay (per layer) | 0 to 99 | `dL.A` |
| 100 | `env-hold amp` | Amp envelope hold (per layer) | 0 to 99 | `Ho.A` |
| 101 | `env-mode filter` | Filter envelope mode (per layer) | 0 adsr, 1 dahdsr, 2 cycle, 3 cycle 8bar, 4 cycle 4bar, 5 cycle 2bar, 6 cycle 1bar, 7 cycle 1/2, 8 cycle 1/4., 9 cycle 1/4, 10 cycle 1/4T, 11 cycle 1/8., 12 cycle 1/8, 13 cycle 1/8T, 14 cycle 1/16., 15 cycle 1/16, 16 cycle 1/16T, 17 cycle 1/32 | `En.F` |
| 102 | `env-up filter` | Filter envelope key-up trigger (per layer) | 0 off, 1 on | `tr.F` |
| 103 | `env-tempo filter` | Filter envelope times in note values (per layer) | 0 off, 1 on | `tI.F` |
| 104 | `env-curve filter` | Filter envelope curve (per layer) | 0 analog, 1 linear, 2 swell | `CU.F` |
| 105 | `env-count filter` | Filter envelope cycles (0 endless) (per layer) | 0 to 99 | `Cn.F` |
| 106 | `env-delay filter` | Filter envelope delay (per layer) | 0 to 99 | `dL.F` |
| 107 | `env-hold filter` | Filter envelope hold (per layer) | 0 to 99 | `Ho.F` |
| 108 | `env-mode env3` | Env 3 mode (per layer) | 0 adsr, 1 dahdsr, 2 cycle, 3 cycle 8bar, 4 cycle 4bar, 5 cycle 2bar, 6 cycle 1bar, 7 cycle 1/2, 8 cycle 1/4., 9 cycle 1/4, 10 cycle 1/4T, 11 cycle 1/8., 12 cycle 1/8, 13 cycle 1/8T, 14 cycle 1/16., 15 cycle 1/16, 16 cycle 1/16T, 17 cycle 1/32 | `En.3` |
| 109 | `env-up env3` | Env 3 key-up trigger (per layer) | 0 off, 1 on | `tr.3` |
| 110 | `env-tempo env3` | Env 3 times in note values (per layer) | 0 off, 1 on | `tI.3` |
| 111 | `env-curve env3` | Env 3 curve (per layer) | 0 analog, 1 linear, 2 swell | `CU.3` |
| 112 | `env-count env3` | Env 3 cycles (0 endless) (per layer) | 0 to 99 | `Cn.3` |
| 113 | `env-delay env3` | Env 3 delay (per layer) | 0 to 99 | `dL.3` |
| 114 | `env-hold env3` | Env 3 hold (per layer) | 0 to 99 | `Ho.3` |
| 115 | `env-mode env4` | Env 4 mode (per layer) | 0 adsr, 1 dahdsr, 2 cycle, 3 cycle 8bar, 4 cycle 4bar, 5 cycle 2bar, 6 cycle 1bar, 7 cycle 1/2, 8 cycle 1/4., 9 cycle 1/4, 10 cycle 1/4T, 11 cycle 1/8., 12 cycle 1/8, 13 cycle 1/8T, 14 cycle 1/16., 15 cycle 1/16, 16 cycle 1/16T, 17 cycle 1/32 | `En.4` |
| 116 | `env-up env4` | Env 4 key-up trigger (per layer) | 0 off, 1 on | `tr.4` |
| 117 | `env-tempo env4` | Env 4 times in note values (per layer) | 0 off, 1 on | `tI.4` |
| 118 | `env-curve env4` | Env 4 curve (per layer) | 0 analog, 1 linear, 2 swell | `CU.4` |
| 119 | `env-count env4` | Env 4 cycles (0 endless) (per layer) | 0 to 99 | `Cn.4` |
| 120 | `env-delay env4` | Env 4 delay (per layer) | 0 to 99 | `dL.4` |
| 121 | `env-hold env4` | Env 4 hold (per layer) | 0 to 99 | `Ho.4` |
| 122 | `edit-layer` | The layer the panel edits (the panel) | 0 1, 1 2 | `Ed.Lr` |
| 123 | `lfo-select` | The LFO the panel edits (the panel) | 0 1, 1 2 | `L.SEL` |
| 124 | `osc-variation` | Oscillator variation (the patch) | 0 to 99 | `OvAr` |
| 125 | `osc-random` | Oscillator random variation (the patch) | 0 to 99 | `OrAn` |

<!-- END PARAMS -->

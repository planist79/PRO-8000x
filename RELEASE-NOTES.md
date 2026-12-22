# PRO-8000x release notes

PRO-8000x is a fork based on Klaine's original PRO-8000 v0.10.5. This file records changes made in this fork; the
inherited engine and upstream feature history are documented in
[Klaine's original release](https://github.com/klaine/pro-8000/releases/tag/v0.10.5).

## 0.12.3

- **Live mod-route editing:** Hear source, destination, depth, Both and Via changes immediately while editing an
  existing route. Press Arp Assign to accept, or Preset to cancel and restore the original sound. Changing layers,
  loading a patch or modifying routes over MIDI also cancels the edit.
- **System menu:** Key 6 selects tempo and beat LED, key 9 selects Variation scale, and key 0 selects display hold
  and brightness.
- **Settings menu:** Key 7 selects glide mode first and bend range on the next press.
- **Submenus:** Repeat the corresponding number to cycle its options. Settings key 6 is the exception: repeated 6
  selects the envelope and Arp Up-Dn selects its settings.
- Update the manual, panel reference and web editor. Existing patch and preset formats are unchanged.
- Firmware and panel behavior were tested in simulation; this release has **not** been tested on a physical synth.
  Back up your patches before updating.

## 0.12.2

- **Variation scale:** Add a system-wide 0-100% scale for fixed and random oscillator variation and optional linked
  filter/envelope variation. The default is 50%; existing patch amounts and options are unchanged. Set it in Settings
  key 9, the web editor, or either MIDI tool.
- **VALUE fine adjustment:** Extend VALUE fine adjustment to every Shift+knob secondary, including system settings,
  macro offsets and velocity routes. Route depths adjust by tenths. A displayed value remains editable while Shift is
  held or latched.
- **Safer patch browsing:** VALUE browses patches only when the patch number or its dotted preview is displayed; other
  screens reserve VALUE for their displayed value or ignore it. Remove Shift's fixed ten-patch skip.
- Update the manual, panel reference, editor, MIDI tools and simulator tests.
- Firmware and panel behavior were tested in simulation; this release has **not** been tested on a physical synth.
  Back up your patches before updating.

## 0.12.1

- **Note Number center:** Set a patch-stored MIDI note center independently for each layer (Settings key 4,
  `n.Ct`, VALUE or a played key). It applies to Note Number as a source and as Via; a Both route uses its owning
  layer's center. Existing patches default to middle C. Chord voicing continues to use the original key.
- **Linked filter variation (`FL2O`):** Optionally link filter cutoff variation to `OvAr` and `OrAn`, with a fixed
  per-voice offset of up to ±20 cents and an independent note-held random offset of up to ±4 cents.
- **Linked envelope variation (`EN2O`):** Optionally vary all four envelopes' seconds-based stage times by up to
  ±5% per voice plus an independent note-held random offset up to ±1%. Sustain and tempo-synced timings are unchanged.
  Both variation options are patch-stored, off by default and accessible from Settings key 9, the editor and tools.
- **More panel settings:** Settings key 4 now provides scale, root, morph target and morph source; key 9 provides
  note priority and unison voice count. Morph source editing replaces that layer's Morph routes with one at depth 99.
- **Route Both and Via on the panel:** While editing a route, Shift + 1 toggles Both; Shift + 2 selects numeric Via,
  source Via or depth. Changes are staged until accepted; Preset cancels.
- **Copy individual groups:** In the LFO or envelope Settings pages, Shift + Seq 1/2 copies the selected LFO or
  envelope to that layer. LFO copying preserves unrelated routes and reports `FULL` without changing the target if
  there is insufficient space.
- Update the editor, both MIDI tools, JSON sound import/export, preset validation, manual and panel reference. Correct
  the displayed `OrAn` range in the editor and tools to match the ±4-cent maximum introduced in 0.12.0.
- Firmware, MIDI-tool and browser behavior were tested in simulation; this release has **not** been tested on a
  physical synth. Back up your patches before updating.

## 0.12.0

- Add patch-stored voice-stealing policies per layer: Standard, First, Last, Highest, Lowest, Softest and Loudest.
- Document deterministic Round Robin voice order and its busy-voice behavior.
- Add the `StAL` settings-menu page, preserving idle/released voice preference and exposing the policies only for active-voice stealing.
- Rename the panel labels to `OvAr` and `OrAn`; reduce their maximum offsets to ±20 cents and ±4 cents, respectively,
  and update the oscillator offset tables.

## Initial fork release: 0.11.0

- Add Round Robin voice allocation and VALUE editing for displayed switches.
- Fix display timing after VALUE edits and make LFO-shape display timing follow the `diSP` Stay setting.

## 0.11.9

- Add patch-stored oscillator randomness (`OrAn`): independent, bounded A/B pitch offsets are sampled at note-on and held for that note. At 99 the range is up to ±10 cents; 0 preserves the existing sound.
- Add `OrAn` to Shift + FREQ B and the Settings key 9 cycle, and expose both `OvAr` and `OrAn` as modulation destinations and parameters in the tools and web editor.
- Document the deterministic `OvAr` per-voice offset tables, formula, and controls.
- Name firmware update packages `PRO-8000x-v<version>.syx`.

## Changes since 0.11.0

- **0.11.1:** Add fixed-time glide mode, completing a glide in the selected time regardless of pitch interval.
- **0.11.2:** Add direct mod-matrix route editing and use PMOD FIL ENV for route-source selection.
- **0.11.3:** Improve panel and mod-route editing, and cycle VALUE through all oscillator waveform combinations.
- **0.11.4:** Add patch-stored envelope time scaling.
- **0.11.5:** Add deterministic, patch-stored oscillator variation (`OvAr`), initially reaching ±4 cents at 99.
- **0.11.6:** Add the FREQ A shortcut and NRPN access for `OvAr`, plus the generated panel/parameter reference.
- **0.11.7:** Increase `OvAr` to ±10 cents; add 10-step shared display/LED brightness and shorter mod-route number display.
- **0.11.8:** Increase `OvAr` to ±35 cents while retaining zero-average per-voice profiles.
- **0.11.9:** Add bounded, patch-stored per-note oscillator randomness (`OrAn`), its panel and editor controls, and modulation destinations for both oscillator-variation settings.
- Keep the manual, panel reference, editor, tools, and tests updated alongside these changes.

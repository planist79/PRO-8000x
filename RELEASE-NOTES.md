# PRO-8000x release notes

PRO-8000x is a fork based on Klaine's original PRO-8000 v0.10.5. This file records changes made in this fork; the
inherited engine and upstream feature history are documented in
[Klaine's original release](https://github.com/klaine/pro-8000/releases/tag/v0.10.5).

## Initial fork release: 0.11.0

- Add Round Robin voice allocation and VALUE editing for displayed switches.
- Fix display timing after VALUE edits and make LFO-shape display timing follow the `diSP` Stay setting.

## 0.11.9

- Add patch-stored oscillator randomness (`orAn`): independent, bounded A/B pitch offsets are sampled at note-on and held for that note. At 99 the range is up to ±10 cents; 0 preserves the existing sound.
- Add `orAn` to Shift + FREQ B and the Settings key 9 cycle, and expose both `oVAr` and `orAn` as modulation destinations and parameters in the tools and web editor.
- Document the deterministic `oVAr` per-voice offset tables, formula, and controls.
- Name firmware update packages `PRO-8000x-v<version>.syx`.

## Changes since 0.11.0

- **0.11.1:** Add fixed-time glide mode, completing a glide in the selected time regardless of pitch interval.
- **0.11.2:** Add direct mod-matrix route editing and use PMOD FIL ENV for route-source selection.
- **0.11.3:** Improve panel and mod-route editing, and cycle VALUE through all oscillator waveform combinations.
- **0.11.4:** Add patch-stored envelope time scaling.
- **0.11.5:** Add deterministic, patch-stored oscillator variation (`oVAr`), initially reaching ±4 cents at 99.
- **0.11.6:** Add the FREQ A shortcut and NRPN access for `oVAr`, plus the generated panel/parameter reference.
- **0.11.7:** Increase `oVAr` to ±10 cents; add 10-step shared display/LED brightness and shorter mod-route number display.
- **0.11.8:** Increase `oVAr` to ±35 cents while retaining zero-average per-voice profiles.
- **0.11.9:** Add bounded, patch-stored per-note oscillator randomness (`orAn`), its panel and editor controls, and modulation destinations for both oscillator-variation settings.
- Keep the manual, panel reference, editor, tools, and tests updated alongside these changes.

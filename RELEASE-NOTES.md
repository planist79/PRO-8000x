# PRO-8000x release notes

## 0.11.9

- Add patch-stored oscillator randomness (`orAn`): independent, bounded A/B pitch offsets are sampled at note-on and held for that note. At 99 the range is up to ±10 cents; 0 preserves the existing sound.
- Add `orAn` to Shift + FREQ B and the Settings key 9 cycle, and expose both `oVAr` and `orAn` as modulation destinations and parameters in the tools and web editor.
- Document the deterministic `oVAr` per-voice offset tables, formula, and controls.
- Name firmware update packages `PRO-8000x-v<version>.syx`.

## Changes since 0.11.0

- **0.11.1:** Add fixed-time glide mode, completing a glide in the selected time regardless of pitch interval.
- **0.11.2:** Add direct mod-matrix route editing and use PMOD FIL ENV for route-source selection.
- **0.11.3:** Add panel quality-of-life improvements.
- **0.11.4:** Add patch-stored envelope time scaling.
- **0.11.5:** Add deterministic, patch-stored oscillator variation with zero preserving calibrated tuning.
- **0.11.6:** Add the FREQ A shortcut for oscillator variation and a generated panel/parameter reference.
- **0.11.7:** Add separate display and LED brightness settings, shorten mod-route number display, and cycle through every oscillator waveform combination.
- **0.11.8:** Increase deterministic oscillator variation to ±35 cents while retaining zero-average per-voice profiles.
- **0.11.9:** Add bounded, patch-stored per-note oscillator randomness (`orAn`), its panel and editor controls, and modulation destinations for both oscillator-variation settings.
- Keep the manual, panel reference, editor, tools, and tests updated alongside these changes.

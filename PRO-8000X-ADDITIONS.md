# PRO-8000x additions and compatibility

PRO-8000x is a fork of Klaine's original PRO-8000 firmware, based on upstream v0.10.5. The original engine and
features documented in that release remain Klaine's work. This guide separates changes made in this fork from the
inherited firmware.

- [Klaine's original source and v0.10.5 release](https://github.com/klaine/pro-8000/releases/tag/v0.10.5)
- [PRO-8000x WebMIDI editor](https://planist79.github.io/PRO-8000x/editor/)
- [PRO-8000x browser installer](https://planist79.github.io/PRO-8000x/editor/install.html)
- [Combined operating manual](MANUAL.md)
- [Panel reference](PANEL-REFERENCE.md)
- [Version-by-version release notes](RELEASE-NOTES.md)

## What this fork adds

- **0.12.3:** Reorganize the settings and system menus; repeated number presses select subpages except for the
  envelope settings, which continue to use Arp Up-Dn. Mod-route edits are heard immediately and can still be cancelled.
  See the [panel reference](PANEL-REFERENCE.md) for the new layout.
- **0.11.0:** Round Robin voice allocation, VALUE editing of displayed switches, and fixes for display timing after
  VALUE edits and for LFO-shape display timing in Stay mode.
- **0.11.1-0.11.4:** Fixed-time glide, direct editing of existing mod routes, panel/display refinements, cycling all
  oscillator waveform combinations, and patch-stored envelope time scaling.
- **0.11.5-0.11.8:** Patch-stored oscillator variation (`OvAr`), panel/editor/NRPN access, a 10-step shared
  display/LED brightness setting and shorter mod-route number display. The final `OvAr` range is up to ±20 cents.
- **0.11.9:** Patch-stored, per-note random oscillator pitch (`OrAn`), up to ±4 cents, with panel/editor/NRPN access.
- **0.12.0:** Patch-stored voice-stealing policies per layer: Standard, First, Last, Highest, Lowest, Softest and
  Loudest.
- **0.12.1:** A patch-stored, per-layer Note Number center; optional filter (`FL2O`) and envelope (`EN2O`) variation
  linked to `OvAr` and `OrAn`; and panel access to scale, root, morph, note priority, unison voice count, route Both/Via
  editing and copying an individual LFO or envelope between layers.
- **0.12.2:** Add a system-wide Variation scale (0-100%, default 50%) for fixed and random oscillator variation and
  the optional linked filter/envelope effects. Extend VALUE fine adjustment to every Shift secondary, including
  velocity route tenths; make patch browsing depend on the patch view, and remove Shift's fixed ten-patch skip.

The Note Number center defaults to MIDI 60 and applies to Note Number as a source and as Via. `FL2O` can add up to
±20 cents of fixed per-voice filter offset and ±4 cents of independent note-held random offset. `EN2O` varies all
four envelopes' seconds-based stage times by up to ±5% per voice plus ±1% note-held random variation; sustain and
tempo-synced timings are unchanged. Those maxima are at 100% Variation scale; the default 50% halves all variation
offsets, including oscillator pitch. Variation scale is stored system-wide and is not saved with a patch. Both linked
options are off by default and patch-stored.

The [manual](MANUAL.md) explains operation of the combined firmware. The original-engine guides on the
[PRO-8000x website](https://planist79.github.io/PRO-8000x/) retain their upstream attribution; fork-specific behavior
is called out separately in the [release notes](RELEASE-NOTES.md) and this guide.

## Preset compatibility: 0.10.5 and 0.12.2

Version 0.12.3 does not change the patch or preset format, so the same compatibility notes apply.

**Older JSON presets load in 0.12.2.** Settings not present in a 0.10.5 preset use their defaults in 0.12.2: Note
Number center is MIDI 60, and filter/envelope variation is off. Variation scale is system-wide, not saved with a
preset, and defaults to 50% when no system setting has been stored. Loading an old preset does not invent patch settings.

**Newer JSON presets can be opened in the current editor on older firmware, with limitations.** The editor checks what
the connected firmware supports and warns when it skips a setting or route feature it does not have. New features such
as `FL2O`, `EN2O` and the adjustable Note Number center cannot take effect on 0.10.5.

**Patch records use the same format.** Both releases use format 2, 768-byte patch records and the same checksum
location. Bytes 471-507 were reserved in 0.10.5; 0.12.2 uses part of that space for later additions. Thus 0.12.2
reads 0.10.5 records with the new options at their defaults, and 0.10.5 can read the records while ignoring fields it
does not know. Variation scale is in the system EEPROM block, not in patch records.

**Downgrading is not feature-preserving.** If 0.10.5 saves a patch record that was last saved by 0.12.2, the older
firmware writes its reserved bytes as zero. That removes the newer fork-only settings from that patch. Back up
patches before downgrading, and avoid saving 0.12.2 patches on older firmware if you need to retain those settings.

This compatibility describes Klaine's PRO-8000 firmware versions, not Behringer's stock PRO-800 firmware. Stock
patch data uses a different format; use the documented stock-patch import/recovery process rather than treating a
stock memory image as a PRO-8000x patch bank.

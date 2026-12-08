# VESPER changelog

## 2.0.3 (2026-12-08)
- Keeps time with your DAW. The FM-1's audio clock runs at 44,117.6 Hz, not 44,100, and VESPER counted tempo as if it were 44,100, so everything ran 0.04% fast. That is about 24 ms a minute, enough to drift audibly off a DAW's grid after a minute or two. The sequencer, arpeggiator, MIDI clock out and tempo-synced FX now count the real rate, so 120 BPM is 120 BPM.
- Synced to an external MIDI clock, VESPER already followed it and is unchanged.
- Identity `FM-1_8837203`.

## 2.0.2 (2026-11-09)
- Works fully on the newer FM-1s. Units sold since autumn 2026 have a different flash chip (a UC25HQ80 instead of the Puya P25Q80). On those units 2.0.1 played but could not save, and could not install another firmware over itself. 2.0.2 recognises both chips (fm1-base PR #35's check; nothing else of the base changed).
- Identity `FM-1_8837202`.

## 2.0.1 (2026-10-31)
- MIDI keyboards play again: a note from USB or the TRS jack sounds on the focused layer's voice. 2.0.0 left them silent.
- Identity `FM-1_8837201`, the FM-1 Firmware Hub's pattern for VESPER.
- The source follows fm1-base's usual layout (`app/`, `base/`).

## 2.0.0 (2026-10-30)
VESPER is rebuilt on fm1-base and felucca-bsp instead of M-VAVE's FM1 Open SDK. The scenes, sounds and screens are the same.
- **Samples built in.** Piano, marimba and glockenspiel are part of the firmware. There is no separate sample install, and the Firmware Hub installs VESPER directly.
- **User presets:**
  - Hold SEL and turn PRESETS to step through your saved presets.
  - A saved preset keeps its scene, sounds, FX and SPACE, even when it is renamed. In 1.x, renaming lost them.
- **Screen:** the panel is tuned as 1.x tuned it. Update screens are in VESPER's colours.
- **Audio:**
  - Lighter on the chip: the sample decoder and the voices' maths are rewritten, with identical sound.
  - Under heavy load, the oldest synth voices are released first instead of the sound breaking up.
- Bluetooth MIDI is not in 2.0 yet.
- Projects saved in 1.x do not carry over.

## 1.1.0 (2026-10-29)
- Smoother screen, about 8 KB more free memory, SEQ with 5 pages, and VESPER's own identity `FM-1_8837001`.

## 1.0.0 (2026-10-29)
First release.

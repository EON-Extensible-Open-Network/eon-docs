<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# EON Prova — status

**As of 25 December 2026.** Plan madde 51; [roadmap](roadmap.md), [parity](parity.md).

**Nothing can be simulated yet.** Milestone 1 (record and design) is written and in review.

## What exists

| Repository | State |
|---|---|
| `eon-prova-spec` | First draft of the project file (`v0`, unstable): schema, rules, the mapping to Wokwi, examples that must pass and examples that must fail. |
| `eon-prova-engine` | The design (`docs/architecture.md`). The crate is empty. |
| `eon-prova-core` | Scaffold. The crate is empty. |
| `eon-prova-app` | Scaffold. The command line answers `--version` and `--help`, nothing else. |

The four are local. They are opened on GitHub with their first working content (madde 43d), so
their CI has never run: **Linux, macOS and ARM64 are unconfirmed.**

## What was tried for the design

With throw-away code, not kept:

- A partial Rust port of `avr8js` (processor, three ports, three timers, serial transmitter)
  kept the same state as the original in the programs compared. **This does not validate a
  port.** SPI, I²C, ADC, EEPROM, watchdog, serial reception, external and pin-change
  interrupts and seven instructions were not run, and neither was any program built by a real
  Arduino compiler.
- The solver method was tried on one capacitor with a resistor and a diode, not on
  transistors, coils or oscillators.

The full list, with numbers, is in the design's §4.3 and appendix.

## Known gaps

- **Tinkercad's editable editor has not been opened.** Its complete parts panel, the settings of
  each part, the list of code blocks, undo, the starter list, and what it does when a part other
  than an LED is overloaded are missing or marked "?" in the parity table.
- Several geometry facts of Wokwi's file (pixels per millimetre, the point a part turns
  about) are guesses until projects are imported and compared; `eon-prova-spec/docs/wokwi.md` marks
  them.
- Datasheet values in the design are from memory, and are checked when each model is written.

## Next

Milestone 2: the engine's foundation. Blink and the serial port run on an Uno from the
command line, the ported tests pass, the core agrees with `avr8js` step by step, and two runs
give identical bytes.

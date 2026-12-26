<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# EON Prova — status

**As of 26 December 2026.** Plan madde 51; [roadmap](roadmap.md), [parity](parity.md).

**Pre-alpha, nothing is published.** An Arduino Uno with resistors, LEDs and breadboards can be simulated from the library and
the command line. Milestone 2 (the engine's foundation) is in place on the main branches; parts of milestone 3 exist.

## What exists

On a main branch of a local repository, with tests:

| Repository | State |
|---|---|
| `eon-prova-spec` | First draft of the project file (`v0`, unstable): schema, rules, the mapping to Wokwi, examples that must pass and fail. |
| `eon-prova-engine` | Uno (digital pins, timers, PWM, serial), two boards joined by wires, static solver, resistor, LED, breadboards, voltage and current readings, diagnostics. |
| `eon-prova-core` | Read, check and save project files; import of a Wokwi project with a report. No export, no compiling, no ZIP. |
| `eon-prova-app` | `eon-prova run` on a compiled program. A first window that draws the built-in Blink example. Running it and asking a wire in the window is **in progress**. |

**Not simulated:** capacitors and everything else that changes with time, buttons, the ADC, SPI and I2C.

## How far it is checked

- Engine, Windows x86-64, `cargo test --workspace`: 576 passed, 0 failed, 59 ignored (58 known differences from the chip, listed
  in the design's §4.3, and one test that needs files not committed). Core, `cargo test`: 74 passed, 0 failed.
- The chip agrees with a patched `avr8js` on 26 programs. That compares two simulators, **not a real board**.
- The same trace hash over 100 runs, natively and in WebAssembly.
- App: its command-line tests against the current engine with the recorded programs are **unconfirmed**.
- CI has never run: **Linux, macOS and ARM64 are unconfirmed.**
- Speed budget not met everywhere: two boards that talk without a pause 2.9× real time (budget 3×); a bare pin edge about 85 ns (budget 40).
- The dynamic (time-dependent) solver is unproven.

## Known gaps

- **Tinkercad's editable editor has not been opened.** Its complete parts panel, the settings of
  each part, the list of code blocks, undo, the starter list, and what it does when a part other
  than an LED is overloaded are missing or marked "?" in the parity table.
- Several geometry facts of Wokwi's file (pixels per millimetre, the point a part turns
  about) are guesses until projects are imported and compared; `eon-prova-spec/docs/wokwi.md` marks
  them.
- Datasheet values in the design were written from memory; each model states its sources in its model card, and values without one say "estimated".

## Next

Finish the window's run-and-ask slice, then placing and wiring in the window, then save and open. The known chip
differences are fixed one by one. Then the report of milestone 2 and the proposal for milestone 3.

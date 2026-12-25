<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# EON Prova — roadmap

**25 December 2026.** The decision is plan madde 51; the capability list is
[parity.md](parity.md); progress is kept in [status.md](status.md).

## The goal

A place where a board, its program and the circuit around it behave as they would on the
bench, before anything is bought or built. First good enough to be used instead of
Tinkercad Circuits (its electronics, not its 3D design) and Wokwi. Then the same engine
grows to the machine the board controls: a conveyor, a robot, a PLC line.

"Real" has a meaning here:

- **Real software.** The program that would be flashed to the board is what runs, not an
  imitation of it.
- **Real electronics.** Voltage, current and delay count, not only highs and lows.
- **Real physics,** later: a machine moves because of torque, mass, friction and contact,
  never because an animation was played.
- **Real interaction and real faults:** the program moves the machine, sensors read it back,
  and a jam, a broken wire or a failed sensor can be tried.

Closeness to reality is never claimed; it is measured, and until it is measured the model
is labelled as not validated.

## Shape

| Repository | What it is | Licence |
|---|---|---|
| `eon-prova-spec` | The project file format, versioned from the first day, with its mapping to Wokwi's `diagram.json`. | `Apache-2.0` |
| `eon-prova-engine` | The simulation: time, nets, the analog solver, processor cores, parts. No window, no files, no network, no clock. Runs natively and as WebAssembly. Usable alone in another project. | `AGPL-3.0-or-later` |
| `eon-prova-core` | Projects: reading and writing them, import and export, compiling through separate programs. | `AGPL-3.0-or-later` |
| `eon-prova-app` | The window (Tauri, TypeScript, Vite) and the command line. | `AGPL-3.0-or-later` |

The engine's design, with the alternatives that were rejected, is in
`eon-prova-engine/docs/architecture.md`.

## Rules that keep the foundation sound

1. **The same input always gives the same output.** The engine never reads the wall clock,
   starts a thread in a step or uses randomness it was not given a seed for.
2. **A ported processor core is compared with its original**, instruction by instruction,
   on the same programs. The original's tests are ported with it.
3. **Board, circuit and interface are separate layers**, and the engine is tested without
   a window.
4. **A bug is not covered with a patch.** First a test that catches it, then the fix of its
   cause.
5. **Code is written to be portable.** Releases are Windows only at first; every change is
   built and tested on Windows, Linux and macOS.
6. **No abstraction before its second user.**

### Every physical model is documented

A part or machine model states, beside its code:

- the equation it solves, in SI units;
- its assumptions and the range in which it is valid;
- what it does **not** model;
- where each parameter comes from: a datasheet, by name, or the word "estimated".

It is compared with the analytic solution where there is one, and with a measurement of the
real thing when there is one. Until a measurement exists, the interface shows **"not
validated"** ("doğrulanmadı") on it. No accuracy figure is written that was not measured. A
simplification made for now is written down as one.

### Safety and untrusted input

- **A person's code is untrusted.** Project files and firmware are parsed with limits. On a
  server, compiling and running happen without network access, without privileges, and with
  processor, memory and time limits.
- **Anything that sends a command to real hardware is off by default** and asks again in
  every session.
- **Safety PLC and emergency-stop simulation is for learning and pre-testing.** It is not a
  certificate and does not replace the test on the real machine. The interface never
  suggests otherwise.
- **Industrial networks** are simulated as behaviour first. PROFINET and EtherCAT timing on
  a real line needs special hardware and a real-time system; nothing here claims it.

## Order of work

### Milestones to `v0.0.0`

| Step | What | Finished when |
|---|---|---|
| 1. Record and design | madde 51, the parity table, the four repositories, the engine's design, the file format draft | reviewed |
| 2. Engine foundation | Time, pins and nets, the AVR core, a command line | Blink and the serial port run on an Uno from the command line; the ported tests pass; the core agrees with `avr8js` step by step; two runs give identical bytes |
| 3. Window design | Mock-ups of the interface | the owner has approved them; no interface code is written before that |
| 4. `v0.0.0` | The Uno, breadboard and wiring, the basic parts, voltages and currents in circuits of resistors and LEDs, the first warnings (a missing resistor, a short circuit), a code editor, compiling, the serial monitor, saving, Wokwi project and `.ino`/`.hex` import and export | the three tests below |

`v0.0.0` is done when:

- ten Uno example projects in Wokwi's format open and work as they should;
- the same project gives exactly the same output in 100 runs;
- the published file has been downloaded and tried on a real computer.

The ten projects must be ones we may redistribute (our own, or under a permissive
licence): a public project on a website is not automatically free to copy into this
repository.

### Alphas after `v0.0.0`

The number says what a version is aimed at, not when it comes. A capability may move, and
the table in [parity.md](parity.md) moves with it.

| Version | Aim |
|---|---|
| `v0.0.1` | Uno's family: Nano, Mega, ATtiny; several boards in one circuit; code blocks; the displays, motors and sensors that need no model of a capacitor, coil or transistor |
| `v0.0.2` | The full analog circuit, changing in time: capacitors, coils, transistors, op-amps, motors with a load, batteries and supplies; the oscilloscope and function generator; what an overload destroys; circuits without a board; schematic view |
| `v0.0.3` | The debugger (breakpoints, stepping, variables, GDB), logic capture to VCD, simulation in CI with scenario files, parts list and `.brd` export |
| `v0.0.4` | Raspberry Pi Pico and micro:bit |
| `v0.0.5` | ESP32 family and simulated WiFi, through QEMU as a separate program; custom chips once their sandbox is designed (madde 51k) |
| `v0.0.6` | STM32; upload to a real board, asked for in every session |

### Code gets to a board three ways

A local `arduino-cli`, a ready `.hex`/`.elf`/`.uf2` file, or the person's own compiler. All
three are separate programs or files; none is linked into Prova.

## Later: from boards to machines

Each step starts with one working example and is finished when that example is measured,
not when it looks right.

| Area | What | Finished when |
|---|---|---|
| Motors and drives | DC motor with its electrical and mechanical equations, H-bridge, encoder, stepper, servo, PID with a live graph | the speed curve and steady speed agree with the equations; halving the step does not change the result noticeably |
| Conveyor, 3D | a physics engine (Rapier, Jolt or MuJoCo; decided by a comparison), belt, boxes, pusher, photocell, limit and inductive switches; the motor's torque drives the physics and the load comes back to the motor; fault scenarios; automatic checks such as "five boxes sorted in ten seconds" | board code sorts boxes; the same scenario gives the same result 100 times |
| Measured against reality | a small low-voltage conveyor, the same firmware on both, parameters fitted on one set of measurements and tested on another | a report states the error under named conditions, reproducibly |
| PLC | scan cycle, a Structured Text subset, ladder, timers, counters, edges, Modbus TCP, an external PLC program connected | the same conveyor passes the same checks under a PLC program |
| Motion systems | frequency drive, industrial servo, six-axis arm, three-axis CNC with G-code | the robot takes a part off the conveyor; the CNC path agrees with the G-code |
| HMI and SCADA | operator screens, alarms, trends, history, user rights | an operator runs the line from the screen and a fault raises an alarm |
| Machine vision | a virtual camera with light and noise, defective products | false accept and false reject rates are reported |
| Industrial communication | MQTT, OPC UA, EtherNet/IP, then PROFINET and EtherCAT as behaviour; delay and loss | an outside client reads data and a dropped connection is handled |
| Process and safety | tanks, valves, pumps, heaters; distributed control; safety PLC behaviour | the process goes to its defined state when a controller fails |
| MES and ERP | work orders, counters, downtime reasons, OEE; an interface to a real ERP, not an ERP | an order becomes a work order and the count comes back |
| Platform | custom parts and boards, KiCad and STEP import, FMI, the engine in the browser | someone outside adds a part from the documentation alone |

The decision point is the measured conveyor: if the error is not small enough to be useful,
or nobody uses it, the order after it is reconsidered.

**A server edition** (Docker) that a person or school runs on their own machine comes after
the first alphas. The project itself hosts nothing before plan madde 30's gate. **Paid
licences** (madde 51g) come last.

## Outside components

Taken, not written, where writing would take months and would not set Prova apart: the
compiler, the code editor, 3D drawing, the physics engine. Written here: the simulation
loop, pins and nets, the solver, part and motor models, the machine description, scenario
and error reports, the PLC scan cycle. Never written here: cryptography.

Every licence is checked again at its source when a component is actually added, and the
reason is recorded where the dependency is declared (madde 37); the table shows what each
project stated on 25 December 2026. No GPL or AGPL code by
others is linked in; those programs run on their own.

| Component | For | Licence | How |
|---|---|---|---|
| `wokwi/avr8js` | AVR core | MIT | ported to Rust with its tests; notice kept |
| `wokwi/rp2040js` | Pico core | MIT | ported the same way |
| `wokwi/wokwi-elements` | drawings of parts | MIT | used in the window; no behaviour inside |
| Monaco, Blockly | code and block editors | MIT, Apache-2.0 | in the window |
| `arduino-cli` | compiling | GPL-3.0 | separate program |
| QEMU | ESP32 | GPL-2.0 | separate program |
| ngspice | reference for the solver's tests | mixed | test tool only, not shipped |
| Rapier, Jolt, MuJoCo | physics | Apache-2.0, MIT, Apache-2.0 | later, one of them |

Velxio is an AGPL simulator by someone else and the closest open one. It may be looked at
as a user would; nothing is copied from it.

## Risks

| Risk | Early sign | Answer |
|---|---|---|
| Scope grows | two milestones open at once | one active milestone; ideas wait in the table |
| Nobody uses it | no one comes back after `v0.0.0` | a few people try every version |
| Physics that only looks right | a model with no equation or no test | the documentation rule above |
| A licence problem | a component with no recorded reason | `cargo deny`, `NOTICE`, this table |
| A weak foundation | the same area fixed twice | stop, find the cause, change the design |

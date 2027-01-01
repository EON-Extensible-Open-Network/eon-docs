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
Tinkercad Circuits (its electronics, not its 3D design) and Wokwi. Then good enough to take
the same circuit to a board that can be ordered, as KiCad and EasyEDA do. Then the same engine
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
| 4. `v0.0.0` | The Uno, breadboard and wiring with wires that can be bent and pinned down, the basic parts, voltages and currents in circuits of resistors and LEDs, a panel that always shows who gives and who takes how much current and in what rhythm, the first warnings (a missing resistor, a short circuit), a code editor, compiling, the serial monitor, saving, Wokwi project and `.ino`/`.hex` import and export | the three tests below |

**Owner's order of 27 December 2026: the first alpha comes only when everything Tinkercad Circuits has is there.**
The list with its 114 components and 68 starter circuits, and what "done" means, is
[tinkercad-list.md](tinkercad-list.md). Until then every audited test build is published on GitHub as a
prerelease, tagged `v0.0.0-test.N`, not called an alpha, with its gaps named in the notes (owner's order of
1 January 2027). From the first of them on, every later version opens the projects it wrote. What the versions below name and the list needs (capacitors, transistors, motors, instruments, ATtiny,
micro:bit) moves into `v0.0.0`; the rest of each row stays.

`v0.0.0` is done when:

- every row of [tinkercad-list.md](tinkercad-list.md) is ✓;

- ten Uno example projects in Wokwi's format open and work as they should;
- the same project gives exactly the same output in 100 runs;
- the published file has been downloaded and tried on a real computer.

The ten projects must be ones we may redistribute (our own, or under a permissive
licence): a public project on a website is not automatically free to copy into this
repository.

### Alphas after `v0.0.0`

_Written before the order above: whatever the Tinkercad list contains comes in `v0.0.0`, not here._

The number says what a version is aimed at, not when it comes. A capability may move, and
the table in [parity.md](parity.md) moves with it.

| Version | Aim |
|---|---|
| `v0.0.1` | Uno's family: Nano, Mega, ATtiny; several boards in one circuit; code blocks; the displays, motors and sensors that need no model of a capacitor, coil or transistor |
| `v0.0.2` | The full analog circuit, changing in time: capacitors, coils, transistors, op-amps, motors with a load, batteries and supplies; the oscilloscope and function generator; what an overload destroys (see "When parts break"); circuits without a board; schematic view |
| `v0.0.3` | The debugger (breakpoints, stepping, variables, GDB), logic capture to VCD, simulation in CI with scenario files, parts list and `.brd` export |
| `v0.0.4` | Raspberry Pi Pico and micro:bit |
| `v0.0.5` | ESP32 family and simulated WiFi, through QEMU as a separate program; custom chips once their sandbox is designed (madde 51k) |
| `v0.0.6` | STM32; upload to a real board, asked for in every session |

### When parts break

Owner's order of 26 December 2026: burning, bursting and failing is simulated for nearly every
object, not only for the LED and the resistor: boards and their pins, supplies, wires,
breadboards, chips, capacitors, motors, batteries.

- **Every object has limits.** It starts with ordinary default values (a resistor's power, an
  LED's current and reverse voltage, a pin's and a board's current, a wire's current, a
  capacitor's voltage), each with its source or marked as estimated. The person can change every
  one of them in the properties panel, and the project keeps the change.
- **Damage takes time and depends on how much too much it is.** Heat builds up and cools down; a
  short pulse does not do what a second of overload does.
- **What happens afterwards belongs to the circuit.** A burnt LED is open, a failed chip may be
  a short: the rest of the circuit is calculated with it.
- **It is seen and explained:** discolouring, smoke, a flash, a burst; and in words what failed,
  why, with which numbers, and what would have prevented it. Reduced motion shows it still.
- **It can be undone:** "replace the part" or a restart; damage can be switched off for a circuit.
- Every damage model has its model card and says "not validated" until measured, like all others.
  It teaches caution and never shows that a real circuit is safe.

| Version | What |
|---|---|
| `v0.0.0` | warnings with numbers for the parts it has; nothing breaks yet |
| `v0.0.1` | the limits as properties of every part, with defaults and changeable; warnings use them |
| `v0.0.2` | heat and damage for LED, resistor, pin, board, supply, wire and breadboard, then for each part that comes with the full analog circuit: capacitors, transistors, motors, batteries |
| after that | a new part comes with its limits and its way of failing, or says that it has none |

### Code gets to a board three ways

A local `arduino-cli`, a ready `.hex`/`.elf`/`.uf2` file, or the person's own compiler. All
three are separate programs or files; none is linked into Prova.

## Then: from the circuit to a board of one's own

Owner's order of 26 December 2026 (plan madde 51o): once nothing Tinkercad Circuits or Wokwi
offers is missing, EON Prova takes on what KiCad and EasyEDA offer, and only after that the
machines. Designing a circuit and running it is finished first.

**What sets it apart:** neither KiCad nor EasyEDA runs the compiled program of the
microcontroller on its own. Here the breadboard, the schematic and the board are three views
of one circuit, and the firmware runs in all of them. A wire that is changed in one view is
changed in all.

| Version | Aim | Finished when |
|---|---|---|
| `v0.0.7` Schematic | an editable schematic beside the breadboard, both from the same connections; one part model that joins symbol, pins, footprint, body and order number; symbols and footprints for every part the simulator has; numbering, electrical rule check; netlist and SPICE export | a breadboard project opens as a schematic, is changed there, and still runs with the same result |
| `v0.0.8` Board | outline, holes, placing, unrouted connections shown; routing by hand on two layers with vias and a live clearance check; copper areas; net classes; design rule check with limits per manufacturer; calculators; silkscreen; 3D view of the board | ten small boards pass our check, and `kicad-cli`'s check finds nothing that ours missed |
| `v0.0.9` Manufacturing | Gerber X2, Excellon drill, parts list and placement files; a preview of the files as written; board drawings; presets per manufacturer; checks and exports from the command line; KiCad project export; a field for supplier part numbers | two independent viewers read the files alike, and one real board was ordered, assembled and does what the simulation said |
| `v0.0.10` Working faster | routing by an outside autorouter; symbol and footprint editors; import of KiCad and Eagle projects and of a person's own EasyEDA project; several and nested sheets, buses, reusable blocks; own design rules; teardrops and stitching; own libraries; panels | someone brings an existing project and finishes it here |
| `v0.0.11` Demanding boards | four and more layers with their stackup, buried vias, differential pairs, length matching, routing that pushes other tracks aside, STEP export, IPC-2581 and ODB++, variants | a four-layer board with USB passes the checks and is made |
| `v0.0.12` Nothing missing | what the table still lists: Altium and other imports, more kinds of analysis, a person's own SPICE and IBIS models, enclosures, flexible boards, several boards in one project, comparing versions, extensions once their sandbox is designed (madde 4) | every row of the KiCad and EasyEDA table is done or has a stated reason |

Sizes, judged and not measured: the schematic, routing by hand and the import of foreign
projects are large; pushing tracks aside is the largest single piece, and no permissively
licensed implementation was found. The research is summarised in [parity.md](parity.md).

### What must be right from the start

These cost little now and much later, so they come before the file format is frozen:

- **One part, three pictures.** A part's identity and its pins belong to the part, never to a
  drawing. The format already keeps connections apart from positions.
- **Room for a body.** A part can name its footprint and its supplier numbers, and a project
  can hold a place on the schematic and on the board beside the one on the bench.
- **Pins are named as on the real part**, so that a pin of the breadboard is a pad of the board.
- Lengths on the board are whole numbers of nanometres: rounding must never move copper.

### Rules for this part

- **Files for a factory are checked by someone else's program** before we call them right. A
  mistake here costs a person money.
- **Libraries.** KiCad's libraries are CC-BY-SA 4.0 with an exception for designs made with
  them. If they are used, they stay a pack of their own under their own licence, with the
  source named; whether that is enough is a question for the review of madde 13. EasyEDA's and
  LCSC's library content is not bundled, converted or collected: their terms restrict it.
- **An autorouter is a separate program** that the person installs. Freerouting is GPL and
  reports usage by default; EON Prova starts it only with that switched off (madde 36).
- **Nothing is sent to a manufacturer by the program.** It writes the files and can open the
  manufacturer's page; the person uploads.
- Components to try first: `i_overlay` (polygons), `gerber-types` (Gerber), three.js (3D),
  `truck` (STEP). Each licence is checked again when it is added. Open CASCADE (LGPL) only if
  `truck` cannot do it, as a decision of its own.

## Later: from boards to machines

Starts after the board design above.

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
| Platform | custom parts and boards, STEP import for machine parts, FMI, the engine in the browser | someone outside adds a part from the documentation alone |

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
| Board files that a factory reads differently | two viewers disagree | the check by outside programs above; no "ready to order" before a real board was made |
| A weak foundation | the same area fixed twice | stop, find the cause, change the design |

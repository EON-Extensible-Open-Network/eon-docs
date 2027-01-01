<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# EON Prova — design brief for the window

**25 December 2026. A proposal, not a decision.** No interface code is written before the
owner has approved mock-ups (plan madde 51, [roadmap](roadmap.md) step 3). This page says
what the mock-ups should show and why. Facts about rivals come from [parity.md](parity.md);
Tinkercad's editable editor has not been opened, so statements about it are limited to its
help pages and public viewer.

## Changed after the owner tried it, 26 December 2026

These replace what the rest of this page says about the same thing.

- **One properties panel, always in the same place.** Whatever is selected, part or wire, its
  name, values, warnings, settings and buttons stand there. Rows and buttons keep their place
  while values change and warnings come and go. The reading on the wire itself stays; no text or
  button floats beside it any more.
- **Parts are chosen by picture.** The left button opens a drawer of small pictures with the
  name below, in groups, with search. The picture is the part's own drawing.
- **Grid or free.** The person chooses whether parts move on a grid or freely; over a
  breadboard, legs always go into holes. A part that is dragged moves itself, with its wires, not
  a ghost of it.
- **The bench follows at the edge.** Holding a part or a wire's end, pushing the pointer against
  or past the edge of the bench moves the view, faster the further it is pushed. Near the edge,
  without touching it, nothing moves.
- **Wires can be pinned down.** While a wire is being drawn, a right click on an empty place
  fixes it there, like a drawing pin. A right click on a finished wire adds such a point, which
  can be dragged and removed.

## The current panel, owner's order of 27 December 2026

The voltage staircase and its button ("Where do the 5 V go?") are removed. In their place stands
one panel that is always there while the circuit runs, without asking: **who gives, who takes,
how much, and in what rhythm.**

- It is the first tab of the lower panel and open by default; the time line and the serial
  monitor are its neighbours. It shares their time axis.
- One row for each object that current goes through: supply and board pins that give, pins that
  take, resistors, LEDs, and every later part. Each row has the name; gives or takes; current
  now; average; lowest and highest; voltage across it; power (given, or absorbed, and for an LED
  or a resistor turned into heat and light); the rhythm (period, frequency, share of the time it
  is on, or "steady"); and a small curve of its current over time.
- The head adds up: given in total, taken in total. The two must agree; the numbers come from the
  solver and are not made to agree.
- Selecting a row selects the object on the bench, and the other way round. A warning marks its
  row. Rows keep their order and place while values change.
- Averages, extremes, energy and periods are counted by the engine side in simulated time, at
  every change, never from the pictures drawn: a fast PWM pin must come out right.
- A value the simulation does not know is said to be unknown. The Uno's own consumption (its
  chip, USB part and power light) is not modelled yet: the panel says so and leaves it out of the
  sum; it never shows an invented number.
- The reading on a selected wire and the properties panel stay as they are.

## What the window is for

Someone has a board, a few parts and a program, and wants to know: **does it work, and if
not, why not?** Everything on screen serves one of the two halves of that question. Building
the circuit is the way there, not the goal.

Three people to design for:

| Who | Comes with | Must succeed at |
|---|---|---|
| A beginner | a kit and a tutorial | an LED that blinks within two minutes, and an answer when it does not |
| A maker | a sketch and a Wokwi or Tinkercad project | opening it, running it, finding the fault |
| A teacher or tester | many projects | opening quickly, seeing the state, the same result every time |

## What we do better

Each line is something the engine's design already makes possible.

| | Tinkercad | Wokwi | EON Prova |
|---|---|---|---|
| **Ask any wire** | a multimeter part has to be wired in | no meter | point at a wire while it runs: its voltage, its current, what drives it. Nothing is added, nothing changes |
| **Warnings with numbers** | an icon on the part, a current for LEDs | wiring only | "31 mA through this LED, 20 mA is its limit", the wire marked, one suggested fix with the calculation |
| **One time line** | separate serial monitor and scope | a file to open in another program | pins, voltages and serial text on one time axis: click a line of serial text and see what the pins did at that moment |
| **Analog and code together** | yes | resistors at most | yes, and with several different boards |
| **Offline, no account, no queue** | account, online | online; offline is paid | everything on your own machine, compiling too |
| **Honest models** | "an approximation" | "basic analog support" | every part says what its model leaves out, and "not validated" until it was measured |

**Ask any wire** is the signature: it is what people will show each other. It should feel as
light as a tooltip and be as exact as an instrument.

## The main screen

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│ Blink ▾   ↶ ↷      ▶ Run   ⟳   ⏸      00:12.480 · real time          ⚠ 1    ⋯   │
├────┬────────────────────────────────────────────────┬────────────────────────────┤
│ ＋ │                                                │ sketch.ino │ libraries │ ＋ │
│ 🔍 │                                                │                            │
│    │              the bench                         │  void setup() {            │
│ ▤  │      (board, breadboard, wires)                │    pinMode(13, OUTPUT);    │
│ ▥  │                                                │  }                         │
│    │         ┌───────────────────┐                  │                            │
│    │         │ D13 → R1          │                  │                            │
│    │         │ 4.68 V   12.7 mA  │                  │                            │
│    │         │ driven by Uno 13  │                  │                            │
│    │         └───────────────────┘                  │                            │
├────┴────────────────────────────────────────────────┴────────────────────────────┤
│ Time line   ▁▁▁▔▔▔▁▁▁▔▔▔  D13      Serial │ on · off · on · off        ⌕  ⏷       │
└──────────────────────────────────────────────────────────────────────────────────┘
```

- **The bench is the largest thing on screen, always.** Code and time line can each be
  folded away with one key; the layout is remembered per project.
- **Left strip:** add a part (opens a searchable drawer over the bench, closes when a part is
  placed), search the circuit, parts list, notes. No permanent parts panel eating width.
- **Run bar:** one large control. During a run it shows simulated time and the honest speed:
  "real time", or "0.4× · held back by the capacitor on SCK".
- **Selecting a part** opens its settings beside the part, not in a far corner; the values a
  person changes while running (temperature, distance, a pot) are the same panel.
- **Warnings** are a count in the bar and a mark on the part or wire. The list explains and
  jumps to the place. They never block the view and never appear twice.

## Flows to draw

1. **First start.** No wizard, no account. "New", "Open", "Import from Wokwi", and three
   examples that can be run at once. If the Arduino tool is not there: say what will be
   fetched, from where and how large, and let people work with a ready `.hex` without it.
2. **Build and wire.** Type "led", Enter, place. Pull a wire from any pin; legal holes light
   up; the strip a hole belongs to lights up with it. Legs of a part snap into holes. Colours
   follow meaning (supply, ground, signal) and can be changed. Everything by keyboard too.
3. **Run.** Compile errors appear in the code at their line, in plain words first, the
   compiler's own text one click below. Building shows progress and can be stopped.
4. **It does not work.** The heart of the design. Point at a wire; pin it, and it becomes a
   row in the time line; warnings explain; pause, look back along the time line.
5. **Import from Wokwi.** A short, honest list: what came over, what is drawn but not
   simulated, what was guessed (for example supply pins that were not wired).
6. **Save and share.** One file. "Export for Wokwi", `.ino`, `.hex`, picture.

Later, but the layout must have room for it: the scope and generator (v0.0.2), schematic view
(v0.0.2), code blocks (v0.0.1), the debugger (v0.0.3), and one day a machine in 3D beside the
bench, driven by the same time line.

## How it should look

- **A quiet bench, vivid electronics.** The surface, panels and text step back; boards, wires
  and light are the only strong colours. Lit LEDs are the brightest thing on screen.
- EON family tokens and Geist as in the other products, dark and light. Two or three
  directions for the bench surface should be drawn and compared, not one.
- **Colour never carries a meaning alone**: a warning has a shape and a text; wires can show
  their net's name.
- Dense where work happens, but text never below 12 px, targets never below 24 px.
- Motion only for cause and effect: a wire settling, a panel opening; 150–200 ms; none with
  reduced motion.
- Part drawings: `wokwi-elements` (MIT) as a start. Their style is known from Wokwi, and
  Prova should not look like a copy; own drawings of the board, breadboard, LED and resistor
  are worth making first, because every screenshot contains them. Nothing is taken from
  Tinkercad.
- Turkish and English from the first version, including part names and every warning.

## Accessibility

Everything reachable by keyboard: parts and pins as a list as well as on the canvas ("LED 1,
anode, connected to R1"); a wire can be made by choosing two pins by name. Visible focus.
A screen reader gets values and warnings as text. Zoom to 200 %.

## What it must not do

- Ask for an account, count what people do, or need the internet to run.
- Pretend: a part that is not simulated is grey and says so; a slow run is shown as slow.
- Imitate the look, drawings or wording of Tinkercad or Wokwi.
- Upload to a real board without asking in that session.

## Mock-ups to make, in order

1. Main screen while running, with a wire being asked (three visual directions, same content)
2. The same screen with a missing resistor: the warning, the marked part, the fix
3. Placing a part and pulling a wire
4. The time line opened, with serial text and two pinned wires
5. First start, and the import report
6. The chosen direction in light and dark, and in a 1280 × 720 window

## To decide by the owner

1. Is "ask any wire" the right signature, or is it something else?
2. Code on the right and open by default, or the bench alone with code one key away?
3. Own drawings of the main parts for `v0.0.0`, or `wokwi-elements` first and own ones later?
4. Which existing EON window should this one feel closest to?

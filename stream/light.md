<!--
SPDX-License-Identifier: CC-BY-SA-4.0
SPDX-FileCopyrightText: 2026 EON contributors
-->

# EON Stream Light

**The owner's request (1 December 2026):** EON Stream must run on the weakest Raspberry Pi;
if that means changing what exists, make a separate light version instead, and keep
developing it. Plan record: madde 2, plan v0.18.

EON Stream Light is a **third program** in `eon-stream-app`, beside the window
(`eon-stream`) and the command line (`eon-stream-cli`). Those two are not changed by it.

## The machine it is built for

The weakest Raspberry Pi still in use is the **Pi 1 / Pi Zero**:

| | Pi Zero / Pi 1 | what it rules out |
|---|---|---|
| CPU | ARM1176, **ARMv6**, one core, 700 MHz–1 GHz | anything compiled for ARMv7 (most "armhf" toolchains) |
| RAM | **512 MB**, shared with the GPU | a web view: WebKitGTK alone wants more than is left |
| Video | VideoCore IV: **H.264 in hardware** up to 1080p30 | HEVC/x265 and AV1 in software; 4K |
| Storage | an SD card | writing whole films; wearing the card |
| Display | HDMI, often **no desktop** (Raspberry Pi OS Lite) | a program that needs X11 or Wayland |

Raspberry Pi OS's 32-bit userland is ARMv6 hard-float, so an ARMv6 build runs on **every**
Raspberry Pi; ARMv7 and ARM64 builds are faster where they apply.

## What it is

- **Same core, same engine.** Addons, search, catalogues, ranking, library, watch history
  come from `eon-stream-core`; torrents, the loopback server and mpv from
  `eon-stream-engine`. Light is glue and an interface, nothing else.
- **A terminal interface.** Drawn with `ratatui` over `crossterm`: no web view, no GUI
  toolkit, no GPU. It works on a Linux console with no desktop, over SSH, and in any
  terminal on Windows and macOS. Keyboard only: arrows, Enter, Esc, letters.
- **mpv plays, with hardware decoding.** `--hwdec=auto-safe`; on Linux with neither
  `DISPLAY` nor `WAYLAND_DISPLAY`, mpv draws straight to the screen (`--vo=gpu
  --gpu-context=drm`) — a Pi with no desktop plays full screen from the console. mpv's own
  caches are capped.
- **Sources the device can decode come first.** On a device without HEVC decoding in
  hardware, x265/HEVC and anything above 1080p sink below what it can play; they stay
  visible, marked.
- **A light torrent profile.** Two worker threads instead of four, 30 peers instead of
  100, a 4 MiB pre-buffer instead of 16, and what has been played is given back to the
  disk as playback passes it (the engine's `release_before`), so a film never sits whole
  on an SD card.
- **Everything beside the executable**, as with the other two: settings, addons, library,
  history in one folder next to it; pieces in a folder that is emptied on exit.

## The budget — measured, not hoped

Light's own process, mpv excluded (mpv's share is the decoder's, and it is the same for
every client):

| | target |
|---|---|
| memory, menus | **≤ 32 MB** resident |
| memory, streaming a torrent | **≤ 64 MB** resident |
| threads | ≤ 6 |
| executable | ≤ 8 MB, static, no shared libraries on Linux |
| start to first screen | ≤ 1 s on a Pi Zero |
| written outside its folder and the piece folder | nothing |

`eon-stream-light --selftest <report>` checks what a machine can: the interface renders at
80×24 and at 40×12, the settings round-trip, the torrent profile is the light one, mpv's
arguments for a console and for a desktop, the source order on a device without HEVC, and
its own memory against the menu budget.

## How it is checked without a Pi

CI builds `arm-unknown-linux-musleabihf` (ARMv6), `armv7-unknown-linux-musleabihf` and
`aarch64-unknown-linux-musl`, and runs each build's `--selftest` under **QEMU with
`-cpu arm1176`** for ARMv6 — the Pi Zero's processor. A single ARMv7 instruction anywhere
in the program, including C code in a dependency, kills it there. QEMU proves the
instruction set and the memory budget; it does not prove speed. Speed on a real Pi is the
one thing CI cannot measure, and it is listed as open until someone runs it on one.

## Stages

- **L0 (`v0.35`):** the program. Addons (add, list, remove), search, catalogues, a title's
  seasons and episodes, its sources in device order, play through mpv with progress and
  peers on screen, continue watching, library. `--selftest`. ARMv6/ARMv7/ARM64 Linux,
  x86_64 Linux, Windows, macOS builds in every release.
- **L1:** the device probe (what mpv can decode in hardware here) instead of a fixed rule;
  subtitles; resume position; a settings screen; memory measured on each release.
- **L2:** a TV face: the menus drawn in mpv's on-screen display, so a Pi on a television is
  driven with its remote (HDMI-CEC) with no terminal visible.
- **L3:** numbers from a real Pi Zero, Pi 3 and Pi 4.

## What it costs

- **A third interface** over the same libraries. The flow from search to playback exists
  in the window, in the command line and now here; a change to how sources are chosen is
  made three times or moved into the core.
- **Every release grows by three Linux ARM builds** and an emulated self-test, and the
  release takes longer.
- **Light does less:** no posters, no mouse, no community, recommendations, account or
  downloads at first. It is a way to watch, not a second copy of the window.
- **QEMU is not a Pi.** Until it runs on real hardware, "runs on the weakest Raspberry Pi"
  means "runs on its processor in an emulator, within its memory".

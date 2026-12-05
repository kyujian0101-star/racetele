# RaceTele

**Telemetry analysis for F1 25/26 and Assetto Corsa (PC).**

RaceTele records and analyses your driving telemetry so you can see — in numbers, not feelings — where a lap is losing time.

> 📦 **Availability:** Paid app (one-time purchase, ¥1,500) launching soon on BOOTH.
> This repository is a project showcase only — the source code and the app itself are not distributed here.

## Features

**Live**
- Real-time speed, gear, and pedal inputs while you drive
- Delta to your reference lap, plus a mini overlay that sits on top of the game

**Analysis**
- A/B lap comparison: overlay two laps by distance (speed, pedals, steering)
- Sector / corner table: per-corner split times and entry speeds (3 detection levels)
- Distance to the inside of the track, per corner
- Grip-envelope tab: aggregates the acceleration actually used at each speed and fits a = a0 + c·v² (the grip you used — a guide, not the tyre's absolute limit)
- Tyre temperatures (surface / inner), brake temperatures, surface type (asphalt / kerb / grass)
- Lap ranking per track, and an "ideal lap" stitched from sector bests (also used as the live delta reference)
- CSV / PNG export
- Japanese / English UI

**Sample data**
- Reference laps for 25 tracks included, so the analysis screens work right away

**UDP relay**
- Forwards incoming telemetry untouched to other apps, so RaceTele can run alongside SimHub and the Fanatec App
- Relay targets are a named list (add / edit / delete, per-target on/off, saved between sessions)
- Design notes: [ARCHITECTURE.md](ARCHITECTURE.md) — how the UDP relay works

## Requirements

- Windows 10 / 11
- F1 25 / F1 26 (PC, UDP telemetry) or Assetto Corsa (PC, shared memory — run RaceTele on the same PC as the game)

## Screenshots

<!-- Add 3 screenshots here: live screen / analysis screen / grip-envelope tab -->

## Changelog

- **v0.3.1** (2026-12-05): UDP relay targets are now a named list
- **v0.3.0** (2026-12-05): UDP relay feature
- **v0.2.3** (2026-11-26): Sample laps for 25 tracks bundled; ghost-lap loading fix
- **v0.2.0** (2026-11-20): Assetto Corsa support; renamed to RaceTele

## Author

Built by [@kyujian0101-star](https://github.com/kyujian0101-star) — articles (Japanese): https://note.com/kyujian0101

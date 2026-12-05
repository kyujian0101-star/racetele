# RaceTele — Architecture Notes

How RaceTele is put together, and the design decisions behind the UDP relay that v0.3.0 added.

## The problem the relay solves

F1 25/26 can send its UDP telemetry to exactly **one** destination. A typical sim-racing desk, however, has several consumers at once:

- RaceTele itself (recording & analysis)
- SimHub (drives the brake-pedal haptic motor)
- The Fanatec App (drives the wheel's ITM display; listens on UDP 20888)

Point the game at any one of them and the other two go dark.

## Design

RaceTele becomes the single entry point, and forwards every packet onward:

```
F1 26 ──UDP 20777──▶ RaceTele receiver ──┬─▶ recording / analysis (internal)
                                         ├─▶ 127.0.0.1:20778  SimHub
                                         └─▶ 127.0.0.1:20888  Fanatec App
```

Key decisions:

1. **Forward first, process second.** Each received packet is forwarded unmodified on a dedicated socket *before* it is handed to recording/analysis, so a slow analysis step can never delay the consumers.
2. **Forwarding must never break recording.** Send failures only increment a `relay_errors` counter; the receive loop keeps going.
3. **No loops.** A target equal to RaceTele's own listen port is automatically excluded.
4. **Named, persistent targets (v0.3.1).** Targets are a user-editable list of {name, host, port, enabled} entries, with presets "SimHub (127.0.0.1:20778)" and "Fanatec App (127.0.0.1:20888)". Settings from v0.3.0 load unchanged.
5. **Assetto Corsa is not relayed** — it is read through shared memory, not UDP, so there is nothing to forward.

## Latency

Forwarding is a localhost UDP hop: on the order of a millisecond. Force feedback does **not** travel over this path (the wheel talks to the game directly), so the relay adds no perceptible input delay — it only feeds displays, haptics and analysis.

## Analysis side

Recorded laps feed per-car × per-track reference comparisons and a speed-dependent grip-envelope model, a_max(v) = a0 + c · v² — see the companion study: [f1-grip-envelope](https://github.com/kyujian0101-star/f1-grip-envelope).

## Status

Paid app (¥1,500, launching soon on BOOTH). This document is a design showcase; source code is not distributed.

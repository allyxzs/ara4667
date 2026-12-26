# Bench Tools Chronicler · ARA 4667

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4667/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4667/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Bench Tools Chronicler logo">

**bench tools chronicler with timeline, milestones, notes and retrospective.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

bench tools chronicler with timeline, milestones, notes and retrospective. The demo is offline and deterministic: same input, same output, every time.

- Write the build log while it is warm: what you wired, what smoked, and the fix you will thank yourself for next time.
- A bench is a system: light you can aim, power you can kill fast, and tools returned to their outline before the next project starts.
- Progress is information, not pressure: a slower week is data for the plan, and safety checks come before speed on the bench.
- Everything stays on this device: export a local JSON backup you control; nothing about your projects or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:46670> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Memories to record (bench setups)** = `30.0`
- **Already recorded** = `7.5`
- **Recorded per week** = `3.0`
- **Weeks of the retrospective** = `9.0`

Outputs:

- **Still to record**: `22.5`
- **Needed per week**: `2.5`
- **Projected recorded**: `30.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4667 demo
Bench Tools Chronicler
{"agent": "ara4667", "name": "Bench Tools Chronicler", "inputs": [30.0, 7.5, 3.0, 9.0], "result": [22.5, 2.5, 30.0, 25.0]}
$ ./bin/ara4667 calculate 30.0 7.5 3.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4667","port":46670}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your maker data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: low-voltage electronics only (battery and USB), no accounts and no tracking. Never work on household mains wiring yourself: that belongs to a licensed professional, and drone flying follows your local rules. A bench is a system: light you can aim, power you can kill fast, and tools returned to their outline before the next project starts.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (46xx · Robotics, Electronics & Maker Culture).

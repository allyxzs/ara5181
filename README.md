# Rhythm Games Organizer · ARA 5181

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5181/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5181/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Rhythm Games Organizer logo">

**rhythm games organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

rhythm games organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its folder: name saves, screenshots and references once, and setup stops eating the first half hour of play.
- Rhythm games reward ears before fingers: calibrate latency once, practice the chorus slowly, and let accuracy grow without chasing combo shame.
- Progress is information, not pressure: a slower play week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your saves, notes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:51810> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (rhythm tracks)** = `28.0`
- **Already organized** = `7.0`
- **Organized per week** = `2.0`
- **Weeks available** = `7.0`

Outputs:

- **Still to organize**: `21.0`
- **Needed per week**: `3.0`
- **Projected organized**: `21.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5181 demo
Rhythm Games Organizer
{"agent": "ara5181", "name": "Rhythm Games Organizer", "inputs": [28.0, 7.0, 2.0, 7.0], "result": [21.0, 3.0, 21.0, 25.0]}
$ ./bin/ara5181 calculate 28.0 7.0 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5181","port":51810}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. No betting and no real money: records, rankings and personal bests are play notes only. Protected game content only as brief reference; play and share only what you own or are licensed for. Rhythm games reward ears before fingers: calibrate latency once, practice the chorus slowly, and let accuracy grow without chasing combo shame.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (51xx · Video Games, Digital Worlds & Play).

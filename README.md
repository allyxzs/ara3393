# Codes & Ciphers Challenge Generator · ARA 3393

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Generates deterministic letter codes challenges with score, time budget and a seed target.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Generates deterministic letter codes challenges with score, time budget and a seed target. The demo is offline and deterministic: same input, same output, every time.

- Same seed, same challenge: fair rematches for everyone.
- Difficulty multiplies score, not just pride.
- Points per minute rewards calm speed, not panic.
- Change one seed digit and watch the target jump.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:33930> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Seed (any number)** = `7.0`
- **Difficulty (1-5)** = `3.0`
- **Questions** = `10.0`
- **Minutes per question** = `2.0`

Outputs:

- **Seed target**: `792.0`
- **Max score**: `300.0`
- **Time budget (min)**: `20.0`
- **Points per minute**: `15.0`

```console
$ ./bin/ara3393 demo
Codes & Ciphers Challenge Generator
{"agent": "ara3393", "name": "Codes & Ciphers Challenge Generator", "inputs": [7.0, 3.0, 10.0, 2.0], "result": [792.0, 300.0, 20.0, 15.0]}
$ ./bin/ara3393 calculate 7.0 3.0 10.0 2.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3393","port":33930}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

This is a playful learning aid: formulas are exact for the model shown (arithmetic steps, quadratic pattern fit, square/circle geometry), but real-world patterns can break the model. Probability here is for dice, coins and classroom play — never betting advice. Check surprising results by hand; that is where the learning is.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).

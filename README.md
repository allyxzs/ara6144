# Music Listening Curator · ARA 6144

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6144/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6144/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Music Listening Curator logo">

**Plan listening sessions and keep a local music diary.** Crystal, local-first, trilingual (EN/PT/ES). Family 61xx — Vacation, Leisure & Free Time; theme: Music & Listening; role: Curator. Unique `cards-row` interface in accent #fbbf24.

## What it does

Plan listening sessions and keep a local music diary. The demo is offline and deterministic: same input, same output, every time.

- One album listened start to finish beats ten shuffled tracks you barely hear.
- Note the song that found you this week; future you will thank present you.
- A listening ritual needs a place: same chair, same hour, phone in another room.
- Your taste history stays on this device: export a local JSON backup you control.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make build    # build bin/ara6144
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:61440> — EN by default, PT/ES in the selector (preference saved). GitHub Pages serves `index.html` from `main`/root with the same trilingual page.

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Listening sessions planned** = `40.0`
- **Sessions already enjoyed** = `14.0`
- **Sessions per week** = `2.0`
- **Weeks left** = `10.0`

Outputs:

- **Sessions left**: `26.0`
- **Needed per week**: `2.6`
- **Projected sessions**: `34.0`
- **Progress so far (%)**: `35.0`

```console
$ ./bin/ara6144 demo
Music Listening Curator
{"agent":"ara6144","name":"Music Listening Curator","inputs":[40.0, 14.0, 2.0, 10.0],"result":[26.0, 2.6, 34.0, 35.0]}
$ ./bin/ara6144 calculate 40.0 14.0 2.0 10.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara6144","port":61440}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers. Export/import are local JSON files you control.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your leisure notes never leave this machine.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It does not replace a qualified professional or emergency services and gives no personalized health or safety recommendation. In an emergency, call the emergency services.

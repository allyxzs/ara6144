# Curador de Escuta Musical · ARA 6144

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara6144/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara6144/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Curador de Escuta Musical logo">

**Planeje sessões de escuta e guarde um diário musical local.** Crystal, local-first, trilingual (EN/PT/ES). Family 61xx — Vacation, Leisure & Free Time; theme: Música & Escuta; role: Curador. Unique `cards-row` interface in accent #fbbf24.

## O que faz

Planeje sessões de escuta e guarde um diário musical local. The demo is offline and deterministic: same input, same output, every time.

- Um álbum ouvido do início ao fim vence dez faixas embaralhadas que você mal escuta.
- Anote a música que te encontrou esta semana; o você do futuro agradece.
- Um ritual de escuta pede um lugar: mesma cadeira, mesma hora, celular em outro cômodo.
- Seu histórico de gosto fica neste aparelho: exporte um backup JSON local sob seu controle.

![Screenshot](assets/print.png)

## Como rodar

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make build    # build bin/ara6144
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:61440> — EN by default, PT/ES in the selector (preference saved). GitHub Pages serves `index.html` from `main`/root with the same trilingual page.

## Exemplo real (demo determinística)

Inputs (see `exemplo/entrada.json`):

- **Sessões de escuta planejadas** = `40.0`
- **Sessões já aproveitadas** = `14.0`
- **Sessões por semana** = `2.0`
- **Semanas restantes** = `10.0`

Outputs:

- **Sessões restantes**: `26.0`
- **Necessário por semana**: `2.6`
- **Sessões projetadas**: `34.0`
- **Progresso até aqui (%)**: `35.0`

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

## Privacidade

Local-first and private: no account, no cloud, no telemetry, no external requests. Your leisure notes never leave this machine.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Não substitui profissional habilitado nem serviços de emergência e não dá recomendação personalizada de saúde ou segurança. Em emergência, ligue para os serviços de emergência.

# Cloud Print - entry file

A Google Cloud Print style service that Erik's MSP runs for its clients: a connector at each client site registers printers with the cloud, staff print from any device, and Erik manages every client's printers from one place. This repo holds both the workspace (context for agents) and the app.

## Where things live

| Folder | What it holds |
|---|---|
| `build/` | pipeline for designing and shipping the app, in stage order |
| `clients/` | one record per client: sites, printers, users, change log |
| `fleet/` | one card per printer model: app platform, firmware, rollback |
| `app/` | source code (cloud service, connector, portal) |
| `_shared/` | factory: principles, glossary, security baseline, MSP standards |
| `_templates/` | stamps: new work is a copy, not a blank page |
| `_tools/` | `links.py` checks links and inputs; `index.py` rebuilds `_index.md` files |

## Route by task

| If you are | Go to | Stop at |
|---|---|---|
| planning or building app features | [build/CONTEXT.md](build/CONTEXT.md) | the current stage's check |
| onboarding, changing or supporting a client | [clients/CONTEXT.md](clients/CONTEXT.md) | the client's `log.md` entry |
| touching a printer's firmware or on-printer apps | [fleet/CONTEXT.md](fleet/CONTEXT.md) | the model card's rollback section |
| writing app code | [app/CONTEXT.md](app/CONTEXT.md) | the ticket's test |
| unsure what a word means | [_shared/glossary.md](_shared/glossary.md) | |
| asked for status | `build/*/output/`, `clients/_index.md`, `fleet/models/_index.md` | report what exists |

## Rules

- Load only the contract for your task, its listed inputs, and nothing else.
- Nothing moves to the next stage until the last stage's check passes.
- Never write passwords, keys or tokens into this repo. They live in the secrets broker; records name the secret, never its value.
- Print jobs live in the app's database, never in folders: they are high-volume and real-time.
- After adding or changing records or model cards, run `python -I _tools/index.py clients fleet/models`, then `python -I _tools/links.py`.

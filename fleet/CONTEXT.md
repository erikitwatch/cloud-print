# Fleet - one card per printer model

## Inputs
- Reference (every run): `../_templates/printer-model.md`
- Reference (every run): `../_shared/security-baseline.md`
- Working (this run): the one model card you are working on

Do NOT load: client records except the ones listed under the card's "Used at".

## Process
1. New model: copy the template to `fleet/models/<make-model>.md` (kebab-case, e.g. `hp-m479fdw.md`).
2. Prefer the vendor app platform (HP Workpath, Xerox ConnectKey, Lexmark eSF, Ricoh SOP) over custom firmware.
3. Custom firmware only when: the printer is owned or the owner approved in writing, warranty and lease terms allow it, and the card has a tested rollback. Otherwise stop and tell Erik.
4. Run `python -I _tools/index.py fleet/models` from the repo root.

## Outputs
- `models/<make-model>.md`
- `models/_index.md` (generated)

## Check
No card moves past `status: unknown` without a tested rollback section. Erik approves any firmware change before it runs.

# Clients - one record per client

## Inputs
- Reference (every run): `../_templates/client/` (the stamp)
- Reference (every run): `../_shared/msp-standards.md`
- Working (this run): the one client folder you are working on

Do NOT load: other clients' folders, build outputs, app code.

## Process
1. New client: copy `_templates/client/` to `clients/<slug>/`, fill the frontmatter, set `status: prospect`.
2. Any change: edit the record, then add a dated line to its `log.md`.
3. Printers link to their model card in `../fleet/models/`; never repeat model facts here.
4. Run `python -I _tools/index.py clients` from the repo root.

## Outputs
- the client's files, updated
- `_index.md` (generated)

## Check
The client's `log.md` has today's line, and `python -I _tools/links.py` passes.

# 03_design - architecture and decisions

One job: choose how the release is built and record each real decision.

## Inputs
- Working (this run): `../02_spec/output/spec.md`
- Reference (every run): `../../_shared/security-baseline.md`
- Reference (every run): `../../_templates/adr.md`
- Reference (every run): `decisions/` (earlier ADRs; they stay valid until superseded)

Do NOT load: ticket files, client records, fleet cards unless the spec touches printer-side apps.

## Process
1. If an input is missing or empty, stop and say which.
2. Sketch components: cloud service, connector, portal, data store. Default proposal to test against: Cloudflare Workers for the cloud side, a small Windows service as the connector.
3. Write one ADR per decision that would be expensive to reverse, copied from the template into `decisions/`.
4. Walk the security baseline rule by rule.

## Outputs
- `design.md` -> `output/`
- new ADRs -> `decisions/NNN-slug.md`

## Check
Erik approves `design.md`. A model writes `output/check.md`: `pass` only if every security-baseline rule is addressed.

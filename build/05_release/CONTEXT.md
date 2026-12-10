# 05_release - ship with evidence

One job: ship the release and prove it works for the pilot client.

## Inputs
- Working (this run): `../04_tickets/output/tickets/`
- Reference (every run): `../../_shared/security-baseline.md`
- Reference (every run): `../../clients/section-22/CONTEXT.md` (pilot)

Do NOT load: 01-03 outputs unless a ticket links to them.

## Process
1. If an input is missing or empty, stop and say which.
2. Confirm every ticket is done and its test passed (CI link or manual note).
3. Write rollout steps and how to roll back.
4. Log the rollout in the pilot client's `log.md`.

## Outputs
- `release.md` -> `output/` (what shipped, test evidence, rollout, rollback)

## Check
CI green and the pilot client confirms a real job printed. Erik marks `release.md` `status: shipped`.

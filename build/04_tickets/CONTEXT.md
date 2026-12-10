# 04_tickets - cut testable tickets

One job: split the design into tickets small enough to build and test one at a time.

## Inputs
- Working (this run): `../02_spec/output/spec.md`
- Working (this run): `../03_design/output/design.md`
- Reference (every run): `../../_templates/ticket.md`

Do NOT load: app code, earlier releases' tickets.

## Process
1. If an input is missing or empty, stop and say which.
2. One ticket per observable change, copied from the template into `output/tickets/`.
3. Order them so the first one proves the path end to end (one printer, one job, pilot client).

## Outputs
- `tickets/T001-slug.md` ... -> `output/`

## Check
Every ticket names its test. Erik skims the list and reorders if needed.

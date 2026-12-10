# 02_spec - define this release

One job: say exactly what this release does for the target chore, and what it does not.

## Inputs
- Working (this run): `../01_problem/output/brief.md`
- Reference (every run): `../../_shared/product-principles.md`
- Reference (every run): `../../_shared/glossary.md`

Do NOT load: the design stage, app code, client records beyond what the brief names.

## Process
1. If an input is missing or empty, stop and say which.
2. Write user stories for operator and end user, in glossary terms.
3. List explicit non-goals.
4. Name the pilot client and what they must see working.

## Outputs
- `spec.md` -> `output/`

## Check
Erik approves `spec.md`. Each story must have a way to tell it works.

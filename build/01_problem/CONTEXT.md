# 01_problem - rank the slowest chores

One job: list what makes managing client printers slow or error-prone today, and rank it.

## Inputs
- Reference (every run): `../../_shared/product-principles.md`
- Reference (every run): `../../clients/_index.md`
- Working (this run): the operator's notes or answers, pasted into `output/notes.md`

Do NOT load: app code, fleet model cards, other stages.

## Process
1. If an input is missing or empty, stop and say which.
2. Interview the operator if `output/notes.md` is thin: what took longest last month, what broke, what got repeated per client.
3. Write each chore as: what happens, how often, minutes lost, which clients.
4. Rank by minutes lost per month. The top one or two become this release's target.

## Outputs
- `brief.md` -> `output/` (ranked chores, the chosen target, one paragraph why)

## Check
Erik reads `brief.md` and edits it in place. Nothing goes to 02 until he says it is right.

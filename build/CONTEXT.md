# Build - the app release pipeline

The flow: find the worst chore, spec the fix, design it, cut tickets, ship.

| Stage | Job |
|---|---|
| [01_problem](01_problem/CONTEXT.md) | rank slowest printer-management chores |
| [02_spec](02_spec/CONTEXT.md) | define what this release does |
| [03_design](03_design/CONTEXT.md) | architecture and recorded decisions |
| [04_tickets](04_tickets/CONTEXT.md) | cut spec into testable tickets |
| [05_release](05_release/CONTEXT.md) | ship with evidence, pilot confirms |

Factory: `../_shared/`. Product: each stage's `output/`.

Status is whatever exists: a stage is complete when its `output/` holds its artifact and any `check.md` there says pass. `.gitkeep` does not count. Starting the next release: move every `output/` into `_archive/release-<name>/` and begin at 01.

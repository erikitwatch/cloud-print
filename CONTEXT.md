# Cloud Print - how the workspace fits together

Three areas share one factory (`_shared/`) and nothing else.

| Area | Form | Repeating unit | Status lives in |
|---|---|---|---|
| `build/` | pipeline | one release of the app | each stage's `output/` and `check.md` |
| `clients/` | record library | one client | `status:` in each client's `CONTEXT.md` |
| `fleet/` | record library | one printer model | `status:` in each model card |

`app/` is product code, not workspace. It follows normal software layout once `build/03_design` picks the stack.

Factory (stable): `_shared/`. Product (changes per run or per client): `build/*/output/`, `clients/*/`, `fleet/models/`, `app/`.

Pilot client for the first release: [Section 22](clients/section-22/CONTEXT.md).

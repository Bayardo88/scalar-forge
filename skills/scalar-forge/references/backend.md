# The backend layer: data, figures and saves

Prism-v1 has a local Node backend (`apps/backend`) and shared rules (`apps/core`). It owns every derived figure and
every save, so a screen only shows and sends. Read Prism-v1 `docs/backend/README.md` (endpoints, versions, the write
model), `docs/backend/engine-notes.md` (the rules) and `docs/product/business-logic-layer.md` (the code map) before
building anything that shows a number or saves one.

## What a screen does

| The screen needs to… | Do this |
|---|---|
| Show a derived figure (equity, EV, ownership, MOIC, a margin…) | Read it through the repository: `useBackendQuery((repo) => repo.company.waterfall(id), [id])`, or `useBackendValuation(id)` for a valuation. Every figure is a `Value` |
| Show a `Value` | `v.kind === 'value'` → the number, formatted for display. Otherwise `ABSENCE_LABEL[v.absence]` ("—", "Not calculated", "N/A", "Draft"). **Never** turn an absent value into `0`, and never add a unit conversion that hides one |
| Know which date and version it is on | The context (`useValuationContext`); pass `{ measurement, financial, capTable }` to the repository read |
| Save an editor | `useEditor(init, { onSave: async (doc) => outcomeFromResult(await repo.capTables.saveSecurities(id, key, { revision, securities: doc })) })`. Saved only when the server acknowledges. List the server's `issues`. A `conflict` means offer Reload; never overwrite |
| Save as New Version | `repo.versions.clone(id, { kind, fromKey, name })`. The copy is independent of its source (P4) |
| Be read-only | `useBackend().readOnly` (the static demo, or a view-only role). Never fake a successful save in memory |
| Show the connection | `ConnectionBanner`: the last data stays on screen, with Retry and Switch to demo data |

The screen's own `data.ts` is the **fallback** for a company the backend has no data for (ABC Co, the Figma frame, keeps
no valuation and reads "Not calculated"). Do not add arithmetic to it; if a figure is missing, the backend should
supply it.

## Rules

- **No maths in a screen or a DS component (P6).** Percent-to-fraction and units-to-thousands are formatting, kept in the
  adapter (`backendData.ts`, `backendScenario.ts`), never a calculation on money.
- Amounts are full currency units; weights, probabilities and percentages are fractions; dates are ISO.
- The engine is illustrative until finance signs off. Do not present a figure as authoritative.
- Never copy private source material into the repo: no private endpoint names, constants or paths in code, fixtures, the
  snapshot or the docs. The snapshot is a publication surface.

## Adding a figure or a save

1. **Engine** (`apps/backend/src/engine`): a pure function returning `Value`s, with a test whose expected number is
   worked by hand or computed independently of the code under test (a published reference value, a sum, an identity).
2. **Service** (`apps/backend/src/services`): read stored inputs, check access with the shared rules (`can`), call the
   engine, return a `Result`. Derived values are never stored. A write quotes a `revision`, runs in one transaction,
   bumps the revision and leaves an audit row.
3. **Route** (`apps/backend/src/api/handler.ts`) and the DTO type in `apps/core/src/dto.ts`.
4. **Repository** (`apps/product/src/data`): the interface, then the HTTP, static (snapshot) and memory implementations.
   The static demo refuses every write.
5. **Snapshot**: add the read to `apps/backend/src/snapshot-cli.ts` so the Netlify demo serves it.
6. **Seed**: if the screen needs data, extend the deterministic generator (`apps/backend/src/seed`) so no table is empty,
   and add an invariant test over all 200 companies. A schema change bumps `SCHEMA_VERSION` (the server then asks for
   `npm run backend:reset`).
7. Docs: `docs/backend/README.md` (endpoint) and the acceptance cases in `docs/backend/seam-inventory.md`.

## Running and checking

```bash
npm run dev:full          # builds, then the API (127.0.0.1:4200) and the UI (:4178, /api proxied)
npm run backend:reset     # drop and reseed the database (needed after a schema change)
npm run demo:static       # static-demo/: the read-only folder the Netlify demo deploys (no API needed)
npm run verify:product    # build, core + backend + product tests, the snapshot, token / table / product-logic lints
```

`?principal=auditor` before the `#` switches the demo role (a local switch, not sign-in). Check a backend screen three
ways: against the API, with the API stopped (banner, last data, Retry), and in the static demo (read-only banner).
Backend needs Node 24 or newer.

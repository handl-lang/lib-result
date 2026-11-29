# lib-result

`result` — Result type for Handl (pure handl).

## Layout

| path | role |
| --- | --- |
| `src/index.hnl` | the library |
| `src/result.test.hnl` | the .hnl test suite |
| `pkg.hnl` | package manifest — `modules: ["result"]` |
| `scripts/hnl-gate.sh`, `workflows/gate.yaml` | the gate / bupha entry |

## Contract

- Pure `.hnl` Result type (ok/err records); no Rust crate. `lib-test`
  assertion helpers return this shape.
- Canonical error handling (P-014): `Result<T,E>` is THE mechanism for
  expected/recoverable failures; `error.raise` is reserved for defects
  and contract violations; `error.try` is the sanctioned bridge.
- API: ctors `ok`/`err` (the only mints); predicates `is_ok`/`is_err`;
  transforms `map`/`map_err`/`and_then`/`or_else`; extraction
  `unwrap`/`or_raise` (raise the `err` payload — the `?`-boundary),
  `unwrap_or`/`unwrap_or_else`; interop `from_tag` (legacy
  `{"__tag__": "ok"|"err"}` records from `ffi.load`/`ffi.sym` →
  canonical `__ctor__`).
- Combinators destructure via `is_ok`/`is_err` + the private `pay`
  payload accessor (`while`-coerced to `type.unknown` for the
  checker), NOT `match … { ok(v): … }` — ctor-pattern binders only
  resolve on statically-known scrutinees. Field access also makes them
  encoding-agnostic (canonical `__ctor__` AND legacy `__tag__`).

## Verification

```bash
HNL=../host-cli/target/debug/hnl scripts/hnl-gate.sh
```

## License

MIT.

<!-- myco:agent-awareness -->

## Agent awareness

- Session start / any work discussion: run `myco status --prompt`
  before proposing next steps — know the board first.
- User describes new work → offer to capture it (`myco todo add`,
  `issue new`, `proposal new`). Don't wait to be asked.
- Picking up a task: `myco resume <ID>` is the briefing.
- Wrapping up: `myco handoff <ID>` anything resumable; keep statuses
  honest (claimed → in-progress → blocked/done).

<!-- /myco:agent-awareness -->

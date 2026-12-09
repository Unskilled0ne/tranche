> **Moved.** This guard is now `tranche` in [appsec-gates](https://github.com/Unskilled0ne/appsec-gates), alongside the other application-security guards and an AST scanner. This repository is archived.

# tranche

**Client-controlled page sizes clamped to a safe bound — unbounded resource use proven blocked both ways in CI.**

An endpoint that trusts a client-supplied `limit`/`page_size` lets one request
ask for everything: `?limit=10000000` dumps the whole table and hammers the
database (OWASP API4: Unrestricted Resource Consumption). Negative or
non-numeric values cause their own surprises. `tranche` shows the dump
**happening** with a naive slice, then shows the clamp bounding every value — on
every push.

```
page_unsafe(items, limit=10_000_000)              ─► returns all 1000 rows    → DUMP (the risk)
page_safe(  items, limit=10_000_000, max=100)     ─► returns 100 rows          → clamped
clamp_limit(-1 / 0 / "abc" / None / "")           ─► default (20)              → invalid → default
page_safe(  items, limit=25)                       ─► returns 25 rows           → honoured
clamp_limit(100) / clamp_limit(101) (max=100)      ─► 100 / 100                 → capped at max
```

## How it works

[`tranche.py`](tranche.py):

- **`clamp_limit(raw, default, max_limit)`** — coerces the parameter to an int
  and clamps it into `[1, max_limit]`; a missing, non-numeric, zero or negative
  value falls back to `default`. This is the whole control: the server decides
  the ceiling, not the client.
- **`page_safe(items, raw, …)`** — returns a slice sized by `clamp_limit`.
- **`page_unsafe`** — slices by the raw client value, included only to
  demonstrate the abuse in the tests.

## Run it

Requires Docker.

```bash
bash tests/run_limit.sh
```

Expected tail:

```
 tranche pagination limit: 11 passed, 0 failed
```

## Layout

```
tranche.py            clamp_limit + page_safe (bounded) + page_unsafe (the demo)
tests/test_tranche.py the two-way proof (dump demonstrated, then clamped; invalid→default; valid honoured)
tests/run_limit.sh    runs it in a pinned Python image
.github/workflows/    CI: the pagination-limit proof + shellcheck
```

## Limits (what this does and does not prove)

- **Clamp, don't 400 (usually).** Returning `max_limit` is friendlier than
  rejecting; some APIs prefer a `400` for an over-limit value. Either is fine —
  the rule is that the client never sets an unbounded size.
- **Page size is one dimension of cost.** Also bound total offset/deep
  pagination (prefer cursor pagination), the number of expensive fields
  requested, and overall request rate (see the companion `weir` rate-limit repo).
- **Set the ceiling from the query's cost.** A cheap list can allow a larger
  `max_limit` than a join-heavy or fan-out query; pick limits per endpoint, not
  one global number, and keep defaults small.
- **`page_unsafe` is a teaching device** that must never ship.

## License

MIT — see [LICENSE](LICENSE).

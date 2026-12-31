# Backtests

Prepare historical data, run a compiled strategy against it once, poll the result, and plot the
equity curve. For running the *same* strategy across a parameter grid instead, see
[`docs/backtest_sweep.md`](backtest_sweep.md).

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/backtest/{exchangeId}/{type}/prepare` | Prepare a dataset |
| `GET` | `/backtest/{exchangeId}/{type}/prepare/{jobId}` | Poll prepare status |
| `POST` | `/backtest/{exchangeId}/{type}/execute` | Run a strategy against a prepared dataset |
| `GET` | `/backtest/{exchangeId}/{type}/execute/{jobId}` | Poll the execution result |
| `DELETE` | `/backtest/{exchangeId}/{type}/execute/{jobId}` | Cancel a running execution |
| `GET` | `/backtests` | [List](#listing-your-backtests-and-sweeps) your backtests, sweeps and sweep groups |

`{type}` is the [`DataSourceType`](../openapi.yaml): `ticker`, `kline` or `funding`.

## Where a job's status lives

The three job-polling endpoints answer "is it done, did it fail" at different places, because each
returns its own result type. The status itself is the same [`JobState`](#response--preparejobstate)
vocabulary (`New`, `Started`, `Completed`, `Aborted`, `Failed`) in all three:

| Poll | Read the status at | Notes |
|---|---|---|
| `GET .../prepare/{jobId}` | `status` | flat: the response is a `PrepareJobState`, a `JobState` with the coverage summary beside it |
| `GET .../execute/{jobId}` | `state.status` | nested: the response is a `BacktestJobResult`, `{state, results}`; a `202` with an empty body means it is not readable yet |
| `GET .../executeSweep/{requestId}/{sweepId}` | `state.status` | the sweep also carries its own top-level `status`, but in a different vocabulary (`RUNNING`, `COMPLETED`, `PARTIAL`, `CANCELLED`); read `state` for the terms of the other two |

A poller that serves all three reads the nested status when there is a `state` and the flat one when there is not (in Python):

```python
status = resp["state"]["status"] if "state" in resp else resp["status"]
```

Every `200` of `execute` and of `executeSweep` carries `state`, so the top-level `status` of a sweep is never the one
read, whatever its vocabulary. A `202` has an empty body and neither: it means ask again, so test for it before this.

## Data sources

| `{type}` | Prepare | Execute | Sweep |
|---|---|---|---|
| `ticker` | yes | yes | yes |
| `kline` | yes | yes | yes |
| `funding` | yes | no | no |

A `funding` request to `execute` or `executeSweep` is rejected with `400` before anything is
queued, and the message names what can be run: `funding data can be prepared but not executed yet.
Sources that can be executed: ticker, kline`.

### Kline: you choose the bar width

A kline run reads bars of exactly the `cadence` you prepared at — from the finest your plan includes
(the default) up to `1q`, the same labels as for tickers (`5s`, `3m`, `8h`, `1w` among them) — whatever
the strategy itself might suggest. The same strategy can therefore be run at several cadences by preparing the range once per
cadence. A label that is not a whole number of seconds is `400` at prepare.

`1w` and `1q` bars open on a Monday at 00:00 UTC, wherever the platform builds them: a run over an exchange
or over your own data, and a candle import. A `1w` bar covers the week an exchange's weekly candle covers;
`1q` is 13 of those weeks (91 days), not a calendar quarter.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/kline/prepare \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"instrument":"BTC/USDT","from":"2026-03-14T10:00:00Z","to":"2026-03-14T16:00:00Z","cadence":"5m"}'
# → 202 {"jobId": "5ikYAMIO...", "cadence": "5m"}

curl -X POST https://api.qtsurfer.net/v1/backtest/binance/kline/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6"}'
```

### Kline over your own data

With `exchangeId: user`, a `kline` run reads the bars of a dataset whose `type` is `klines`: its rows
are the bars, at the dataset's own cadence unless you prepare at a coarser exact multiple of it. That
includes a file you uploaded, if it holds candles (`open`, `high`, `low` and `close` on every row and
no order book): its `type` is read from the data when it has been ingested, see [What `type`
is](datasets.md#what-type-is). A dataset of `type` `ticker` has no bars to give, so its `kline`
prepare is `400`, naming the dataset's type; the same dataset prepared as `ticker` runs as always.
See [which datasets run under which `{type}`](datasets.md#which-datasets-run-under-which-type).

## Preparing data

`POST .../prepare`

Enqueues a prepare task over a date range and returns a `jobId` immediately; poll the `GET`
below for completion. Same params → same `jobId` (idempotent) — repeated calls reuse the
existing job instead of enqueueing duplicate work.

### Request body — `PrepareRequest`

Two shapes, chosen by the `exchangeId` path segment:

| Field | Type | Notes |
|---|---|---|
| `from`, `to` | string | required. ISO-8601, ISO date, or basic ISO date (`2024-12-14T23:59:59Z`, `2024-12-14`, `20241214`) |
| `instrument` | string | required **unless** `exchangeId` is the reserved value `user` |
| `datasetId` | string | **only** for `exchangeId: user` — a dataset from `POST /datasets`, in place of `instrument` |
| `datasetVersionId` | string | **only** for `exchangeId: user`, optional — pins a past version instead of the dataset's current one |
| `cadence` | string | optional. Managed exchange, `ticker` or `funding`: one of `1s`, `5s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `8h`, `12h`, `1d`, `1w`, `1q` — default the finest your plan includes ([Cadences by plan](#cadences-by-plan)). Managed exchange, `kline`: the same labels — same default; any other label is `400`, and one your plan does not include is `402`. `exchangeId: user`: default is the dataset version's own discovered cadence, served as-is; any cadence equal to or coarser than it and an exact multiple of it is accepted, even outside that list (e.g. `15s`), and an `rt` dataset resamples to any fixed cadence. Finer than the source, or not an exact multiple of it, is `400` |

`exchangeId: user` is reserved for your own uploaded data — see
[`docs/datasets.md`](datasets.md).

### Cadences by plan

The data the platform keeps for an exchange is prepared, and imported (see
[`docs/datasets.md`](datasets.md)), at the cadences your plan includes. **This table is the one
place that lists them;** the rest of the contract refers to it.

| Plan | Cadences | Default |
|---|---|---|
| free | `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h` | `3m` |
| basic | those, and `8h`, `12h`, `1d` | `3m` |
| pro | those, and `1m`, `1w` | `1m` |
| elite | those, and `1s`, `5s`, `1q`, and the native rate of a source | `1s` |

A plan includes a set, not "everything coarser than the finest": `1d` is not on a free plan. A request
that names no `cadence` gets the plan's default, its finest cadence, and the `202` says which
(`{"jobId": "…", "cadence": "3m"}`). Naming one your plan does not include is `402`, and the message
names it and what the plan includes. The native rate of a source (the per-trade swaps of a pool, the
finest cadence a range of an exchange holds) is only for the plans whose row says so: an import of it
that names no cadence is given that, not the default ([`docs/datasets.md`](datasets.md)).

Your own data is not held to this table: a dataset you uploaded is prepared (`exchangeId: user`) at its
own cadence, or any coarser exact multiple of it, whatever the plan.

### Example

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/prepare \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"instrument":"BTC/USDT","from":"2026-03-14","to":"2026-03-15"}'
# → 202 {"jobId": "5ikYAMIO...", "cadence": "3m"}   (a free plan: no cadence named, so its finest)
```

Errors: `400` invalid request, `from` older than the lookback window, `to` in the future, a `kline`
`cadence` that isn't a kline cadence, or (for
`exchangeId: user`) the dataset's upload hasn't finished ingesting / `cadence` finer than the
dataset's discovered cadence / a `kline` prepare over a dataset that isn't `klines` / range exceeds
your tier's limit · `402` `cadence` is not one of your plan's ([Cadences by plan](#cadences-by-plan)) —
doesn't apply to `exchangeId: user` · `404` exchange/type not found, or
(for `exchangeId: user`) `datasetId`/`datasetVersionId` doesn't exist or isn't yours · `429` global
platform at capacity or too many active backtests — doesn't apply to `exchangeId: user`, which reads
an already-ingested file rather than using platform capacity.

## Polling prepare status

`GET .../prepare/{jobId}`

A single-instrument prepare is always terminal (`status: Completed`) — decide from
`coverageRatio` (e.g. execute once it clears a chosen threshold; against an `rt` dataset, which
has no ratio, from `dataFrom`/`dataTo`) rather than polling for missing
hours that may never arrive. A missing hour usually means low activity, not missing data.

### Response — `PrepareJobState`

The `JobState` shape (`contextId`, `status`, `statusDetail`, `size`, `completed`, `startTime`,
`endTime`) plus a coverage summary. **Two coverage shapes**, by exchange vs. dataset:

| Field | Notes |
|---|---|
| `dataFrom`, `dataTo` | available data range. Present either way |
| `coverageRatio` | `0`–`1`. Managed exchange: `hoursWithData / totalHours`. Dataset (`exchangeId: user`): `rows / expectedStepsAtCadence` over the dataset version's own range, echoing what ingest computed once. **Absent for an `rt` dataset** — no fixed step, so no expected row count |
| `totalHours`, `hoursWithData` | managed exchange only — absent for a dataset-backed prepare |
| `hoursWithoutData` | managed exchange only — one entry per empty hour: `{hour, expected, rationale}`. `rationale` is `pending_conversion` (re-poll may fill it), `low_activity`, or `unknown` |
| `cadence`, `gaps`, `largestGapSteps` | dataset-backed only — the dataset version's own discovered cadence (a fixed grid or `rt`, see [`docs/datasets.md`](datasets.md)), and its gap count/size at that cadence. `gaps`/`largestGapSteps` are `0` for `rt` |

### Example

```bash
curl https://api.qtsurfer.net/v1/backtest/binance/ticker/prepare/$PREPARE_JOB_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "contextId": "ctx_0bjmoxd4vahkgc0hnvdldh",
  "status": "Completed",
  "size": 0,
  "completed": 24,
  "startTime": "2026-04-14T15:00:00Z",
  "endTime": "2026-04-14T15:00:01Z",
  "dataFrom": "2026-04-14T13:00:00Z",
  "dataTo": "2026-04-14T15:30:05Z",
  "coverageRatio": 0.994,
  "totalHours": 168,
  "hoursWithData": 167,
  "hoursWithoutData": [
    {"hour": "2026-04-14T02:00:00Z", "expected": 0, "rationale": "low_activity"}
  ]
}
```

## Executing a backtest

`POST .../execute`

Runs the strategy identified by `strategyId` over the data from `prepareJobId`; instrument and
date range are recovered from the prepare job, not sent again. Works unchanged for a
dataset-backed prepare. Same `(prepareJobId, strategyId, storeSignals, equityCurve, baseConfig,
params, offset, attachDelay, attachContext)` → same `jobId` (idempotent) while the platform computes it with the same engine; after an
engine upgrade it is a new job, computed again. Two different `params` vectors over one prepare are
two different jobs, and `9` and `9.0` are the same one. An [`attachContext`](#notice-data-in-a-backtest), when you send
one, is part of the job too, and a request without it has the `jobId` it always had.

**A backtest runs over one instrument**: the one the prepare named, or the dataset's own. The strategy
is fed that instrument's ticks and no other: `getInstruments()` lists only it, so another instrument
the strategy accepts never ticks and has no indicators. A strategy that trades only some other
instrument still ends `Completed`, not as an error, with no trades and no metrics. A strategy whose
logic spans several instruments, reading the others' indicators or a triangular arbitrage with a leg
on each pair, cannot be backtested the way it runs live. A live run is different: its source takes
several instruments.

Optionally takes `params`: strategy properties for this one run, applied without recompiling.
Use this to re-run a sweep row as an ordinary backtest result with a chosen parameter vector — for
example, when you need the plain-backtest result alongside a sweep curve (see
[`docs/backtest_sweep.md`](backtest_sweep.md)). Compile the strategy once, call this endpoint N
times with different `params`, and each response includes the curve under the same conditions as
any other plain backtest. This is an independent execution rather than a replay of the sweep trial,
but the two paths are pinned to agree on every leaderboard metric for the same vector. Treat a
difference as a bug worth reporting, not as expected behaviour. That holds for a sweep submitted
with an [`emulator`](backtest_sweep.md#execution-emulator) too: send the same `baseConfig.emulator`
and the row is reproduced.

Optionally takes `baseConfig`: capital/fee/position-size overrides, the same
[`SweepBaseConfig`](backtest_sweep.md#baseconfig--sweepbaseconfig) shape `executeSweep` accepts —
send the same object to either endpoint. This endpoint has one effective fee rate rather than a
sweep's independent buy/sell legs: a `baseConfig` that resolves to different buy/sell rates, or
sets a non-default `feeLeg`, is rejected with `400` instead of silently collapsed to one side. Omit
it to run at the platform defaults (`initialFunding: 100`, `feeRate: 0.001`). An
[`emulator`](backtest_sweep.md#execution-emulator) in `baseConfig` chooses how the orders of the run
are filled, the same object a sweep takes, and the result returns it with every default filled in.
With `amm`, or `auto` on a DEX, the pool sets the fees: leave `feeRate`, `buyFeeRate`, `sellFeeRate` and `feeLeg` out.
`feeRate` at its default and `feeLeg` as `RECEIVED` or `QUOTE` are accepted and have no effect, which is what lets the same
`baseConfig` go to `execute` and to `executeSweep`; any `buyFeeRate` or `sellFeeRate`, any other `feeRate` and `feeLeg: BASE`
are `400`.

```json
"baseConfig": {"initialFunding": 1, "emulator": {"kind": "amm", "params": {"pool": "pumpCurve"}}}
```

`initialFunding` can also be [an amount per quote currency](backtest_sweep.md#funds-by-currency), and the run
takes the one of its instrument.

The account starts with `initialFunding` and nothing else enters or leaves it during the run: there are no deposits and no
withdrawals, so a plan that adds money every month cannot be represented. Funding the whole plan from the start measures
something else, an account funded once.

Orders that rest at the venue (a limit order, a stop, a market order an emulator lands on a later
data point) are filled against the data that follows, as in a sweep.

### A strategy can end its backtest early

A strategy that asks to leave its source with `detach` ([QTScript](qtscript.md#a-strategy-that-leaves-a-source), [Java](strategy_coding.md#attaching-and-detaching-a-source))
stops the backtest there: the data after that point is not read, `onDetach` is told `STRATEGY`, and the job ends `Completed` with the results of
what the strategy read. Its `state.completed` is the number of data points the strategy was given, below `state.size`: a run that ends this way is
not partial and not failed. A backtest reads one instrument, so detaching it ends the run. A strategy that never detaches reads the whole range,
as before. A strategy for a pump and its dump can take its profit, detach, and cost a backtest only what it read.

An order the strategy left at the venue is not taken back by a detach: a sell placed in the same
data point as the `detach`, or an order an emulator lands on a later point, still fills, and the run
goes on reading, for the venue only, until nothing is pending. The strategy is not given those points
and they do not count in `state.completed`. Whatever a run leaves open at the end of its data (a
position, an order still resting) is reported as the notice `strategy.left-open-at-end`; nothing is
filled that the data did not fill.

The orders the simulated venue refused (an `amm` buy at a price the pool does not admit, for one) are reported as the notice
`strategy.orders-refused`, with how many and why. A run whose only entry was refused would otherwise read like one that chose not to
trade.

### Attaching late, as live does

Live, a strategy attaches when a notice arrives (a listing, a new token a signal provider vouches
for), and the notice arrives after the instrument was born. Replayed from its first row, a capture
that starts at the birth shows the strategy a start it never sees live. `offset` and `attachDelay`
move the attach to where live puts it:

- `offset` is when the notice arrives: a duration after the first data point of the prepared range
  (`10m`, `1h30m`), or an ISO-8601 date-time (`2026-12-17T10:42:30Z`, UTC when no zone is given)
  when you know the instant.
- `attachDelay` is the time from the notice to the first data point the strategy sees, `0s` by
  default.

They add up. The strategy sees nothing before the first data point at or after
`first data point + offset + attachDelay` (`offset + attachDelay` for a date-time): `onAttach` runs on
that point, with its time as the clock, and the data before it is neither given to the strategy nor
shown to the simulated venue. A bar is delivered whole: the first bar is the first that opens at or
after that instant, never one already open. The equity curve starts there too.

A duration is numbers each followed by a unit (`d`, `h`, `m`, `s`, `ms`), the units from largest to
smallest and each at most once, with no spaces: `500ms`, `1000s`, `90m`, `1h30m`, `2d`, at most `30d`.
`90m` and `1h30m` are the same request. A date without a time is not taken.

A date-time before the data starts (the prepared range, narrowed to a dataset's own span) is `400`, and
so is a late attach past the end of the range. One the range cannot rule out but the data does (a
capture that ends before its range) fails the job, saying where the attach fell and where the data
ended: never a run of no trades that reads like a strategy that chose not to trade.

The result says where the run attached: `offset` and `attachDelay` in one spelling, and `attachedAt`,
the instant the attach resolved to in epoch milliseconds.

A capture of a token from its first second, with a provider that vouches for tokens 6 to 14 minutes after
their birth, is run once at each end of that window: the strategy has to survive the late one.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/user/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","offset":"14m","attachDelay":"2s"}'
# → 202 {"jobId": "3hTq0Lm2..."}
# results: {..., "offset": "14m", "attachDelay": "2s", "attachedAt": 1765967042000}
```

### Notice data in a backtest

Live, a notice can carry `data`: what its provider sends with the alert, such as a score, which the strategy reads in
`onAttach` ([What the strategy reads from a notice](signals.md#what-the-strategy-reads-from-a-notice)). A backtest has
no notice, so it takes the same data from its request. `attachContext` is a flat map from a key to a text, a number or a
boolean, and the strategy reads it in `onAttach` through the accessors it reads a notice's `data` with: `getData`, `hasData`, `getDataCount` and
`getDataKey` in Java ([Notice data in a backtest or a sweep](strategy_coding.md#notice-data-in-a-backtest-or-a-sweep)),
`$context.getData(...)` and its three siblings in QTScript ([the same, in QTScript](qtscript.md#notice-data-in-a-backtest-or-a-sweep)).
That is how a strategy that gates on what a provider says, such as `risk.score`, is tried over a capture: once with the
score the provider would have sent, once with another, once without.

- **The limits are those of a notice's `data`.** Up to 32 entries; each key starting with a letter and made of letters of
  either case, digits and `_`, with parts separated by `.` (`risk.score`, `delaySec`), up to 64 characters, kept in the case
  it was sent in (two keys that differ only in case, such as `delaySec` and `delaysec`, are `400`); each value a text, a number or
  a boolean, of 1 to 256 characters once written as text. A map outside any limit is `400`: the message says what is wrong, and
  nothing is created.
- **The strategy reads text, and the answer returns text.** `72` and `72.0` are `"72"`, `true` is `"true"`: see
  [The values of `data`](signals.md#the-values-of-data). So `72` and `"72"` are the same job.
- **`{}` and `null` are the same as leaving it out.** The strategy reads no data, the `jobId` is the one the request would
  have without the field, and the result has no `attachContext`.
- **Only what you send changes.** The other fields of the context the strategy is given (`getId()`, `getExchange()`,
  `getSegment()`, its instrument) are what a backtest gives it today, with or without `attachContext`.
- **It is part of the job.** The same request with another `attachContext` is another job, and the same entries in another
  order are the same one. A request without `attachContext` keeps the `jobId` it had before the field existed.
- **It works with a late attach.** `onAttach` runs, with the data, on the data point where the strategy attaches.
- **The result says what the strategy was given.** `attachContext` comes back in the result, every value as text, and is absent when the
  request carried none.

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/user/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","attachContext":{"risk.score":72}}'
# → 202 {"jobId": "6dRw2Zk8..."}
# results: {..., "attachContext": {"risk.score": "72"}}
```

A [sweep](backtest_sweep.md#notice-data-in-a-sweep) takes the same field.

### Request body

| Field | Type | Notes |
|---|---|---|
| `prepareJobId` | string | required — must be a `Completed` prepare job |
| `strategyId` | string | required |
| `storeSignals` | boolean | default `false`. When `true`, the emitted signals are stored and the result gains `signalsUrl`/`signalsId` |
| `equityCurve` | [`EquityCurveOptions`](equity_curves.md#plain-backtests-choose-the-transform-on-submit) | optional — reshape the curve baked into `results.equityCurve` |
| `baseConfig` | [`SweepBaseConfig`](backtest_sweep.md#baseconfig--sweepbaseconfig) | optional — capital/fee/position-size overrides, same shape `executeSweep` accepts. One effective fee rate: a value implying asymmetric buy/sell fees, or a non-default `feeLeg`, is `400` |
| `params` | object | optional, at most 64 entries. Flat map of strategy property name → scalar (number, string or boolean). Keys are the `name` declared on `@StrategyProperty` (not necessarily the Java field it annotates) — `GET`/`POST /strategy` returns `declaredProperties` for the valid names. An unknown key fails the job rather than silently running at defaults. Omit a key to leave it at its default; `null` is not a value. Arrays are rejected — a list is a sweep axis, this endpoint runs exactly one vector. `strategyId`, `storeSignals`, `equityCurve`, `backtestEnabled`, `backtestFakeExecution` are reserved (they configure the job, not the strategy) |
| `offset` | string | optional — attach late: a duration after the first data point (`10m`, `1h30m`) or an ISO-8601 date-time. See [attaching late](#attaching-late-as-live-does) |
| `attachDelay` | string | optional, default `0s` — a duration from the notice to the first data point; adds to `offset` |
| `attachContext` | object | optional — data the strategy reads in `onAttach`, as it reads a notice's `data` live: up to 32 entries, keys such as `risk.score` or `delaySec` (at most 64 characters, case kept as sent), values that are a text, a number or a boolean. `{}` or `null` is the same as leaving it out. See [notice data in a backtest](#notice-data-in-a-backtest) |

### Example

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6"}'
# → 202 {"jobId": "4GmNN0i9..."}
```

Re-running a sweep leaderboard row for its curve, with `params`:

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","params":{"ema.fast.period":9,"ema.slow.period":21}}'
# → 202 {"jobId": "9k2LpQi7..."}
```

With a `baseConfig` override (capital and position size, instead of the platform defaults):

```bash
curl -X POST https://api.qtsurfer.net/v1/backtest/binance/ticker/execute \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"prepareJobId":"5ikYAMIO...","strategyId":"2ul144qe9tlwzu5anhwvc6","baseConfig":{"initialFunding":1000,"entryPct":10}}'
# → 202 {"jobId": "7pQx91Ab..."}
```

Errors: `400` invalid request, an `attachContext` outside its limits, or a `type` that can't be executed yet (`funding`) · `404` prepare job
not found or expired · `402` the strategy uses the pro indicators and your plan does not include them, see
[the pro indicators and your plan](qtscript.md#the-pro-indicators-and-your-plan) · `409` the strategy, as it was
compiled, no longer works with the current version of the platform (a release removed something it calls): nothing is
enqueued; register the strategy again and submit again · `429` rate limited.

## Polling the result

`GET .../execute/{jobId}`

A `202` (empty body, `{}`) means the result isn't readable yet — keep polling under your existing
timeout, and never treat it as terminal. It's returned both while the job is still running *and*
when a terminal job's stored result couldn't be read back, so a poll loop should key off `200`
plus `state.status`, not off "not 202 anymore".

### Response — `BacktestJobResult`

`state` ([`JobState`](#response--preparejobstate)) plus `results` (`ResultMap`):

| Field | Notes |
|---|---|
| `hostName`, `iops`, `strategyId`, `instrument` | always present. `strategyId` here is the **execution context id** (`strategy:<user>:<strategyId>`) — take the segment after the last `:` to get back the id you compiled with |
| `pnlTotal`, `pnlTotalPercent`, `totalTrades`, `winRate`, `sharpeRatio`, `sortinoRatio`, `cagr`, `maxDrawdown`, `maxDrawdownPercent` | yield metrics — present once the strategy emitted at least one trade |
| `grossProfit`, `grossLoss`, `averageWin`, `averageLoss`, `payoffRatio`, `profitFactor`, `expectancy`, `recoveryFactor` | trade outcome — present under the same condition. A trade above zero is a win; any other trade, a trade of zero included, is a loss. `grossLoss` is a positive amount. `profitFactor` = `grossProfit` / `grossLoss`, `payoffRatio` = `averageWin` / `averageLoss`, `expectancy` = average PnL per trade, `recoveryFactor` = `pnlTotal` / `maxDrawdown`. A ratio that cannot be defined (no win, no loss, nothing lost, an equity that never fell) is absent, never 0 |
| `equityCurve` | [`EquityCurveResult`](equity_curves.md) — present under the same condition as the yield metrics |
| `emulator` | the [execution emulator](backtest_sweep.md#execution-emulator) the run traded on, with every default filled in. Absent when the request named none |
| `params` | the strategy properties this run was given, echoed back as sent. Absent when the request carried none — its presence is what distinguishes a parameterised run from one at the declared defaults |
| `attachContext` | the [notice data](#notice-data-in-a-backtest) the strategy was given in `onAttach`, every value as text. Absent when the request carried none |
| `runInfo` | what produced the result: the versions, the emulator, the funding and fees, the instant of the first data point and a fingerprint of the configuration, see [Run info](#run-info) |
| `notices` | diagnostics the engine raised, each `{level, code, message, provenance: execute}`. **Absent means nothing was raised** — the one surface where silence is a real answer. Raised on failed/aborted runs too, and those are the most worth reading: a run with no trades often says why here |
| `noticesTruncated` | how many notices were dropped past the cap of 50; absent when none were |
| `signalCount`, `signalsId`, `signalsUrl`, `signalsUpload`, `signalsUploadedAt`, `signalsUploadReason` | only when the request set `storeSignals: true`. `signalsUpload` is `Done` \| `Failed` \| `Skipped`; `signalsUrl` is a Parquet file with **every** emitted signal (indicator values, markers) — the full detail behind the summary `equityCurve` |

### Example

```bash
curl https://api.qtsurfer.net/v1/backtest/binance/ticker/execute/$EXECUTE_JOB_ID \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "state": {"status": "Completed", "completed": 85058},
  "results": {
    "pnlTotal": 42.75, "pnlTotalPercent": 42.75, "totalTrades": 156, "winRate": 0.5833,
    "sharpeRatio": 1.245, "sortinoRatio": 1.872, "cagr": 0.1534,
    "maxDrawdown": 12.50, "maxDrawdownPercent": 8.75,
    "grossProfit": 118.25, "grossLoss": 75.50, "averageWin": 1.2995, "averageLoss": 1.1615,
    "payoffRatio": 1.1188, "profitFactor": 1.5662, "expectancy": 0.2740, "recoveryFactor": 3.42,
    "iops": 123956.53,
    "equityCurve": {
      "points": [
        {"timestamp": 1700000000000, "equity": 100.0},
        {"timestamp": 1700000060000, "equity": 142.86},
        {"timestamp": 1700000120000, "equity": 130.36},
        {"timestamp": 1700000180000, "equity": 142.75}
      ],
      "meta": {
        "inputPointCount": 4, "outputPointCount": 4,
        "resampled": false, "differential": false, "outMode": "ARRAY"
      }
    }
  }
}
```

Errors: `400` invalid request · `404` execution job not found.

### Run info

`runInfo` says what produced the result, so two results can be told apart, or told to be the same, without keeping the
request next to them. A field that does not apply is left out; none is ever `null`.

| Field | Notes |
|---|---|
| `engineVersions` | the versions of the engine that ran the strategy, always a list with each version once. One entry for a backtest |
| `apiVersion` | the version of the API that accepted the request |
| `contractVersion` | the version of this contract that the API implemented when it accepted the request |
| `emulator` | the [execution emulator](backtest_sweep.md#execution-emulator) the run traded on. Always there: `{"kind": "classic"}` when the request named none, which is the default execution. The top-level `emulator` is the same object and is absent when the request named none |
| `economy` | the funding and fees the run used, every default filled in: `funding` (in the quote currency of the instrument, as `initialFunding` is), `buyFee`, `sellFee`, `feeLeg` and `entryPct` (`100` when the request set none, which locks everything that is free). The fees are the ones charged. With the `classic` emulator (which `auto` with `venue: cex` stands for) and its default `feeModel`, `fixed`, they are its own `buyFeeRate` and `sellFeeRate` when its `params` give them, and otherwise the rate the run has for that side. With a `feeModel` that has no rate per side (`makerTaker`) there is no `buyFee` or `sellFee`: the `params` of the `emulator` hold the fees. An emulator that prices a pool (`amm`, or `auto` with `venue: dex`) brings its own fees, so it has no `buyFee` or `sellFee` and its `feeLeg` is `QUOTE` |
| `firstDataAt` | the instant of the first data point the strategy was given, epoch milliseconds like `attachedAt`. With a [late attach](#attaching-late-as-live-does) it is the first point at or after the cut. Absent while the run has read no data |
| `configHash` | a fingerprint of the configuration: `sha256:` and 64 lower case hexadecimal digits |

```json
"runInfo": {
  "engineVersions": ["x.y.z"],
  "apiVersion": "x.y.z",
  "contractVersion": "x.y.z",
  "emulator": {"kind": "classic"},
  "economy": {"funding": 100.0, "buyFee": 0.001, "sellFee": 0.001, "feeLeg": "RECEIVED", "entryPct": 100.0},
  "firstDataAt": 1765967042000,
  "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
}
```

- **`configHash` says whether two results were asked the same question.** It is made of the strategy, the data and its
  range, the emulator, the funding, fees and sizing, the strategy `params`, the [`attachContext`](#notice-data-in-a-backtest)
  and the late attach. It is made of the values the run used and not of the text of the request: leaving out a setting that
  has a default and sending that default give the same value, and so do two requests that differ in the order of the keys.
  The versions of the engine, the API and the contract are not among its inputs, so an upgrade does not change it by
  itself: a different value after an upgrade means that a value the run used changed, such as a default the platform fills
  in. `engineVersions` says which engine answered. It does not depend on who asked. It is not a signature, and says nothing
  about the result itself.
- **On a failed or aborted run** the block is there with what the run knew by then: `firstDataAt` only if it had read data.
- **A result that predates the block does not have it.** The same block is in the result of a
  [sweep](backtest_sweep.md#run-info) and of a group of sweeps.

## Cancelling

`DELETE .../execute/{jobId}`

Requests cancellation; status transitions to `Aborted` once processed — asynchronous, so poll
`GET` to confirm. `200` `{"status": "cancelling", "jobId": "..."}` · `404` not found.

## Listing your backtests and sweeps

`GET /backtests`

Your own backtests, [sweeps](backtest_sweep.md) and [sweep groups](backtest_sweep.md#reading-a-group) whose result can still be
read, the last one submitted first. You do not have to keep the ids to find them again.

| Query param | Type | Default | Notes |
|---|---|---|---|
| `kind` | `backtest` \| `sweep` \| `group` | — | only the jobs of this kind |
| `strategyId` | string | — | only the jobs of this strategy |
| `limit` | integer, up to 200 | 50 | how many per page |
| `cursor` | string | — | where the page starts; it comes in `_links.next.href` |

```bash
curl -s "https://api.qtsurfer.net/v1/backtests?kind=sweep&limit=20" -H "Authorization: Bearer $TOKEN"
```

```json
{
  "backtests": [
    {
      "id": "swp_9f2b7c10", "kind": "sweep", "strategyId": "5f0c2f6e",
      "createdAt": "2026-12-22T10:15:04.512Z", "status": "Completed",
      "exchangeId": "binance", "type": "ticker", "instrument": "BTC/USDT",
      "from": "2026-12-01T00:00:00Z", "to": "2026-12-08T00:00:00Z",
      "_links": {"result": {"href": "/v1/backtest/binance/ticker/executeSweep/5ikYAMIO/swp_9f2b7c10"}}
    }
  ],
  "_links": {"next": {"href": "/v1/backtests?limit=20&kind=sweep&cursor=1797934504512-swp_9f2b7c10"}}
}
```

- **One entry per submit.** The sweeps a group makes, one per dataset, are read through the group and are not listed. `prepare`
  requests are not listed.
- **A job leaves the list when its result expires**, so what is listed can be opened. Jobs submitted before the list existed are not
  in it.
- **Submitting the same request again** while its job is still there answers the same id and changes nothing in the list. If the job had failed or
  expired it is run again, and moves to its new `createdAt`.
- **`status`** is in the vocabulary of [`state.status`](#where-a-jobs-status-lives) for the three kinds. A sweep or a group that
  ended `PARTIAL` or `CANCELLED` is `Aborted` here; its own result says which.
- A `group` has `datasets`, how many it runs over, in place of `instrument`, `from` and `to`.
- Follow `_links.next.href` for the next page. The last page has no `_links`.

## Visualizing the equity curve

The shared [equity-curve guide](equity_curves.md) covers plotting, percentage normalization,
`ARRAY` and `SHORT` shapes, resampling, differential encoding, metadata, size guards, and the
different submit/read semantics for plain backtests and retained sweep trials.

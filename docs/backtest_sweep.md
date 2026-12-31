# Parameter Sweeps

Run a strategy across a parameter grid instead of one fixed set of values, poll a ranked
leaderboard, optionally validate the winner out of sample with walk-forward folds, and inspect
which parameters actually moved the objective.

All six endpoints share `{exchangeId}/{type}/executeSweep/{requestId}` (`requestId` is the
`jobId` from `POST /backtest/{exchangeId}/{type}/prepare` — a sweep reuses the same prepared
dataset, never a fresh one). `{type}` is `ticker` or `kline`; a kline sweep, walk-forward included,
runs over bars of the cadence the request was prepared at (see
[`docs/backtest_execute.md`](backtest_execute.md#data-sources)). `funding` can be prepared but not
swept yet:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `.../executeSweep/{requestId}` | Submit a sweep |
| `POST` | `.../executeSweep/{requestId}/validate` | Check a sweep without running it — see [Checking a sweep before running it](#checking-a-sweep-before-running-it) |
| `GET` | `.../executeSweep/{requestId}/{sweepId}` | Poll progress and the leaderboard |
| `DELETE` | `.../executeSweep/{requestId}/{sweepId}` | Cancel a running sweep |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/sensitivity` | Marginals and heatmaps |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/runs/{runIx}/equityCurve` | A selected trial's curve — see the [shared equity-curve guide](equity_curves.md#sweeps-select-retain-and-fetch-curves) |

To run one grid over several of your datasets at once and rank every parameter vector across all of them, see
[Sweeping a collection of datasets](#sweeping-a-collection-of-datasets): it has its own three routes,
`executeSweepGroup`, and each dataset in it is an ordinary sweep of the routes above.

## Submitting a sweep

`POST .../executeSweep/{requestId}`

### Request body — `ExecuteSweepRequest`

| Field | Type | Default | Notes |
|---|---|---|---|
| `strategyId` | string | — | required |
| `sweep` | [`SweepSpecRequest`](#sweep--sweepspecrequest) | — | required — the grid itself |
| `baseConfig` | [`SweepBaseConfig`](#baseconfig--sweepbaseconfig) | — | backtest config shared by every trial |
| `walkForward` | [`WalkForwardRequest`](#walk-forward-validation) | — | opt in to out-of-sample validation instead of a flat sweep |
| `equityCurve` | [`EquityCurveRequest`](equity_curves.md#sweeps-select-retain-and-fetch-curves) | `{mode: "auto"}`, which retains no curve | select retained trial curves and their default response transform. `topN` or `topPct` is what keeps curves: with `auto`, as with `none`, no row has one |
| `storeSignals` | boolean | `false` | has no effect today: a sweep keeps no signals of its runs. To read the signals of one, send its `params` to [`execute`](backtest_execute.md#executing-a-backtest) with `storeSignals: true` |
| `shards` | integer ≥ 0 | `0` | requested horizontal shard count; `0` selects automatically |
| `minTradeFloor` | integer ≥ 0 | `30` | trials below this trade count are flagged (`belowTradeFloor`) but stay in the results |
| `offset` | string | — | attach every trial late: a duration after the first data point or an ISO-8601 date-time, as a [backtest](backtest_execute.md#attaching-late-as-live-does) takes it |
| `offsets` | array of string, 2–16 | — | run the grid at several late attaches in one sweep, each value as `offset` takes it, and rank every parameter vector by its worst one. Not with `offset` or `walkForward`; see [Several attach offsets in one sweep](#several-attach-offsets-in-one-sweep) |
| `attachDelay` | string | `0s` | a duration from the notice to the first data point; adds to `offset`, or to each of `offsets` |
| `attachContext` | object | — | data the strategy of every run reads in `onAttach`, as it reads a notice's `data` live: up to 32 entries, keys such as `risk.score` or `delaySec` (at most 64 characters, case kept as sent), values that are a text, a number or a boolean. One map for the whole sweep, every offset and fold included. `{}` or `null` is the same as leaving it out. See [Notice data in a sweep](#notice-data-in-a-sweep) |

#### `sweep` — `SweepSpecRequest`

| Field | Type | Default | Notes |
|---|---|---|---|
| `params` | map of string → [`SweepAxis`](#params--map-of-sweepaxis) | — | required, ≥ 1 entry — one axis per swept parameter |
| `sampler` | `grid` \| `random` \| `lhs` | `grid` | `grid` runs every combination and is held to your plan's grid limit, see [How large a grid may be](#how-large-a-grid-may-be) |
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | `sharpe` | |
| `samples` | integer ≥ 1 | — | sample count for `random`/`lhs`; ignored by `grid` |
| `seed` | int64 | — | reproducibility seed. Omitted → the server generates one (Java's `L64X128MixRandom`) and returns the effective value in `ExecuteSweepAccepted.seed` |

##### `params` — map of `SweepAxis`

Each strategy property being swept gets one axis, expressed as either a numeric range or an
explicit list:

```json
"rsiPeriod":       {"from": 7, "to": 28, "step": 1},
"useTrendFilter":  {"values": [true, false]}
```

- **range** — `from`, `to`, `step` (all required, `step` > 0)
- **enumerated** — `values` (≥ 1 item, each `number` or `boolean`)

##### How large a grid may be

A sweep with the `grid` sampler runs every combination of its axes, and the number of combinations is
the product of the axes' sizes. Your plan sets the largest full grid it may run: `maxSweepCartesian`
in [`GET /account`](account.md), 100 on the free plan and larger on the paid ones. A grid over that
number is refused with `400`, and the message asks for the `random` or `lhs` sampler. Those two run
only `samples` combinations, whatever the size of the space they draw from, and are not held to the
plan's grid limit. A platform-wide ceiling on the number of combinations of one sweep applies to every
plan and every sampler. With [`offsets`](#several-attach-offsets-in-one-sweep) both count the runs: the combinations times the
number of offsets.

```json
"sweep": {"sampler": "random", "samples": 200, "params": {"rsiPeriod": {"from": 2, "to": 40, "step": 1},
                                                       "atrMultiplier": {"from": 0.5, "to": 5, "step": 0.1}}}
```

#### `baseConfig` — `SweepBaseConfig`

Applied identically to every trial in the sweep.

| Field | Type | Default | Notes |
|---|---|---|---|
| `initialFunding` | number > 0, or an object | `100` | [by currency](#funds-by-currency) |
| `feeRate` | number ≥ 0 | `0.001` | |
| `buyFeeRate` / `sellFeeRate` | number ≥ 0 | — | override `feeRate` per side |
| `feeLeg` | `RECEIVED` \| `QUOTE` \| `BASE` | `RECEIVED` | |
| `entryPct` | number, 0 < n ≤ 100 | — | share of the account's funds each entry locks, in percent. Left out, an entry locks everything that is free. A `lockPcnt` in the sweep's axes, or in the `params` of a single backtest, wins over it. `percentAmountToLock` is its former name, still accepted; sending both is a `400`. A live run's [`paper` block](live_paper.md#starting-a-run-with-paper-trading) has a default of its own |
| `emulator` | object `{kind, params}` | — | how orders are filled, see [Execution emulator](#execution-emulator) |

#### Funds by currency

The same number is a very different book on instruments quoted in different currencies, so `initialFunding`
can also name an amount for each quote currency, in the `baseConfig` of a backtest, a sweep or a sweep group:

```json
"baseConfig": {"initialFunding": {"USDT": 1000, "BTC": 0.02}}
```

Each run takes the amount of its instrument's quote currency: 1000 USDT on `BTC/USDT`, 0.02 BTC on `ETH/BTC`.
Nothing is converted. Currencies are matched whatever their case. A request that reads an instrument the object
names no amount for is a `400` that names the currency; an empty object, a currency named twice or an amount
that is not above zero are `400` too. An amount no instrument of the request uses changes nothing: it is the
same request without it.

#### Execution emulator

Without `emulator`, an order fills at the signal price and pays the fee rates above, whatever its
size. With it you choose how orders are filled. One emulator applies to every trial of the sweep,
walk-forward included. [`execute`](backtest_execute.md#executing-a-backtest) takes the same object in
its `baseConfig`, so a row of such a sweep is reproduced by sending it back. A live run takes it in
its [`paper`](live_paper.md#execution-emulator) block.

| `kind` | For | Fills |
|---|---|---|
| `classic` | any market | at the signal price, with a choice of fee model and slippage |
| `amm` | DEX pools | against the pool: the larger the order, the worse its price; the pool's fees, in the quote asset |
| `auto` | when you know the venue, not the details | `{venue: "cex"}` is `classic`; `{venue: "dex", protocol: "pumpCurve" \| "pumpSwap"}` is `amm` |

With `amm`, or `auto` on a DEX, leave `feeRate`, `buyFeeRate`, `sellFeeRate` and `feeLeg` out: the
pool sets the fees. `feeRate` at its default and `feeLeg` as `RECEIVED` or `QUOTE` are accepted and
have no effect; any `buyFeeRate` or `sellFeeRate`, any other `feeRate` and `feeLeg: BASE` are `400`. `initialFunding` is in the quote asset and matters here, because the
size of an order moves its price.

```json
"baseConfig": {"initialFunding": 1, "emulator": {"kind": "amm", "params": {"pool": "pumpCurve"}}}
```

The result carries `emulator` with every default filled in; sending it back repeats the execution.

**`classic` parameters**

| Parameter | Default | Meaning |
|---|---|---|
| `feeModel` | `fixed` | `fixed` (one rate per side) or `makerTaker` |
| `buyFeeRate` / `sellFeeRate` | the run's rates | with `fixed` |
| `makerRate` / `takerRate` | — | required with `makerTaker` |
| `slippageBps` | `0` | basis points a fill moves against you |

**`amm` parameters**

| Parameter | Default | Meaning |
|---|---|---|
| `pool` | — (required) | `pumpCurve` (pump.fun's bonding curve), `pumpSwap`, or `constantProduct` |
| `landing` | `nextClose`, in a sweep, in `/execute` and in a paper run | where an order fills: the close of the next bar; `worstOfNext`, the next bar's high for a buy and low for a sell, the worst price the next bar offered; `nextOpen`; or `immediate`, at the signal price. Name it to choose another; the emulator returned with the result carries the value that ran |
| `maxSlippagePct` | no limit | an order whose average price is worse than the signal's by more than this is refused and pays only the network fee |
| `networkFee` | `0.000005` | fixed fee per order, in SOL |
| `barPrice` | `average` | what a bar's close is: the average price of its last swap, or `spot` |
| `barVolume` | `quoteVolume` | which column holds the SOL traded in the bar: `quoteVolume`; `volume`, for candles whose `volume` is the SOL amount; or `none`. Only with `barPrice: average` |
| `graduation` | `refuse` | `pumpCurve` only: once the curve completes, `refuse` its orders or `continue` them as a PumpSwap pool |
| `decimals` | `6` | token decimals |
| `totalSupply` | pump.fun's | with the price, the market cap that picks the `pumpSwap` fee tier |
| `curveFeeBps` | `125` | `pumpCurve` fee |
| `feeTiers` | the program's tiers | `pumpSwap` fee by market cap in SOL, `fromMarketCap:bps,...`, ascending from 0 |
| `poolK` / `virtualQuote` | what a pump.fun curve hands over | `pumpSwap` pool constant and virtual quote reserve |
| `baseReserve` / `quoteReserve` / `feeBps` | reserves required, fee `0` | `constantProduct` only |

The pool's price is rebuilt from each bar's price: no pool state is needed in the data.

#### `equityCurve` — `EquityCurveRequest`

Selection, retention, transform defaults, pointer responses, and read-time overrides are documented
in the [shared equity-curve guide](equity_curves.md#sweeps-select-retain-and-fetch-curves).

### Example

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {
      "sampler": "grid",
      "objective": "sharpe",
      "params": {
        "rsiPeriod": {"from": 7, "to": 28, "step": 1},
        "useTrendFilter": {"values": [true, false]}
      }
    }
  }'
```

`ExecuteSweepAccepted` (`202`):

```json
{
  "sweepId": "swp_95e47a7f0966ce11",
  "requestId": "5ikYAMIO...",
  "totalRuns": 44,
  "gridSize": 44,
  "shards": 1,
  "seed": 487221,
  "queued": true
}
```

`gridSize` is the number of parameter vectors the grid expands to. `totalRuns` is the same number, unless
the submit carried [`offsets`](#several-attach-offsets-in-one-sweep), which run every vector once at each
offset: then it is `gridSize` times the number of offsets. On a [walk-forward](#walk-forward-validation) sweep
it stays the size of the grid, and `walkForward.totalRuns` is what the sweep costs.

`queued: false` means an identical sweep already existed and this call did not enqueue a
duplicate — prepare and execute requests are idempotent, keyed on their body. The `sweepId` depends
on the engine too: after an engine upgrade the same body is a new sweep, computed again. A submit that
carried an [`attachContext`](#notice-data-in-a-sweep) echoes it, every value as text, at the top level of this answer.

Errors: `400` invalid spec (an `offsets` list or an `attachContext` that cannot be taken included), a `type` that can't be swept yet
(`funding`), or the expanded grid, times its offsets, exceeds the server limit · `404` `requestId`
not found or expired · `402` the strategy uses the pro indicators and your plan does not include them, see
[the pro indicators and your plan](qtscript.md#the-pro-indicators-and-your-plan) · `409` the strategy, as it was
compiled, no longer works with the current version of the platform (a release removed something it calls): nothing is
enqueued; register the strategy again and submit again · `429` sweep capacity or per-user concurrency limit reached.

### Checking a sweep before running it

`POST .../executeSweep/{requestId}/validate` takes the same body as the sweep and checks it the same
way, without starting anything: nothing is queued and nothing counts against your plan. A body the sweep
would refuse is refused here with the same status and message. Otherwise it answers what the sweep would
run:

```json
{
  "totalRuns": 6,
  "gridSize": 3,
  "shards": 1,
  "offsets": ["10m", "20d"],
  "outOfRange": [
    {"offset": "20d", "reason": "The strategy would attach at 2026-11-21T00:00:00Z, after the data ends at 2026-11-11T00:00:00Z."}
  ]
}
```

| Field | Notes |
|---|---|
| `totalRuns` | the runs the sweep would make, the grid times its offsets |
| `gridSize` | the parameter vectors of the grid |
| `shards` | the parts it would be split into to run in parallel (the folds, for a walk-forward sweep), as `progress.shardCount` reports them |
| `offsets` | the sweep's [offsets](#several-attach-offsets-in-one-sweep), smallest first; present only when the body sends `offsets` |
| `outOfRange` | every offset that leaves nothing to run, with the reason the sweep would give; empty when there is none |

The sweep itself stops at the first offset outside the data; this lists them all, so they can be moved in
one go. A `200` does not promise the sweep will be accepted: capacity and the runs you already have
running are counted only when it is submitted.

## Polling progress and the leaderboard

`GET .../executeSweep/{requestId}/{sweepId}`

| Query param | Type | Default | Notes |
|---|---|---|---|
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | sweep's own objective | re-score the leaderboard by a different objective than the one it was submitted with |
| `order` | `ranked` \| `natural` | `ranked` | `natural` returns every row, untruncated, in stable `runIx` order — use it to materialise durable trial rows |
| `ranking` | `plateau` \| `raw` | `plateau` | how the `ranked` view is ordered; ignored when `order=natural` |
| `offset` | string | — | only for a sweep submitted with [`offsets`](#several-attach-offsets-in-one-sweep): read the sweep at this one offset. A value that is none of the sweep's offsets is `400`. No effect on a sweep submitted without `offsets` |
| `rank` | metrics, comma-separated | — | only for a sweep submitted with `offsets`: order the vectors by [what they did across their offsets](#ranking-across-the-offsets) instead of by their worst one |

`ranking=plateau` sorts by **plateau score** — the objective of the *worst* run in a parameter
point's immediate neighbourhood — rather than the raw objective, so a spike that doesn't survive
the parameters moving slightly no longer wins by default. Pass `ranking=raw` for the old,
unadjusted ordering.

### Response — `ExecuteSweepResult`

| Field | Notes |
|---|---|
| `status` | `RUNNING` \| `COMPLETED` \| `PARTIAL` \| `CANCELLED` |
| `ranking` | which ordering was **actually** applied — not always the one requested (a sweep with no stored grid can't be plateau-ranked and falls back to `raw`) |
| `pbo`, `pboSplits` | probability of backtest overfitting, combinatorially symmetric cross-validation over the whole sweep. `> ~0.5` → the sweep is selecting noise. Present only once the last shard finishes, and only for a non-walk-forward sweep. With `offsets` it is worked out per offset: the highest one in the `robust` view, that offset's own with `?offset=` |
| `failReason` | why the sweep produced less than it should — the cause reported by the *first* shard to fail, not an exhaustive list. Turns an empty leaderboard with `done: 0` into an answer (e.g. `"Failed to load/configure strategy"`) instead of a mystery |
| `progress` | [`SweepProgress`](#progress--sweepprogress) |
| `leaderboardSize` | total rows currently available |
| `truncated` | `true` only when the `ranked` view exceeds its display limit |
| `leaderboard` | array of [`SweepRunRow`](#leaderboard-rows--sweeprunrow) |
| `walkForward` | present only for a walk-forward sweep — see [below](#walk-forward-validation) |
| `emulator` | the [execution emulator](#execution-emulator) as applied, only for a sweep that asked for one |
| `attachContext` | the [notice data](#notice-data-in-a-sweep) every run of the sweep gave its strategy, every value as text. Absent when it carried none |
| `runInfo` | what produced the results: the engine, API and contract versions, the emulator, the funding and fees and a fingerprint of the configuration, see [Run info](#run-info). In every view of the result |
| `view`, `offsets`, `gridSize`, `attaches` | only for a sweep submitted with [`offsets`](#several-attach-offsets-in-one-sweep): `view` is `robust` or, with `?offset=`, `offset`; `offsets` are the sweep's, sorted, in one spelling each; `gridSize` is the number of parameter vectors; `attaches` has one `{offset, attachedAt, pbo, pboSplits}` per offset, in the order of `offsets`, leaving out what is not known yet |
| `state` | the same [`JobState`](backtest_execute.md#response--preparejobstate) shape a single execute's result carries — not a lookalike, the same type. See below for how it relates to `status` above |

`state.status` is a **different vocabulary** from the sweep's own `status` field above (`New` /
`Started` / `Completed` / `Aborted` / `Failed`, mapped from it — `PARTIAL` and `CANCELLED` both
become `Aborted`, since a sweep's `PARTIAL` is already terminal, unlike the non-terminal `Partial`
a single job can be in). `state.completed` is real ticks processed on a plain sweep; on a
walk-forward sweep it is always `0`.

`state.size` is an upfront estimate — the requested range against the prepare's target cadence,
set before any data is loaded rather than measured from it — on a single execute and a plain sweep
alike, so `completed / size` is a usable progress ratio from the moment the job starts. A plain
sweep's value is the sum of every shard's own estimate (each shard's per-run size times its own
vector slice), the same additive shape `state.completed` already uses. `0` means the prepare
context behind the job predates this field, never a guessed value standing in for a real one. On a
`walkForward` sweep `state.size` is still always `0`, the same scope exclusion `state.completed`
already has there — don't build a fold progress bar on it.

#### `progress` — `SweepProgress`

Partitions the shards (or, for a walk-forward sweep, the folds): every unit is finished, failed,
retrying, or not yet started.

| Field | Notes |
|---|---|
| `done`, `total` | rows/units completed vs. total |
| `aborted` | individual **runs** that executed and aborted (row-level) |
| `completed`, `failed`, `cancelled` | how the sweep ended, run by run: runs with a result (the same as `done`), runs that failed (aborted, or in a shard that failed; on a `PARTIAL` sweep every run without a result), and runs that did not run because the sweep was cancelled (`0` until a cancelled sweep has drained). On a finished sweep they add up to `total`. Absent on a walk-forward sweep |
| `shardCount`, `pendingShards` | total and still-pending shards. On a cancelled sweep, `pendingShards: 0` is what says the in-flight runs have finished — see [`CANCELLED` comes before the sweep has drained](#cancelled-comes-before-the-sweep-has-drained) |
| `failedShards` | whole shards/folds that failed and will **not** be retried — distinct from `aborted`, which counts bad runs, not missing units |
| `retrying` | units whose last attempt hit a transient error and are queued to retry — not a failure yet |
| `notStarted` | units that haven't reported anything; persistent alongside a rising `stalledSeconds` is worth investigating |
| `stalledSeconds` | seconds since anything last advanced; omitted on a finished sweep |
| `etaSeconds` | rough seconds remaining. An estimate, not a countdown: it can be short as well as long, most of all on its first figure and in the last seconds, and long when part of the sweep spent time waiting to retry. Omitted, never `0`, when it can't be computed |

#### Leaderboard rows — `SweepRunRow`

| Field | Notes |
|---|---|
| `runIx` | deterministic zero-based expansion index, stable across shards and ranking |
| `rank` | present only in the `ranked` view |
| `plateauScore`, `neighbourCount` | plateau score is the objective of the worst neighbour; `neighbourCount: 0` means the point had no neighbours to compare against — the score is unevidenced, not confirmed. Always read together |
| `deflatedSharpe` | probability this run's Sharpe reflects real edge rather than the best draw among however many vectors were tried. `> ~0.95` survives the multiple-testing correction; `≤ 0.5` is indistinguishable from the best of a pile of coin flips. **Absent, not zero**, where the statistic isn't meaningfully computable: an aborted run, a sweep with too few trials to establish any dispersion, fewer than 3 period returns, or a degenerate (near-constant) return series |
| `offset`, `attachedAt` | only in a sweep submitted with [`offsets`](#several-attach-offsets-in-one-sweep): the offset the row ran at and the instant it resolved to (epoch milliseconds, present once the data has been read) |
| `vectorIx`, `offsetsDone`, `complete`, `byOffset` | only on the entries of the [`robust` view](#reading-the-result): the vector's position in the grid, the offsets it has a result for, whether that is all of them, and its row at each |
| `params`, `sharpe`, `sortino`, `pnl`, `pnlPct`, `cagr`, `maxDdPct`, `trades`, `winRate` | the trial's own results |
| `grossProfit`, `grossLoss`, `averageWin`, `averageLoss`, `payoffRatio`, `profitFactor`, `expectancy`, `recoveryFactor` | the trial's trade outcome, with the [backtest's rules](backtest_execute.md): a ratio that cannot be defined is absent. A sweep run before these were computed has none of them |
| `belowTradeFloor`, `aborted`, `runtimeMs` | on a `robust` entry `belowTradeFloor` and `aborted` are `true` when any of the vector's offsets has them |
| `refusedOrders` | only when the simulated venue refused orders in this run: one `{reason, count, firstDetail}` per reason. A trial with no trades and no `refusedOrders` chose not to trade; with it, its orders were refused (an [`amm`](#execution-emulator) buy at a price the pool does not admit, for one) |
| `equityCurve` | present when this completed trial has a retained curve. It may contain a URL alone or a URL plus inline points; inspect `points`/`equities`, not object or URL presence, to tell. See [Equity curves](equity_curves.md#sweeps-select-retain-and-fetch-curves) |

### Example

```bash
curl "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID/$SWEEP_ID" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "status": "RUNNING",
  "ranking": "plateau",
  "progress": {
    "done": 31, "total": 44, "aborted": 0,
    "shardCount": 1, "pendingShards": 0,
    "failedShards": 0, "retrying": 0, "notStarted": 1,
    "etaSeconds": 12
  },
  "leaderboardSize": 31,
  "truncated": false,
  "leaderboard": [
    {
      "runIx": 12, "rank": 1,
      "params": {"rsiPeriod": 16, "useTrendFilter": true},
      "sharpe": 1.84, "plateauScore": 1.61, "neighbourCount": 6,
      "sortino": 2.10, "pnl": 8.12, "pnlPct": 8.12, "cagr": 0.31,
      "maxDdPct": 6.4, "trades": 118, "winRate": 0.576,
      "belowTradeFloor": false, "aborted": false, "runtimeMs": 842
    }
  ],
  "state": {
    "contextId": "swp_95e47a7f0966ce11",
    "status": "Started", "size": 0, "completed": 31,
    "startTime": "2026-03-18T13:21:28.958Z", "endTime": null
  }
}
```

Errors: `404` sweep not found or expired.

### A sweep that attaches late

With `offset` (and `attachDelay`), every trial attaches where a [backtest](backtest_execute.md#attaching-late-as-live-does)
with the same fields would: on the first data point at or after the attach, nothing before it seen. Every trial of one sweep
attaches at the same point. With `walkForward`, the folds split the data from the attach on. The submit echoes `offset` and
`attachDelay` in one spelling; the result adds `attachedAt` (epoch milliseconds) once the data has been read. An `offset` is
one late attach: to run the same grid at several of them in one sweep, send [`offsets`](#several-attach-offsets-in-one-sweep).

### Several attach offsets in one sweep

A strategy attached late meets a different market at each attach, and a grid tuned on one `offset` finds the parameters that
suit that moment. Send `offsets` instead of `offset` to run the same grid at several attaches in one sweep, and read each
parameter vector by how it did at the offset that suited it least. A capture of a token from its first second, with a
provider that vouches for tokens 6 to 14 minutes after their birth, is run at `6m`, `10m` and `14m`.

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler": "grid", "objective": "sharpe",
              "params": {"rsiPeriod": {"from": 7, "to": 28, "step": 1},
                         "useTrendFilter": {"values": [true, false]}}},
    "offsets": ["14m", "6m", "10m"],
    "attachDelay": "2s"
  }'
```

```json
{
  "sweepId": "swp_3c1b7e90a4d25f68",
  "requestId": "5ikYAMIO...",
  "totalRuns": 132,
  "gridSize": 44,
  "shards": 1,
  "seed": 487221,
  "queued": true,
  "offsets": ["6m", "10m", "14m"],
  "attachDelay": "2s"
}
```

What is accepted:

- `offsets` is 2 to 16 values, each one `offset` takes: all durations or all ISO-8601 date-times, and a list that mixes the two
  is `400`. `0s` is a value like any other, the first data point. `attachDelay` adds to every offset.
- `offsets` and `offset` together are `400`, and so is `offsets` with `walkForward`.
- The offsets are sorted by what they resolve to, and two spellings of one value (`90m`, `1h30m`) count once. The same offsets in
  another order or spelling are the same sweep, and the submit echoes them sorted, one spelling each. Fewer than two different
  values is `400`.
- Every parameter vector runs once at every offset, on the same data, so the sweep makes the grid size times the number of offsets
  runs: `totalRuns`, where `gridSize` is the grid alone. Your plan's grid limit and the platform's ceiling on the
  runs of one sweep both count `totalRuns`, and a sweep over either is `400`, saying how many vectors, offsets and runs it asked for.
- `runIx` is `offsetIx × gridSize + vectorIx`: `offsetIx` is the position of the offset in `offsets`, from zero, and `vectorIx`
  the position of the vector in the grid, which is the same at every offset.
- A date-time before the data starts, or an offset past the end of the range, is `400`, as for `offset`. An offset the data
  rules out, but not its range (a capture that ends before it), fails the sweep before any run starts, and `failReason` names the
  offset.

#### Reading the result

By default the result is the `robust` view (`view: "robust"`), which ranks parameter vectors, not runs:

- Each leaderboard entry is one vector. Its own fields are the row of the vector's **worst offset**: the offset where it scored
  worst on the objective, which is the lowest Sharpe, Sortino or PnL and, for `maxdd`, the highest drawdown. `runIx`, `offset`
  and `attachedAt` are that row's, so a client that reads only the top-level fields of an entry reads a valid row, and the
  worst one. A value that is not a number counts as the worst.
- `byOffset` holds the vector's row at every offset it has finished, in the order of `offsets`: `offset`, `attachedAt`,
  `runIx`, `sharpe`, `sortino`, `pnl`, `pnlPct`, `cagr`, `maxDdPct`, `trades`, `winRate`, `belowTradeFloor` and `aborted`.
  `vectorIx` is the vector's position in the grid, `offsetsDone` the offsets it has a result for, and `complete` says whether
  that is all of them.
- `aborted` and `belowTradeFloor` are `true` on an entry when any of its offsets has them.
- The order is three groups. First the vectors that finished at every offset, then the vectors still missing one
  (`complete: false`, ranked on the offsets finished so far, so they can move when the rest arrive), then the vectors with an
  aborted run at any offset. Within a group the order is `ranking`'s, over the worst-offset rows. `rank` runs through the
  groups in sequence.
- `leaderboardSize` and `truncated` count vectors. `deflatedSharpe` is worked out over the worst-offset rows and deflated for every
  run the sweep made, the vectors times the offsets.
- `offsets`, `gridSize` and `attaches` are at the top level, and `attaches` carries each offset's `attachedAt` and its own `pbo`
  and `pboSplits`: PBO is worked out over the runs of one offset at a time. The top-level `pbo` is the highest of them.
- `equityCurve` with `topN` or `topPct` chooses vectors by this ranking, and a chosen vector keeps the curve of each of its
  offsets: the `runIx` of a `byOffset` row opens it, as [for any trial](equity_curves.md#sweeps-select-retain-and-fetch-curves).

##### Ranking across the offsets

The worst offset asks how badly a vector can do. `?rank=` asks instead how it did over all of them, with the metrics and the rules
[a group applies across datasets](#ranking):

`GET .../executeSweep/{requestId}/{sweepId}?rank=winRate,totalPnlPct,profitRatio`

- `rank` names one metric or several, the most important first. `winRate` is the share of the offsets it traded at where it gained,
  `profitRatio` the sum of its gains over the sum of its losses, and `totalPnlPct` (or `total`) the sum of its `pnlPct`. Each is
  descending, and the ones left out settle the ties in that order. Any other name, or a metric named twice, is `400`.
- The three groups of entries stay: a vector still missing an offset, or aborted at one, does not lead for the offsets it has.
  Within each, a vector that traded at no offset comes last.
- Each entry carries the figures in `acrossOffsets`: `{entries, wins, winRate, profitRatio, totalPnlPct}`. `winRate` is left out with
  no entry, and `profitRatio` also when no entry lost. The entry's own fields are still the row of its worst offset, so its
  top-level `winRate` is still about the trades of that run.
- The response echoes `rank`, and `ranking` is `raw`: no plateau score is applied over the order you asked for.
- It is worked out when you read, so it needs nothing in the submit. It has no effect with `?offset=`, with `order=natural` or on
  a sweep submitted without `offsets`, and `rank` is then not in the response.
- The offsets read the same data from different moments. `totalPnlPct` across them compares vectors; it is not the return of a
  portfolio.

##### Other views

Two other views:

- `?offset=14m` reads the sweep at that offset alone (`view: "offset"`), as a sweep submitted with only that `offset` would read:
  the rows of that offset, ranked with plateau scores, `deflatedSharpe` over that offset's grid and that offset's `pbo`, with
  `offset` and `attachedAt` at the top level. The value is matched by what it resolves to (`90m` finds `1h30m`);
  one that is none of the sweep's offsets is `400`, and the message lists the offsets that are. The rows keep their
  `runIx`.
- `order=natural` stays flat: one row per run, every offset, in ascending `runIx`, each row carrying its `offset` and
  `attachedAt`.

```json
{
  "status": "COMPLETED",
  "view": "robust",
  "ranking": "plateau",
  "offsets": ["6m", "10m", "14m"],
  "attachDelay": "2s",
  "gridSize": 44,
  "attaches": [
    {"offset": "6m",  "attachedAt": 1765966562000, "pbo": 0.31, "pboSplits": 70},
    {"offset": "10m", "attachedAt": 1765966802000, "pbo": 0.38, "pboSplits": 70},
    {"offset": "14m", "attachedAt": 1765967042000, "pbo": 0.47, "pboSplits": 70}
  ],
  "pbo": 0.47,
  "pboSplits": 70,
  "progress": {
    "done": 132, "total": 132, "aborted": 0,
    "shardCount": 1, "pendingShards": 0,
    "failedShards": 0, "retrying": 0, "notStarted": 0
  },
  "leaderboardSize": 44,
  "truncated": false,
  "leaderboard": [
    {
      "runIx": 100, "rank": 1, "vectorIx": 12, "offsetsDone": 3, "complete": true,
      "offset": "14m", "attachedAt": 1765967042000,
      "params": {"rsiPeriod": 16, "useTrendFilter": true},
      "sharpe": 0.92, "plateauScore": 0.74, "neighbourCount": 6,
      "sortino": 1.18, "pnl": 3.01, "pnlPct": 3.01, "cagr": 0.11,
      "maxDdPct": 9.8, "trades": 64, "winRate": 0.531,
      "belowTradeFloor": false, "aborted": false, "runtimeMs": 790,
      "byOffset": [
        {"offset": "6m",  "attachedAt": 1765966562000, "runIx": 12,  "sharpe": 1.84, "sortino": 2.10, "pnl": 8.12,
         "pnlPct": 8.12, "cagr": 0.31, "maxDdPct": 6.4, "trades": 118, "winRate": 0.576,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "10m", "attachedAt": 1765966802000, "runIx": 56,  "sharpe": 1.31, "sortino": 1.62, "pnl": 5.45,
         "pnlPct": 5.45, "cagr": 0.19, "maxDdPct": 7.9, "trades": 91, "winRate": 0.549,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "14m", "attachedAt": 1765967042000, "runIx": 100, "sharpe": 0.92, "sortino": 1.18, "pnl": 3.01,
         "pnlPct": 3.01, "cagr": 0.11, "maxDdPct": 9.8, "trades": 64, "winRate": 0.531,
         "belowTradeFloor": false, "aborted": false}
      ]
    }
  ],
  "state": {
    "contextId": "swp_3c1b7e90a4d25f68",
    "status": "Completed", "size": 0, "completed": 132,
    "startTime": "2026-03-18T13:21:28.958Z", "endTime": "2026-03-18T13:21:51.204Z"
  }
}
```

### Notice data in a sweep

Live, a notice can carry `data`, which the strategy reads in `onAttach`
([What the strategy reads from a notice](signals.md#what-the-strategy-reads-from-a-notice)). A sweep has no notice, so, as
for a [backtest](backtest_execute.md#notice-data-in-a-backtest), it takes the same data from its request:
`attachContext`, a flat map from a key to a text, a number or a boolean that the strategy of every run reads in `onAttach` through `getData`, `hasData`,
`getDataCount` and `getDataKey` ([Java](strategy_coding.md#notice-data-in-a-backtest-or-a-sweep),
[QTScript](qtscript.md#notice-data-in-a-backtest-or-a-sweep)). A strategy that gates on `risk.score` is swept over its
grid at the score a provider would have sent.

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler": "grid", "objective": "sharpe",
              "params": {"maxRisk": {"from": 40, "to": 90, "step": 10}}},
    "attachContext": {"risk.score": 72}
  }'
```

```json
{
  "sweepId": "swp_8a4d1f6c20b97e35",
  "requestId": "5ikYAMIO...",
  "totalRuns": 6,
  "gridSize": 6,
  "shards": 1,
  "seed": 487221,
  "queued": true,
  "attachContext": {"risk.score": "72"}
}
```

- **The limits are those of a notice's `data`.** Up to 32 entries; each key starting with a letter and made of letters of
  either case, digits and `_`, with parts separated by `.` (`risk.score`, `delaySec`), up to 64 characters, kept in the case
  it was sent in (two keys that differ only in case, such as `delaySec` and `delaysec`, are `400`); each value a text, a number or
  a boolean, of 1 to 256 characters once written as text. A map outside any limit is `400`: the message says what is wrong, and
  nothing is created.
- **The strategy reads text, and the answer returns text.** `72` and `72.0` are `"72"`, `true` is `"true"`: see
  [The values of `data`](signals.md#the-values-of-data). So `72` and `"72"` are the same sweep.
- **One map for the whole sweep.** Every parameter vector reads the same data. With
  [`offsets`](#several-attach-offsets-in-one-sweep) every offset reads the same map, and the `runIx` layout does not change.
  With [`walkForward`](#walk-forward-validation) every fold does, in-sample runs and the out-of-sample run alike. The data
  of a run is not a parameter and cannot be an axis: to compare two scores, submit two sweeps.
- **`{}` and `null` are the same as leaving it out.** The strategy reads no data, the `sweepId` is the one the sweep would
  have without the field, and nothing is echoed.
- **It is part of the sweep.** The same grid with another `attachContext` is another sweep, and the same entries in another
  order are the same one. A sweep without `attachContext` keeps the `sweepId` it had before the field existed.
- **Only what you send changes.** The other fields of the context the strategy is given (`getId()`, `getExchange()`,
  `getSegment()`, its instrument) are what a sweep gives it today. A run of the sweep reads what a
  [backtest](backtest_execute.md#notice-data-in-a-backtest) of the same vector reads with the same `attachContext`, and
  the two agree.
- **It is echoed.** The `202` of the submit and the [result](#polling-progress-and-the-leaderboard) carry `attachContext`
  at the top level, every value as text, and have none when the submit sent none.
- **A group does not take it yet.** [`executeSweepGroup`](#what-a-group-does-not-combine-yet) answers `400`.

### Run info

Every result says what produced it, in `runInfo`. It is the same block in the result of a
[backtest](backtest_execute.md#run-info), in every view of a sweep's result (the ranked list, `?offset=`, walk-forward) and
in the result of a [group](#reading-a-group). A field that does not apply is left out; none is ever `null`.

| Field | Notes |
|---|---|
| `engineVersions` | the versions of the engine that computed the result, always a list, each version once, in ascending order of version (a pre-release before its release, each part compared as a number). More than one when the runs of a sweep, or the sweeps of a group, were computed by more than one. An empty list for a sweep that has not produced a run yet. A version the engine cannot tell is `unknown`, and comes last |
| `apiVersion` | the version of the API that accepted the request |
| `contractVersion` | the version of this contract that the API implemented when it accepted the request |
| `emulator` | the [execution emulator](#execution-emulator) the run traded on. Always there: `{"kind": "classic"}` when the request named none, which is the default execution. For a sweep it can be the emulator as the request named it until the first run has finished, and is the one the engine resolved, every default filled in, from then on |
| `economy` | the funding and fees the run used, every default filled in: `funding` (in the quote currency of the instrument, as `initialFunding` is; a group whose datasets started with different amounts has none here), `buyFee`, `sellFee`, `feeLeg` and `entryPct` (`100` when the request set none, which locks everything that is free). The fees are the ones charged. With the `classic` emulator (which `auto` with `venue: cex` stands for) and its default `feeModel`, `fixed`, they are its own `buyFeeRate` and `sellFeeRate` when its `params` give them, and otherwise the rate the run has for that side. With a `feeModel` that has no rate per side (`makerTaker`) there is no `buyFee` or `sellFee`: the `params` of the `emulator` hold the fees. An emulator that prices a pool brings its own fees, so it has no `buyFee` or `sellFee` and its `feeLeg` is `QUOTE`. In a sweep, a field that a parameter of the plan sets for each run (`lockPcnt`, `amnt`, `backtestFunding`, `backtestFeeRate`, `backtestBuyFeeRate`, `backtestSellFeeRate`, `backtestFeeLeg`) is left out: the runs differ in it |
| `firstDataAt` | the instant of the first data point the strategy was given, epoch milliseconds like `attachedAt`. Only in the result of a [backtest](backtest_execute.md#run-info); a sweep and a group do not carry it |
| `configHash` | a fingerprint of the configuration: `sha256:` and 64 lower case hexadecimal digits |

```json
"runInfo": {
  "engineVersions": ["x.y.z"],
  "apiVersion": "x.y.z",
  "contractVersion": "x.y.z",
  "emulator": {"kind": "classic"},
  "economy": {"funding": 100.0, "buyFee": 0.001, "sellFee": 0.001, "feeLeg": "RECEIVED", "entryPct": 100.0},
  "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
}
```

- **`configHash` says whether two results were asked the same question.** It is made of the strategy, the data and its
  range, the emulator, the funding, fees and sizing, the plan, the seed and the minimum number of trades, the
  [`attachContext`](#notice-data-in-a-sweep), the offset or `offsets`, and the walk-forward settings. For a group, the
  datasets it froze (the dataset, its version and its range) stand in for the one set of data. It is made of the values the
  run used and not of the text of the request: leaving out a setting that has a default and sending that default give the
  same value, and so do two requests that differ in the order of the keys. The versions of the engine, the API and the
  contract are not among its inputs, so an upgrade does not change it by itself: a different value after an upgrade means
  that a value the run used changed, such as a default the platform fills in. `engineVersions` says which engine answered.
  It does not depend on who asked. It is not a signature, and says nothing about the result itself.
- **A result that predates the block does not have it.** A result that is read again does not change, except the
  `engineVersions` and `emulator` of a sweep or a group while its runs finish.
- **A group's block is the group's.** `engineVersions` lists every version that computed a run of any of its datasets.
  Each dataset's own sweep, read with its `sweepId`, has its own `runInfo`.

### A strategy that detaches

A trial whose strategy asks to leave its source with `detach` stops reading there, as a [backtest](backtest_execute.md#a-strategy-can-end-its-backtest-early)
does: its row counts the trades of what it read and ranks like any other. In a grid sweep, `state.completed` adds up the data points the
trials were given, so it can be below `state.size` while the sweep is `COMPLETED`; `progress` counts trials and is complete either way.

## Walk-forward validation

Add `walkForward` to `executeSweep`'s body to test whether the winning parameters keep working,
not just which ones won. The data splits into sequential folds; each optimizes the full grid on
its own window and is scored **only** on the window immediately after — data its winner was not
chosen on. Omit the block and nothing about the sweep changes, including the response shape.

The cost is why it's opt-in: `folds × (grid size + 1)` backtests, since each fold runs the whole grid on its own window
and then one more run, its winner on the window after it. So 4 folds over a 500-point grid is 4 × 501 = 2004 runs where
the plain sweep is 500. A request whose `folds × grid size` is over the platform's ceiling on the runs of one sweep is a `400`.

### `WalkForwardRequest`

| Field | Type | Default | Notes |
|---|---|---|---|
| `folds` | integer ≥ 2 | — | required. 2 is a structural minimum, not a tuning choice: `paramDrift` compares consecutive fold winners, and a single fold has no pair to compare |
| `inSamplePct` | integer, 10–90 | `66` | share of the session each fold optimizes on; the remainder is where its winner is scored |

### Example

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler":"grid","objective":"sharpe",
              "params":{"rsiPeriod":{"from":7,"to":28,"step":1}}},
    "walkForward": {"folds": 4}
  }'
# → 202 {"sweepId":"swp_...","walkForward":{"folds":4,"inSamplePct":66,"totalRuns":92}}
```

`ExecuteSweepAccepted.walkForward` (`WalkForwardAccepted`: `folds`, `inSamplePct`, `totalRuns`)
confirms the fold plan the moment the sweep is accepted — before any fold has finished — so it's
safe to branch on while polling whether a sweep is walk-forward or a flat grid.

### Result shape — `WalkForwardResult`

On `getSweepResult`, `ExecuteSweepResult.walkForward` is present only for a walk-forward sweep,
and its **presence**, not its contents, is what identifies one:

| Field | Notes |
|---|---|
| `folds`, `inSamplePct` | requested folds and resolved in-sample share |
| `completedFolds` | folds finished so far; `0` while the first is still running |
| `paramDrift` | mean normalized lattice distance between consecutive fold winners. Low = the parameter means something; winners jumping across the grid every fold = the sweep is fitting noise. **Absent is not zero** — omitted when it can't be computed (fewer than two folds finished), because `0` is itself a meaningful reading here |
| `results` | one [`WalkForwardFold`](#walkforwardfold) per completed fold, oldest first |

#### `WalkForwardFold`

| Field | Notes |
|---|---|
| `foldIx` | position in the sequence, oldest first |
| `inSampleFrom`, `inSampleTo`, `outOfSampleTo` | window indices into the prepared session |
| `params` | the vector that won this fold's optimization window |
| `inSampleSharpe` | how that winner scored on the window it was chosen on — only there to compare against `outOfSample`, since any grid produces a flattering in-sample winner |
| `outOfSample` | a full [`SweepRunRow`](#leaderboard-rows--sweeprunrow) — the honest number |
| `vectorsRun` | vectors evaluated in-sample before picking the winner |

When `walkForward` is present, the top-level `leaderboard` becomes one row per completed fold —
that fold's out-of-sample winner, `runIx` carrying the fold index rather than a grid position —
instead of one row per parameter point. `ranking` is always `raw`, and no plateau score, DSR, or
`pbo` is reported: the out-of-sample scores are already the honest number.

## Parameter sensitivity

`GET .../executeSweep/{requestId}/{sweepId}/sensitivity`

| Query param | Type | Notes |
|---|---|---|
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | defaults to the sweep's own objective |
| `offset` | string | only for a sweep submitted with [`offsets`](#several-attach-offsets-in-one-sweep): aggregate the runs at this one offset, matched by value as in the result; a value that is none of the sweep's offsets is `400`. Without it each parameter vector counts once, at its worst offset |

Aggregated directly from the sweep's stored rows — no re-run, no engine call — so it works on a
sweep still in flight (the aggregates then describe whatever finished so far). Aborted runs are
excluded throughout: a run that threw measured nothing, and counting it as a bad outcome would
invent evidence against a value that was never really tested. `404` if the sweep is unknown or
expired.

A leaderboard says which point won; it can't say whether an axis mattered at all. Sensitivity
answers that with two views:

- **Marginal** — one axis, every other axis collapsed away: for each value, aggregate every run
  that used it, whatever the rest of the parameters were. A flat marginal means the axis was
  irrelevant over the range swept. `best`, `mean`, and `worst` disagreeing is itself a signal — a
  high `best` with a poor `mean` only works in specific company, an interaction invisible behind
  a single number.
- **Heatmap** — the same, over a *pair* of axes, so that interaction becomes visible directly.
  Quadratic in the axis count (`N` axes → `N(N-1)/2` surfaces), which is why this is a separate
  endpoint rather than fields on the poll response — `heatmapsTruncated: true` means at least one
  surface was left out to stay inside the response budget.

### `SweepSensitivity`

| Field | Notes |
|---|---|
| `rowsAnalysed` | rows available when computed; grows while the sweep is still running. For a sweep submitted with `offsets` and no `offset`, vectors rather than runs |
| `view`, `offset` | only for a sweep submitted with `offsets`: `robust` (each vector at its worst offset among those finished so far, a vector with an aborted run at any offset left out) or `offset`, with the `offset` asked for |
| `marginals` | array of `{param, points: [{value, count, best, mean, worst}]}` |
| `heatmaps` | array of `{paramA, paramB, cells: [{valueA, valueB, count, best, mean}]}` |
| `heatmapsTruncated` | `true` when a two-parameter surface was dropped to stay inside the budget |

### Example

```bash
curl "https://api.qtsurfer.net/v1/backtest/binance/ticker/executeSweep/$PREPARE_JOB_ID/$SWEEP_ID/sensitivity" \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "sweepId": "swp_95e47a7f0966ce11",
  "status": "COMPLETED",
  "objective": "sharpe",
  "rowsAnalysed": 44,
  "marginals": [
    {
      "param": "rsiPeriod",
      "points": [
        {"value": 7,  "count": 4, "best": 0.94, "mean": 0.62, "worst": 0.31},
        {"value": 16, "count": 4, "best": 1.84, "mean": 1.53, "worst": 1.22},
        {"value": 28, "count": 4, "best": 0.77, "mean": 0.55, "worst": 0.28}
      ]
    }
  ],
  "heatmaps": [
    {
      "paramA": "rsiPeriod",
      "paramB": "useTrendFilter",
      "cells": [
        {"valueA": 16, "valueB": true, "count": 1, "best": 1.84, "mean": 1.84}
      ]
    }
  ],
  "heatmapsTruncated": false
}
```

Rendered, `heatmaps[0]` above looks like this (illustrative — the response only carries the
numbers; plotting them is a client concern):

![Mean Sharpe by rsiPeriod × useTrendFilter, an 8×2 heatmap peaking at 1.84 for rsiPeriod 16 with useTrendFilter true](img/sweep-sensitivity-heatmap.svg)

## Cancelling a sweep

`DELETE .../executeSweep/{requestId}/{sweepId}`

Requests cancellation between parameter vectors — already-completed rows remain readable.

```json
{"status": "cancelling", "sweepId": "swp_95e47a7f0966ce11"}
```

Only a running sweep is cancelled. A sweep that has already ended is left as it ended, and the answer
carries how it ended, so sending the request twice, or after the sweep finished, changes nothing:

```json
{"status": "COMPLETED", "sweepId": "swp_95e47a7f0966ce11"}
```

Errors: `404` sweep not found or expired, or submitted by another account.

### `CANCELLED` comes before the sweep has drained

Cancelling is a request, not a stop. The sweep reports `status: CANCELLED` (and `state.status:
Aborted`) as soon as the request is accepted, while runs that were already in flight keep going
until they finish. In that window:

- `progress.pendingShards` is above `0`;
- `progress.done` and the leaderboard can still grow after you first read `CANCELLED`;
- the rows that arrive late are real, finished runs, not partial ones.

So `CANCELLED` alone does not mean the leaderboard is complete. If you store the rows, or treat
every run you do not have as "not run", keep reading until `progress.pendingShards` is `0`. The wait
is bounded by how long a single run takes, so give it a generous limit rather than waiting forever.
A sweep that ends `PARTIAL` is already terminal when it reports it; this applies to `CANCELLED`.

## Sweeping a collection of datasets

A parameter vector tuned on one dataset finds what suits that dataset. To learn whether it suits a kind
of market, run the same grid over several of your [datasets](datasets.md) and read each vector on all of
them together: in how many it traded, in how many it gained, and how those gains and losses add up.
`executeSweepGroup` does it in one submit. It runs an ordinary sweep on each dataset, with the same grid,
the same seed and the same `baseConfig`, and answers with one leaderboard that scores every parameter
vector across the datasets.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/backtest/user/{type}/executeSweepGroup` | Submit a group |
| `GET` | `/backtest/user/{type}/executeSweepGroup/{groupId}` | Poll progress and the leaderboard |
| `DELETE` | `/backtest/user/{type}/executeSweepGroup/{groupId}` | Cancel the group |

`{type}` is `ticker` or `kline`, as for a backtest of a dataset: a `kline` group needs every dataset to hold
`klines`, and a `ticker` group takes either ([which datasets run under which
`{type}`](datasets.md#which-datasets-run-under-which-type)). Nothing is prepared beforehand and the path has no
`requestId`: the submit prepares each dataset itself, at its own cadence, over the whole span of its current
version. The scopes are those of a sweep, see [Authentication and
scopes](auth.md#the-scope-each-operation-requires).

### Submitting a group

`POST /backtest/user/{type}/executeSweepGroup`

#### Request body — `ExecuteSweepGroupRequest`

| Field | Type | Default | Notes |
|---|---|---|---|
| `strategyId` | string | — | required |
| `sweep` | [`SweepSpecRequest`](#sweep--sweepspecrequest) | — | required — the grid, the same for every dataset, with one seed for all of them |
| `baseConfig` | [`SweepBaseConfig`](#baseconfig--sweepbaseconfig) | — | backtest config shared by every trial of every dataset |
| `equityCurve` | [`EquityCurveRequest`](equity_curves.md#sweeps-select-retain-and-fetch-curves) | `{mode: "auto"}`, which retains no curve | which trials keep a curve, in the sweep of each dataset. `topN` and `topPct` choose the trials by each dataset's own ranking under `sweep.objective`, not by the group's [`rank`](#ranking); with `auto`, as with `none`, no trial keeps one |
| `minTradeFloor` | integer ≥ 0 | `30` | as for a sweep, in the sweep of each dataset |
| `shards` | integer ≥ 0 | `0` | requested shard count of the sweep of each dataset; `0` selects automatically |
| `collectionId` | string | — | run the datasets of this [collection](datasets.md#collections) that you have not deleted |
| `excludeDatasetIds` | array of string | — | datasets of the collection to leave out. Only with `collectionId` |
| `datasetIds` | array of string, at least 2 | — | the datasets to run, one by one |
| `offset` | string | — | attach every trial of every dataset late, as a [sweep](#a-sweep-that-attaches-late) takes it |
| `offsets` | array of string, 2 to 16 | — | run the grid at [several attaches](#several-attaches-over-every-dataset) on every dataset. Not with `offset` |
| `attachDelay` | string | `0s` | a duration from the notice to the first data point; adds to `offset` or to each of `offsets` |

Name the datasets in **exactly one** of two ways: `collectionId`, with `excludeDatasetIds` if you want some
left out, or `datasetIds`. Sending both, or neither, is `400`.

```bash
curl -X POST "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweepGroup" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "strategyId": "2ul144qe9tlwzu5anhwvc6",
    "sweep": {"sampler": "grid", "objective": "sharpe", "seed": 487221,
              "params": {"rsiPeriod": {"from": 7, "to": 28, "step": 1},
                         "useTrendFilter": {"values": [true, false]}}},
    "collectionId": "dc_3f9a1c2e7b0d4a5f",
    "excludeDatasetIds": ["ds_c41d07ab9e5f2638"],
    "offset": "7m"
  }'
```

```json
{
  "groupId": "grp_5d1e0b7c93a24f68",
  "queued": true,
  "datasets": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "versionId": "dsv_8e2b4f19c6a03d7e", "name": "BTC 1m",
     "instrument": "BTC/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "5ikYAMIO...", "sweepId": "swp_95e47a7f0966ce11"},
    {"datasetId": "ds_8e2b4f19c6a03d7e", "versionId": "dsv_1c7a90d2e48b3f56", "name": "ETH 1m",
     "instrument": "ETH/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "9fQb2LrD...", "sweepId": "swp_3c1b7e90a4d25f68"}
  ],
  "gridSize": 44,
  "totalRuns": 88,
  "seed": 487221,
  "offset": "7m",
  "attachDelay": "0s"
}
```

| Field | Notes |
|---|---|
| `groupId` | names the group in the routes that read and cancel it |
| `queued` | `false` when an identical group already existed and this call created nothing |
| `datasets` | the [frozen list](#the-frozen-list-of-datasets) |
| `gridSize` | the parameter vectors of the grid, the same in every dataset |
| `totalRuns` | the runs of the whole group: `gridSize` times the number of datasets, times the offsets if there are any |
| `seed` | the effective seed, the same for every dataset |
| `offset`, `attachDelay` | the attach every dataset takes, in one spelling each. Present only when the submit carried them |
| `offsets` | the offsets every dataset runs at, smallest first. Present only when the submit carried them, with `attachDelay` |

The `groupId` follows from what the group runs: the datasets and their versions, the strategy, the grid
and its seed, `baseConfig`, `minTradeFloor`, the attach, and the engine. The same submit again answers with
the same `groupId` and `queued: false` and creates nothing. Naming the same datasets through a
`collectionId` or through `datasetIds`, or listing the exclusions in another order, is the same group; one
dataset more or fewer is another group. A submit without a `seed` is given a new one, so it is a new group
every time: send back the `seed` the answer carried to repeat it. After an engine upgrade the same submit is
a new group, computed again.

#### Choosing the datasets

- `collectionId` selects every dataset of the collection that you have not deleted. A dataset of the
  collection that cannot be run is not skipped: the submit is `400` and names it, and you leave it out with
  `excludeDatasetIds`.
- An id in `excludeDatasetIds` that is not in the collection is `400`, so that a typo is not taken for an
  exclusion.
- A collection that does not exist, or is not yours, is `404`, as on every route that takes one.
- A group needs at least two datasets once the exclusions are taken out. For one dataset, submit a
  [sweep](#submitting-a-sweep).
- Every dataset runs over the whole span of its current version: a group has no `from` and `to`.

A dataset is refused, with a `400` that names **every** dataset that is, and why, when:

- it does not exist, or is not yours;
- it is deleted;
- it has no ready current version;
- it holds the wrong kind of data for `{type}`: a `kline` group over a dataset that is not `klines`;
- its span is longer than the range your plan allows on a dataset, `maxRangeDays` in
  [`GET /account`](account.md). Leave it out, or run it alone over a shorter range.

Nothing is created when any dataset is refused.

#### The frozen list of datasets

The submit resolves the selection once and freezes it: each dataset as `{datasetId, versionId, name,
instrument, from, to}`, where `versionId` is the dataset's current version at that moment and `from` and
`to` are that version's whole span. The list is in ascending order of `datasetId`, whatever order you named
the datasets in and whatever order the collection lists them, and every read of the group answers with the
same list in the same order.

It is echoed so that you know what the numbers cover. A collection keeps changing after a submit: datasets
are added, moved out, uploaded again. The group does not. It runs the versions it froze, a dataset added to
the collection later is not in it, and the same collection submitted again is a new group if its datasets
are not the same.

Each dataset also says the `currency` it is counted in, its instrument's quote, and the `funding` each of its
runs started with, when the quote currency can be told from the instrument. `funding` is left out when the plan
varies `backtestFunding`, as the runs did not share one.

Each dataset in the list carries `requestId` and `sweepId`: the prepare the dataset's own sweep runs on and
the sweep itself, an ordinary one over the whole grid. See [Drilling down into one
dataset](#drilling-down-into-one-dataset).

#### Attaching late

`offset` and `attachDelay` apply to every dataset, each as a [sweep](#a-sweep-that-attaches-late) over that
dataset alone takes them: a duration counts from the first data point of each dataset's own data, and a
date-time is the same instant for all. An attach that falls outside the data of any dataset, a date-time before
a dataset's data starts for one, is `400` and names that dataset; nothing is created.

#### Several attaches over every dataset

`offsets` takes 2 to 16 attaches, as [in a sweep](#several-attach-offsets-in-one-sweep): the whole grid runs at each of them
on every dataset, and the group asks which parameters hold up over datasets **and** attach moments at once. Four datasets,
four vectors and four offsets are 64 runs.

```json
{"datasetIds": ["ds_3f9a1c2e7b0d4a5f", "ds_8e2b4f19c6a03d7e"], "offsets": ["0s", "1m", "7m"], "attachDelay": "2s", "...": "..."}
```

Every run of a vector, one per dataset and offset, counts in its [figures](#a-vector-across-the-datasets) as a dataset does in a
group without `offsets`: a vector that gains on both datasets at `0s`, closes no trade at `1m` and loses on both at `7m` has 4
entries and 2 wins over 6 runs. The vector then carries `runs`, how many it is scored over (those 6), and `byDataset` has one item per dataset and offset, each with its
`offset`. `?offset=7m` on the read makes the leaderboard of that offset alone. `progress` is always of the whole group.

#### Checking a group before running it

`POST /backtest/user/{type}/executeSweepGroup/validate` takes the same body and starts nothing. A body the group would refuse is
refused here with the same status and message, except for the attaches outside the data of a dataset: the group is refused for
them, and this lists every one.

```json
{
  "totalRuns": 12,
  "gridSize": 2,
  "datasets": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "versionId": "dsv_8e2b4f19c6a03d7e", "name": "BTC 1m",
     "instrument": "BTC/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z"},
    {"datasetId": "ds_8e2b4f19c6a03d7e", "versionId": "dsv_1c7a90d2e48b3f56", "name": "ETH 1m",
     "instrument": "ETH/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-12T00:00:00Z"}
  ],
  "offsets": ["0s", "1m", "9d"],
  "outOfRange": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "offset": "9d",
     "reason": "The strategy would attach at 2026-03-10T00:00:00Z (offset 9d + attachDelay 0s), after the data ends; the data runs from 2026-03-01T00:00:00Z to 2026-03-07T00:00:00Z."}
  ]
}
```

`totalRuns` is what the group would cost, `datasets` the ones it would freeze now. A `200` does not promise the group will be
accepted: capacity and the runs you already have running are counted only when it is submitted.

Errors of the submit: `400` a selection that is not exactly one of the two forms, an `excludeDatasetIds` without a
`collectionId` or with an id that is not in the collection, fewer than two datasets, a dataset that is
refused (above), `walkForward` or `attachContext`, an invalid sweep spec or attach (one that falls outside the data of a
dataset included), a `type` that can't be swept
(`funding`), a grid over the limits of a sweep, or a group over the [limits of a group](#limits-of-a-group) ·
`404` the collection does not exist or is not yours · `402` and `409` as for a [sweep](#submitting-a-sweep),
for the strategy · `429` sweep capacity or your concurrency limit reached.

### Reading a group

`GET /backtest/user/{type}/executeSweepGroup/{groupId}`

| Query param | Type | Default | Notes |
|---|---|---|---|
| `rank` | metrics, comma-separated: `winRate`, `profitRatio`, `totalPnlPct` (or `total`) | `winRate` | the [order](#ranking) of the leaderboard, the most important first. Any other name, or a metric named twice, is `400` |
| `offset` | string | — | for a group with [`offsets`](#several-attaches-over-every-dataset), the one the leaderboard is made of. One the group does not have is `400`; ignored for a group without them |

The leaderboard is ranked by the group's own figures, not by `sweep.objective`,
which still orders each dataset's own sweep.

#### Response — `ExecuteSweepGroupResult`

| Field | Notes |
|---|---|
| `groupId` | |
| `status` | `RUNNING` \| `COMPLETED` \| `PARTIAL` \| `CANCELLED`, see [Status](#status-of-a-group) |
| `rank` | the order the leaderboard is in: the `rank` asked for, or `winRate` |
| `datasets` | the [frozen list](#the-frozen-list-of-datasets), each dataset with the `status` of its own sweep (`RUNNING`, `COMPLETED`, `PARTIAL` or `CANCELLED`) and, when that sweep did not complete, its `failReason` |
| `progress` | `{datasetsDone, datasets, runsDone, runsCompleted, runsFailed, runsCancelled, runs}`: the datasets whose sweep has ended, however it ended, out of all of them, and the runs finished out of the runs of the whole group. `runsCompleted`, `runsFailed` and `runsCancelled` say how the runs of the datasets whose sweep has ended came out: with a result, failed, or not run because that dataset's sweep was cancelled (all of its runs). Once every dataset's sweep has ended they add up to `runs` |
| `offsets`, `attachDelay` | the offsets of the group and the delay added to each. Present only when it was submitted with `offsets` |
| `offset` | the one offset the leaderboard is made of, when the query named it |
| `leaderboardSize` | the parameter vectors that have a result on at least one dataset, before the leaderboard is limited |
| `truncated` | `true` when the leaderboard shows fewer vectors than `leaderboardSize`. It is limited as the ranked view of a sweep is, and to fewer vectors when each has many runs; every row of a dataset is in that dataset's own sweep, with `order=natural` |
| `leaderboard` | array of [vectors](#a-vector-across-the-datasets), in the order of `rank` |
| `runInfo` | what produced the results of the group, see [Run info](#run-info) |
| `failed` | only when `status` is `PARTIAL`: one `{datasetId, reason}` for each dataset whose sweep did not complete |

A group that is unknown, has expired or is another user's is `404`.

#### A vector across the datasets

Each leaderboard entry is one parameter vector, scored over the datasets that have a result for it:

| Field | Notes |
|---|---|
| `rank` | the vector's position in the order of the response, from 1 |
| `gridIx` | the vector's position in the grid, from zero. The same in every dataset: it is the `runIx` of the vector's run in the sweep of each, or its `vectorIx` there with `offsets` |
| `params` | the vector's parameter values |
| `datasets` | how many datasets have a result for the vector. Fewer than the group's while it runs, or when the sweep of a dataset ended without reaching the vector |
| `runs` | only with [`offsets`](#several-attaches-over-every-dataset): how many runs the vector is scored over, one per dataset and offset. The figures below then count runs where they say datasets |
| `entries` | how many of them it **entered**: the vector closed at least one trade and its run did not abort |
| `wins` | how many entries gained: `pnlPct` above zero. An entry at exactly zero is neither a win nor a loss |
| `winRate` | `wins` over `entries`. Absent when the vector has no entries (`entries: 0`) |
| `profitRatio` | the sum of the `pnlPct` of the entries that gained over the absolute value of the sum of the `pnlPct` of the entries that lost. Absent when no entry lost, and when the vector has no entries (`entries: 0`) |
| `totalPnlPct` | the sum of `pnlPct` over the entries, in percent |
| `aborted` | `true` when the vector's run aborted on any dataset |
| `byDataset` | the vector's result on each dataset that has one, in the order of `datasets`: `{datasetId, trades, entered, pnlPct, pnl, aborted}`, plus `offset` with `offsets` |

- **Entry.** A dataset counts for a vector only if the vector traded there. A position still open when the
  data ends, never closed, is not a trade for this, and the row of a run does not say that it was there: a
  run whose only position is still open at the end of the data has no entry on that dataset. A run that
  aborted is not an entry either, whatever it traded before.
- **`entered`** is that rule, one dataset at a time: `true` when the run did not abort and closed at least one trade, so
  the cells of a vector with `entered: true` are its `entries`. With `entered: false` the cell's `pnlPct` and `pnl` are not
  a gain or a loss of the vector: it did not trade on that dataset, or its run aborted.
- **`winRate` here is not a row's `winRate`.** In a [sweep row](#leaderboard-rows--sweeprunrow) it is the
  share of one run's trades that won. In a group it is the share of datasets where the vector gained.
- **`profitRatio`** is the sum of the gains over the sum of the losses, in percent points, across the
  entries. It is absent when no entry lost, because there is nothing to divide by: a vector that never lost
  on any dataset it entered has no ratio, and it ranks as the best. A vector with no entry at all has no
  ratio either, and it does not rank as the best: [vectors with an entry come
  first](#ranking). `entries` tells the two apart.
- **No field of an entry is ever `null`.** One that has no value is left out: `winRate` when `entries` is `0`, and
  `profitRatio` when `entries` is `0` or no entry lost.
- **`totalPnlPct`** adds `pnlPct` over the entries only, in percent points: it is not compounded.
- **Why `pnlPct` and not `pnl`.** A collection mixes instruments, and `pnl` is in the currency each one is
  quoted in, so it cannot be added up across datasets. `pnlPct` is a percentage of the funds the run started
  with, each dataset against its own, so it can. Every sum in a group is of `pnlPct`.
  `pnl` is in `byDataset`, to be read one dataset at a time.

#### Ranking

`rank` chooses the order of the leaderboard. It names one metric or several separated by commas, the most important first, all
descending. The metrics it leaves out settle the ties, in the order `winRate`, `profitRatio`, `totalPnlPct`:

| `rank` | Order |
|---|---|
| `winRate` (default) | `winRate`, then `profitRatio`, then `totalPnlPct` |
| `profitRatio` | `profitRatio`, then `winRate`, then `totalPnlPct` |
| `total` or `totalPnlPct` | `totalPnlPct`, then `winRate`, then `profitRatio` |
| `winRate,totalPnlPct` | `winRate`, then `totalPnlPct`, then `profitRatio` |

In every order:

- A vector with **at least one entry comes before one with none**.
- A `profitRatio` that is absent because no entry lost counts as the highest value: the vector that never lost ranks above
  every vector that has a finite ratio.
- A vector that **aborted on any dataset goes last**, after every other vector and whatever its figures.
  Those at the end keep the order of the keys among themselves.
- `gridIx` ascending settles a tie on every key.

#### Status of a group

| `status` | When |
|---|---|
| `RUNNING` | the sweep of any dataset has not ended |
| `COMPLETED` | every dataset's sweep completed |
| `PARTIAL` | every dataset's sweep has ended and at least one did not complete. `failed` names each, with its reason |
| `CANCELLED` | the group was cancelled |

**A group that is running aggregates only the datasets that have finished.** The leaderboard counts a
dataset once its sweep has ended, and not before: while the group is `RUNNING` the `datasets` of each entry
and `progress.datasetsDone` grow as the datasets finish, and the order can change when the rest arrive. Poll
until `status` is no longer `RUNNING` to read the leaderboard of the whole group. A dataset whose sweep ended
`PARTIAL` counts with the runs it finished, so a vector it did not reach has one dataset fewer.

```json
{
  "groupId": "grp_5d1e0b7c93a24f68",
  "status": "COMPLETED",
  "rank": "winRate",
  "datasets": [
    {"datasetId": "ds_3f9a1c2e7b0d4a5f", "versionId": "dsv_8e2b4f19c6a03d7e", "name": "BTC 1m",
     "instrument": "BTC/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "5ikYAMIO...", "sweepId": "swp_95e47a7f0966ce11", "status": "COMPLETED"},
    {"datasetId": "ds_8e2b4f19c6a03d7e", "versionId": "dsv_1c7a90d2e48b3f56", "name": "ETH 1m",
     "instrument": "ETH/USDT", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "9fQb2LrD...", "sweepId": "swp_3c1b7e90a4d25f68", "status": "COMPLETED"},
    {"datasetId": "ds_c41d07ab9e5f2638", "versionId": "dsv_5b2e8c71a0d94f36", "name": "SOL 1m",
     "instrument": "SOL/USDC", "from": "2026-03-01T00:00:00Z", "to": "2026-03-07T00:00:00Z",
     "requestId": "c3VnT8xE...", "sweepId": "swp_a7d40e1b6c92f385", "status": "COMPLETED"}
  ],
  "progress": {"datasetsDone": 3, "datasets": 3, "runsDone": 132, "runsCompleted": 132, "runsFailed": 0, "runsCancelled": 0, "runs": 132},
  "runInfo": {
    "engineVersions": ["x.y.z"], "apiVersion": "x.y.z", "contractVersion": "x.y.z",
    "emulator": {"kind": "classic"},
    "economy": {"funding": 100.0, "buyFee": 0.001, "sellFee": 0.001, "feeLeg": "RECEIVED", "entryPct": 100.0},
    "configHash": "sha256:0f2b8c6e4a1d93b7c5e0a8f4d2b6c1e97a3f5d8b0c2e4a6f8b1d3c5e7a9f0b24"
  },
  "leaderboardSize": 44,
  "truncated": false,
  "leaderboard": [
    {
      "rank": 1, "gridIx": 30, "params": {"rsiPeriod": 22, "useTrendFilter": true},
      "datasets": 3, "entries": 3, "wins": 3, "winRate": 1,
      "totalPnlPct": 5.5, "aborted": false,
      "byDataset": [
        {"datasetId": "ds_3f9a1c2e7b0d4a5f", "trades": 58, "entered": true, "pnlPct": 1.9, "pnl": 1.9, "aborted": false},
        {"datasetId": "ds_8e2b4f19c6a03d7e", "trades": 41, "entered": true, "pnlPct": 1.2, "pnl": 1.2, "aborted": false},
        {"datasetId": "ds_c41d07ab9e5f2638", "trades": 73, "entered": true, "pnlPct": 2.4, "pnl": 2.4, "aborted": false}
      ]
    },
    {
      "rank": 2, "gridIx": 12, "params": {"rsiPeriod": 13, "useTrendFilter": true},
      "datasets": 3, "entries": 3, "wins": 2, "winRate": 0.667, "profitRatio": 3.75,
      "totalPnlPct": 3.3, "aborted": false,
      "byDataset": [
        {"datasetId": "ds_3f9a1c2e7b0d4a5f", "trades": 64, "entered": true, "pnlPct": 3.0, "pnl": 3.0, "aborted": false},
        {"datasetId": "ds_8e2b4f19c6a03d7e", "trades": 37, "entered": true, "pnlPct": -1.2, "pnl": -1.2, "aborted": false},
        {"datasetId": "ds_c41d07ab9e5f2638", "trades": 52, "entered": true, "pnlPct": 1.5, "pnl": 1.5, "aborted": false}
      ]
    },
    {
      "rank": 3, "gridIx": 7, "params": {"rsiPeriod": 10, "useTrendFilter": false},
      "datasets": 3, "entries": 2, "wins": 1, "winRate": 0.5, "profitRatio": 2.25,
      "totalPnlPct": 0.5, "aborted": false,
      "byDataset": [
        {"datasetId": "ds_3f9a1c2e7b0d4a5f", "trades": 0, "entered": false, "pnlPct": 0.0, "pnl": 0.0, "aborted": false},
        {"datasetId": "ds_8e2b4f19c6a03d7e", "trades": 33, "entered": true, "pnlPct": 0.9, "pnl": 0.9, "aborted": false},
        {"datasetId": "ds_c41d07ab9e5f2638", "trades": 29, "entered": true, "pnlPct": -0.4, "pnl": -0.4, "aborted": false}
      ]
    }
  ]
}
```

The example shows three of the 44 entries of the leaderboard. In the last one the vector never traded on the
first dataset, so that dataset is not an entry: it counts in `datasets` and `byDataset` but not in `entries`.

### Drilling down into one dataset

The group's leaderboard says which vectors hold across the datasets, and nothing about the curve of any one
run. For that, each dataset has its own ordinary sweep, and `requestId` and `sweepId` in its entry of
`datasets` open it with the routes of a [sweep](#polling-progress-and-the-leaderboard):

```bash
curl "https://api.qtsurfer.net/v1/backtest/user/ticker/executeSweep/$REQUEST_ID/$SWEEP_ID" \
  -H "Authorization: Bearer $TOKEN"
```

That is the dataset's whole leaderboard, with its plateau scores, `pbo`, `deflatedSharpe` and every other
field of the [result of a sweep](#response--executesweepresult), `order=natural` for every row, its
[sensitivity](#parameter-sensitivity) and, for the trials that kept one, its [equity
curve](equity_curves.md#sweeps-select-retain-and-fetch-curves).

The grid and the seed are the same in every dataset, so a vector keeps its place: the `gridIx` of an entry
of the group is the `runIx` of that vector's row in the sweep of each dataset, and
`.../executeSweep/{requestId}/{sweepId}/runs/{gridIx}/equityCurve` is its curve on that dataset, where one
was kept.

In a group with [`offsets`](#several-attaches-over-every-dataset) the vector has one row per offset in each of those sweeps, and
`gridIx` is their `vectorIx`. The `runIx` to put in that path is `offsetIx × gridSize + gridIx`: `offsetIx` is the position of the
offset in `offsets` of the response, from zero, and `gridSize` is in the answer to the submit. With a grid of 4 and `offsets`
`["0s", "1m", "7m"]`, the vector with `gridIx` 2 is run 2 at `0s`, run 6 at `1m` and run 10 at `7m`. `gridIx` alone reaches only
the first offset.

### Cancelling a group

`DELETE /backtest/user/{type}/executeSweepGroup/{groupId}`

Cancels the group and the sweep of every dataset in it. The group reports `status: CANCELLED` at once.

```json
{"status": "cancelling", "groupId": "grp_5d1e0b7c93a24f68"}
```

As for a [single sweep](#cancelled-comes-before-the-sweep-has-drained), cancelling is a request, not a stop:
runs already in flight keep going until they finish. The datasets whose sweep had already finished stay in
the leaderboard, and the ones that were cut short add nothing to it. Errors: `404` group not found, expired
or not yours.

### Limits of a group

- **Each dataset's grid** is held to the limits of a sweep: your plan's grid limit
  ([How large a grid may be](#how-large-a-grid-may-be)) and the platform's ceiling on the runs of one sweep.
  The grid is the same for every dataset, so it is checked once.
- **The datasets in one group**, and **the runs of the whole group**, the datasets times the grid times the offsets, each
  have a ceiling of the platform. A group over either is `400`, and the message says how many of each and what product
  it asked for. [Check it first](#checking-a-group-before-running-it) to know what a group costs.
- **A dataset's span** is held to your plan's `maxRangeDays`, since a group runs every dataset whole.
- **Concurrency.** A group counts as one of your running executions (`maxExecute` in
  [`GET /account`](account.md)), however many datasets it holds; the sweeps of its datasets are not counted
  one by one. It stops counting when a read of the group shows it has ended, or when you cancel it, so read
  a group through to the end.

### What a group does not combine yet

`walkForward` and `attachContext` are `400` on a group: a group runs each dataset whole, and one
[`attachContext`](#notice-data-in-a-sweep) would be the same text for all of them. To validate a dataset out of sample, or run it with the text its notice carried, submit a [sweep](#submitting-a-sweep) of that dataset alone.

The group computes the figures above and nothing more. Plateau scores, `pbo` and `deflatedSharpe` stay in
each dataset's own sweep.

## Visualizing a winner: equity curve

The shared [equity-curve guide](equity_curves.md) covers sweep retention modes, leaderboard
pointers, read-time query parameters, response transforms, metadata, plotting, and the manual
reproduction path when a trial curve was not retained.

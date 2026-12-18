# Parameter Sweeps

Run a strategy across a parameter grid instead of one fixed set of values, poll a ranked
leaderboard, optionally validate the winner out of sample with walk-forward folds, and inspect
which parameters actually moved the objective.

All five endpoints share `{exchangeId}/{type}/executeSweep/{requestId}` (`requestId` is the
`jobId` from `POST /backtest/{exchangeId}/{type}/prepare` — a sweep reuses the same prepared
dataset, never a fresh one). `{type}` is `ticker` or `kline`; a kline sweep, walk-forward included,
runs over bars of the cadence the request was prepared at (see
[`docs/backtest_execute.md`](backtest_execute.md#data-sources)). `funding` can be prepared but not
swept yet:

| Method | Path | Purpose |
|---|---|---|
| `POST` | `.../executeSweep/{requestId}` | Submit a sweep |
| `GET` | `.../executeSweep/{requestId}/{sweepId}` | Poll progress and the leaderboard |
| `DELETE` | `.../executeSweep/{requestId}/{sweepId}` | Cancel a running sweep |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/sensitivity` | Marginals and heatmaps |
| `GET` | `.../executeSweep/{requestId}/{sweepId}/runs/{runIx}/equityCurve` | A selected trial's curve — see the [shared equity-curve guide](equity_curves.md#sweeps-select-retain-and-fetch-curves) |

## Submitting a sweep

`POST .../executeSweep/{requestId}`

### Request body — `ExecuteSweepRequest`

| Field | Type | Default | Notes |
|---|---|---|---|
| `strategyId` | string | — | required |
| `sweep` | [`SweepSpecRequest`](#sweep--sweepspecrequest) | — | required — the grid itself |
| `baseConfig` | [`SweepBaseConfig`](#baseconfig--sweepbaseconfig) | — | backtest config shared by every trial |
| `walkForward` | [`WalkForwardRequest`](#walk-forward-validation) | — | opt in to out-of-sample validation instead of a flat sweep |
| `equityCurve` | [`EquityCurveRequest`](equity_curves.md#sweeps-select-retain-and-fetch-curves) | `{mode: "auto"}` | select retained trial curves and their default response transform |
| `storeSignals` | boolean | `false` | store signals for every trial; keep `false` for normal sweeps |
| `shards` | integer ≥ 0 | `0` | requested horizontal shard count; `0` selects automatically |
| `minTradeFloor` | integer ≥ 0 | `30` | trials below this trade count are flagged (`belowTradeFloor`) but stay in the results |
| `offset` | string | — | attach every trial late: a duration after the first data point or an ISO-8601 date-time, as a [backtest](backtest_execute.md#attaching-late-as-live-does) takes it |
| `offsets` | array of string, 2–16 | — | run the grid at several late attaches in one sweep, each value as `offset` takes it, and rank every parameter vector by its worst one. Not with `offset` or `walkForward`; see [Several attach offsets in one sweep](#several-attach-offsets-in-one-sweep) |
| `attachDelay` | string | `0s` | a duration from the notice to the first data point; adds to `offset`, or to each of `offsets` |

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
| `initialFunding` | number > 0 | `100` | |
| `feeRate` | number ≥ 0 | `0.001` | |
| `buyFeeRate` / `sellFeeRate` | number ≥ 0 | — | override `feeRate` per side |
| `feeLeg` | `RECEIVED` \| `QUOTE` \| `BASE` | `RECEIVED` | |
| `percentAmountToLock` | number, 0 < n ≤ 100 | — | |
| `emulator` | object `{kind, params}` | — | how orders are filled, see [Execution emulator](#execution-emulator) |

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
pool sets the fees. A rate other than the default, or `feeLeg: BASE`, is `400`; the defaults are
accepted and have no effect. `initialFunding` is in the quote asset and matters here, because the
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
| `landing` | `nextClose` in a sweep and in `/execute`; `worstOfNext` in a paper run | where an order fills: the close of the next bar; `worstOfNext`, the next bar's high for a buy and low for a sell, the worst price the next bar offered; `nextOpen`; or `immediate`, at the signal price. Name it to choose another; the emulator returned with the result carries the value that ran |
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
on the engine too: after an engine upgrade the same body is a new sweep, computed again.

Errors: `400` invalid spec (an `offsets` list that cannot be taken included), a `type` that can't be swept yet
(`funding`), or the expanded grid, times its offsets, exceeds the server limit · `404` `requestId`
not found or expired · `402` the strategy uses the pro indicators and your plan does not include them, see
[the pro indicators and your plan](qtscript.md#the-pro-indicators-and-your-plan) · `409` the strategy, as it was
compiled, no longer works with the current version of the platform (a release removed something it calls): nothing is
enqueued; register the strategy again and submit again · `429` sweep capacity or per-user concurrency limit reached.

## Polling progress and the leaderboard

`GET .../executeSweep/{requestId}/{sweepId}`

| Query param | Type | Default | Notes |
|---|---|---|---|
| `objective` | `sharpe` \| `sortino` \| `pnl` \| `maxdd` | sweep's own objective | re-score the leaderboard by a different objective than the one it was submitted with |
| `order` | `ranked` \| `natural` | `ranked` | `natural` returns every row, untruncated, in stable `runIx` order — use it to materialise durable trial rows |
| `ranking` | `plateau` \| `raw` | `plateau` | how the `ranked` view is ordered; ignored when `order=natural` |
| `offset` | string | — | only for a sweep submitted with [`offsets`](#several-attach-offsets-in-one-sweep): read the sweep at this one offset. A value that is none of the sweep's offsets is `400`. No effect on a sweep submitted without `offsets` |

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
      "sortino": 2.10, "pnl": 812.40, "pnlPct": 8.12, "cagr": 0.31,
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
      "sortino": 1.18, "pnl": 301.20, "pnlPct": 3.01, "cagr": 0.11,
      "maxDdPct": 9.8, "trades": 64, "winRate": 0.531,
      "belowTradeFloor": false, "aborted": false, "runtimeMs": 790,
      "byOffset": [
        {"offset": "6m",  "attachedAt": 1765966562000, "runIx": 12,  "sharpe": 1.84, "sortino": 2.10, "pnl": 812.40,
         "pnlPct": 8.12, "cagr": 0.31, "maxDdPct": 6.4, "trades": 118, "winRate": 0.576,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "10m", "attachedAt": 1765966802000, "runIx": 56,  "sharpe": 1.31, "sortino": 1.62, "pnl": 544.70,
         "pnlPct": 5.45, "cagr": 0.19, "maxDdPct": 7.9, "trades": 91, "winRate": 0.549,
         "belowTradeFloor": false, "aborted": false},
        {"offset": "14m", "attachedAt": 1765967042000, "runIx": 100, "sharpe": 0.92, "sortino": 1.18, "pnl": 301.20,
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

### A strategy that detaches

A trial whose strategy asks to leave its source with `detach` stops reading there, as a [backtest](backtest_execute.md#a-strategy-can-end-its-backtest-early)
does: its row counts the trades of what it read and ranks like any other. In a grid sweep, `state.completed` adds up the data points the
trials were given, so it can be below `state.size` while the sweep is `COMPLETED`; `progress` counts trials and is complete either way.

## Walk-forward validation

Add `walkForward` to `executeSweep`'s body to test whether the winning parameters keep working,
not just which ones won. The data splits into sequential folds; each optimizes the full grid on
its own window and is scored **only** on the window immediately after — data its winner was not
chosen on. Omit the block and nothing about the sweep changes, including the response shape.

The cost is why it's opt-in: `folds × totalRuns` backtests, so 4 folds over a 500-point grid is
2004 runs where the plain sweep is 500. A request exceeding the server's sweep budget is a `400`.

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

Errors: `404` sweep not found.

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

## Visualizing a winner: equity curve

The shared [equity-curve guide](equity_curves.md) covers sweep retention modes, leaderboard
pointers, read-time query parameters, response transforms, metadata, plotting, and the manual
reproduction path when a trial curve was not retained.

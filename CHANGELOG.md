# Changelog

All notable changes to the QTSurfer OpenAPI contract are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). While the API is
pre-1.0, its version follows the version in `openapi.yaml`.

## [Unreleased]

## [0.128.108] — 2026-12-30

### Added

- `initialFunding` can name an amount per quote currency, `{"SOL": 10, "WETH": 0.5}`, in the `baseConfig` of a
  backtest, a sweep and a sweep group, and in the `paper` block of a live run. A number still works. A `paper`
  block is returned with the form it was given in, so `initialFunding` there can be a number or an object.
- Each entry of a sweep group's `datasets` says its `currency` and `funding`.
- A paper account lists the positions it lost in `lostPositions`.
- With `initialFunding` by currency, an instrument quoted in a currency with no amount is left out of the
  paper simulation and the others go on: the paper read lists it in `unfunded`, and with `output: mix`
  each of its `BUY` or `SELL` hints is answered with a `refused` item.

### Changed

- A sweep group whose datasets start with different amounts has no `funding` in `runInfo.economy`.

### Documentation

- A position open at a restart can be lost, not always: the platform keeps it when it can rebuild it.
- `gaps` of a paper account counts positions lost, one per instrument each time.

## [0.128.107] — 2026-12-30

### Changed

- `1w` and `1q` bars open on a Monday at 00:00 UTC, in runs, resampled datasets and candle imports. They opened on a
  Thursday. A `1w` bar now covers the week an exchange's weekly candle covers; `1q` stays 91 days, now 13 of those weeks,
  not a calendar quarter. A run at either width gives different bars than before.
- `percentAmountToLock` is now `entryPct`, in `baseConfig` and in the `paper` block, and responses (`economy`, the
  `paper` block of a run) say `entryPct`. Requests may still use the old name, which is deprecated; sending both is a `400`.

### Fixed

- A candle dataset whose weekly rows open on a Monday lost its first bar and dated the rest four days early.
- A single backtest sizes each entry with `entryPct`, as a sweep and live paper do. It took it as the whole budget of the
  strategy, so a strategy holding several entries invested less than in a sweep. Its results change.
- A sweep that varies `lockPcnt` while `baseConfig` names a share now runs each value of the axis; the share of
  `baseConfig` was applied over it and every run came out the same. A `lockPcnt` in the `params` of a single backtest
  wins over `baseConfig` too.

### Documentation

- The sweep guide says how to reach the run of a vector at each offset from a group with `offsets`, and its example of entries
  and wins accounts for every offset.

## [0.128.106] — 2026-12-22

### Added

- A sweep group takes `offsets`: the grid runs at each of 2 to 16 attaches on every dataset, and a vector is scored over
  datasets and offsets together. `offset` in the query of the read makes the leaderboard of one of them. The response
  carries `offsets`, a vector `runs`, and each item of `byDataset` its `offset`. Groups without `offsets` do not change.
- `POST /backtest/user/{type}/executeSweepGroup/validate` says what a group would run without starting it, and lists every
  offset that falls outside the data of a dataset. New schema: `SweepGroupValidation`.

### Fixed

- `feeRate`, `buyFeeRate`, `sellFeeRate`, `initialFunding` and `percentAmountToLock` outside their published limits are now
  `400` with the `field`. A backtest or a sweep used to accept them.

### Documentation

- The signals guide tells a strategy to check that a key of a notice's `data` is there before reading it.

## [0.128.105] — 2026-12-22

### Added

- `GET /backtests` lists your own backtests, sweeps and sweep groups whose result can still be read, the last one submitted
  first, with their status and the path of their result. `kind` and `strategyId` narrow it, `limit` and `cursor` page it.
  It takes the `backtests` : `read` scope. New schemas: `BacktestList`, `BacktestSummary` and `BacktestKind`.
- `rank` accepts several metrics, the most important first, as in `winRate,totalPnlPct,profitRatio`. The three names a sweep
  group already took order as they did; `totalPnlPct` is accepted as another name for `total`.
- `rank` also orders a sweep submitted with `offsets`, by what each vector did across its offsets instead of by its worst
  one. The entries then carry the figures in `acrossOffsets` (new schema: `SweepAcrossOffsets`) and the response echoes
  `rank`. Without `rank` nothing changes.

### Changed

- The `rank` of a sweep group, in the request and in the response, is a text and no longer a closed list of values.

### Documentation

- The guides no longer say that notice data is read as it was sent, or that a paper run has a default `landing` of its own.

## [0.128.104] — 2026-12-22

### Added

- A value of a notice's `data` or of `attachContext` may be a number or a boolean, not only a text. It is kept, read by the
  strategy and returned as text: `37` as `"37"`, `1.50` as `"1.5"`, `true` as `"true"`. New schemas: `NoticeDataValue`, for
  what is sent, and `AttachContextText`, for what the results of a backtest and a sweep return.
- The `429` of the limit on requests per address carries `Retry-After`. The authentication guide says how to read the
  `X-RateLimit-*` headers, what a `429` without `Retry-After` means, and which requests are safe to send again.

### Changed

- A paper run that names an emulator that prices a pool and leaves `landing` out fills at the close of the next bar,
  `nextClose`, as a backtest and a sweep do. Before, it was `worstOfNext`. A run already started keeps what it has, and a
  run that names no emulator does not change.

### Documentation

- `storeSignals` has no effect on a sweep, which keeps no signals of its runs.
- A backtest has no deposits or withdrawals after `initialFunding`.
- What a dataset tells without downloading it, and what it does not keep.

## [0.128.103] — 2026-12-20

### Added

- `GET /plans` lists every plan of the platform with its limits, from the smallest to the largest, with no credential,
  so a client can show what a change of plan gives. Each plan has the limits of `GET /account`, with the same meaning.
- `GET /account` has the limits of live runs: `maxLiveRuns`, `maxDetachedRuns`, `sandboxMinMinutes`, `maxDexPools` and
  `liveInstrumentWildcard`.
- A `400` about one field of the body carries `field`, the path of that field (`strategyId`, `walkForward.folds`,
  `baseConfig.feeRate`), with a `reason`. New reasons: `MISSING_FIELD`, `VALUE_OUT_OF_RANGE` and `VALUE_NOT_ALLOWED`.
  The messages and statuses do not change.
- `runInfo.economy.currency` is the currency `funding` is counted in, the quote currency of the instrument (`USDT` on
  `BTC/USDT` and on `BTC/USDT:USDT`); in a sweep group, only when every dataset's instrument has the same one. It does
  not change `configHash`.
- The `progress` of a sweep has `completed`, `failed` and `cancelled`, how the sweep ended run by run; on a finished
  sweep they add up to `total`. The `progress` of a sweep group has `runsCompleted`, `runsFailed` and `runsCancelled`.
- `POST /backtest/{exchangeId}/{type}/executeSweep/{requestId}/validate` checks a sweep's body without running it and
  answers `totalRuns`, `gridSize`, `shards` and every offset outside the data, with its reason.
- `GET /live/{runId}` and `GET /strategy/{strategyId}/live` carry `feed`: whether the run has anything to read, the
  subscriptions that feed it with their free places, and a `warning` on a waiting run that nothing feeds.

### Changed

- `DELETE` of a sweep cancels only a running one. A sweep that has already ended is left as it ended, and the answer
  carries its `status` (`COMPLETED`, `PARTIAL` or `CANCELLED`); before, it was marked `CANCELLED`. A sweep that does
  not exist or has expired is `404`, as the contract said.
- A sweep, its sensitivity and the curves of its runs answer `404` to an account other than the one that submitted it.

## [0.128.102] — 2026-12-20

No field of the contract changes its shape in this version. The keys of a notice's `data` and of `attachContext` take
letters of either case; several sentences said something the API does not do, or left out what it does, and now say what
it does.

### Changed

- A key of a notice's `data` and of a backtest's or a sweep's `attachContext` may hold letters of either case
  (`delaySec`), as before starting with a letter, in parts of letters, digits and `_` separated by `.`, up to 64
  characters. The case is kept as sent, and the strategy finds a key by its exact text. The same rules hold on both
  paths, so a key that a live notice carries is one a backtest can replay. Two keys of one map that differ only in case
  (`delaySec` and `delaysec`) are `400`, naming both. `getDataKey` returns the keys in ascending order of their
  characters, upper case before lower case.

### Added

- The guide of live runs has the table of the body of `POST /strategy/{strategyId}/live`, each field with its type,
  default and effect, the body of `PATCH /live/{runId}`, and the routes it lacked: the paper totals, accounts and curves
  of all your runs, the totals, instruments and PnL of one paper run, the recording of an attachment's signals and
  the rotation and revocation of a stream URL.
- The scopes of the authentication guide cover those routes, and the listings: `live:read` for the reads, `live:write`
  to delete a recording, `live:execute` to attach or detach a source, and `exchanges:read` for `GET /listings/{exchangeId}`.
- The table of request size limits lists every route that reads a body: the signal channels, their notices, offers,
  codes and subscriptions, the webhook, the commands, the attachments and the collections were missing. A route that
  takes no body has no cap.
- The table of `POST /datasets/imports` has `collectionId` and `meta`.
- `eventTsMs` is the market time of a hint and the clock of the closed trades (`openedAtMs` and `closedAtMs`);
  `emittedAtMs` is when it was published and is later when a run catches up, so hints are matched with trades on
  `eventTsMs`. A `BUY` or `SELL` hint is not a fill.
- `runInfo.economy.funding`, `initialFunding` and the sweep's `baseConfig` say that funding is in the quote currency of
  the instrument.
- `backtestEnabled` and `backtestFakeExecution` are settings of the backtest job: they are not in `declaredProperties`
  and `execute` refuses them in `params`. The name of a QTScript strategy is a quoted text or one identifier.

### Fixed

- `POST /datasets/imports` accepts a body large enough for the documented `meta`. The guide already allowed up to 16
  keys and 4096 bytes of `meta`, which a smaller body could not hold; the table of request size limits now lists the
  size of this route with the others.
- The result examples add up. With the default funding of 100, `pnlTotalPercent` of the `execute` example is `42.75`
  for a `pnlTotal` of `42.75` (its equity curve now ends on `142.75`), the sweep rows have `pnl` equal to `pnlPct`
  (`8.12`, `5.45`, `3.01`) and the `pnl` of each cell of the sweep-group example is its `pnlPct`. A percentage is
  `pnl` over the funding, and `pnl` is in the quote currency of the instrument.
- The cost of a walk-forward sweep is `folds × (grid size + 1)`, as `walkForward.totalRuns` already said: 4 folds over
  a 500-point grid are 2004 runs, not `folds × totalRuns`. What a request is refused for is `folds × grid size` over
  the platform's ceiling on the runs of one sweep.
- `equityCurve.mode: auto`, the default of every sweep, retains no curve, exactly as `none` does: no row has an
  `equityCurve` and `GET .../runs/{runIx}/equityCurve` answers `404` for every trial. The text said that `auto` kept
  curves within size limits. To have curves, ask for `topN` or `topPct`. The description of the curve route also no
  longer says that only the winners of the ranking have one.
- With an `amm` emulator, or `auto` on a DEX, `feeRate` at its default and `feeLeg` as `RECEIVED` or `QUOTE` are
  accepted and have no effect; any `buyFeeRate` or `sellFeeRate`, any other `feeRate` and `feeLeg: BASE` are `400`. The
  guides of `execute`, of the sweep and of paper trading, and the `ExecutionEmulator` schema, now say the same.
- The `paper` block of a live run no longer claims "the same defaults and limits" as a backtest's `baseConfig`: the
  fields mean the same, and what differs is said on each field. `initialFunding` has an upper bound only in paper,
  `percentAmountToLock` defaults to `10` on a shared account and to all the free balance with `accounts: instrument`,
  an omitted `emulator` is chosen from the run's sources, and `landing` of `amm` defaults to `worstOfNext`.
- The `stage` of a run is `SANDBOX` or `LIVE`, in upper case, and the `stage` of a signal is `sandbox` or `live`, in
  lower case: the same two stages, said where each is described.
- A plan that may not broadcast gets `402` when it asks for a stream URL, at start or when rotating it, not `429`.
- The idempotency of an execution is `(prepareJobId, strategyId, storeSignals, equityCurve, baseConfig, params, offset,
  attachDelay, attachContext)`; the equity-curve guide had a shorter tuple.
- The status of the three kinds of job is read with one expression that cannot read a sweep's own `status` by
  mistake, and the `202` with an empty body is dealt with first.
- A native import (a per-trade import) with no `dex.id` or `dex.version` is `400`, also when a `cadence` was sent for a
  network that has no candle source and was ignored.
- `version` of an upload or an import that `failed` holds only `datasetId` and `id`, and the answer can come without
  it: read `error`. It was said to be there like on `ready`.
- A position lost when a run is promoted from the sandbox to `live` is a gap, as one lost at a restart is, and the
  guides say so. With `output: separate` and a shared account a gap names no instrument; only `output: mix` does.
- The authentication guide names every route that takes no bearer token (`GET /signals/channels/public` and
  `POST /signals/hook/{hookKey}` besides the two it named), says that the `403 error code: 1010` of the REST routes is
  another refusal than the one a live WebSocket connection can meet, and defines `$TOKEN`; the market-data examples
  use `$TOKEN` too.
- The guides of the strategies: the `Watcher` example imports what it uses and implements `getInterval()`, the example
  that creates an information signal is the `onChange` of a listener, and the message of an unknown pro indicator is
  shown cut and says that the names are case-sensitive (`zScore`, not `zscore`).

## [0.128.101] — 2026-12-19

### Added

- A backtest and a sweep can give the strategy the data a notice carries live: `attachContext` on `execute` and
  on `executeSweep`, a flat map of text to text with the limits of a notice's `data` (up to 32 entries, keys such as
  `risk.score`, string values of 1 to 256 characters). The strategy reads it in `onAttach` through `getData`,
  `hasData`, `getDataCount` and `getDataKey` (`$context` in QTScript), as it does live; without it they answer `""`,
  `false` and `0`, as before. The other fields of the strategy's context are unchanged. A key or value outside the
  limits is `400`, and `{}` or `null` is the same as leaving the field out.
- It is part of the job or the sweep: the same request with another `attachContext` is another `jobId` or `sweepId`,
  and a request without it keeps the id it had. A sweep gives the same map to every run, at every offset of `offsets`
  and in every `walkForward` fold. `executeSweepGroup` does not take it yet and answers `400`.
- The result of `execute`, and the `202` and the result of `executeSweep`, echo `attachContext` as sent, and have none
  when the request sent none.
- The Java and QTScript guides, and the signals guide, no longer say that a backtest has no notice data: each has a
  strategy that skips a source above a `risk.score` threshold, run with and without `attachContext`.
- Every result says what produced it: `runInfo`, in the result of `execute`, in every view of the result of
  `executeSweep` (the ranked list, `?offset=`, walk-forward) and in the result of `executeSweepGroup`. It has
  `engineVersions` (always a list, each version once, in ascending order of version, each part compared as a number;
  more than one when a sweep or a group was computed by more than one), `apiVersion`, `contractVersion`, `emulator`
  (`{"kind": "classic"}` when the request named none), `economy` (`funding`, `buyFee`, `sellFee`, `feeLeg`,
  `percentAmountToLock`, every default filled in; the fees are the ones charged: with the `classic` emulator, which
  `auto` with `venue: cex` stands for, and its default `feeModel`, `fixed`, they are its own `buyFeeRate` and
  `sellFeeRate` when its `params` give them and otherwise the rate the run has for that side; with a `feeModel` that
  has no rate per side (`makerTaker`) there is no `buyFee` or `sellFee`, as for a pool, and the `params` of the
  `emulator` hold the fees; a pool emulator has no fee rates and `feeLeg` is `QUOTE`; a field that a parameter of a
  sweep sets for each run is left out), `firstDataAt` (epoch milliseconds, like `attachedAt`;
  only in the result of `execute`) and `configHash` (`sha256:` and 64 lower case hexadecimal digits). A field that does
  not apply is left out, and none is ever `null`. `configHash` is a fingerprint of the values the run used, not of the
  text of the request: a default left out and sent explicitly give the same value, and so does a different key order;
  the versions are not among its inputs. A result that predates the block does not have it.
- `byDataset` of a vector of `executeSweepGroup` has `entered` in every cell: `true` when the run did not abort and
  closed at least one trade, the rule `entries` counts by.
- A paper run says what produced it too: `runInfo` in `GET /live/{runId}/paper`, in `GET /live/{runId}/paper/summary`
  and in each group of `GET /live/paper/summary` with `groupBy=run` (a group of a strategy or an instrument adds runs
  and has none). It is the `runInfo` of a backtest without `emulator` and `economy`: `engineVersions` (each version
  that has run it once, in ascending order of version; more than one when the run was started again by another),
  `apiVersion`, `contractVersion`, `firstDataAt` (epoch milliseconds, the first data point the strategy was given; the
  data a run is replayed from before it starts counts) and `configHash` (`sha256:` and 64 lower case hexadecimal
  digits). `apiVersion`, `contractVersion` and `configHash` are always there; `engineVersions` and `firstDataAt` are
  left out, never an empty list or `null`, for a run that was started before they were recorded until it is started
  again (and `firstDataAt` is then the first data point of that start). `configHash` is made of the strategy and the
  `paper` block it was started with: leaving out `accounts` or `emulator` (which is `auto`) and sending that value
  give the same hash, `percentAmountToLock` left out is not any value, and the
  `output` is not an input; the instruments and sources the run reads are not either, so attaching or detaching them
  never changes it, and neither do the versions, the strategy `params`, the name and the visibility.
- Each account of `GET /live/{runId}/paper` says what it trades on: `effective`, with the `emulator` and the `economy`
  of a backtest's `runInfo`, every default filled in: for a run that named no emulator, or left it to its sources
  (`auto`), the kind picked for the account when it opened (`{"kind": "classic"}`, the default execution, on an
  exchange), and `percentAmountToLock` is the share an entry locks when the strategy does not size it itself, which
  without one in the `paper` block is the default of the account mode. It is left out for an account that has not recorded it, which a run
  started before this can lack until it is started again.

### Changed

- `winRate` and `profitRatio` of a vector of `executeSweepGroup` (0.128.100) are left out when they have no value
  instead of being `null`, and are no longer required: `winRate` when the vector has no entries (`entries: 0`),
  `profitRatio` when it has none and when no entry lost (which still ranks as the best; `entries` tells the two
  apart). No field of a leaderboard entry or of a `byDataset` cell is ever `null`. A client that read these keys as
  always present will find them missing for those vectors.

### Fixed

- `ExecutionEmulator` said that `execute` refuses `emulator` with `400`. It accepts it, runs on it and returns it in
  `emulator` of the result, and so the description says now.

## [0.128.100] — 2026-12-18

### Added

- A sweep over several of your datasets: `POST /backtest/user/{type}/executeSweepGroup`, with `GET` and
  `DELETE` on `.../executeSweepGroup/{groupId}`. It runs one grid, with one seed and one `baseConfig`, as an
  ordinary sweep on each dataset over the whole span of its current version, and ranks every parameter vector
  across the datasets. Nothing has to be prepared first. Name the datasets with `collectionId` (and
  `excludeDatasetIds` to leave some out) or with `datasetIds`, exactly one of the two. The submit freezes the
  selection and answers with it, in ascending order of `datasetId`: `{datasetId, versionId, name, instrument,
  from, to}` for each, with the `requestId` and `sweepId` of that dataset's own sweep, which the existing
  sweep routes read. A dataset that is missing, not yours, deleted, without a ready current version, of the
  wrong kind for `{type}` or longer than your plan's `maxRangeDays` is `400`, and the message names every one;
  so is an excluded id that is not in the collection, and a group of fewer than two datasets. `offset` and
  `attachDelay` apply to every dataset, and an attach that falls outside the data of one is `400`; `offsets`
  and `walkForward` are `400`. `equityCurve` chooses, in each dataset's sweep, the trials that keep a curve. A group counts as one of your
  running executions. The same submit answers with the same `groupId` and `queued: false`.
- The result scores each parameter vector over the datasets that have finished: `datasets`, `entries` (the
  datasets where it closed at least one trade and did not abort), `wins` (entries with `pnlPct` above zero),
  `winRate` (`wins` over `entries`, `null` with no entry), `profitRatio` (the `pnlPct` of the entries that
  gained over that of the entries that lost, `null` when none lost, which ranks as the best),
  `totalPnlPct`, `aborted` and `byDataset`. Every sum is of `pnlPct`, never of `pnl`, since a collection mixes
  currencies. `rank` chooses the order: `winRate` (the default, then `profitRatio`, then `totalPnlPct`),
  `profitRatio` or `total`. Vectors with an entry come first, and a vector aborted on any dataset comes last.
  `status` is `RUNNING`, `COMPLETED`, `PARTIAL` (with `failed`) or `CANCELLED`, and `progress` counts datasets
  and runs. `gridIx` of a vector is its `runIx` in the sweep of each dataset, which opens the dataset's own
  leaderboard and curves.

## [0.128.99] — 2026-12-18

### Added

- A sweep can run its grid at several late attaches: `offsets` on `executeSweep`, 2 to 16 values,
  all durations or all ISO-8601 date-times, each one as `offset` takes it. It is `400` together with `offset` or
  with `walkForward`, and `attachDelay` adds to every value. The values are sorted and counted once by what they
  resolve to, so the same offsets in another order or spelling are the same sweep. Every parameter vector runs
  at every offset: `totalRuns` is the grid size times the number of offsets, and the submit now returns
  `gridSize`, the grid alone, with the `offsets` and `attachDelay` it took. Both the plan's grid limit and the ceiling
  on the runs of a sweep count the grid times the offsets. An offset the data rules
  out fails the sweep, naming it.
- The result of such a sweep ranks parameter vectors, not runs (`view: robust`). Each entry carries the row
  of the vector's worst offset (for `maxdd`, the highest drawdown) and, new in `SweepRunRow`, `offset`,
  `attachedAt`, `vectorIx`, `offsetsDone`, `complete` and `byOffset`, its row at each offset. `aborted` and
  `belowTradeFloor` are `true` when any offset has them. Vectors that finished at every offset come first, then
  those still missing one, then those with an aborted run. `leaderboardSize` and `truncated` count vectors.
- `runIx` of such a sweep is `offsetIx × gridSize + vectorIx`. `order=natural` stays flat, one row per run,
  each row with its `offset` and `attachedAt`.
- `offset` on `GET .../executeSweep/{requestId}/{sweepId}` reads the sweep at one of its offsets alone
  (`view: offset`), with its plateau scores, `deflatedSharpe` over that offset's grid and that offset's `pbo`. A
  value that is none of the sweep's offsets is `400`, and the message lists the offsets.
- `offset` on `GET .../sensitivity` aggregates the runs at one offset; without it each vector counts once, at
  its worst offset, and the response says which in `view` and `offset`.
- The result of such a sweep carries `offsets`, `attachDelay`, `gridSize` and `attaches`: per offset,
  `attachedAt` and its own `pbo` and `pboSplits`. The top-level `pbo` is the highest of them. Its `offset`
  and `attachedAt` are there only with `view: offset`.

## [0.128.98] — 2026-12-17

### Added

- A backtest and a sweep can attach the strategy late, as live attaches it when a notice arrives: `offset`
  (a duration after the first data point, such as `10m` or `1h30m`, or an ISO-8601 date-time) and
  `attachDelay` (a duration, `0s` by default), which add up. The strategy sees nothing before the first data
  point at or after the attach, and `onAttach` runs on that point. A bar is delivered whole.
- The result of such a backtest, and of such a sweep, says where it attached: `offset`, `attachDelay` and
  `attachedAt` (epoch milliseconds). The submit of a sweep echoes `offset` and `attachDelay`.
- A late attach before the data starts or past its end is `400`; one the data rules out, but not its range,
  fails the run saying where the attach fell and where the data ended.

## [0.128.97] — 2026-12-17

### Added

- The trade outcome of a strategy, next to its other KPIs: `grossProfit` and `grossLoss` (the PnL of the
  winning trades, and of every other trade as a positive amount), `averageWin`, `averageLoss`,
  `payoffRatio` (`averageWin` / `averageLoss`), `profitFactor` (`grossProfit` / `grossLoss`), `expectancy`
  (average PnL per trade) and `recoveryFactor` (net PnL / maximum drawdown). A trade of zero counts as a
  loss of nothing. A ratio that cannot be defined (no win, no loss, nothing lost, no trade, an equity that
  never fell) is absent, never 0.
- In a backtest's `results`, in each row of a sweep's leaderboard, and in a paper account's `kpi`.
- In the paper totals of `GET /live/{runId}/paper/summary` and `GET /live/paper/summary` (every `groupBy`),
  over the closed trades of every account added: the gross sums add and the ratios are computed again on
  them. There is no `recoveryFactor` in a total, since drawdowns do not add.

## [0.128.96] — 2026-12-16

### Added

- `GET /live/paper/accounts` reads every paper account of your runs in one paged read: what an account of
  `GET /live/{runId}/paper` says (funding, equity, realised and unrealised PnL, trades, gaps, KPIs) and the
  run it belongs to. Its cursor is a position, so a run started while you page does not move the next page.
- `GET /live/paper/equity` reads the curves of your paper runs in one read: `groupBy=currency` adds the PnL
  of every account of a currency on the grid of `interval`; `groupBy=account` gives one small curve per
  account, paged like the accounts.
- Both take the filters of `GET /live/paper/summary` and carry an `ETag`.

### Changed

- `GET /live/paper/summary` counts and lists only runs with a paper account (in `currency`, when it is
  given): `limit` counts the groups or items answered, no page is empty, and `_links.next` is there only
  while something is left. A run with no account in `currency` is no longer listed with empty `totals`.
- `GET /live/paper/summary?groupBy=instrument` covers every run the filters select: the `400` for too many
  runs is gone.

### Fixed

- `GET /live/{runId}/paper/equity` carries the `ETag` and answers `304` to `If-None-Match`, as this contract
  already said. It did not.
- `GET /live/{runId}/signals` serves a promoted run's signals of the `sandbox` stage to its owner, before
  the `live` ones (newest first: after them), each with the `stage` it was produced in, as this contract
  already said. Once a run was promoted, they were no longer served.


## [0.128.95] — 2026-12-15

### Changed

- `precisionMs` of an exchange listing event no longer says it is always "how much earlier" than `atMs`. For a `detected` event
  it is how much earlier it may have happened; for a `historical` one, whose `atMs` is the open time of the instrument's first
  candle, how much later. The guide and the schema descriptions of `atMs` and `precisionMs` say so. No field or value changed.

## [0.128.94] — 2026-12-12

### Changed

- `etaSeconds` of a sweep can be short as well as long, and its description says so. A sweep without walk-forward is now
  estimated from how fast its vectors are finishing, so its first figures are much lower than before.

## [0.128.93] — 2026-12-12

### Added

- `GET /listings/{exchangeId}` reads what happened to an exchange's instruments: first seen in its list, open for trading, halted, trading again, removed. Newest first, filtered by `segment`, `kind`, `symbol` and `sinceMs`, a page at a time through `_links.next`. An event is in the answer once it is as old as the delay of your plan, and the answer carries `delaySeconds` and `visibleUntilMs`. The new guide `docs/exchange_listings.md` has the events and how to follow an exchange.
- `GET /account` carries `listingDelaySeconds`, the delay of your plan.

## [0.128.92] — 2026-12-11

### Fixed

- The guides for backtests and sweeps say what 0.128.91 says: the `jobId` of `/execute` and the `sweepId` of a sweep depend on the
  engine that computes them.

## [0.128.91] — 2026-12-11

### Changed

- The `jobId` of a backtest (`/execute`) and of a sweep now depends on the engine that computes it: the same request after an engine
  upgrade is a new job, computed again, instead of being answered with the earlier result.

## [0.128.90] — 2026-12-10

### Changed

- A sweep and `/execute` whose `baseConfig.emulator` prices a pool (`amm`, or `auto` with `venue: dex`) and names no `landing` now land
  an order on the close of the next bar (`nextClose`); before, it landed on the worst price of the next bar (`worstOfNext`), which made
  almost every run look worse than it would trade. A `landing` you name is what runs, and the emulator returned with the result carries
  the value that ran. A paper run is unchanged.

## [0.128.89] — 2026-12-10

### Changed

- `docs/qtscript.md` says how a body configures an order before emitting it: `createBuySignal`, `createSellSignal`, `BuySignal`, `SellSignal`, `MarketHintSignal` and `OrderKind` are in scope without an import, and an example of a limit entry with a protective stop.

### Added

- The orders the simulated venue refused are reported. A sweep row carries `refusedOrders` (`{reason, count, firstDetail}` per reason) when the venue refused any order of that run, and a plain backtest raises the notice `strategy.orders-refused`. Before, a run whose orders were all refused read like one that chose not to trade.

### Fixed

- The `emulator` row of the `paper` fields table in `docs/live_paper.md` was cut off from the table by a blank line, so it showed as loose text. It is part of the table again.

## [0.128.88] — 2026-12-09

### Added

- Execution emulator on `execute`. `baseConfig.emulator` (the same `{kind, params}` a sweep takes) chooses how the orders of a plain backtest are filled, and the result carries `emulator` as applied, with its defaults; a sweep row is reproduced by sending it back. An emulator that prices a pool sets its own fees: a `feeRate`, `buyFeeRate` or `sellFeeRate` other than the default is `400`. A plain backtest now also fills the orders that rest at the venue (limit, stop, an order an emulator lands on a later data point), keeps filling an order the strategy left when it detaches, and reports what it leaves open at the end of its data as the notice `strategy.left-open-at-end`.
- Live paper trading chooses its execution emulator. `paper.emulator` (`{kind, params}`, the same object as a sweep's `baseConfig.emulator`) sets how the accounts of a live run fill their orders: `classic`, `amm` (priced against a DEX pool, with the pool's own fees in the quote asset) or `auto`. `GET /strategy/{strategyId}/live` returns it with every default filled in, and `feeLeg` as `QUOTE` for a pool. The emulator is optional: a paper block without one, or with `{"kind": "auto"}` and no `venue`, leaves the choice to the platform, which decides when each account opens from what the run reads then. A run that reads Solana tokens through pump.fun's feed trades on `amm` with `pool: pumpCurve`, `graduation: continue` and `landing: immediate`; an exchange, and a block that sets fees of its own, keep the default execution; a run started with no source decides when its first source is attached. `{"kind": "classic"}` asks for the default execution on a pool. An attachment can name the emulator of its own instruments, `emulator` in `POST /live/{runId}/attachments`, for a run started with `paper.accounts: instrument`; it is returned inside the `source` of the attachment. A pool emulator fills an order on a later data point and does not report an order the pool refuses. 0.128.87 said paper trading does not take an emulator; it does now.

## [0.128.87] — 2026-12-08

### Added

- Execution emulator for sweeps. `baseConfig.emulator` (`{kind, params}`) chooses how the orders of `executeSweep`, walk-forward included, are filled: `classic` (fee model and slippage), `amm` (priced against a DEX pool: pump.fun's bonding curve, PumpSwap or a constant-product pool, with the pool's own fees in the quote asset) or `auto` (picks one from the venue). The sweep result carries `emulator` as applied, with its defaults. Without it nothing changes. `execute` does not accept it and answers `400`, and live paper trading does not take one.

## [0.128.86] — 2026-12-05

### Added

- Recording the signals of an attachment. A waiting run started with `storeSignals: true` records, for each source attached to it, the signals the run publishes about that source's instruments, into two Lastra files: one with the `info` series and one with the other signals. Each attachment says how its recording ended (`signalsUpload`, `signalCount`); `GET /live/{runId}/attachments/{attachmentId}/signals` gives the download addresses and `DELETE` on the same path removes the files. They count against `maxTotalStorageBytes`.

## [0.128.85] — 2026-12-03

### Added

- A `run:<runId>` channel on the live WebSocket connection (`asyncapi.yaml` 0.5.0), for the run's owner: a notice each time the run, its attachments or its deliveries change, naming what to read again (`changed`). It carries no state and keeps nothing.

## [0.128.84] — 2026-12-03

### Changed

- In the rare case a `dex` run fails for lack of data of its pool or token, `reason` says so (`The run could not start: the platform has no data of its pool or token. Try again later.`) instead of saying that the address is not a pool.

### Fixed

- A `dex` pool or token the platform will not follow, the one a run is started with included, does not fail the run: its attachment ends `DETACHED` (`REFUSED`, `CAPACITY` or `NO_DATA`) and the run waits for another source. The reference said such a start failed.
- A `dex` start with an instrument that is not an address, with more than one, or with a `ticker` type is refused with `400`. The reference said it was accepted and then failed.
- A `dex` start that sends `["*"]` or names no pool is refused with `400` on every plan. The reference said `402` on a plan without the wildcard.

## [0.128.83] — 2026-12-02

### Added

- `GET /live/{runId}/paper/summary`: a paper run's `accountMode` and one total per quote currency (`LivePaperTotal`), the same shape for a shared account and for one account per instrument. Amounts of one currency are added, never across currencies; ratios that do not add are given only for one shared account.
- `GET /live/{runId}/paper/instruments`: every instrument of a paper run in one list for both account modes, with `returnPct` and `returnBasis`, sorted (`sort`, `order`), filtered (`currency`, `instrument`, `open`, `minTrades`) and paged.
- `windows` on both: each total and item carries `pnl`, its realised PnL, trades and total PnL over each window, counted back from the run's `asOfMs`.
- `GET /live/{runId}/paper/pnl`: realised PnL, closed trades, wins and losses per hour or day, and the total PnL at each interval's end.
- `instruments=a,b,c` on `GET /live/{runId}/paper/equity`: several instruments' curves in one read (`LivePaperEquityCurves`).
- `GET /live/paper/summary`: the totals of your paper runs, grouped by run, strategy or instrument, filtered and paged.
- `paper` on each run of `GET /live` (`LiveRunPaperFigure`), for an account per instrument too.
- `partial: true` on a total whose accounts do not all have a value now.
- An `ETag`, and `304` to `If-None-Match`, on every paper read.
- `maxLiveInstrumentsPerRun` in `GET /account`.

### Changed

- An open position is valued as it stands at its instrument's price in the account's latest mark; before, it had no value whenever it had changed since that mark.

## [0.128.82] — 2026-12-02

### Added

- **A duplicate window per feed, `dedupeMinutes`.** When feeding a run from a subscription (`POST
  /signals/subscriptions/{subscriptionId}/runs`), `dedupeMinutes` (0 to 10080) sets a window during which a notice about an
  instrument the feed already attached is not attached again: no pool is followed, the run is not started again, nothing counts
  against the plan, and the delivery is `SKIPPED` with the new reason `DUPLICATE`. It counts from the feed's attachment. Left out,
  there is none, as before; `0` turns it off; sent for a run already fed, it is the one thing that changes. Each run of a subscription
  shows `dedupeMinutes` when it has one.

## [0.128.81] — 2026-12-01

### Fixed

- Name the live attachment transition and nested instrument and trade schemas so generated clients
  expose stable type names. The JSON shapes are unchanged.
- Describe the signal page order as requested by the caller, including descending reads.

## [0.128.80] — 2026-12-01

### Added

- **`GET /live/{runId}/signals` reads newest first, and by instrument id and kind.** `order=desc` gives the newest signals first, with
  `_links.next` going back in time, so "the latest N" is one request; it answers without holding. `instrumentId` keeps the signals of
  one or more instruments by `instrument.id` (a pool's address: the way to ask for an instrument whose symbol is a short form of it),
  and `kind` keeps one or more kinds. Both are checked on each signal, so a page can come back short and still carry `_links.next`.
  `limit` now caps at 500. A cursor continues in the order it was given in.
- **`GET /live/{runId}/deliveries`**: what one of your runs received, across every subscription and channel that feeds it, with
  `status` to narrow it. Each delivery is a `SignalDelivery` with the `subscriptionId`, `channelId` and `channelName` it came
  through. The run's owner only.
- **`GET /live/{runId}/trades`**: the trades a paper run closed, newest first, kept with the run (unlike its signals), by `instrument`
  or `instrumentId`: account, instrument (`symbol`, and `id` for a pool), side, `openedAtMs`, `closedAtMs`, `heldMs`, `enterAmount`,
  `exitAmount`, `pnl` and `gainPct`.
- **`GET /live/{runId}/instruments`**: every instrument a run of yours reads or has read, those it reads now first, each with its
  `symbol`, `name`, `source`, latest `attachment`, `firstSignalAtMs`/`lastSignalAtMs` and, for a paper run, `paper` (trades, wins,
  PnL). The run's owner only.
- **Each attachment carries `transitions`**: every change it went through, with `state`, `atMs`, `reason` and `message`.
- **`GET /live/{runId}` carries an `ETag`** and answers `304` to an `If-None-Match` that names it, while the run reads the same.
- **`GET /live` gives each run `names`**: what the notices that attached its instruments called them, by instrument.

### Changed

- **`GET /live/{runId}/signals` says what a read waits for.** The answer holds what is there: it does not wait until `limit` signals
  exist, so a page can be short, and `_links.next` is present whenever there may be more. A running run with nothing to
  show yet may be held for a moment for a signal that arrives, and comes back as soon as one does, or empty; any other run (stopped,
  failed, waiting for a source, still starting) is answered at once. The hold is the server's and a request cannot lengthen it. An
  empty answer is not a reason to read again straight away: keep a pause of your own between reads. `availableSinceMs` is absent while
  nothing is retained yet (it was sent as a date in the year 1). Behaviour only: no route, parameter or field is added.

## [0.128.79] — 2026-12-01

### Added

- **Each `DeclaredProperty` says whether it is built in (`builtIn`).** `true` for one of the base properties the engine gives every
  strategy (`amnt`, `name`, `enabled`, `multiEntry`, `lockPcnt`, `minPcnt`, `minGain`, `whitelist`, `blacklist`, `warmUpMs`), `false` for
  one the strategy declares itself, so a client that shows a strategy's parameters can tell its own from the predefined ones without a list
  of names (which `reflected` does not give: `enabled` and `multiEntry` are reflected, `amnt` is not). A strategy that declares a property
  under a base name replaces it, and the entry is then its own. The list is not filtered: the base properties are valid sweep keys. It is
  in `POST /strategy`, `GET /strategy/{strategyId}` and the `200` of `POST /strategy/{strategyId}/validate`, and absent for a strategy
  registered before it existed (registering the same source again fills it in). Additive; no route changes.

## [0.128.78] — 2026-12-01

### Added

- **`GET /strategy/{strategyId}` carries `declaredProperties`, and each one a `type`.** The list of the keys a sweep or an execute
  param map accepts, which only `POST /strategy` gave, now comes back with the state of the strategy (`StrategyState`, so also in the
  `200` of `POST /strategy/{strategyId}/validate`): a strategy registered by API, or by another client, can be asked for its properties
  later. It is the same best-effort, not exhaustive list as in `POST /strategy`, read off the latest compilation, and it is absent when
  nothing was recorded for it (a compilation made before the list was kept; registering the same source again fills it in). It is never
  an empty list, because every strategy carries the engine's base properties. `GET /strategies` does not carry it. Each `DeclaredProperty`
  has an optional `type`, one of `int`, `long`, `double`, `boolean` or `string`, absent for a property of any other type and for a
  strategy registered before it existed. No route changes; both fields are additive.

## [0.128.77] — 2026-12-01

### Changed

- **A strategy can say how much of the account an entry takes.** `emitBuy(price, sizePercent)` (QTScript, and Java inside a window
  listener) gives that entry a size of its own, in percent of the account's funds, above 0 and up to 100, which wins over the run's
  `percentAmountToLock` and never locks more than the balance that is free; a value outside the range is an error in the strategy.
  `emitSell(price, sizePercent)` says how much of the open position the sell closes, and matters only in multiple-long
  execution (`LONG_MULTI`); in the default long execution a sell closes the position. At strategy-class level, in Java, the size is
  set with `setSizePercent(percent)` on the signal. No route changes.

### Fixed

- **The size of an entry is a share of the account's funds, not of what is left.** The guides and the descriptions of
  `percentAmountToLock` said an entry locks a percentage of the free balance, and the example had a second entry locking 20% of
  what the first left. An entry locks that share of the funds and never more than the free balance: with `20` on 1000, two open
  entries lock 200 each.
- **The `Score gate` example of the guides goes on past `onAttach`**, in QTScript and in Java, the same in both: it keeps the score of each
  source, enters only the sources that pass a threshold, sizes the entry by the score with `emitBuy(price, sizePercent)`, and sells and
  detaches on a target or a stop. The Java guide had no example of reading the `data` of a notice; it has this one. Both were compiled
  and run against the engine the platform runs.

## [0.128.76] — 2026-12-01

### Changed

- **The strategy of a run reads the `data` of the notice that attached its source.** The `data` of a signal-channel notice was
  text for buyers to read with it and "did not reach the strategy". It now does: the attachment the notice makes carries it, and
  `onAttach` reads it with `$context.getData(key)`, `hasData(key)`, `getDataCount()` and `getDataKey(i)` in QTScript, and the same
  four on the `StrategyContext` in Java. The values are the provider's text, as sent, and the limits of `data` do not change. An
  attachment that does not come from a notice, and a backtest, have no data. A later notice about an instrument the run already
  reads is answered with the attachment that exists, with the data it was made with. A `dex` pool or token that stops delivering is
  taken away with the `reason` `NO_DATA`, which was only described for a centralized exchange: its place in the plan is free again and
  the strategy's `onDetach` is told `REFUSED`. A run that waits, and that is given a `dex` pool the platform will not follow, no longer
  fails: the attachment ends `DETACHED` with the `reason` `REFUSED` or `CAPACITY` and the run waits for the next attach, as one that is
  already reading does; only a run started with such a pool fails, as before. The `data` of a notice may hold up to 32 entries,
  where it held 16: the other limits of `data` do not change, and a notice of up to 16 entries is accepted as before. The run's `attachments` show it too:
  `LiveAttachment` has a new optional `data` object, absent when there is none. No route changes.

## [0.128.75] — 2026-11-28

### Changed

- **How many collections an account can keep is a limit of its plan.** Until now it was one limit of the platform, the same for every
  account. `GET /account` now carries `maxCollections`, the values are in the Datasets guide (a new section, "Collections by plan"), and
  `POST /collections` past it is `429` with `reason: PLAN_LIMIT`, `retryable: false`. The platform's own limit stays above every plan and
  keeps `reason: COLLECTIONS_LIMIT`. An account that already has more collections than its plan allows keeps all of them and cannot
  create another until it is under the limit; nothing is deleted. Renaming, moving datasets and deleting a collection are not affected.

## [0.128.74] — 2026-11-27

### Changed

- **A notice's `ref` answers the notice it made only while that notice has not expired.** Until now the same `ref` sent to the
  same channel answered the first notice for good, so a provider that used the instrument as its `ref` could never alert about the
  same instrument twice: the second alert was answered as the first and delivered to nobody. Now the same `ref` answers the notice
  it made until that notice's `expiresAtMs` (the one the `202` returned); after that it makes a new notice, which counts against the
  rate of the channel like any other. A request retried within the notice's life is as safe as before. `POST /signals/channels/{channelId}/notices`
  and `POST /signals/hook/{hookKey}`, and the `ref` of `SignalNoticeRequest`, say so.

### Documentation

- **What a notice's `source` names, by market**, in the signal channels guide: a pair of a centralized exchange, the address of a pool of
  an EVM chain, and, on `solana`, the mint of the token, case-sensitive, which names the token and not a pool. The `ref` is the alert's,
  never the instrument's: the instrument is in `source`.

## [0.128.73] — 2026-11-27

### Added

- **A buyer holds one subscription to a channel at a time: `ALREADY_SUBSCRIBED`.** `POST /signals/subscriptions` answers `409` with `reason: ALREADY_SUBSCRIBED` when
  you already subscribe to the channel of the code and that subscription is not over: an `ACTIVE` one, or an `EXPIRED` one, which is what `renew` is for. The
  code is **not used**, so it stays valid. A subscription you cancelled, or that was revoked, does not count, so you can subscribe to the channel again. It is
  checked after `CODE_USED` and before the plan's limit, and the same code sent again by the same user still answers the subscription it gave (`200`). Subscriptions
  to one channel that were made before this rule are left as they are. `renew` with a code of another offer of the channel is still `OTHER_OFFER`; to move to that
  offer, cancel the subscription and redeem the code. The Signal channels guide says so.

## [0.128.72] — 2026-11-26

### Fixed

- **The backtest guide and the live guide, after the entry of 0.128.71 on a strategy that detaches.** In the backtest guide the new section "A strategy can
  end its backtest early" had been inserted in front of the paragraphs on `params` and `baseConfig`, which therefore sat under its heading; it now follows them,
  just before "Request body". In the live guide, the old bullet "A backtest ignores it" is removed: it contradicted the bullet that says a backtest stops
  there. No route, schema or behaviour changes.

## [0.128.71] — 2026-11-25

### Changed

- **A strategy that detaches its source ends its backtest or sweep run there.** `detach(...)` (QTScript `detach();`, Java `detach(instrument)`,
  `detach(context)` or a listener's `detach()`) was ignored in a backtest; now the run stops reading at that point and ends `Completed` with the
  results of what it read, and `onDetach` is told `STRATEGY`. A backtest reads one instrument, so detaching it ends the run. `state.completed` is the
  number of data points the strategy was given and can be below `state.size`; in a grid sweep it adds up the trials'. A strategy that never detaches is
  unchanged. Live runs already honoured it. The QTScript, Java, backtest, sweep and live guides say so, and that `detach` closes and cancels
  nothing: a strategy that takes its profit sells first and detaches after.

## [0.128.70] — 2026-11-25

### Changed

- Name the per-market import usage and newly minted signal code schemas so generated clients use
  stable type names. Their JSON shapes are unchanged.
- Version the live WebSocket contract as AsyncAPI `0.4.0`. The shared parameter update reply can omit
  `effectiveAtMs` while the run is waiting for a source. DEX signals can carry `instrument.id`, and
  system signals are available through REST history when requested. Sandbox replay retains a limited
  history without a fixed count or duration guarantee in the contract.

## [0.128.69] — 2026-11-24

### Added

- **Conditions in QTScript**: `isEqual`, `isNotEqual`, `isGreatThan`, `isGreatOrEqual`, `isLessThan` and `isLessOrEqual` are written on a
  `setup:` line like the other indicators, each as `isLessThan("oversold", "rsi14", 30)`: the name it registers, the indicator it reads
  and the number. A body reads the condition with `isValue("oversold")`, `true` when it holds and `false` when it does not, and `false`
  until the indicator it reads has a value; `isValue` takes the name of any indicator and is `true` when it has a value that is not 0.
  `isTrue`, which takes a function, stays Java-only. The QTScript guide lists the six names and their forms and has a section on
  `isValue`; the Java guide has the same section for `setupIndicators` and `AbstractWindowListener`.

## [0.128.68] — 2026-11-23

### Added

- **Collections of datasets**: a collection is a one-level folder for your datasets. `POST /collections`, `GET /collections`,
  `GET /collections/{collectionId}`, `PATCH /collections/{collectionId}` and `DELETE /collections/{collectionId}` create, list, read,
  rename (or change the description of) and delete one. A collection reports its `datasetCount`, and `datasetCountByType` when it
  holds datasets; `description` is absent when it has none. A dataset is in at most one collection, collections may hold datasets of
  any `type`, and a dataset's `name` stays unique among all your datasets, not per collection. Deleting a collection never deletes
  data: its datasets are kept and go back to the root. An id that is not one of your collections is `404` everywhere, exactly as one
  that does not exist. The number of collections an account can keep is limited: past it, `POST /collections` is `429` with
  `reason: COLLECTIONS_LIMIT`, `retryable: false` and no `Retry-After`; a plan change does not lift it. See "Collections" in the
  datasets guide.
- **`collectionId` on a dataset**: `Dataset` carries it when the dataset is in a collection, and leaves it out at the root (never
  `null`). `POST /datasets` and `POST /datasets/imports` take an optional `collectionId`, answered `404` before anything is created or
  counted when it is not one of yours; their `201` and `202` carry it only when you sent one.
- **`PATCH /datasets/{datasetId}`** moves a dataset into a collection, or back to the root with `{"collectionId": null}`. The body is
  exactly that one field, anything else is `400`. It answers the dataset, as `GET /datasets/{datasetId}` does.
- **`GET /datasets?collectionId=`** lists the datasets of one collection, or the ones at the root with `collectionId=none`; it combines
  with `includeDeleted`.
- The collection routes need the `datasets` scope: `read` for the `GET`s, `write` for `POST`, `PATCH` and `DELETE`, as the table in the
  authentication guide says.

## [0.128.67] — 2026-11-23

### Added

- **`name` and `language` of a strategy**, in the answer of `POST /strategy`, in `GET /strategy/{strategyId}` and in every entry of
  `GET /strategies`. The name is what the strategy calls itself: the name in the `strategy "Name"` header of a QTScript strategy,
  the public class of a Java one; it is absent when the source gives none. The language is `qtscript` or `java`. Until now a client that
  listed strategies had to read each source to name one, and a QTScript strategy could only be told from a Java one by its code. Strategies
  registered before today have their name from the same place.

## [0.128.66] — 2026-11-22

### Added

- **`$globalStore`** in QTScript, in a window, `onCommand`, `onAttach` and `onDetach`: the strategy's own state store, for state that
  belongs to no single instrument, a namespace apart from a window's `store`. In Java it is `getStateStore()` with no argument (and
  `getGlobalState()` in a window listener). It is not available in `init` or `instruments`; the compiler says so.

### Changed

- The QTScript guide no longer calls the builder's catalogue "free": only the pro indicators are marked as a tier.

## [0.128.65] — 2026-11-22

### Added

- **A strategy can leave a source by itself**: `detach()` in QTScript (in a window, in `onAttach { }` or in `onDetach { }`) and
  `detach(...)` in a Java strategy ask the platform to detach the source. It is applied before the next event, the attachment ends
  `DETACHED` with the `reason` `STRATEGY`, and the strategy's `onDetach` is told `STRATEGY`. See "A strategy that leaves a source" in
  the live execution guide. Called from `onDetach` it does nothing, because the source is already going.
- The signal type **`system`**, with `kind` `DETACH`, is the record of that request: `GET /live/{runId}/signals?type=system`. The
  history does not return it unless `type` asks for it, and the WebSocket channel never carries it.

## [0.128.64] — 2026-11-22

### Added

- **`resolveInstrument`** on an attachment (`POST /live/{runId}/attachments`) and on a subscription's run
  (`POST /signals/subscriptions/{subscriptionId}/runs`), `true` by default, shown on `LiveAttachment` and on the run of a
  subscription: how the strategy is told of a `dex` pool. With `true` its `onAttach` runs when the pool delivers its first
  candle, with the pair the candles carry; with `false`, at once, with a stand-in instrument made of the pool's address and
  `<exchange>:<segment>`. A centralized exchange's source accepts the field and ignores it. See "The instrument of a pool" in
  the live execution guide.
- **`instrument.id`** on the signals of a `dex` run (`LiveSignalInstrument`): the contract the signal is about, the pool's
  address or the token's mint. The `symbol` does not identify a token, since another can be issued under the same one.

### Changed

- The context of `onAttach` and `onDetach` of a `dex` source now carries its instrument (before, `getInstrumentCount()` was
  `0`), and by default `onAttach` runs when the pool delivers its first candle instead of when the source takes effect. Both
  guides say so.

## [0.128.63] — 2026-11-22

### Changed

- **Connors RSI smooths its two RSIs with Wilder's averages by default**, as it is usually defined; it used Cutler's simple averages. A strategy
  that calls `connorsRsi` gets other values than before, in a backtest, a sweep and a live run alike. `connorsRsi(String, int, int, int, boolean)`
  is the form that chooses: `true` takes the simple averages (the old values), `false` is the default. The QTScript guide lists the form.

## [0.128.62] — 2026-11-22

### Added

- **`uses pro.*` brings in all seventy-six pro indicators**, up from twelve: the statistics and risk families, the classic oscillators,
  channels and moving averages. `uses pro.<name>` brings in any one. The QTScript guide has a row for each, with its forms, the
  indicator it registers and the others registered beside it, and says which of them read whole bars (thirty-six) and which read the
  close (forty). A call that needs whole bars on a `ticker` strategy is warned about, as before. A window on a line that registers
  several indicators attaches to the first, whichever pro indicator it is.

## [0.128.61] — 2026-11-21

### Added

- A live run can read a Solana **token by its mint**: the segment `pumpfun` of `solana` follows a token from pump.fun's bonding
  curve to its PumpSwap pool as one series of one-second candles, so a token can be read before it has a pool. See "Solana: a
  token by its mint" in the live execution guide. The segment has no instrument listing
  (`GET /exchange/solana/pumpfun/instruments` answers `404`), and a live run reads it when `GET /exchanges` lists it in the
  `liveSegments` of `solana`. A mint that is not a token of pump.fun or PumpSwap, or that does not trade for a while after
  the run asks for it, is refused like any pool the platform cannot serve.

### Changed

- The `instruments` entry of a `dex` source (a live run's start, an attached source and a signal notice) is, on `solana`, the
  token's mint: a base58 key of 32 bytes, case-sensitive, kept exactly as sent. For the other exchanges it is still the pool's
  `0x` address, not case-sensitive.
- The text that said a live run cannot read a Solana pool and that `uniswap-v3` is the only protocol of a `dex` source no longer
  says which segments are open to a live run: `GET /exchanges` does.

## [0.128.60] — 2026-11-21

### Changed

- The contract and the guides no longer state values that are settings of the platform or that change with it: how often a listing or the
  counters of a run are refreshed, how many entries a listing holds and the least liquidity a listed pool has, waits and delays inside
  the platform, how long a history is kept, how deep the history of a source reaches, which hours the download routes serve, how often the account of a
  paper run is marked to market, how far back a run replays by default, or the names of internal components. They say what a
  client can rely on and point to the field of the response that tells the current value (`meta.updatedAt`, `meta.limit`,
  `meta.minTvlUsd`, `stats.asOfMs`). A capability that was described as the only one "today" now points to `GET /exchanges`, the list of
  exchanges and segments. The earlier entries of this changelog that stated such values were edited the same way.

## [0.128.59] — 2026-11-21

### Added

- The pools of Solana have a listing: `GET /exchange/solana/{segment}/instruments` answers, for each of its protocols (`orca`,
  `raydium`, `raydium-clmm`, `meteora`, `pumpswap`), the pools worth running in the same shape as the listing of Robinhood Chain, in
  `PoolDetail`, with `meta.venueType: dex`. It is refreshed periodically (`meta.updatedAt`). The pools are for importing as datasets
  and for backtesting: a live run cannot read a Solana pool yet (its segments are not in `liveSegments` of `GET /exchanges`).
  Guide: Market data ("Solana").

### Changed

- `PoolDetail.id` (and `baseAddress`, `quoteAddress`) is a base58 address on `solana`: 32 to 44 characters, case-sensitive, to be used
  exactly as listed. On an EVM chain it stays `0x` and 40 hexadecimal digits in lower case.
- `PoolDetail.feePercent` is no longer always present: it is left out when the source does not tell the pool's fee tier, which is the
  case of most pools of `solana`. Every pool of `robinhood` still carries it.

## [0.128.58] — 2026-11-20

### Added

- Signal channels: a user publishes notices about an instrument of a centralized exchange or a pool on a channel of theirs (`POST /signals/channels`, `POST /signals/channels/{channelId}/notices`, or the channel's secret `webhookUrl` with no token) and sells access to them as offers (`POST /signals/channels/{channelId}/offers`: a delay, how many runs one subscription feeds, how long it lasts, an optional `https` `purchaseUrl`), one single-use code per sale (`POST /signals/offers/{offerId}/codes`, shown once; `DELETE /signals/codes/{codeId}` revokes it and the subscription it gave). A buyer redeems a code (`POST /signals/subscriptions`), feeds up to the offer's number of its live runs from the subscription (`POST /signals/subscriptions/{subscriptionId}/runs`) and renews it with another code of the same offer (`.../renew`); each notice reaches those runs at the offer's delay as an attachment of the instrument, and `GET /signals/subscriptions/{subscriptionId}/deliveries` says what each delivery did, per run. Channels are `unlisted` (found by their `channelId`) or `public` (`GET /signals/channels/public`, no token, with their offers). New scope resource `signals` (`read`, `write`). The plan limits are in the Signal channels guide; the refusals carry `reason` tokens: `NOTICE_RATE_LIMIT` (with `Retry-After`), `CODE_USED`, `SUBSCRIPTION_RUNS_LIMIT`, `RUN_FED_BY_ANOTHER`, `SUBSCRIPTION_INACTIVE`, `OTHER_OFFER`, `DOES_NOT_EXPIRE`, `OFFER_LIMIT`, `CODE_LIMIT`.
- A dataset has a `meta`: a flat object of text to text that says how it came to be, written once when it is created and returned by `GET /datasets` and `GET /datasets/{datasetId}` (`{}` for an upload and for a dataset created before this). An import (`POST /datasets/imports`) records what it was asked for under `import.type`, `import.cadence`, `import.from`, `import.to` (the range requested), `dex.network`, `dex.contract`, `dex.id`, `dex.version`, `dex.factory`, `cex.exchange`, `cex.segment` and `cex.data_type`, leaving out a key that has no value. The import takes an optional `meta` of its own, of which only the keys `pool.*` and `user.*` are accepted: a key of the platform's, or of any other namespace, is `400`, as is a key that is not lower-case letters, digits and `_` in dot-separated parts (up to 64 characters), a value that is not a non-empty text of up to 256 characters without control characters, more than 16 keys, or a whole `meta` over 32 keys or 4096 bytes. `POST /datasets` does not take `meta` and answers `400` to it.
- `GET /account` returns `maxCexImportRangeHours`, the longest time range, in hours, of one import of a centralized exchange's history (`POST /datasets/imports` with `type: "cex"`). It is counted apart from `maxImportRangeHours`, which now speaks of a decentralized exchange's pool alone, so that a plan's range of history can reach weeks while a pool's stays small. A `cex` import over the plan's range is `400`.
- `GET /account` returns `maxConcurrentImports`, the number of dataset imports (`POST /datasets/imports`, of an exchange's history or of a pool) an account may have in flight at once, queued or running. A new import over it is refused with `429` until one has finished; an import frees its place when it is ready or has failed, without the client having to poll it. The `429` of `POST /datasets/imports` now also covers it.
- `reason`, the token that names the cause of an error, is now also returned for the causes that apply to any operation:
  `STRATEGY_OUTDATED` (`409`, a strategy compiled for an earlier version of the platform), `PLAN_REQUIRED` (`402`), `PLAN_LIMIT`
  (`429` without `Retry-After`), `INVALID_VALUE`, `INVALID_BODY` and `WRONG_FIELD_TYPE` (`400`) and `INTERNAL_ERROR` (`500`).
  Errors with other causes carry no `reason`, as before.
- An import of an exchange's history (`POST /datasets/imports` with `type: cex`) can be held by the size of the file instead of by hours: the API estimates the bars the range holds at its `cadence` and refuses, with `400` and `reason: IMPORT_TOO_LARGE`, a range whose file would be over your tier's `maxDatasetBytes`, saying how many days that cadence reaches; `reason: IMPORT_OUTSIDE_HISTORY` for a `from` earlier than your tier's history, and `reason: IMPORT_TOO_FEW_BARS` for a range of fewer than two bars.
- `GET /account` returns `maxCexHistoryDays`, how far back an exchange import may start, and `maxCexImportInstrumentsPerMonth`, how many different instruments of one market an account may import per calendar month (UTC). Over the latter an import is `429` with `reason: IMPORT_MONTHLY_QUOTA` and no `Retry-After`; importing the same instrument again in the month costs nothing and a failed import gives its place back.
- `GET /account/usage` returns `cexImportMonth` and `cexImportInstruments`, the instruments imported this month per market.
- The `429` of `POST /datasets/imports` for an account that already has as many imports in flight as its tier allows (`maxConcurrentImports`) carries `reason: IMPORT_CONCURRENT_LIMIT`. It stays `retryable: true` with its `Retry-After`, because it clears by itself when one of the account's imports ends; the other refusals of that endpoint are limits of the plan and are `retryable: false` with no `Retry-After`: the dataset count and the storage are `reason: PLAN_LIMIT` (they used to be sent as retryable, with a `Retry-After` and no `reason`), and the instruments of the month are `IMPORT_MONTHLY_QUOTA`. The dataset count of `POST /datasets` is `reason: PLAN_LIMIT` too.
- The `429` of starting a run with no `sources` when the plan's limit of runs left waiting for a source is reached carries `reason: WAITING_RUNS_LIMIT`, with no `Retry-After` (waiting does not fix it: stop one of them, give one a source, or change plan). The other limits of the plan on starting a live run keep `reason: PLAN_LIMIT`.

### Changed

- A signal delivery not due yet (`GET /signals/subscriptions/{subscriptionId}/deliveries`) no longer shows the notice's `source` and `data`: they are present from its `dueAtMs` on, so a subscription at a delayed level does not learn of the instrument before its time. `source` is no longer a required field of `SignalDelivery`.
- A live run can read several `dex` pools at once, on the same chain and protocol (attach each as its own source), up to the plan's
  limit on pools followed at once, which is now also counted when a run is started with a pool. A pool attached to a run that already
  reads another is read from the moment it takes effect: `warmFrom` above `0` is refused with `400`, and `0` or leaving it out is
  accepted. A `dex` pool is one address (`0x` and 40 hexadecimal digits, case does not matter) and is kept in lower case.
- A `dex` pool attached to a run that is already reading is taken away, without failing the run, when the platform cannot follow
  it: `DETACHED` with the `reason` `REFUSED` or `CAPACITY`, or `SAME_PAIR` when the run already reads another pool of the same pair
  (the strategy sees the pair, never the pool). The strategy's `onDetach` is told `CAPACITY` when the platform has no room, and `REFUSED` for the other two (`SAME_PAIR` included).
- `PUT /live/{runId}/params` (and `live.params`) on a run that reads no source (`state: WAITING`) keeps the new values for the run and publishes nothing: the run starts with them when its first source is attached. Its answer has no `effectiveAtMs`, so `effectiveAtMs` is no longer required in `LiveParamsUpdateResult`; for a run that reads a source it is returned as before.
- A source attached to a run started with `paper.accounts: instrument` needs its instruments named, as a start does: a wildcard (`*`, or a pair with a `*` on one side) is `400` on every plan. The plan's own rule on the wildcard is judged first, as before. A run with the shared account per currency, or with no `paper`, is not affected.

## [0.128.57] — 2026-11-11

### Added

- A live run can start with no market-data source and be given one afterwards. `POST /live/{runId}/attachments` attaches a
  source (the entry `sources` takes at start, with an optional `warmFrom` and a `ref` that makes a retry safe) and
  `DELETE /live/{runId}/attachments/{attachmentId}` detaches it; the run's `attachments` list them with their `state`
  (`ATTACHING`, `ATTACHED`, `DETACHING`, `DETACHED`, `REFUSED`). Several sources can be attached at once, on the same market
  feed. A run with no source has the new `state` `WAITING`: it holds no place on the platform and reads no data until one is
  attached. Attaching is limited by your plan (the instruments a run reads across all its sources, the `dex` pools you
  follow at once), the runs you keep waiting with none are limited by your plan at start, and a run counts toward the live-run limit only while a source is attached.
  Guide: Live execution ("Attaching and detaching a source").
- A strategy is told of each attach and detach. A Java strategy overrides `onAttach(StrategyContext)` and
  `onDetach(StrategyContext)`; a QTScript strategy declares `onAttach { }` and `onDetach { }`, where `$context` gives the
  attachment. `onDetach` runs for a source detached while the run goes on, not when the run stops or fails; to act before a
  run ends, send it a command and stop it once the command has been applied. Guides: Coding Java strategies, QTScript.
- Paper trading: detaching a source reports as gaps the positions open in its instruments. Guide: Paper trading on live runs
  ("Gaps").

### Changed

- `sources` of `POST /strategy/{strategyId}/live` takes one entry or none (before, exactly one). A run's `sources` lists the
  sources it is reading, and is empty while it waits.
- `POST /live/{runId}/commands` answers `409` to a run with no source attached.
- The sandbox trial counts only the time a source is attached.

## [0.128.56] — 2026-11-09

### Changed

- The `timestamp` column of a CSV dataset upload reads more forms. A date alone (`2010-06-29`) is midnight UTC; a date-time
  with no zone (`2010-06-29T14:30:00`, or with a space, `2010-06-29 14:30:00`) is UTC; seconds are optional; an offset or
  `Z` is honoured; epoch seconds, milliseconds and microseconds are read as before. Until now only a complete instant
  (`2010-06-29T00:00:00Z`) was accepted, although the guide said ISO-8601, so a daily series that carries dates alone
  could not be uploaded. Day-first and month-first dates are still not accepted (they are ambiguous). A timestamp in none
  of the accepted forms fails the upload with an error that names the line and lists the forms that would have been
  accepted. Plain, `.gz` and `.zip` uploads read alike. Guides: Datasets ("The timestamp column"), the upload description
  of the OpenAPI.

## [0.128.55] — 2026-11-08

### Added

- The expiry of an API key is readable. `POST /auth/token` answers `key_exp` (seconds since epoch) when the key has an
  expiry, the token carries the same value as its `key_exp` claim, and `GET /account` answers `apiKeyExpiresAt`
  (ISO-8601, UTC; `null` when no key expiry applies). A key that never expires has no `key_exp`. It is the key's
  expiry, not the token's: `expires_in` is unchanged, and a token issued just before the key lapses lasts out its own
  hour. Before this the only signal was the first `401` after the key had lapsed. Guides: Authentication and scopes
  ("When your key expires"), Account.

### Changed

- `POST /auth/token` `401` is described as the route sends it: `{"error": "invalid_credentials"}` (new schema
  `AuthTokenRejected`), the same for a key that is missing, unknown, revoked or expired. The contract listed
  `invalid_apikey`, `apikey_revoked` and `apikey_expired` as the `code` of that answer; the route has never sent them,
  so they are removed from `AuthTokenError`, which now describes only the `403` (`apikey_without_scopes`) and shows the
  `error` field that answer also carries. A client that matched on one of the removed codes never saw it. Regenerate
  the clients to drop the unused values.

## [0.128.54] — 2026-11-04

### Changed

- Guides: the pro indicators. Eleven of the twelve read whole bars and mean nothing on a `ticker` strategy (the engine notice
  says so); `kurtosis` is the exception: it reads the close, so it means something on a `ticker` strategy and raises no
  notice. The guides said that all twelve read bars.

## [0.128.53] — 2026-11-02

### Changed

- `executeBacktest` and `executeSweep` (walk-forward included) answer `409` when the strategy, as it was compiled, no longer
  works with the current version of the platform (a release removed something it calls), with the message "The strategy was compiled for an earlier version of the platform and no longer works with the current one. Register it again to start a new run." Nothing is
  enqueued; register the strategy again and submit again. It was accepted and then failed as a job. Same answer as
  `startLive` (0.128.52). Guides: Backtests, Parameter Sweeps.

## [0.128.52] — 2026-11-01

### Changed

- `startLive` answers `409` when the strategy, as it was compiled, no longer works with the current version of the platform
  (a release removed something it calls), with the message "The strategy was compiled for an earlier version of the platform and no longer works with the current one. Register it again to start a new run." No run is created and no place is taken; register the
  strategy again and start it. It was accepted and then ended by the platform within seconds.
- A run that stops for that reason carries the same sentence as its `reason` in `GET /strategy/{strategyId}/live` and
  `GET /live`, and is stopped for good (`desired` becomes `STOPPED`) so it holds no place. Guides: Live, "A failed run is
  final" and "Why a run failed or stopped".

## [0.128.51] — 2026-11-01

### Changed

- QTScript: `atr` and eleven more indicators (`wma`, `tema`, `hma`, `mma`, `kama`, `stdDev`, `variance`, `volatility`,
  `percentVolatility`, `bollingerPercentB`) are free: a `setup:` line calls them with no `uses` line and on every plan. The
  free catalogue goes from 28 to 39 names.
- `pro.atr` no longer exists: the pro set is twelve indicators, and `uses pro.atr` answers `unknown pro indicator 'atr'`
  with the list of those that exist. A strategy that only uses `atr` now answers `requires: []`.
- The guide says that `atr` reads whole bars and belongs in a `kline` strategy. Guides only, no change to the schema.

## [0.128.50] — 2026-10-28

### Added

- `importDataset` takes Solana pools: `dex.network` lists `solana`. Solana has candles only, so a request that names no
  `cadence` gets the plan's default as candles on every plan (elite: `1s`, not a per-trade import, which does not exist
  there), and `dex.id`, `dex.version` and `dex.factory` are never needed. The address of a Solana pool is base58 and
  case-sensitive: send it as written. Guide: Datasets (new example), and the `importDataset` operation.

### Changed

- A candle import (one that names a `cadence`, or gets the plan's default) whose `from` is earlier than the history
  candles reach back is `400` up front, on every network. It used to be accepted and fail afterwards as a
  whole. A per-trade import and a `cex` import are not held to it. The candle examples of the guide and of the operation
  now use recent dates.
- The guide and the operation say that the candles of a pool are not a contiguous grid: a width in which the pool had no
  trade may have no bar. Guides only, no change to the API.

## [0.128.49] — 2026-10-26

### Changed

- The data the platform keeps for an exchange is prepared and imported at the cadences your plan includes, listed in
  "Cadences by plan" of the Backtests guide. A plan includes a set, not everything coarser than its finest. A cadence
  outside it is `402` (`PlanRequiredError`) in `prepareBacktest` and `importDataset`. Until now the API accepted any
  cadence of the list on any plan; only the app held a plan to its own.
- A prepare that names no `cadence` is prepared at the plan's default (its finest cadence, in the same table), not at
  `1s` for every plan. The same for an import. A `dex` import that names none now builds candles (the dataset's `type`
  is `klines`, `dex.id` and `dex.version` are ignored); a plan that includes the native rate of a source keeps the
  per-trade import when it names none. A `dex` import can ask for any cadence of the list, not only `1s`, `1m`, `5m`.
- Your own data is not held to the plan's cadences: an upload is stored at the cadence detected in it and is prepared
  (`exchangeId: user`) at it, or at any coarser exact multiple, on every plan.
- Guides only, no change to the API. The QTScript guide no longer lists `conditional` among the names that a `setup:` line can
  write: like the builder's methods that take a function, it can only be written in Java. The guide says how to compare an
  indicator with a number.

### Added

- The `202` of `prepareBacktest` says the `cadence` in effect (schema `PrepareAccepted`), and the `202` of `importDataset`
  says the `cadence` the dataset is built at (`rt` for per-trade data; absent for a `cex` import that names none on a
  plan that includes the native rate of a source, whose cadence the range decides).

## [0.128.48] — 2026-10-25

### Added

- A plan that does not include what a request asks for is refused with `402`, not `429`. The body is the usual error
  (`retryable` is `false`) plus `upgradeUrl`, the page where the plan can be changed, present only when the
  platform has one for the environment. Schema `PlanRequiredError`. It replaces the `429` of `POST /strategy/{strategyId}/live`
  for a plan with no live runs, one that cannot ask for a `stream` and one that does not admit a wildcard instrument list,
  and the `429` of `POST /live/{runId}/stream` for a plan that cannot broadcast. A limit that is reached (more runs or
  instruments than the plan allows, a sandbox window shorter than the plan's) and the platform's capacity stay `429`.
- The pro indicators of a QTScript file (`uses pro.*`) and of Java code run only on a plan that includes them (Pro and
  Elite). A strategy that uses them is registered on every plan, and `POST /strategy` answers `requires`: `["indicators.pro"]`
  or `[]`. Running it on a plan without them is a `402` in `POST /strategy/{strategyId}/validate`, `executeBacktest`,
  `executeSweep` and `POST /strategy/{strategyId}/live`; the message names the first pro indicator the strategy asks for,
  the line of the file and the plan (`strategy uses pro indicators (pro.adx, QTScript line 7); your plan: free`).

### Changed

- Guides only, no change to the API. The live guide says which SDKs manage the WebSocket connection: Java and TypeScript do, Python
  does not and reads a live run's signals through a stream URL. The backtest guide says a backtest runs over one instrument, the
  prepared one: the strategy is fed that instrument's ticks only, so one that trades another instrument ends `Completed` with no trades.
- The `retryable` description lists the `402` among the plan limits that are `false`.
- Guides only, no change to the API. The QTScript guide lists the forms of each free indicator that a line can write and has a
  section on the `uses` declaration that brings in the pro indicators, with their forms and the ids they register, and one on
  the pro indicators and your plan. The strategy-coding guide has the Java side: `Pro.on(indicators)`, an example that
  compiles, and the same refusal. The pro indicators run in backtests, sweeps, validation and live runs.

## [0.128.47] — 2026-10-23

### Added

- `POST /strategy/{strategyId}/live` takes `sandboxMinutes`, an integer from 5 to 1440: how long, in minutes, the run is tried in the
  `sandbox` stage before it can be promoted. Every plan has a shortest trial and the longest is 24 hours; omitted, the run gets its
  plan's shortest; less than the plan gives is `429` (the message names the plan and the number), and anything that is not an integer
  from 5 to 1440 is `400`. It is a minimum: a run that has not been fed enough of the market feed to be judged (about one update for
  each second of the trial) stays in the sandbox past it, up to the 24 hours. Set only at start. Schemas `StartLiveRequest` and `SandboxMinutes`.
- `sandboxMinutes` on the run, in the start response, `GET /strategy/{strategyId}/live` and `GET /live/{runId}` (`LiveRunWithStream`,
  `LiveRunDetail`): the trial the run was given. Absent from a run that has none, never `null`. The guide has a new section, "How long
  the sandbox lasts".

### Changed

- The sandbox trial is no longer described as 24 hours for everyone: it lasts at least the plan's shortest trial and at most 24 hours
  (`stage`, `gate` and the lifecycle section of the guide). Runs that do not ask for anything and are on a plan whose shortest trial is
  24 hours behave as before.

## [0.128.46] — 2026-10-22

### Fixed

- In `docs/live_paper.md`, the example of `?instrument=BTC/USDT` (an instrument's cumulative realised PnL, `measure: realisedPnl`) follows the paragraph that describes it again. The sections added in 0.128.44 and 0.128.45 (an account per instrument, and the curve with what the position holds) had been inserted between the paragraph and its example, so the example read as part of the `totalPnl` one. No field, route or behaviour changes.

## [0.128.45] — 2026-10-22

### Added

- The `paper` block of `POST /strategy/{strategyId}/live` takes `accounts`: `currency` (the default, one shared account
  per quote currency, as every run has had) or `instrument`, one isolated account per instrument, each a simulation of
  that instrument alone with its own `initialFunding`, comparable with a backtest of it. The split is fixed at start and
  returned with the block when given. With `instrument` the instruments must be named: a wildcard (`*`, or a pair with
  a `*` on one side) is a `400` on every plan, and without `percentAmountToLock` an entry locks the whole free balance,
  as a backtest does (the shared account keeps its 10% default). Schema `LivePaperConfig`.
- `GET /live/{runId}/paper`: with `accounts: instrument`, each account carries `instrument`, the instrument it is
  (`currency` is its quote and several accounts can share it), and has no `instruments`; the `unrealisedPnl` and
  `totalPnl` every account carries (0.128.44) are then that instrument's own. `initialFunding` is per account and is
  never the run's total: the guide says accounts are never added together. Schema `LivePaperAccount`.
- `GET /live/{runId}/paper/equity`: with `accounts: instrument`, `instrument` selects the account that instrument is and
  the answer is that account's own curve (`measure: equity`, with its `gaps`, and the `instrument` beside the
  `currency`); `measure` is a `400` there, and with several accounts one has to be named.
- `docs/live_paper.md` has a section "One account per instrument", examples of both routes, and the new refusals.

## [0.128.44] — 2026-10-22

### Added

- A paper account's open positions say what they are worth. In `GET /live/{runId}/paper`, an entry of `openPositions`
  carries `markPrice` (the price it was valued at in the last mark), `markedAtMs` and `unrealisedPnl` (`base` times
  `markPrice`, minus `cost`) when that mark is of the position as it stands now; a position opened or changed since
  has none of the three yet. The schema is `LivePaperPosition`.
- The account itself carries `unrealisedPnl` (the sum of its positions' values; `0` when it holds nothing; absent
  while any of its positions has no current mark) and `totalPnl` (`realisedPnl` plus `unrealisedPnl`), so a client has
  one pair of fields whichever way the account is broken down.
- Each entry of `instruments` carries `unrealisedPnl` (`0` when the instrument holds nothing, absent while its
  position has no current mark) and `totalPnl` (the realised plus the unrealised), and its `openPosition` the same
  three fields as above.
- `GET /live/{runId}/paper/equity?instrument=…&measure=totalPnl`: the instrument's curve with the unrealised value of
  its open position, a point at each closed trade and at each mark while a position is open. `measure` takes
  `realisedPnl` (the default) or `totalPnl`, is only for an instrument's curve (without `instrument` it is a `400`),
  and the answer's `measure` can now be `totalPnl`.
- The `mark` item of the paper output (`type: paper`) carries `positions`: one entry per open position with
  `instrument`, `base`, `cost`, `markPrice` and `unrealisedPnl`.

## [0.128.43] — 2026-10-22

### Added

- `GET /live/{runId}/paper`: each account carries `instruments`, what it realised per instrument. One entry for
  every instrument that has closed a trade or holds a position now: `instrument`, `trades`, `wins`, `losses`,
  `realisedPnl`, `contributionPct` (the realised PnL as a percent of the account's `initialFunding`, so the
  contributions add up to the account's realised return), `openPosition` when it holds one, and `kpi` (the KPIs of its
  closed trades alone, read against the account's `initialFunding`). It is exact for what was realised and it is not how
  the instrument would have done on its own: the account is shared. The schema is `LivePaperInstrument`.
- `GET /live/{runId}/paper/equity?instrument=BTC/USDT`: one instrument's cumulative realised PnL from 0, a point at
  each of its closed trades, in the same curve shape and with the same options and paging. `currency` need not be
  given (an instrument belongs to the account of its quote currency; another `currency` is a `400`); `gaps` is empty,
  since a gap belongs to the account.
- The answer of that route says what its values are in `measure`: `equity` for an account's curve (always present now)
  and `realisedPnl` for an instrument's, with `instrument` beside it. The shape still names the values `equity`.
- `docs/live_paper.md` has a section "Per instrument", and "The equity curve" a paragraph on an instrument's curve.

## [0.128.42] — 2026-10-21

### Changed

- The `type` of a dataset follows its data. It was only the label of the way the dataset was created
  (an upload was always `ticker`); it is now read from the rows when a version becomes `ready`, and
  it is the `type` of the current version. Any row with an order book (`bid`, `bidSize`, `ask`,
  `askSize`) makes a `ticker`; no book and `open`, `high`, `low` and `close` on every row make
  `klines`; anything else (only a `close`, only some of the OHLC columns, or only some rows) is a
  `ticker`. A file with no book whose high and low hardly ever change, or whose opens do not follow
  the closes before them (the exchange's 24-hour figures), stays `ticker`.
- An import does not guess: a `cex` import has the `type` of its `dataType`, and a `dex` import that
  asked for candles is `klines`. Only uploads and `dex` imports of on-chain swaps are read from the
  rows.
- A file of candles you upload is therefore `klines` once ingested, and a `kline` backtest runs over
  it. Before, every upload was `ticker` and a `kline` prepare over it was `400`.
- A `kline` prepare judges the `type` of the version it reads: the current one, or the one
  `datasetVersionId` pins.
- Before the first version is `ready` the `type` is only the label of the way the dataset was
  created, so `DatasetCreated.type` is still `ticker` for an upload. Datasets stored before this
  rule keep the `type` they had.

### Added

- `docs/datasets.md`: "What `type` is".

## [0.128.41] — 2026-10-21

### Changed

- A `kline` backtest runs over your own data: with `exchangeId: user`, a `kline` prepare, `execute`,
  `executeSweep` and walk-forward take a dataset whose `type` is `klines`, and its rows are the bars
  (at the dataset's own cadence, or at a coarser exact multiple of it). Before, the prepare answered
  `202` and the run then failed.
- A `kline` prepare over a dataset that is not `klines` is now a `400` at prepare, naming the
  dataset's type, instead of a run that fails after it is queued. A `ticker` prepare takes any
  dataset, as before.
- For `exchangeId: user`, a `kline` prepare also checks that the `cadence` is a width a bar can have
  (a whole number of seconds), as it does for a managed exchange.

### Added

- `docs/datasets.md`: "Which datasets run under which `{type}`". `docs/backtest_execute.md`: "Kline
  over your own data".

## [0.128.40] — 2026-10-21

### Changed

- **Breaking, for one route.** `GET /live/{runId}/paper/equity` now returns the API's one equity curve
  (`EquityCurveResult`) of one paper account, so a paper curve is read and shaped like the curve of a
  backtest or a sweep trial. The route is four weeks old.
  - It takes `outMode`, `resample` and `differential`, as every curve does, and `sinceMs`, which stays
    (and is inclusive). By default the whole curve comes in one answer, compacted by the server above
    a size threshold, with `meta` saying what was applied.
  - Paging stays, **on request**: `limit` or `cursor` turns the answer into one page of the raw curve
    with `_links.next`, the way to read a long curve at full resolution. `resample` cannot be combined
    with it (`400`). Each page is the same shape and is decoded on its own.
  - The answer is `{points, meta}` (or `{timestamps, equities, meta}` with `outMode=SHORT`) plus the
    account's `currency` and `gaps`. A point is `{timestamp, equity}`; it was
    `{currency, kind, eventTsMs, equity}`. The closed-trade and mark-to-market points are one series.
  - A `gap` is no longer a point: its time is listed in `gaps`.
  - `currency` may be left out only when the run has a single account (or none yet). With several
    accounts and no `currency` the request is `400`; before, every account's points came interleaved.
  - A curve too long to be read in one request answers `400`; narrow it with `sinceMs`, or page it.
- A `resample` smaller than the server's largest size threshold is now kept for a curve above that
  threshold, on every route that serves a curve. Before, the curve was resampled to the threshold
  whatever was asked.
- The schemas `LivePaperEquityPage` and `LivePaperEquityPoint` are replaced by `LivePaperEquityCurve`,
  which is `EquityCurveResult` with `currency` and `gaps`.

### Added

- `docs/equity_curves.md` has a section, "Live paper accounts", and `docs/live_paper.md` shows the new
  answers, including the compact form.

## [0.128.39] — 2026-10-20

### Added

- `ResponseError` describes `retryable`, a field of the error answers: whether sending the same request
  again can succeed. It is `true` for `408`, `425`, `429` and every `5xx`, and `false` for any other `4xx`,
  which fails the same way until the request changes.
- `JobState` describes `retryable` too, as the `state` of an execute job carries it: once the job has failed,
  `true` for a temporary fault reading the market data and `false` for any other failure. The `state` of a
  prepare does not carry it.

## [0.128.38] — 2026-10-18

### Changed

- The API now checks the scopes of a key. An operation that needs a scope the key behind the token does not carry is answered `403` with the code `insufficient_scope` and the scope it needed in `required` (`resource:action`, lower case). `KeyScopes` and the guide (`docs/auth.md`) no longer say that the scopes are only reported. A key's token that came from a key with every scope an operation needs is not affected.

### Added

- The `403` answer on every operation that needs a scope (44 of them), through the shared response `InsufficientScope` and the schema `InsufficientScopeError`.
- A section in the guide, "When a scope is missing", with the body of the answer and what to do.

## [0.128.37] — 2026-10-17

### Added

- `KeyScopes` and the guide say that a scope is a resource and an action: a resource is listed only with at least one action, and a key with no scope is `{}`.
- `POST /auth/token` can answer `403` with the code `apikey_without_scopes` to a key that carries no scopes, where a deployment requires them. No token is minted; the answer says to create a key with at least one scope. The code is in `AuthTokenError` and the guide (`docs/auth.md`) says so.

### Fixed

- The example of the `200` answer of `POST /auth/token` still showed `scopes` as an empty list; it shows the map of 0.128.35.

## [0.128.36] — 2026-10-17

### Changed

- Both instruments routes share the named `InstrumentCatalogueResponse` schema, a union of
  centralized-exchange instruments and decentralized-exchange pools. Generated clients expose the
  same catalogue type for both routes; `meta.venueType` distinguishes the two answers even when
  `data` is empty. The response JSON and routes are unchanged.

## [0.128.35] — 2026-10-17

### Changed

- `scopes` in the answer of `POST /auth/token` is now an object, a map from a resource to its actions in lower case (`{ "backtests": ["read", "write", "execute"] }`; `{}` for a key with none), not a list of strings. It was described as reserved and always empty, which stopped being true: it carries what the key was granted. Anything that read it as a list needs to read the object; nothing in the contract depended on the list.

### Added

- `scopes` in `GET /account`, the same map for the same key, so a client can see what its key may do without asking for a token.
- The schema `KeyScopes`, shared by both. It says that the scopes are reported, and that the API does not yet refuse an operation for a missing one.
- A guide, `docs/auth.md`: getting a token, the shape of the scopes, the resources and actions, and the scope each operation will require. The README, the account guide and the market-data guide point to it.

## [0.128.34] — 2026-10-16

### Fixed

- The example hour of the hourly download routes (`2026-01-15T10`, in the description, the `hour` parameter's example and the guide's `curl`) is now `2026-10-15T10`, and the text says it only shows the shape of the value: the hour has to be a recent one, and the old one answered `400` `OUTSIDE_WINDOW`.

### Changed

- The provisional answer for the hour in progress and the last hours (0.128.32) is described as something a deployment may give, not something every one does: where it does not, those hours are `404` `NOT_YET_AVAILABLE` with `Retry-After`, as they already were when there was nothing to give, and a client that needs them handles both. No field, header or status is added or removed.

## [0.128.33] — 2026-10-16

### Fixed

- The text of `POST /backtest/prepare` (and the guide's) said that a kline run takes eight cadences (`1s`, `1m`, `5m`, `15m`, `30m`, `1h`, `4h`, `1d`) and that `5s`, `3m` or `8h` are `400`. The service has accepted the same fifteen labels for klines as for tickers and funding (`1s` to `1q`) and refuses only a label that is not a whole number of seconds. The text now says what the service does; no behaviour changes.

## [0.128.32] — 2026-10-16

### Added

- The hourly download routes answer the hour in progress, and an hour that has ended but is not stored yet, with what has been received so far, marked provisional: `200` with the new response headers `X-Data-Status: provisional` and `X-Data-Through` (the instant of the last row, an ISO-8601 UTC time whatever the unit of `ts`). The body is the same as any other hour's. A provisional answer can still grow and the stored hour replaces it once there is one. Until now those hours were `404` with `NOT_YET_AVAILABLE`, which remains the answer when there is nothing to give (no rows of the instrument yet, or what has been received does not reach back to the start of the hour).

## [0.128.31] — 2026-10-16

### Changed

- The hourly download routes (`GET /exchange/{exchangeId}/tickers/{base}/{quote}` and `.../klines/...`) serve recent hours only. An older hour is `400` with `reason: OUTSIDE_WINDOW`, and the error carries `next`: the `POST /datasets/imports` request (`type: "cex"`) that imports exactly that hour as a dataset. Older history and ranges are imported the same way, within the plan's limits. The market-data guide explains it.
- Their errors are typed. `ResponseError` (with the `reason` and `next` that 0.128.30 added) is what every failure answers, and the contract lists the causes: `404` `NOT_YET_AVAILABLE` (the hour has just ended and is not stored yet, with `Retry-After`) and `NO_DATA` (the hour is stored and holds nothing for the instrument), `400` `OUTSIDE_WINDOW`, and the new `503` `TEMPORARILY_UNAVAILABLE` (reads of stored data are being limited, with `Retry-After`). The routes used to answer these with a body of the shape `{"error": ...}`, which the contract never described; a client that read `error` reads `message` now.
- The `ts` column of a Lastra response is declared: microseconds since the epoch, in the column's metadata (`ts_unit: micros`) and in the new response header `X-Ts-Unit: micros`. Until now the unit was not declared and the service served milliseconds; the SDKs return the bytes untouched, so a client that decoded `ts` as milliseconds has to read the header (a Parquet response keeps its `TIMESTAMP` column in milliseconds).
- The content type of a Lastra response is `application/vnd.qtsurfer.lastra`, which is what the service has always answered; the contract said `application/vnd.lastra`.

## [0.128.30] — 2026-10-15

### Added

- `POST /datasets/imports` imports the history of a centralized exchange, not only a decentralized pool's. `type` takes the two values of the `venueType` of `GET /exchanges`, `dex` (as before) and `cex`, and a `cex` import has its own block, `cex`, with `exchange` (the id of a centralized exchange of `GET /exchanges`; a decentralized one is `400`, and is imported with `type: dex`), `segment` (`spot`, the only segment a `cex` import takes today) and `dataType` (`ticker` or `klines`, also the resulting dataset's `type`). The range is capped by the tier's `maxImportRangeHours` and counted against its dataset limits, like any import. Two examples and a section of the datasets guide cover it.
- The `cadence` of an import takes more values for a `cex` import: `1s`, `5s`, `1m`, `3m`, `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `8h`, `12h`, `1d`, `1w` or `1q`, for tickers and for klines alike (the same labels as the cadence of a backtest preparation). Omitted, the dataset gets the finest cadence every part of the range holds, so a range whose history changes cadence part-way comes out entirely at the coarser one and has no gap that is only a change of cadence. A `cadence` finer than the range holds fails the import (`failed`), and `error` names the finest one. For a `dex` import `cadence` is as before: `1s`, `1m` or `5m`.
- The `cadence` a dataset version reports (`DatasetVersion.cadence`) can now also be `3m`, `2h`, `8h`, `12h` or `1w`, so a dataset whose rows are that many minutes, hours or days apart is reported at that step instead of `rt`. It applies to uploads as well as to imports.
- `ResponseError` gains two optional fields. `reason` is a stable token that names the cause, for a client to branch on without reading `message`; `next` is the call that gets past the error (`method`, `path` and, when it has one, `body`), ready to send. An error that has neither does not carry them, and a client treats a `reason` it does not know like an absent one. Each operation that returns them lists the values it uses.

## [0.128.29] — 2026-10-15

### Changed

- A field with no data is left out of an entry of the instruments listings instead of being sent as `null`. `lastPrice` and `volume24h` of `InstrumentDetail` and of `PoolDetail`, and `createdAt` of `PoolDetail`, are optional and no longer `null`: when the price, the volume or the date is not known the field is absent, so a client reads "absent" as "no data" and never meets a `null`. These were the only fields of the contract that admitted `null`. A client that read one of them expecting `null` has to treat it as optional. The market-data guide says so.

## [0.128.28] — 2026-10-15

### Added

- The listing of the instruments of a centralized exchange and the listing of the pools of a decentralized one can be read the same way. `meta.venueType` (`cex` or `dex`, the venue type `GET /exchanges` gives the exchange) is in both, required, in `InstrumentListMeta` (`cex`) and `PoolListMeta` (`dex`), which also tells the two answers of the `200` of both instruments routes apart. `InstrumentDetail` gains `symbol` (required, the same as `id`) and `PoolDetail` gains `lastPrice` (the price of one base in the quote token) and `volume24h` (what traded over the last 24 hours, in the quote token), both numbers or `null`, with the same meaning they have in `InstrumentDetail`. `volume24hUsd` and `tvlUsd` stay in `PoolDetail`, which ranks and filters in US dollars. A pool's price and volume are as of `meta.updatedAt`, refreshed every hour, so up to one hour old; an instrument's are refreshed every few minutes. The market-data guide has a table of the fields both listings share and those that belong to one kind only.
- `InstrumentDetail` lists `settle`, the settlement currency a futures instrument has, which the listing already carried.

### Changed

- `lastPrice` and `volume24h` of `InstrumentDetail` can be `null` in the schema, as they already were in the answers for an instrument with no recent price or volume.

## [0.128.27] — 2026-10-14

### Added

- `GET /exchange/{exchangeId}/instruments` and `GET /exchange/{exchangeId}/{segment}/instruments` also list the pools of a decentralized exchange: `GET /exchange/robinhood/uniswap-v3/instruments` returns the pools of that protocol with the most volume over the last 24 hours among those with enough liquidity, refreshed periodically, in the same `data` / `meta` / `_links` envelope. A new schema `PoolDetail` describes a pool (`id`, its address and the value to put in `instruments` of a live run; `symbol`, the pair as the signals name it; the two tokens; `feePercent`; `tvlUsd`; `volume24hUsd`; `createdAt`), `PoolListResponse`, `PoolListMeta` and `PoolLinks` the envelope, and the `200` of both routes is one of `InstrumentListResponse` or `PoolListResponse`. The market-data guide has a section for it and "DEX pools" in the Live execution guide says where to find a pool.

### Changed

- `segment` of `GET /exchange/{exchangeId}/{segment}/instruments` is no longer limited to `spot` and `futures` in the schema: it is one of the `segments` that `GET /exchanges` lists for the exchange, a protocol for a decentralized one. A decentralized exchange's id is still `400` in every other route that takes an `exchangeId`.
- The `404` of both instruments routes says what it is, that the catalogue of that exchange and segment is not available. An `exchangeId` that `GET /exchanges` does not list and a segment the exchange does not have are a `400`, as they have been; the `404` description used to say they were not found.

## [0.128.26] — 2026-10-14

### Added

- A live run can read one pool on a decentralized exchange: `venueType` `dex`, with the chain in `exchange` (`robinhood`), the protocol in `segment` (`uniswap-v3`), `type` `kline` and the pool's address as its single instrument. `LiveSource` and `LiveSourceRequest` list `cex` and `dex` as the values of `venueType`, and the Live execution guide has a "DEX pools" section under "Sources": what the strategy receives (one candle per second, flat candles for a second without trades), how the pair is named in the signals, how warming up behaves on a pool nobody else is reading, and how a source that cannot be run fails.
- Two more sentences for the `reason` of a `FAILED` run, both for a `dex` run and both ending it within seconds (`desired: STOPPED`, so it holds no place): its pool address is not a pool of its protocol on its chain, and the platform has no room to follow its pool. They are in the guide's table, in "DEX pools" and in the description of `reason`.
- `GET /exchanges` names, for every exchange, its `venueType` (`cex` for a centralized exchange, `dex` for a decentralized one) and its `segments`, and lists the Robinhood Chain next to Binance and Bybit. The segments of a `cex` exchange are the ones its instrument catalogues are served under (`spot`, `futures`); those of a `dex` exchange are the protocols whose pools a run can read. A `dex` exchange has no instrument catalogue, so its id is answered `400` by the routes that take an `exchangeId`, which the two instrument routes now list as a response. Ids, venue types and segments are lower-case, as everywhere else in the API; the guide's "Sources" and the market-data guide point to the list for the values of `exchange`, `venueType` and `segment`. Each exchange also names its `liveSegments`, the segments among `segments` for which live data is published (`spot` for the centralized exchanges today, the protocols for the decentralized one): `Exchange` has the three new fields, all required. The venue type is spelled `cex` and `dex`; `cx` (the spelling of 0.128.25 and before) is still read as `cex`, and the run reports the new one.
- The `venueType`, `exchange` and `segment` of a live run's source have to be ones `GET /exchanges` lists together: the start answers `400`, naming what the list has, for a venue type that is not `cex` or `dex`, an exchange the list does not have under that venue type, or a segment the exchange does not offer. Case and the spaces around a value do not matter, and the run reports them back (and `type`) in lower case. The 400 description of `POST /strategy/{strategyId}/live` and the "Sources" and "DEX pools" sections of the guide say so; an unsupported chain or protocol of a `dex` source, which failed within seconds, is now refused at the start. A segment the exchange offers but has no live data for (`futures`, the instrument catalogue's) is refused too, saying which ones a live run reads, since a run on it started and received nothing.

## [0.128.25] — 2026-10-09

### Changed

- A strategy that has already been through the sandbox trial does not repeat it: when an earlier run of yours of the same compiled strategy was promoted to `LIVE`, and none of that compilation's runs was stopped for using more resources than allowed, a new run of it starts in `LIVE` at once, with `gate` present from the start (the earlier verdict, with `inheritedFrom` naming the run it relies on). A recompiled strategy still starts in the sandbox, like a first run. Described on `POST /strategy/{strategyId}/live`, on `stage` and `gate`, and in the live execution guide.

### Added

- `sandbox` in the body of `POST /strategy/{strategyId}/live`: `true` starts the run in the `SANDBOX` stage even though the strategy has been through it, for example to read its signals back over the connection while debugging, which the `LIVE` stage does not keep. Anything but a boolean is `400`.

## [0.128.24] — 2026-10-07

### Changed

- A cancelled sweep reports `CANCELLED` as soon as the request is accepted, before runs that were already in flight have finished: `progress.pendingShards` is above `0` and the leaderboard can still grow. A client that needs the final rows reads until `pendingShards` is `0`. Described on `DELETE .../executeSweep/{requestId}/{sweepId}`, on `pendingShards`, and in the sweep guide.

## [0.128.23] — 2026-10-06

### Added

- `history` on the WebSocket connection: while a run is in the `sandbox` stage, a client subscribed to its `sig:<runId>` channel can read the signals the channel still holds, oldest first, each with the `offset` it was pushed with, and carry on from a position (`since`: `offset` and `epoch`). The channel keeps the 300 most recent signals of the `sandbox` stage, until 5 minutes after the last one, and nothing of the `live` stage. A connection that is not subscribed gets error `103`, and a `since` with an `epoch` the channel no longer has gets `112`. Described in `asyncapi.yaml` (operation `history`, `HistoryCommand`, `HistoryReplyFrame`) and in the new section of `docs/live.md`, "Reading earlier signals over the connection".

### Changed

- The `subscribe` reply, the `offset` of a pushed signal and the `103` code of `asyncapi.yaml` say how they relate to `history`; subscribing still never delivers past signals on its own.

## [0.128.22] — 2026-10-06

### Added

- `instruments` can be left out of the `sources` of a live run, and the request has its own schema for it (`LiveSourceRequest`). A QTScript strategy can declare which instruments it accepts with an `instruments` line in its source: when the compilation of the strategy records that selection as a list of pairs, a start that leaves `instruments` out, or sends `["*"]`, takes that list; otherwise the run reads every instrument the exchange and segment offer. A list you send is taken as sent.
- An entry of `instruments` can have a `*` on one side: `*/USDT` is every pair quoted in USDT and `BTC/*` is BTC against every quote.

### Changed

- The `instruments` of the run (`LiveSource`) are the instruments it actually reads, so a run started without them shows the list it got.
- Against a plan's limit, a list with an entry that has a `*` on a side counts like `["*"]`; the other entries are counted one by one.
- `[]` and `null` for `instruments` are refused with `400`.

## [0.128.21] — 2026-10-06

### Changed

- `sources[].instruments` says how symbols are read: they are not case-sensitive and spaces around them are ignored (`btc/usdt` and `BTC/USDT` are the same instrument); an entry that is not of the form `BASE/QUOTE` makes the run fail when it starts. The guide's *Sources* section says the same. No schema change.

## [0.128.20] — 2026-10-06

### Changed

- `warmFrom` is an optional integer and is never `null`: the representations that carry it (`LiveRunWithStream` and `LiveRunDetail`) leave it out for a run started before the field existed, instead of sending `null`. Every run started since carries it. Version 0.128.19 had declared it required and nullable; that is superseded.

## [0.128.19] — 2026-10-06

### Changed

- `warmFrom` is now a required property, an integer or `null`, of the run returned by starting a run, by `GET /strategy/{strategyId}/live` and by `GET /live/{runId}` (`LiveRunWithStream` and `LiveRunDetail`). It was declared as an optional property of `LiveRun`, so a generated client could treat "absent" and `null` as different values although the API always sends it there; `null` still means only a run started before the field existed. `LiveRun` itself, which is what stopping a run returns, no longer declares `warmFrom` and the response never carried it.

## [0.128.18] — 2026-10-05

### Added

- `warmFrom` on `POST /strategy/{strategyId}/live`: how many seconds before its start a run replays the market feed from, so its indicators and windows have history when the first live tick arrives. An integer from `0` to `3600`; `0` replays nothing, so the run delivers its first signal as soon as it is running, with indicators that start empty and a first bar that can be partial; omitted, the platform chooses how far back to replay, as before, so that the first bar of the usual windows is complete. It can be set only when the run is started (it is not a parameter of `PUT /live/{runId}/params`), and any other value is `400`.
- A live run reports the `warmFrom` in effect: an integer, the one requested or, when none was, the one the platform chose (0 to 900), and `null` only for a run started before the field existed. It is returned in the start response, `GET /strategy/{strategyId}/live` and `GET /live/{runId}`.
- The "Live execution" guide has a section on it, "Warming up".

## [0.128.17] — 2026-10-03

### Added

- A live run carries `stats` when you read it (`GET /strategy/{strategyId}/live` and `GET /live/{runId}`): its latest counters, refreshed periodically while it is being executed — updates processed (`processed`), rate (`opsPerSecond`), instruments seen (`instrumentsSeen`), when they were written (`asOfMs`), the last time `processed` grew (`progressedAtMs`) and `stale`, which says only that the platform stopped updating them. A run whose `processed` is flat is not stale: a source that updates rarely, a funding rate for example, can stay flat for hours. Absent until the first snapshot exists; starting and stopping a run do not return it. A refresh of `stats` does not move `updatedAtMs`. New schema `LiveRunStats`; documented in the live execution guide.

## [0.128.16] — 2026-10-01

### Added

- A **stream URL** for a run: pass `stream: true` to `POST /strategy/{strategyId}/live` and the response carries `streamUrl`, a secret `wss://` address a simple client, or a service that passes your signals on to others, opens as an ordinary WebSocket to receive the run's signals as plain JSON text frames, from the `sandbox` stage on. It turns `relay` on, can only be asked for when the run is started, and is available on the plans that may broadcast (any other plan gets `429`). `GET /strategy/{strategyId}/live` returns the same `streamUrl` while the run is running and the plan allows it; stopping a run and `GET /live/{runId}` never carry it (they keep returning `LiveRun`; starting a run and `GET .../live` return the new `LiveRunWithStream`).
- `POST /live/{runId}/stream` (`rotateLiveStream`) gives the run a new address and retires the old one; `DELETE /live/{runId}/stream` (`revokeLiveStream`) revokes it for good. Owner only.
- The "Live execution" guide has a section on the stream: what a frame is, `?after=<signalId>` to resume, the limits (connections per URL and per client address), why a connection closes (`1008`, `1013`, `4001`, `1001`, `1009`), and how to keep the URL secret. The sentences that said only you can read a sandbox run now say "except through a stream URL you create".

### Changed

- `POST /strategy/{strategyId}/live` answers `400`, not `500`, for a `relay` that is not `true` or `false`, and the same for `stream`; a `stream` where streams are not available yet is also `400` ("stream is not available").
- `429` on `POST /strategy/{strategyId}/live`: a refusal for your **plan** (no live runs, a limit reached, no stream) no longer says to retry: it carries no `Retry-After`, since retrying will not help until something changes. A refusal because the platform is at capacity keeps it.

## [0.128.15] — 2026-09-30

### Added

- `GET /live/{runId}` reads one of your runs by its own id (`getLiveRun`): the state `GET /strategy/{strategyId}/live` returns, plus `updatedAtMs`, when the run last changed. Until now a run could only be read as its strategy's most recent one, or from the `GET /live` listing, which omits most of its fields. A run that is not yours answers `404`. Documented in the live execution guide.

## [0.128.14] — 2026-09-30

### Documented 📝

- The account guide lists `maxExecute`, `maxRangeDays` and `maxImportRangeHours`, the three limits `GET /account` has returned since 0.128.12, in its example and its field table.

### Added

- `GET /account` returns `maxSweepCartesian`, the largest full grid a sweep may run with the `grid` sampler. A larger grid is refused with `400`, asking for the `random` or `lhs` sampler, which are not held to it. Documented in the account and sweep guides and on `executeSweep`.

## [0.128.13] — 2026-09-29

### Changed 🔧

- **`POST /strategy/{strategyId}/live` refuses a source `type` the strategy cannot consume** with a
  `400` that names both sides (a ticker strategy with a `kline` source, or the reverse), instead of
  answering `201` and leaving a run that ends `FAILED`. A QTScript strategy is a ticker strategy
  unless its header says `kline`.
- **`reason` says why a run `FAILED`**, on `GET /strategy/{strategyId}/live` and now on each entry of
  `GET /live` (until now it appeared only for a resource stop, and only on the first). It is one of a
  fixed set of sentences, never an internal message.

### Documented 📝

- A `FAILED` run is final, but usually stays `desired: RUNNING` and counts as active (`409` on a new
  start, and toward the live-run limit) until you stop it with `DELETE`. One that can never run
  because its strategy cannot consume its source type is stopped by the platform itself
  (`desired: STOPPED`, `state: FAILED`) and holds no place.

## [0.128.12] — 2026-09-29

### Added

- `GET /account` returns `maxExecute`, `maxRangeDays` and `maxImportRangeHours` next to the dataset and storage
  limits, so every limit your account is held to can be read from one place.

## [0.128.11] — 2026-09-28

### Added ✨

- **`GET /strategies` and `GET /datasets` take `includeDeleted=true`** to also list what you have
  deleted, each entry carrying a new `deletedAt`. Without it both listings are unchanged. Useful
  to keep your own copy of the list in sync: a deleted item shows up as deleted instead of simply
  disappearing.

## [0.128.10] — 2026-09-27

### Fixed 🩹

- **A command's `properties` land as top-level entries on the strategy's `CommandRequest`, not nested
  under their own `properties` key.** `docs/strategy_coding.md`'s "Receiving commands" example read
  `Map<String, Object> properties = request.get("properties"); properties.get("instrument")` — that
  was a real design error published earlier today (0.128.9), not just wording: every
  property is put directly on the request's own map, so the correct read is `request.get("instrument")`.
  Corrected, along with a note that a value keeps its JSON type (so assigning a non-string one to a
  `String` throws `ClassCastException`). The command's own text is kept as its own field, separate
  from `properties` entirely, so no property name is off limits — `cmd` included.

## [0.128.9] — 2026-09-27

### Added ➕

- **[`docs/strategy_coding.md`](docs/strategy_coding.md) documents receiving a command, in Java.** A
  "Receiving commands" section replicates what [`docs/qtscript.md`](docs/qtscript.md#handling-a-command)
  already said for QTScript — `CommandRequestHandler`, `request.getCommand()`, a command's `properties`
  map, `getStateStore(...)` from inside `handle`, and that neither a `@StrategyProperty` field nor a
  `StateStore` written there survives a restart — so the API's own docs cover the Java side directly
  instead of pointing only at the external skill. `docs/live.md`'s `Commands` section and
  `docs/qtscript.md`'s own closing note now cross-reference it.

## [0.128.8] — 2026-09-27

### Added ➕

- **`POST /live/{runId}/commands` admits an optional `properties` object alongside `command`** — a map of
  your own choosing, forwarded unchanged to the strategy's own handler; `command` and `properties` are the
  only keys the body may carry, `400` for anything else or a `properties` that is not an object.
  [`docs/qtscript.md`](docs/qtscript.md#handling-a-command) documents QTScript's own way to read it,
  `$command.<key>` sugar for a value from the map, and `getStateStore(...)`, now reachable from `onCommand`
  by a symbol a command's own properties name.

## [0.128.7] — 2026-09-27

### Changed 🔄

- **`POST /live/{runId}/commands` is not Java-only.** `docs/live.md` said a command needs a strategy "whose
  Java implements the engine's `CommandRequestHandler`" — true when 0.128.6 shipped, no longer true now that a
  QTScript strategy can implement it too, through a new `onCommand { }` section. Reworded to name both routes,
  and [`docs/qtscript.md`](docs/qtscript.md#handling-a-command) documents `onCommand { }` and `$command`. No
  change to the endpoint itself — `CommandRequestHandler` was always the actual, language-neutral contract.

## [0.128.6] — 2026-09-27

### Added ✨

- **`POST /live/{runId}/commands` tells a running strategy something without restarting it**, for a strategy
  that implements the engine's `CommandRequestHandler`: `{"command": "<text>"}`, `202` with a `commandId` and
  the market position every execution applies it at. A command is transient, unlike a parameter — nothing
  about it is stored, so an execution that restarts never sees one from
  before the restart. `409` for a run that is not running, a compiled strategy with no record of whether it
  handles commands (register it again), or one that does not implement the handler at all; `503`, nothing
  sent, when it could not be delivered; `413` at 2 KiB, same convention as every other body-reading route.

## [0.128.5] — 2026-09-26

### Changed 🔄

- **A signal's `data` is public on a public run, and one over 8 KiB is not pushed.** The Live execution guide, `LiveSignal.data` and the
  Java strategy guide say that whoever may read a run may read the `data` its strategy sets on a signal, so on a `public` run it is
  public. A signal whose `data` is over 8 KiB (8,192 bytes of its JSON) is not pushed on the WebSocket channel; `GET
  /live/{runId}/signals` returns it whole. Before, the size was not bounded, and a payload past the broker's message limit was
  lost to the channel without a word.

## [0.128.4] — 2026-09-26

### Changed 🔄

- **A `200` from `POST /strategy` is said to mean "parsed and compiled", not "will run".** The QTScript guide's "When something is wrong"
  now marks the line between what registering catches (a `400` with `Line N, Column M:`) and what only `validate` can, with the case
  to know, a window on an indicator that is not registered. The same sentence is in the Strategy guide and in the `POST /strategy`
  description.

## [0.128.3] — 2026-09-26

### Changed 🔄

- **A request body over its cap is refused with the API's JSON error, naming the cap.** It was a bare plain-text `413`, with no content
  type. The Strategy guide has a table of the caps by endpoint (a strategy's source is 32 KiB, the JSON bodies of the others 1 to
  8 KiB), and `POST /strategy` documents the `413`.
- **The dataset size limit is described as what it is: a limit on the stored size.** `maxDatasetBytes` (in the guide and in `GET
  /account`) is the `bytes` of a ready version, the converted file for a CSV upload; a new "Size limits" section in the Datasets guide
  says how to estimate it from rows, and that an upload over it ends `failed` after a `202`. The `413` of `finalize` is described as
  the early check for a file many times the limit.
- **The Backtests guide says where each job's status lives:** `status` for a prepare, `state.status` for an execute and a sweep, with
  the sweep's own top-level `status` marked as a different vocabulary.

## [0.128.2] — 2026-09-26

### Changed 🔄

- **The `Live execution` guide says how long the sandbox trial lasts and what to watch while it runs.** The trial is 24 hours and
  what it checks is now listed; `stage`, `state` and `gate` are described as what a caller can poll in the meantime, with `gate`
  documented as absent until the trial ends. `state` gains its vocabulary (`STARTING`, `RUNNING`, `LAGGING`, `HUNG`, `DEGRADED`,
  `FAILED`, `STOPPED`) in the guide and in `LiveRun.state`. A table says who can read a run and whether it is listed, by
  visibility and stage, and that `relay` never decides who may read.
- `GET /live/public` is described as listing runs that have been promoted to `live` and are running; a `public` run still in the
  sandbox is not listed.
- The `409` of `PUT /live/{runId}/params` (and of the `live.params` call) now says what to do: register the strategy again with
  `POST /strategy` and start a new run. AsyncAPI `0.2.1`.

## [0.128.1] — 2026-09-26

### Changed 🔄

- **A signal produced at the promotion from `sandbox` to `live` arrives once.** `0.128.0` said such a signal could reach a
  subscriber twice, once per stage, with the same `signalId`. The two stages now split a run's signals at one instant, so each
  arrives on one side of it. The quiet spell around the promotion is unchanged. Deduplicating on `signalId` is still the right
  thing after a reconnection.

## [0.128.0] — 2026-09-25

### Changed 🔄

- **A run's owner reads it privately from the start of the sandbox.** A run started with `relay: true`
  now pushes its signals over its WebSocket channel from its first signal, in the `sandbox` stage
  too, where only its owner can subscribe; the same subscription carries on after the promotion to
  `live`, with `LiveSignal.stage` flipping from `sandbox` to `live`. The channel can stay quiet for
  several minutes around the promotion; what the run produced meanwhile then arrives in order, and a signal
  produced right at the promotion can arrive twice, once per stage, with the same `signalId`.
  `LiveRun.relay` reports the requested value in either stage (it was `false` on a `sandbox` run).
- **`visibility: public` takes effect at the promotion.** While a run is a `sandbox` trial it is read
  by its owner only, whatever visibility it asked for: the channel subscription (`103` for anyone
  else), `GET /live/{runId}/signals`, `GET /live/{runId}/paper` and `GET /live/{runId}/paper/equity`
  answer as they do for a private run, and it is not listed in `GET /live/public`. Nothing needs
  repeating at the promotion. AsyncAPI `0.2.0`.

## [0.127.0] — 2026-09-24

### Added ✨

- **Paper trading on live runs.** `POST /strategy/{strategyId}/live` accepts an optional `paper`
  block (`LivePaperConfig`): the same economics as a backtest's `baseConfig`, plus `output`
  (`separate` or `mix`). The run's hints are then executed in simulation from its first tick, with
  one account per quote currency. The run echoes the block, normalised, as `LiveRun.paper`. An
  invalid block is a `400`. A strategy that overrides `getExecutionCallback()` cannot start without
  one, also a `400`.
- `GET /live/{runId}/paper`: each paper account's starting capital, latest equity, realised PnL,
  open positions and backtest KPIs (`LivePaper`, `LivePaperAccount`, `LivePaperPosition`,
  `LivePaperKpi`).
- `GET /live/{runId}/paper/equity`: the paper equity curve, paged, optionally for one currency
  (`LivePaperEquityPage`, `LivePaperEquityPoint`).
- `GET /live/{runId}/signals` takes a `type` filter (comma-separated), which combines with
  `instrument`.
- `LiveSignal.type` gains `paper`: items a `mix` run writes into its own signals, never pushed on
  the WebSocket channel. `LiveSignal.instrument` is `null` for a paper item about a whole account.
- `docs/live_paper.md`, a guide to paper trading on live runs: configuration and sizing, accounts per
  quote currency, reading an account, the equity curve with paging, `mix` output, gaps. `docs/live.md`
  links to it.
- `SweepBaseConfig.percentAmountToLock` has a description.

### Fixed 🐛

- `GET /live/{runId}/signals`: `_links.next` now carries the `instrument` (and `type`) filter, so
  following it no longer returns the next page unfiltered.

## [0.126.2] — 2026-09-23

### Added ✨

- `GET /live` — list your own live runs, any `stage`/`desired`/`visibility`, paged the same way
  as `GET /live/public` (`cursor`/`limit`, `_links.next.href`). Unlike `GET /live/public` it needs
  a Bearer token and does not filter by state, so a `sandbox` trial or an already-stopped run
  still shows up. New schemas `LiveListResponse`/`LiveRunSummary`.

## [0.126.1] — 2026-09-23

### Added ✨

- `asyncapi.yaml` — the Live Execution WebSocket as a machine-readable contract (AsyncAPI 3.1.0,
  its own version, starting at `0.1.0`), alongside this OpenAPI spec. It names the protocol — the
  [Centrifugo](https://centrifugal.dev) v6 client protocol, JSON — so clients can use an official
  Centrifugo library, and fixes what is QTSurfer's own: the URL, `connect` with the token from
  `POST /live/token`, `sig:<runId>` channels, the signal `push`, the `live.params` RPC, `refresh`,
  ping/pong, the server unsubscribe, and the error codes (`103`, `400`, `404`, `409`). The signal
  payload and the `live.params` result are `$ref`s into this spec's `LiveSignal` and
  `LiveParamsUpdateResult`, so REST and WebSocket share one definition.
- `scripts/live_ws_conformance.py` checks it: offline, every example against its schema; live, every
  frame the running service sends.

### Fixed 🐛

- `LiveSignal.kind`, `LiveSignalOrder` and its `price`/`amount`/`stopPrice`/`trailPct` were marked
  `nullable: true`, an OpenAPI 3.0 keyword that 3.1 (and JSON Schema) ignores, so a validator
  rejected the `null` values the service actually sends. They are now `type: ['string', 'null']`
  (`['object', 'null']` for `order`). Generated clients may change these fields' types to optional.
- `docs/live.md` gave the connect reply's `ping` as `25000`; the service answers in seconds (`25`).
  The guide now also covers what a client needs to stay connected: answering pings, refreshing the
  token on the same connection, the `push` frame around each signal, and being unsubscribed when a
  run turns private.

## [0.126.0] — 2026-09-23

### Added ✨

- `GET /live/{runId}/signals` — read the signals a run has already produced, page by page. The
  real-time channel only carries what happens while you are connected, and only for a run that
  asked for `relay`; signals are recorded either way, so this serves them whether or not `relay`
  was ever on, in both the `sandbox` and `live` stages.
  - Optional `instrument` filter: a pair (`BTC/USDT`), either half wildcarded (`*/USDT`, `BTC/*`),
    or a comma-separated list. Symbols match exactly, case included.
  - `sinceMs`, `cursor` and `limit` (default 20, max 100) for positioning and paging; entries come
    back in the same shape the signal channel pushes.
  - Every response carries `availableSinceMs`, the oldest moment still readable. The window moves
    as older signals are discarded, so a `sinceMs` earlier than that is served from
    `availableSinceMs` rather than rejected.
  - A cursor whose position has since been discarded answers `410` (with that `availableSinceMs`
    in the message) instead of silently returning a shortened page. On a busy run this is an
    ordinary outcome of paging, not a failure — see [`docs/live.md`](docs/live.md).

## [0.125.2] — 2026-09-22

### Fixed 🐛

- `LiveRun.relay` now reflects a promoted run's real state — it used to always report `false`, even
  once relay was genuinely active on a `live` run. `StartLiveRequest` was also missing its own
  `relay` field: the flag was already accepted by `POST /strategy/{strategyId}/live`, just absent
  from the spec. See [`docs/live.md`](docs/live.md) for the stage rule around it.

## [0.125.1] — 2026-09-22

### Changed 🔄

- The request/response bodies inline on `POST /strategy/{strategyId}/live`, `PATCH /live/{runId}`,
  `PUT /live/{runId}/params`, and `GET /live/public`'s pagination wrapper are now named schemas
  (`StartLiveRequest`, `UpdateLiveRequest`, `UpdateLiveParamsRequest`, `PublicLiveListResponse`)
  instead of anonymous inline objects — same shapes, only how they're named in the spec changes.

## [0.125.0] — 2026-09-22

### Added ✨

- **Live execution**, a new endpoint group: run a strategy continuously against a live market feed
  instead of a fixed historical window.
  - `POST`/`GET`/`DELETE` `/strategy/{strategyId}/live` — start, inspect, and stop a run. A new run
    starts in a `SANDBOX` trial and is promoted to `LIVE` automatically once it passes.
  - `GET /live/public` — browse other users' runs marked `public`, without revealing who owns them.
  - `PATCH /live/{runId}` — change a run's visibility, name, or description.
  - `PUT /live/{runId}/params` — change a running strategy's parameters without restarting it.
  - `POST /live/token` — mint a token for the WebSocket connection that streams a run's signals in
    real time and carries the `live.params` RPC (the WebSocket form of the `PUT` above). See
    [`docs/live.md`](docs/live.md) for the full protocol.

## [0.124.0] — 2026-09-21

### Added ✨

- `DataSourceType` is now `ticker`, `kline` or `funding` (it was `ticker`). `kline` can be prepared,
  executed and swept — walk-forward included — over bars of the `cadence` the data was prepared at.
  The bar width is the caller's choice at prepare time, not the strategy's, so one strategy can be
  run at several cadences. For `kline`, `PrepareRequest.cadence` accepts `1s` (the default), `1m`,
  `5m`, `15m`, `30m`, `1h`, `4h` and `1d`; any other label is `400` and the message lists them.
- `funding` can be prepared, but `execute` and `executeSweep` reject it with `400` before anything
  is queued (`funding data can be prepared but not executed yet`), naming the sources that can be
  run. Running funding-rate strategies is not available yet.

### Changed 🔄

- The strategy endpoints describe both languages a source can be written in: Java, and QTScript
  (beta), a compact language whose braced bodies are plain Java, told apart by starting with
  `strategy`. Descriptions only — no request or response changes. One statement changes with it:
  `strategyId` ignoring comments and re-indentation holds for Java, not for QTScript, where
  indentation is part of the grammar; the QTScript rules are spelled out on `POST /strategy`.

## [0.123.0] — 2026-09-17

### Added ✨

- `Dataset` gains `status` (`ready`/`failed`/`pending`, always present) plus `bytes`/`rows`/`gaps`/
  `largestGapSteps` (present when `status` is `ready`) and `error` (present when `status` is
  `failed`) — mirrors what `DatasetUploadState`/`DatasetVersion` already report for a specific
  upload/import, now also on `GET /datasets` and `GET /datasets/{datasetId}` without needing an
  `uploadId`/`importId`. Backward-compatible: purely additive fields, `currentVersionId`'s own
  semantics unchanged.

## [0.122.0] — 2026-09-16

### Added ✨

- Dataset uploads now accept a `lastra` file (our own native columnar format — the same one a
  dataset's `dataUrl` hands back by default) in addition to CSV and parquet. A `lastra` upload is
  stored as-is, same as parquet today, so downloading a dataset and handing that exact file to
  another user to upload works with no conversion in between.

### Changed

- `dataFormat` on `DatasetVersion`/`GetDatasetResult` clarified: `lastra` can now mean either a
  converted CSV upload or an unconverted lastra upload — the value alone no longer implies how the
  data was originally uploaded.

## [0.121.0] — 2026-09-12

### Added ✨

- `GET /account` — your identity, current tier, and that tier's limits (`maxDatasets`,
  `maxDatasetBytes`, `maxTotalStorageBytes`). No database call behind it, safe to fetch on every
  page load.
- `GET /account/usage` — your live storage usage against `maxTotalStorageBytes`: datasets,
  strategy-execution signals, and registered strategies all count against one shared pool, not a
  cap per resource type, since they compete for the same underlying storage.
- `429` on `POST /datasets/{datasetId}/uploads/{uploadId}/finalize` and `POST /datasets/imports`
  when the account's total storage limit is reached or would be exceeded — see
  [Account](docs/account.md) and [Datasets](docs/datasets.md).

## [0.120.0] — 2026-09-12

### Added ✨

- `Dataset` (and `DatasetWithLinks`) gains `timestampUnit`, mirroring `from`/`to`/`cadence` from
  the current version — a dataset viewer can now decode the `timestamp` column of `dataUrl`'s file
  without a second call to `GET .../uploads/{uploadId}`.

### Fixed 🐛

- `POST /datasets/imports`'s docs previously said an unsupported cadence/network combination fails
  asynchronously; it's actually silently ignored (the import falls back to native cadence).
  Corrected in [Datasets](docs/datasets.md); `dex.id`/`dex.version` are documented as required in
  that fallback case too.

## [0.119.0] — 2026-09-11

### Added ✨

- `executeBacktest` (`POST .../execute`) accepts `baseConfig`, the same `SweepBaseConfig` shape
  `executeSweep` already accepts (`initialFunding`, `feeRate`/`buyFeeRate`/`sellFeeRate`, `feeLeg`,
  `percentAmountToLock`) — a client can send the identical object to either endpoint. This endpoint
  has one effective fee rate rather than a sweep's independent buy/sell legs: a `baseConfig` that
  implies asymmetric buy/sell fees, or a non-default `feeLeg`, is rejected with `400`.

### Changed 🔄

- `SweepBaseConfig.initialFunding`'s default is `100` (was `10000`) — same default capital on both
  `executeBacktest` and `executeSweep`. The default fee rate is unchanged.

## [0.115.1] — 2026-09-07

### Changed 🔄

- `ScalarStrategyParamValue` names the scalar values accepted by `executeBacktest.params` and
  returned in `ResultMap.params`. The JSON contract is unchanged; generated clients now expose a
  stable component-derived type instead of a path-derived anonymous model.

## [0.115.0] — 2026-09-07

### Added ✨

- Dataset resources and completed upload versions can expose `dataUrl`, a presigned URL for the
  stored data, and `dataFormat`, which identifies that data as `lastra` or `parquet`.
- Dataset upload accepts a CSV or parquet file directly, or a gzip/zip containing exactly one of
  those files.

### Changed 🔄

- `DatasetVersion.bytes` now describes the stored data rather than the originally uploaded bytes.
  Read `dataFormat` before choosing a reader.
- `JobState.size` is an upfront estimate for single executions and plain sweeps; a value of `0`
  identifies contexts predating the estimate, or walk-forward sweeps where it is not calculated.
- `deflatedSharpe` is absent when it cannot be meaningfully computed, rather than a zero value.

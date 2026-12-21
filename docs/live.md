# Live execution

Run a strategy continuously against a live market feed, watch its signals as they happen, and
change its parameters without restarting it.

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/strategy/{strategyId}/live` | Start a strategy live |
| `GET` | `/strategy/{strategyId}/live` | Read this strategy's current (or last) run |
| `DELETE` | `/strategy/{strategyId}/live` | Stop it |
| `GET` | `/live` | List your own runs |
| `GET` | `/live/{runId}` | Read one of your runs by its id |
| `GET` | `/live/public` | Browse runs other users made public |
| `GET` | `/live/paper/summary` | The totals of your paper runs, see [Paper trading](live_paper.md) |
| `GET` | `/live/paper/accounts` | The accounts of your paper runs |
| `GET` | `/live/paper/equity` | The equity curves of your paper runs |
| `PATCH` | `/live/{runId}` | Change visibility, name, or description, see [Changing a run's visibility, name or description](#changing-a-runs-visibility-name-or-description) |
| `PUT` | `/live/{runId}/params` | Change parameters while it stays live |
| `POST` | `/live/{runId}/commands` | Tell it a command while it stays live |
| `POST` | `/live/{runId}/attachments` | Attach a market-data source to it |
| `DELETE` | `/live/{runId}/attachments/{attachmentId}` | Detach a source |
| `GET` | `/live/{runId}/attachments/{attachmentId}/signals` | Read the recording of an attachment's signals, see [Recording the signals of an attachment](#recording-the-signals-of-an-attachment) |
| `DELETE` | `/live/{runId}/attachments/{attachmentId}/signals` | Delete that recording |
| `POST` | `/live/{runId}/stream` | Rotate the run's [stream URL](#a-plain-websocket-stream-of-a-run) |
| `DELETE` | `/live/{runId}/stream` | Revoke the run's stream URL |
| `GET` | `/live/{runId}/signals` | Read the signals it has already produced |
| `GET` | `/live/{runId}/deliveries` | What it received from the signal channels that feed it |
| `GET` | `/live/{runId}/trades` | The trades its paper trading closed |
| `GET` | `/live/{runId}/instruments` | Every instrument it reads or has read, with what is known of each |
| `GET` | `/live/{runId}/paper` | Read its paper trading — see [Paper trading](live_paper.md) |
| `GET` | `/live/{runId}/paper/equity` | Read one paper account's equity curve, in the shape of every [equity curve](equity_curves.md) — see [Paper trading](live_paper.md) |
| `GET` | `/live/{runId}/paper/summary` | The totals of a paper run, per currency |
| `GET` | `/live/{runId}/paper/instruments` | The instruments of a paper run, one by one |
| `GET` | `/live/{runId}/paper/pnl` | The PnL of a paper run over intervals |
| `POST` | `/live/token` | Mint a WebSocket connection token |

## The start request

`POST /strategy/{strategyId}/live` takes a JSON body, and every field of it is optional: `{}` starts a private run that waits
for a source and has no paper trading, in the sandbox unless the strategy has already been through it (see [Starting again does not repeat the trial](#starting-again-does-not-repeat-the-trial)). It answers `201` with the run's state, the object
`GET /strategy/{strategyId}/live` gives, and `streamUrl` when you asked for a stream.

| Field | Type | Default | Effect |
|---|---|---|---|
| `sources` | array, at most one source | none | The source the run starts on: `venueType`, `exchange`, `segment`, `type` (`ticker` or `kline`) and `instruments`, see [Sources](#sources). Left out, or `[]`, the run waits with `state: WAITING` until you [attach](#attaching-and-detaching-a-source) one. More than one source is `400` |
| `params` | object | the strategy's declared defaults | The parameter values the run starts with. They change afterwards only through [`PUT /live/{runId}/params`](#runtime-parameters) |
| `visibility` | `private` \| `public` | `private` | `public` lists the run in `GET /live/public` and opens its channel to anyone, from the `live` stage on, see [Visibility](#visibility) |
| `relay` | boolean | `false` | Push the run's signals over its WebSocket channel from the first one, in the sandbox too, where only you can subscribe. It never decides who may read them |
| `stream` | boolean | `false` | Ask for a [stream URL](#a-plain-websocket-stream-of-a-run), returned as `streamUrl`. Only at start, and it turns `relay` on. A plan that may not broadcast gets `402` |
| `sandbox` | boolean | `false` | `true` starts in the `sandbox` stage a strategy that has already been through it, see [Starting again does not repeat the trial](#starting-again-does-not-repeat-the-trial). For any other strategy it changes nothing |
| `storeSignals` | boolean | `false` | Record the signals of each source you attach, see [Recording the signals of an attachment](#recording-the-signals-of-an-attachment). Only for a run started with no source: with a `sources` entry it is `400`. Only at start |
| `warmFrom` | integer, `0` to `3600` | the platform's choice | Seconds of the feed to replay before the start, see [Warming up](#warming-up-warmfrom). Only at start |
| `sandboxMinutes` | integer, `5` to `1440` | the shortest trial of your plan | The least time the trial lasts, see [How long the sandbox lasts](#how-long-the-sandbox-lasts-sandboxminutes); less than your plan gives is `429`. Only at start |
| `name`, `description` | string | none | Labels of the run, returned with it and shown in `GET /live`. `PATCH /live/{runId}` changes them afterwards |
| `paper` | object | none | Execute the run's hints in simulation, see [Paper trading](live_paper.md#starting-a-run-with-paper-trading). Without it the run has no paper trading |

A field of the wrong type, or a value out of its range, is `400`. Other answers: `402` the plan
does not include what the request asks for, `404` no such strategy of yours, `409` a run of this strategy is already
active, and `429` a limit of your plan or the platform at capacity.

## Lifecycle: sandbox, then live

Starting a run (`POST /strategy/{strategyId}/live`) never puts it in front of anyone but you. It
begins in the `sandbox` stage, a trial whose length depends on your plan: every plan has a shortest one, and the longest any
run has is **24 hours** ([How long the sandbox lasts](#how-long-the-sandbox-lasts-sandboxminutes)). During it the platform runs an independent
second execution of your strategy beside the first and checks four things: that the run is
processing market data, that its memory use and per-tick time stay within the platform's allowance,
that it does not hang or fail repeatedly, and that the two executions produce the same signals.
Only you can read a sandbox run: over the WebSocket channel from its first signal if you asked for
`relay`, and through the read routes either way (see [Visibility](#visibility)) — and through a
[stream URL](#a-plain-websocket-stream-of-a-run) if you create one for it, which lets whoever you give it
to read the run's signals from the sandbox on.

A run that passes is promoted to `live` automatically when its trial is over. There is no
separate "promote" call and nothing for you to do while you wait. A run that does not pass is not
promoted, and keeps running in the sandbox.

Starting a run needs a plan that includes live runs. A plan that does not, the Free plan, is refused with `402`: `Live runs
are not included in tier free. Upgrade your plan to run strategies live.` A strategy that uses the pro indicators on a plan
that does not include them is refused with `402` too, see [the pro indicators and your plan](qtscript.md#the-pro-indicators-and-your-plan).

### Starting again does not repeat the trial

A strategy that has been through the trial once does not go through it again. When you stop a run
that was promoted and start the strategy again, the new run begins in `live` at once, with no
wait. That holds when an earlier run of yours of **the same compiled strategy** was
promoted, and none of that compilation's runs was stopped for using more resources than allowed.
The parameters, sources and instruments of the new run may differ from the earlier one. If you submit
the strategy again (`POST /strategy`) it is compiled anew, and the new compilation goes through the
sandbox like a first run.

What changes for such a run:

- `stage` is `LIVE` in the response to the start, and `gate` is there from the start: the verdict of
  the earlier run it relies on, with `inheritedFrom` naming that run.
- Nothing compares a second execution against it, because there is no trial. The platform stops a
  live run that uses more resources than allowed, as it does any other (see
  [State of a run](#state-of-a-run)).
- If it is `public`, it is in the catalogue and open to anyone from its first signal.
- It has no history on the connection: that is kept for the `sandbox` stage only (see
  [Reading earlier signals over the connection](#reading-earlier-signals-over-the-connection)). Its
  signals are still readable through `GET /live/{runId}/signals`.

To get the sandbox anyway — to debug a strategy, or to read its signals back over the connection —
start it with `"sandbox": true`. For a strategy that has not been through the trial the field changes
nothing: it always starts in the sandbox.

What you can watch while it waits, on `GET`/`PATCH` `.../live`:

- `stage` is `SANDBOX` until the promotion and `LIVE` after it (`LIVE` from the start for a strategy
  that has already been through the trial, see above). The `stage` of a run is in upper case; the `stage`
  of a [signal](#signal-shape) names the same two stages in lower case, `sandbox` and `live`.
- `state` is the run's health right now (see [State of a run](#state-of-a-run)).
- `gate` is **absent for the whole trial** and appears when it ends, holding the verdict. An
  absent `gate` therefore means "the trial has not finished", never "nobody is evaluating the
  run". Its `passed` field is the verdict; the rest is diagnostic detail whose shape may change.
  A run that started in `live` has it from the start (see above).

## State of a run

`state` says what the run is doing. It is a string that may gain values, so read an unknown one as
"running, with something to look at".

| `state` | What it means |
|---|---|
| `STARTING` | Accepted; the platform has not reported on it yet. |
| `WAITING` | Running with no market-data source attached: it holds no place on the platform and reads no data until you [attach one](#attaching-and-detaching-a-source). |
| `RUNNING` | Running normally. |
| `LAGGING` | Running, but behind the market data: usual while it catches up after starting or after a platform restart. It clears by itself. |
| `HUNG` | Your strategy is stuck inside one call for longer than the platform allows. It clears when that call returns. |
| `DEGRADED` | The run's independent executions produced different signals from the same market data. The run keeps publishing. In the sandbox this counts against the trial: the run is not promoted. |
| `FAILED` | The platform refused the run, could not start it, or the run failed while running. `reason` says why (see [Why a run failed or stopped](#why-a-run-failed-or-stopped)). |
| `STOPPED` | Stopped, by you or by the platform (`reason` says so when it was for exceeding its resource allowance). |

`LAGGING`, `HUNG` and `DEGRADED` are flags on a run that is otherwise running: they come and go, and
the run's signals keep flowing throughout. `desired` is what you last asked for (`RUNNING` or
`STOPPED`), and `state` can trail it briefly.

Only one run per strategy at a time. Starting again while one is `RUNNING` is `409` — stop it
first with `DELETE`.

Starting is also `409` when the strategy, as it was compiled, no longer works with the current version of the
platform: a release removed something it calls. The answer is a fixed sentence (`The strategy was compiled for an earlier version of the platform and no longer works with the current one. Register it again to start a new run.`), no run is created and no
place is taken. Register the strategy again (`POST /strategy` with the same source) and start it; if the source
itself uses what was removed, registering it says so.

A stop (`DELETE`) is a request, not an instant kill: `desired` flips to `STOPPED` immediately, but
`state` can stay `RUNNING` for a short window while the run winds down. Calling `DELETE` again on
an already-stopped run is not an error.

### A failed run is final, and still holds its place

`FAILED` is final for that run: it is not processing data and nothing restarts it. To try again,
fix what `reason` names and start a new run. Usually `desired` stays `RUNNING` until you stop the
run yourself, and a run counts as active by its `desired`, not its `state`: a `FAILED` run still
answers `409` to a new start of the same strategy and still counts toward your plan's live-run
limit. Call `DELETE` on it, then start again.

The exception is a run that cannot run, and will not by waiting: when its strategy cannot consume its
source type, when its strategy no longer works with the current version of the platform, or when the pool of a
`dex` run is not a pool, has no room to be followed or has no data, the platform stops it itself (`desired` becomes `STOPPED`,
`state` stays `FAILED`, `reason` says why), so it does not hold a place. A `dex` pool the platform will not follow does
not normally fail the run at all: the run waits (see [DEX pools](#dex-pools)).

### Why a run failed or stopped

`GET /strategy/{strategyId}/live`, and each entry of `GET /live`, carry a `reason` when there is
one to give. It is absent otherwise, and it is never a stack trace or an internal message: it is
one of a fixed set of sentences, so a client can match on it.

| `reason` | When |
|---|---|
| `resource: ...` | The platform stopped the run for exceeding its resource allowance; the text says which limit. |
| `The run could not start: its strategy cannot consume the source type it was started with.` | A ticker strategy started with a `kline` source, or the reverse. Start refuses this with a `400` (see [Sources](#sources)); it can only show up on a run created before that check existed. |
| `The run could not start: its definition was refused.` | The run's definition is not one the platform can run. |
| `The run could not start after several attempts.` | A start that kept failing for a reason that was not yours. Start again. |
| `The run stopped because its strategy failed while processing data.` | Your strategy's own code brought the run down. |
| `The run stopped for good: its strategy does not work with the current version of the platform. Register it again to start a new run.` | The strategy was compiled for an earlier version of the platform and a release removed something it calls. A start refuses this up front with a `409`; a run that was already running when the version changed ends with this reason, and is not started again. |
| `The run stopped because it lost its data feed.` | The run's market data stream broke and the run stalled. |
| `The run could not start: its pool address is not a pool of that protocol on that chain.` | A `dex` run (see [DEX pools](#dex-pools)) names an address that is not a pool of its protocol on its chain, or whose tokens the platform cannot read. |
| `The run could not start: the platform is following as many pools as it can right now. Try again later.` | A `dex` run names a pool the platform has no room to follow. |
| `The run could not start: the platform has no data of its pool or token. Try again later.` | A `dex` run names a pool or a token the platform has no data of: its data provider is not delivering, or the token does not trade. |
| `The run failed.` | Anything else. |

The three sentences about a `dex` pool or token are rare: one the platform will not follow normally does not fail the
run, which waits instead (see [DEX pools](#dex-pools)).

The set may grow. Read an unrecognised sentence as "the run failed", and do not parse it for
detail: the text is for people.

## What a run is doing: `stats`

While a run is being executed the platform keeps its latest counters and refreshes them periodically
(`asOfMs` says when they were last written). `GET /strategy/{strategyId}/live` and `GET /live/{runId}` return
them as `stats`:

```json
"stats": {
  "processed": 18233,
  "opsPerSecond": 4.2,
  "instrumentsSeen": 12,
  "asOfMs": 1758330060000,
  "progressedAtMs": 1758330060000,
  "stale": false
}
```

| Field | What it means |
|---|---|
| `processed` | Updates of instruments the run has accepted since it started executing. It can start again from zero if the run is restarted. |
| `opsPerSecond` | Updates accepted per second over the last refresh interval. An average, so it does not jump from one update to the next. `0` when none arrived. |
| `instrumentsSeen` | Distinct instruments the run has received an update for. |
| `asOfMs` | When these counters were last written. |
| `progressedAtMs` | The last refresh in which `processed` had grown. Absent until the run has processed anything. |
| `stale` | `true` when the run is meant to be running and its counters have not been refreshed for much longer than they usually are. |

Three things to know:

- **`stats` is absent, not zero, when there is nothing yet**: a run that has just started has no
  snapshot. Starting (`POST`) and stopping (`DELETE`) a run do not return it; read it with one of the
  two `GET`s above.
- **`stale` only says the platform stopped updating the counters.** Check it against `state`. A run
  whose `processed` stays flat is *not* stale and is not broken: one fed by a source that updates rarely
  (a funding rate, for example) can stay flat for hours. `progressedAtMs` is how to tell such a run from
  one that has stopped.
- **A refresh of `stats` is not a change of the run.** It does not move `updatedAtMs`.

## Sources

`sources` takes one entry, or none: a start with no `sources` (left out, or `[]`) makes a run that waits, and you [attach a source](#attaching-and-detaching-a-source) when you want one. More sources, on the same market feed, are attached afterwards. One entry:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}
  ]
}
```

`exchange` and `segment` are the ids `GET /exchanges` lists, in lower-case, and `venueType` is the one it
gives the exchange: `cex` for a centralized exchange, `dex` for a decentralized one (`cx`, the spelling used
before, is still read as `cex`). The segment has to be one of the exchange's `liveSegments`: the segments for
which live data is published.

The three have to go together in that list, and a start whose source does not is refused with `400`
naming what the list has, before it takes a place: `sources[0].exchange 'coinbase' is not a cex exchange
(binance, bybit); GET /exchanges lists them`, `sources[0].segment 'perp' is not one of [spot, futures] for
the exchange 'binance'`, `sources[0].exchange 'robinhood' is a dex exchange, not a cex one`. Case and the
spaces around a value do not matter, and the run reports `venueType`, `exchange`, `segment` and `type` back
in lower case.

A segment that the exchange offers but has no live data is refused the same way, saying which ones a live run
reads: `futures` of a centralized exchange is its instrument catalogue's segment, so
`sources[0].segment 'futures' has no live data on the exchange 'binance': a live run reads one of [spot]`. A run
on a segment nobody publishes would otherwise start, look alive and never receive a bar.

`type` has to match the kind of strategy: a ticker strategy runs on a `ticker` source and a kline
strategy on a `kline` one, and a start with the other one is refused with `400`, naming both. A
QTScript strategy is a ticker strategy unless its header says otherwise (`strategy "Name" kline`);
a Java one is whichever base class it extends (`AbstractTickerStrategy` or `AbstractKlineStrategy`).

`type` is `ticker` or `kline`. Both connect to the lightest (fastest) cadence available for the
exchange; choosing among several cadences is not offered.

`instruments` can be left out. A QTScript strategy can declare which instruments it accepts with an `instruments`
line in its source. When the compilation of the strategy records that selection as a list of pairs, a
start that leaves `instruments` out, or sends `["*"]`, takes that list; otherwise the run reads every
instrument the exchange/segment offers, subject to your plan's instrument-count limit:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker"}
  ]
}
```

A list of instruments is taken as sent, and `[]` and `null` are refused with `400`.

Write instruments as `BASE/QUOTE`. They are not case-sensitive and spaces around them are ignored, so
`btc/usdt`, `BTC/USDT` and `" btc / usdt "` are the same instrument. Either side can be `*` to mean any:
`*/USDT` is every pair quoted in USDT and `BTC/*` is BTC against every quote. An entry that is not of that
form (no `/`, an empty side, a `.` or a space inside a side, or a `*` mixed with other characters of a side)
makes the run fail when it starts. Against your plan's limit, a list with an entry that has a `*` on a side
counts like `["*"]`, and only plans that include the wildcard accept it; the other entries are counted one by one.

The instruments the run actually reads come back in the run's `sources`: a run started without `instruments`
shows the list it got, which can have entries like `*/USDT`.

### DEX pools

A run can read one pool on a decentralized exchange instead of a centralized exchange's market. Set `venueType`
to `dex`:

```json
{
  "sources": [
    {"venueType": "dex", "exchange": "robinhood", "segment": "uniswap-v3", "type": "kline", "instruments": ["0x52e65b17fb6e5ba00ed806f37afcd2daa50271ca"]}
  ]
}
```

| Field | For a `dex` source |
|---|---|
| `exchange` | The chain the pool or the token is on: an exchange `GET /exchanges` lists with `venueType: dex` and a protocol in its `liveSegments`, for example `robinhood` (Robinhood Chain) or `solana`. |
| `segment` | The protocol of the pool, one of that exchange's `liveSegments`, for example `uniswap-v3`; on `solana`, `pumpfun` (see [Solana: a token by its mint](#solana-a-token-by-its-mint)). |
| `type` | `kline` only. A `ticker` source is not available for a pool, and a ticker strategy cannot run on one. |
| `instruments` | Exactly one entry: the pool's address, `0x` and 40 hexadecimal digits, not case-sensitive; on `solana`, the token's mint, which is case-sensitive. It cannot be left out and `*` is not accepted. |

To find pools to run, list the exchange's instruments: `GET /exchange/robinhood/uniswap-v3/instruments` returns
the pools with the most volume over the last 24 hours among those with enough liquidity, refreshed
periodically. Each has its `id` (the address to put in `instruments`), its pair named the
way the signals name it, its fee tier, liquidity and volume (see
[Pools of a decentralized exchange](market_data.md#pools-of-a-decentralized-exchange)). The list is a place to
start, not the whole market: a run can read any Uniswap V3 pool of the chain, listed or not.

What the strategy receives:

- One candle per second of the pool's trades, with the usual `open`, `high`, `low`, `close` and `volume`. A
  second in which nothing traded still gets a candle: it repeats the previous close, with zero volume and zero
  trades, so a strategy that counts bars is counting time even on a pool that trades rarely.
- A candle is published once its second is over and late trades have had a moment to arrive. Signals therefore
  trail the market by that wait plus the strategy's own work.
- A pool that has not traded since the platform started following it produces no candles until its first trade:
  there is no price yet to repeat.
- The signals of the run name the pair as the pool's tokens written `BASE/QUOTE`, such as `WETH/USDG`, in
  their `instrument` (`exchange` is the chain and `segment` the protocol). The platform fixes the orientation of
  a pool, so the same pool is always quoted the same way.

Starting and warming up work as for any run (see [Warming up](#warming-up-warmfrom)). The platform follows a
pool when a run asks for it and replays the history the run's `warmFrom` calls for before the first live
candle, so a run on a pool nobody else is reading takes a while to catch up: the longer the warm-up, the
longer it takes. While it catches up the run can show `LAGGING`. A run that starts on a pool the platform is already following gets the
history that exists for it, which is shorter than its `warmFrom` when the pool was started only a moment ago.

#### Solana: a token by its mint

On `solana` a run reads a **token**, not a pool. Set `segment` to `pumpfun` and `instruments` to the token's mint:

```json
{
  "sources": [
    {"venueType": "dex", "exchange": "solana", "segment": "pumpfun", "type": "kline", "instruments": ["2TngN4B7XaoGSKsYvttq5bFAdM4Z4xCSnuyRwGiFpump"]}
  ]
}
```

The segment can be read live when `GET /exchanges` lists it in the `liveSegments` of `solana`. Everything above
holds, with these differences:

- **The mint names the token.** It is a base58 key of 32 bytes (32 to 44 letters and digits) and it is
  **case-sensitive**: write it exactly as the token has it. Two mints that differ only in case are two different
  tokens, and what you send is kept as it is.
- **One series from the curve to the pool.** A token starts on pump.fun's bonding curve, where there is no pool;
  when it graduates it trades in the PumpSwap pool pump.fun creates for it. The candles go on without a break and
  with the same mint, so a run needs no change when the token graduates. Another pool of the same token is a
  different market and is not part of the series.
- **No list to choose from.** Tokens are born all the time: `GET /exchange/solana/pumpfun/instruments` answers
  `404`. Take the mint from wherever the token was found.
- **The pair.** The `instrument` of the signals is `BASE/QUOTE`: `BASE` is the first 8 characters of the mint and
  `QUOTE` is what the token is quoted in, `SOL`, `USDC` or `USDT`. A token quoted in anything else cannot be
  followed.
- **There is no history.** The platform has no trades of a token from before it started following it, so
  `warmFrom` does not bring older candles: a run reads the token from the moment the platform starts following it,
  which is when the first run asks for it.
- **A gap is a gap.** While the platform cannot follow a token, no candles are published for it: a second with no
  candle was not observed, whereas a candle with zero volume and zero trades is a market that did not trade.
- **A token that does not trade is not followed.** A mint that is not a token of pump.fun or PumpSwap, or a token that
  does not trade for a while after the run asks for it, ends like any pool the platform will not follow: its attachment
  ends `DETACHED` and the run waits (see below). It takes longer than for a pool, because the platform waits for the
  token to trade before it gives up.

A `dex` pool the platform will not follow does not fail the run, whether the run was started with it or it was
attached later. Its attachment ends `DETACHED` with a `reason` that says why, and a run left with no source waits
(`state: WAITING`, `desired` stays `RUNNING`) until you [attach](#attaching-and-detaching-a-source) another source or
stop it:

- `REFUSED`: the address is not a pool of that protocol on that chain, or the platform cannot read its tokens. It
  takes a few seconds. Ask for the same address again right away and it can take a little longer.
- `CAPACITY`: the platform is following as many pools as it can. It takes a few seconds. Attaching again works once
  there is room: a pool is released a few minutes after the last run reading it has stopped.
- `NO_DATA`: the platform has no data of the pool or the token. The address may well be right: attach it again later.

`GET /live/{runId}/instruments` shows the latest attachment of each instrument, with its `reason`.

A chain or a protocol that `GET /exchanges` does not list for a `dex` exchange is refused with `400` when the run
is started, and so are an instrument that is not an address (`["*"]` included, on every plan), more than one
instrument, a start that names no pool, and a `ticker` type. A kline strategy is required, as for any `kline` source:
starting a ticker strategy on a `dex` source is refused with `400`.

#### Several pools in one run

A run can read several pools at once: attach each one as its own source (see [Attaching and detaching a
source](#attaching-and-detaching-a-source)). They have to be on the same chain and the same protocol, and your plan limits
how many pools you can follow at once across your runs (`429`, with the number). Two things are different from a start:

- **A pool attached to a run that is already reading another is read from the moment it takes effect.** It has no history:
  send `warmFrom: 0` or leave it out, since any other value is a `400`. Its first signal arrives some seconds after the
  request: the attach takes effect a little ahead of time, and then come the wait for late trades and the second of the
  candle itself. Only the first source of a waiting run, which starts the run,
  takes `warmFrom` as a start does.
- **One pool per pair.** The strategy sees the pair (`WETH/USDG`), never the pool, so it could not tell two pools of the same
  pair apart, and a pair usually has several (one per fee tier). The first pool to give a candle of the pair keeps it. A pool of
  the same pair attached afterwards is taken away: it becomes `DETACHED` with the `reason` `SAME_PAIR`, usually within
  half a minute of taking effect, and none of its candles reaches the strategy. Attach it to another run, or detach the first
  pool.

#### The instrument of a pool

A pool is named by its address, but the strategy sees the pair its candles carry (`Rocco/WETH`), which is known only once
the pool has delivered a candle. So by default, with `resolveInstrument` `true` when you
[attach](#attaching-and-detaching-a-source) it, the strategy's `onAttach` is told when the pool delivers its first candle,
and just before that candle, with the pair as the attachment's instrument. A pool the platform refuses before then was never
told of, and nothing is told of its end.

With `resolveInstrument` `false`, `onAttach` runs at once, when the source takes effect, with a stand-in instrument built
from what the attach says: the pool's address as its base and `<exchange>:<segment>` as its quote, such as
`0x52e65b17fb6e5ba00ed806f37afcd2daa50271ca/robinhood:uniswap-v3`. The stand-in is not the pair of the candles, so a strategy
that keys its state by the pair of its candles pairs `onAttach` and `onDetach` by the attachment's id, the same in both;
`onDetach` carries the pair if the pool delivered one. A source given when a run starts has no choice: it is told as with
`true`. To choose, start the run with no source and attach it.

A symbol does not identify a token: another can be issued under the same one. Identify it by its address, which every signal of
a `dex` run carries as `instrument.id`. A first candle needs the platform to be following the pool, so with `true` the
strategy hears of a pool some seconds after the attach takes effect, and of a token of pump.fun when it next trades.

## Attaching and detaching a source

A run does not have to start on a market feed. Start it with no `sources` and it **waits** (`state: WAITING`): it
exists, keeps its [stream URL](#a-plain-websocket-stream-of-a-run), its channel and its paper accounts, reads no market
data and holds no place on the platform. When an alert tells you which instrument matters, **attach** it; when you are
done, **detach** it and attach another. A run started with an entry in `sources` is the same thing with its first
source attached for you.

`POST /live/{runId}/attachments` takes one source and answers `202`:

```json
{
  "source": {"venueType": "dex", "exchange": "robinhood", "segment": "uniswap-v3", "type": "kline",
             "instruments": ["0x3f4e0b2c8e1a4b6d9c0f1a2b3c4d5e6f708192a3"]},
  "warmFrom": 120,
  "ref": "alert-8841"
}
```

```json
{"attachmentId": "3p5YyWkq0vH2nJb7LrT9Zc", "state": "ATTACHING", "effectiveAtMs": 1758330015000}
```

| Field | Meaning |
|---|---|
| `source` | Required. The same entry `sources` takes at start, checked the same way: exchange, segment and type, and its instruments (a `dex` source is exactly one pool). See [Sources](#sources). |
| `warmFrom` | Optional. How many seconds of the feed before the attachment the strategy sees first, `0` to `3600`, as [at start](#warming-up-warmfrom) but for this source only. Left out, the same default as at start. A `dex` pool attached to a run that already reads another is read from now on: `0`, or left out, are the only values it takes (see [Several pools in one run](#several-pools-in-one-run)). |
| `resolveInstrument` | Optional, `true` by default; only a `dex` pool reads it. `true`: the strategy is told of the source, with the pair the pool's candles carry, when the pool delivers its first candle, and before that candle. `false`: it is told at once, with a stand-in instrument made of the pool's address and `<exchange>:<segment>`. See [The instrument of a pool](#the-instrument-of-a-pool). A `cex` source accepts the field and ignores it. |
| `emulator` | Optional. How the paper account of this source's instruments fills its orders: `{kind, params}`, the same object as [`paper.emulator`](live_paper.md#execution-emulator). Only for a run started with `paper.accounts: instrument` (an account has one emulator, so with the accounts of a quote shared it is the one of `paper`), otherwise `400`. It wins over the run's for these instruments; left out, the account takes the run's. Returned with the `source`. |
| `ref` | Optional. A string of yours, up to 64 characters. Sending the same `ref` to the same run answers the attachment it already made instead of making another one, so a retried request, or an alert that arrives twice, is safe. Sending a source the run already has attached, or is attaching, answers that attachment too, whatever its `ref`. |

**Every source attached to a run at the same time is on the same market feed**: the same exchange for a `cex`, the same
chain and protocol for a `dex`. A source on another feed is refused with `409` until the others are detached. A waiting run takes any.

**When it happens.** The first source of a waiting run starts it, the way a start does. Any other attach, and every
detach, takes effect at `effectiveAtMs`, a moment a few seconds ahead that every execution behind the run applies at the
same market position, so they stay identical to each other, as with a [command](#commands). The `202` is the
acceptance; `state` says when it has happened.

### Reading the attachments

`attachments` is a list on the run, in `GET /strategy/{strategyId}/live` and `GET /live/{runId}`: for each one its
`attachmentId`, the `source` as the platform holds it, `warmFrom`, `resolveInstrument`, your `ref`, `state`, `reason` and `message` when
there is something to say, `data` when the attachment was made by a [signal-channel notice](signals.md#what-the-strategy-reads-from-a-notice)
that carried some (the same text the strategy reads in `onAttach`), `createdAtMs` and `effectiveAtMs`. The run's `sources` are the sources of its attachments that
are `ATTACHING` or `ATTACHED`, and empty while it waits.

Each attachment also carries `transitions`: every change it went through, oldest first, each with its `state`, when
(`atMs`), and its `reason` and `message` when there was something to say. That is how to tell since when a source the run
let go had been read, or what an earlier refusal said.

`GET /live/{runId}` carries an `ETag`: send it back in `If-None-Match` and, while nothing about the run changed, the
answer is `304` with no body. A page that follows a run reads it as often as it likes for almost nothing. In `GET /live`,
each run carries `names`: what the notices that attached its instruments called them, by instrument, so a list can show a
pool's name rather than its address.
A paper run also carries `paper`: its account mode and the first of its totals (`totalPnl`, `totalPnlPct`,
`realisedPnlPct`, `asOfMs`, or `partial: true` while a position has no value), so a list shows a figure for every paper run
without reading each one. See [Paper trading](live_paper.md#totals-get-liverunidpapersummary).

`GET /live/{runId}/instruments` puts it together per instrument: one entry for each instrument the run reads or has
read, those it reads now first, with its `symbol`, its `name`, its `source`, its latest `attachment`, when the oldest and
newest of its retained signals were produced, and what a paper run closed in it. A page of a run reads it in one request.

| `state` | What it means |
|---|---|
| `ATTACHING` | Accepted; it takes effect at `effectiveAtMs`. |
| `ATTACHED` | The run is reading it. |
| `DETACHING` | A detach is accepted; it takes effect at its `effectiveAtMs`. |
| `DETACHED` | The run no longer reads it. `reason` says why when it was not you. |
| `REFUSED` | The platform could not follow it. `reason` and `message` say why. The run stays as it was. |

`reason` is a string that may gain values: `OWNER` (you detached it), `REFUSED` (the platform refused it), `POOL_GONE` (a
`dex` pool stopped being followed), `CAPACITY` (the platform has no room to follow it), `SAME_PAIR` (a `dex` pool of a pair the run
already reads through another pool), `STRATEGY` (the strategy asked for it) and `NO_DATA` (the platform has had
no data for the source for a while: an instrument of a centralized exchange that it does not capture, or a `dex` pool or token whose data does not arrive). A `dex` pool that the platform will not follow does not
fail the run, whether the run was started with it, or it was attached while the run was reading or waiting. The
attachment ends `DETACHED` with the
`reason` `REFUSED` (it is not a pool of that protocol on that chain) or `CAPACITY` (the platform has no room to follow it),
usually within half a minute of taking effect; the run goes on with the sources it reads, or waits for the next attach if it had none,
and the strategy's `onDetach` is told `CAPACITY` when the platform has no room and `REFUSED` otherwise, `SAME_PAIR` included.

A pool or a token that stops delivering is taken away the same way. While it follows a pool the platform publishes a candle every second,
a flat one when nothing traded, so a market that is only quiet never looks like this; when the platform has had no candle of the source
for a while (its data provider is not delivering, or a token has not traded since you attached it) the attachment ends `DETACHED` with the
`reason` `NO_DATA`, its place in your plan is free again, and the strategy's `onDetach` is told `REFUSED`. It is applied without waiting for
a candle, which a silent source never sends, so a run whose sources are all silent lets them go and then waits for the next attach. A detach
closes nothing: a position the strategy holds in the source stays as it is (see [A strategy that leaves a
source](#a-strategy-that-leaves-a-source)). A notice about the same instrument made later attaches it again.

### Detaching

`DELETE /live/{runId}/attachments/{attachmentId}` answers `202` with the attachment in `DETACHING`; repeating it is not
an error. On a run that has stopped there is nothing to tell, and the attachment goes straight to `DETACHED`. Positions that a [paper account](live_paper.md#gaps) had open in that source's instruments are reported as
gaps. When the last source is detached the run waits again: the strategy's memory is released, so the next attach
starts it clean, and the paper accounts are kept.

### A strategy that leaves a source

A strategy can end a source by itself, when it has finished with the token or the pool: it asks, and the platform detaches it. In
[QTScript](qtscript.md#a-strategy-that-leaves-a-source) a window body, `onAttach { }` or `onDetach { }` calls `detach()`; a Java
strategy calls `detach(instrument)`, `detach(context)` or, in a window, `detach()` ([Coding Java
strategies](strategy_coding.md#a-strategy-that-leaves-a-source)).

- **It is a request, applied before the next event.** The source is read up to the event the strategy was processing when it asked,
  and the platform ends it before the first event after that one, the same on every execution of the run, as for a
  [command](#commands). A run that reads several sources may hand the strategy one more event of that source than the one it asked at.
- **A source is detached whole.** A `cex` source that reads several instruments goes with all of them: `detach` ends the source that
  reads the instrument.
- **From `onDetach` it does nothing.** A strategy may call `detach` there, for instance from closing code it shares with the
  other hooks, and the platform ignores the request: the source is already going.
- **It closes nothing and cancels nothing.** A position the strategy holds is its own to close: it signals the sell, then detaches, in that
  order, as in [A strategy that leaves a source](qtscript.md#a-strategy-that-leaves-a-source).
- **A backtest stops there too.** In a [backtest](backtest_execute.md#a-strategy-can-end-its-backtest-early) or a sweep run the strategy stops
  reading where it asks, and the job ends `Completed`; a backtest reads one instrument, so detaching it ends the run.
- **It ends like any detach.** The attachment becomes `DETACHED` with the `reason` `STRATEGY`, the strategy's `onDetach` is told
  `STRATEGY`, and when it was the last source the run waits again, so that the next attach, a new notice for instance, starts it.
- **It is a signal of the type `system`**, `kind` `DETACH`, with the attachment in its `data`. It is in the run's history,
  `GET /live/{runId}/signals?type=system`: without `type` the history does not carry it, so a client that does not know the type never
  sees it. It is never pushed on the channel.

### What can refuse an attach

| Status | When |
|---|---|
| `400` | The body: no `source`, a `warmFrom` outside `0` to `3600`, a `ref` longer than 64 characters, a `resolveInstrument` that is not `true` or `false`, an `emulator` the run cannot take (no `paper`, accounts shared by quote, an unknown kind or parameter); or a source a start would refuse, with the same messages (a malformed one, a pool that is not one address, a type the strategy cannot consume, a segment with no live data); or a `warmFrom` above `0` for a `dex` pool attached to a run that already reads another; or a wildcard instrument (`*`, or a pair with a `*` on one side) on a run started with `paper.accounts: instrument`, on every plan (that run opens one account for each instrument it reads, so they have to be named: attach one at a time, or a list). |
| `402` | A wildcard instrument on a plan that does not include it. |
| `404` | No such run, or it is not yours; on a detach, no such attachment. |
| `409` | The run is not running, or the source is on another market feed than the ones already attached. |
| `422` | An instrument that the strategy's recorded selection leaves out (a QTScript `instruments` line). |
| `429` | A limit of your plan, which the message names with its number: the instruments a run may read (the same limit as at start, counted over all its attachments), the `dex` pools you may follow at once across your runs (also counted when a run is started with a pool); or the platform has no room. |

A run counts toward your live-run limit only while it has a source attached. The runs you keep waiting, with none, are
limited too, by your plan; the limit applies when you start such a run, and a start past it is refused with `429` and
`reason: WAITING_RUNS_LIMIT`, with no `Retry-After`: stop one of them or give one a source.

The sandbox accepts attachments too. Its trial counts only the time with a source attached: a waiting run does not advance
it (see [How long the sandbox lasts](#how-long-the-sandbox-lasts-sandboxminutes)). A [command](#commands) sent to a run
with no source attached is refused with `409`: there is nothing to deliver it to.

The strategy is told of each attach and detach, see [QTScript](qtscript.md#attaching-and-detaching-a-source) and
[Coding Java strategies](strategy_coding.md#attaching-and-detaching-a-source).

### Recording the signals of an attachment

The signals of a run are kept for a limited span (see [The window moves](#the-window-moves-and-cursors-expire)). A run
that waits can also record them into files, so that you can look afterwards at what it did with each source. Start it with
no `sources` and `storeSignals: true`:

```json
{"sources": [], "storeSignals": true}
```

`storeSignals` is set at start and holds for every attachment of the run. With a source in `sources` it is `400`.

- **What is recorded.** Each attachment records the signals the run publishes about the source's instruments from the
  moment the source takes effect until the run lets it go, by market time (`eventTsMs`), in the `sandbox` and in the
  `live` stage: `hint`, `info`, `marker`, `command` and `system`. What belongs to the time replayed to warm up
  (`warmFrom`) is not part of it.
- **Paper trading.** In a run with `paper.output: mix`, the `paper` items that name one of the source's instruments are
  recorded too; the ones about a whole account, with no instrument, are not. With `separate`, the default, paper trading
  stays out of the run's signals, and of the recording: read it with the [paper routes](live_paper.md).
- **One recording per attachment.** Attaching the same instrument again makes a new attachment, with its own recording.
- **Owner only**, also for a `public` run.
- **Kept until you delete it.** Stopping the run does not remove it.
- **It uses your storage.** The files count against your `maxTotalStorageBytes` (see [Account](account.md)). When your
  storage is full the recording is cut short and says so; the run goes on.

**How it ends.** The attachment, in `attachments` of the run and in `GET /live/{runId}/instruments`, gets `signalsUpload`
when its recording is over: after the source is let go or the run stops or fails, or earlier when it is cut short. Until
then it is absent. With `Done` or `Skipped`, `signalCount` says how many signals the files hold. The run reads differently when that happens, so a client that follows it by its
`ETag` or by the [`run:<runId>` channel](#knowing-when-a-run-changes-the-runrunid-channel) learns of it.

| `signalsUpload` | What it means |
|---|---|
| `Done` | The files hold the recording. |
| `Skipped` | There was nothing to record, or your storage was full: the files, if any, hold what had been recorded. `signalsUploadReason` says which. |
| `Failed` | It could not be stored; `signalsUploadReason` says more. |
| `Deleted` | You deleted the files. |

**Downloading.** `GET /live/{runId}/attachments/{attachmentId}/signals`:

```json
{
  "attachmentId": "3p5YyWkq0vH2nJb7LrT9Zc",
  "signalsUpload": "Done",
  "signalCount": 214,
  "signalsEventsUrl": "https://storage.qtsurfer.com/…/events.lastra",
  "signalsSeriesUrl": "https://storage.qtsurfer.com/…/series.lastra"
}
```

The addresses do not last: read the route again for new ones. `DELETE` on the same path removes the files of a recording
that is over and frees their space.

**The files.** Two [Lastra](https://github.com/QTSurfer/lastra-java) files, readable for example with
[lastra-java](https://github.com/QTSurfer/lastra-java) or [lastra-ts](https://github.com/QTSurfer/lastra-ts). The
**events file** holds, in its events section, one row for each `hint`, `marker`, `command`, `system` and `paper` signal. The
**series file** holds, in its series section, one row for each `info` signal. Rows are in market time order. A file that
would have no rows is not there, and neither is its address.

| Column | File | Type | What it holds |
|---|---|---|---|
| `eventTsMs` | both | long | Market time of the signal, in milliseconds since the epoch. |
| `stage` | both | text | `sandbox` or `live`. |
| `symbol` | both | text | `instrument.symbol` of the signal. |
| `instrumentId` | both | text | `instrument.id`, for a `dex` source; empty otherwise. |
| `paramsVersion` | both | long | The parameter set in force. |
| `type` | events | text | `hint`, `marker`, `command`, `system` or `paper`. |
| `kind` | events | text | As in the [signal](#signal-shape); empty when it has none. |
| `signalId` | events | text | The signal's id. |
| `order` | events | text (JSON) | The `order` of a `hint`; empty otherwise. |
| `data` | events | text (JSON) | The signal's `data`. |
| `data.<key>` | series | double | One column for each key of `data` that holds numbers; `NaN` in a row with no number under that key. |
| `data` | series | text (JSON) | What of a row's `data` is not in a `data.<key>` column: other kinds of values, a key too long to name a column, keys beyond what a file holds as columns. |

Read both the `data.<key>` columns and `data`: a value of a row is in one or the other. Each file says what it is a
recording of in the metadata of its `eventTsMs` column: `runId`, `attachmentId`, `venueType`, `exchange`, `segment` and
`type`.

The series holds the `info` signals the run publishes. In the `live` stage there are none but the ones the strategy
emits: emit what you want to look at afterwards, for example with `emitInfo`.

## Warming up: `warmFrom`

A strategy that reads an average, a window or any other indicator needs some history before its values
mean anything: the average of the last 50 prices has nothing to average on its first tick. So a run is
started **warm**. Before its first live tick it replays the market feed from a moment shortly before the
run's start, and the strategy sees that stretch first, as if it had been running. While it catches up, the
run can show `LAGGING`, and its first signal reaches the channel and the stream only once it has caught up.
Signals about the replayed time describe events from before the run started, so they are not pushed.

`warmFrom` is how you choose how much to replay: the number of **seconds before the run's start** to
replay from. Set it in the body of `POST /strategy/{strategyId}/live`, next to `sources`:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}
  ],
  "warmFrom": 300
}
```

| `warmFrom` | What happens |
|---|---|
| omitted | The platform chooses how far back to replay, so that the first bar of the usual windows is complete. The value it chose is reported back as `warmFrom`. |
| `0` | No replay. The run starts at its start: it delivers its first signal as soon as it is running, with indicators that start empty and a first bar of a window that can be partial. |
| `1` to `3600` | The strategy sees that many seconds of the feed before the start, then carries on live. |

- It is an integer number of seconds from `0` to `3600` (one hour). Anything else (a negative number, one
  above `3600`, a fraction, text) is refused with `400`.
- Choose it for what the strategy needs. A strategy with long indicator periods should ask for at least the
  time its slowest indicator takes to fill: with `0`, its first values are computed on whatever has arrived
  since the start; with it left out, the replay is the platform's choice and depends on when the run starts.
- It can be set **only when the run is started**. It is not one of the parameters `PUT /live/{runId}/params`
  accepts, and it cannot be added later: to change it, stop the run and start it again.
- The run reports the value in effect back as `warmFrom` when you read it (the start response,
  `GET /strategy/{strategyId}/live` and `GET /live/{runId}`; the response to stopping a run does not carry it): the one you asked for or, if you left it out, the
  one the platform chose. Send that number to get the same amount of warm-up in another run. A run started
  before this field existed has no `warmFrom` at all; it is never `null`.

## How long the sandbox lasts: `sandboxMinutes`

Every run starts with a trial in the `sandbox` stage (see [Lifecycle](#lifecycle-sandbox-then-live)). How long it lasts depends on
your plan: each plan has a **shortest trial**, anything from an hour to a full day, and the longest any run has is **24 hours**.
A run that asks for nothing gets the shortest trial its plan gives. The trial counts only the time the run has a source attached (see [Attaching and detaching a source](#attaching-and-detaching-a-source)): a run that waits does not advance it.

`sandboxMinutes` is how you ask for a longer one. Set it in the body of `POST /strategy/{strategyId}/live`, next to `sources`:

```json
{
  "sources": [
    {"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}
  ],
  "sandboxMinutes": 480
}
```

| `sandboxMinutes` | What happens |
|---|---|
| omitted | The shortest trial your plan gives. |
| from your plan's shortest to `1440` | The run is tried for at least that many minutes. |
| less than your plan's shortest | `429`: the message names your plan and the number. Retrying with the same value will not help. |

- It is an integer number of minutes from `5` to `1440`. Anything else (a string, a fraction, `null`, a number outside the range)
  is refused with `400`.
- It is a **minimum**, not the moment of the promotion. A trial is also not over until the platform has fed the run enough of the
  market feed to judge it, about one update for each second of the trial. A run on a quiet instrument, with few updates, can stay
  in the sandbox past `sandboxMinutes`, up to the 24 hours, and is judged then with what it has been given.
- It can be set **only when the run is started**. It is not one of the parameters `PUT /live/{runId}/params` accepts: to change it,
  stop the run and start it again.
- The run reports the value in effect back as `sandboxMinutes` when you read it (the start response, `GET /strategy/{strategyId}/live`
  and `GET /live/{runId}`; the response to stopping a run does not carry it). A run that has no trial has no `sandboxMinutes` at all
  (never `null`): one started before this field existed, and one that [starts straight in `live`](#starting-again-does-not-repeat-the-trial)
  because the strategy has already been through the trial. `"sandbox": true` asks for the trial, and then the same time applies.

## Listing your runs

`GET /live` (needs a Bearer token) returns every run you have started — any `stage`, any
`desired` state, any `visibility` — newest first, paged the same way as `GET /live/public`
(`cursor`/`limit`, `_links.next.href`). It does not filter by `state`: a `sandbox` trial or a
run you have already stopped still shows up, unlike `GET /live/public`, which needs no
`Authorization` header but only ever lists other runs — anyone's, yours included — that are
`public` and currently `RUNNING`.

## Reading one run

`GET /live/{runId}` (needs a Bearer token) returns one of your runs by its own id, whatever its
`stage`, `desired` state or `visibility` and however long ago you stopped it: the same state
`GET /strategy/{strategyId}/live` gives, plus `updatedAtMs`, when the run last changed. That value
only moves forward, so when you keep your own copy of a run, apply a read only if its `updatedAtMs`
is larger than the one you hold. A run that is not yours, or does not exist, answers `404`; a run
someone made public is found through `GET /live/public`, not here. To learn when to read it again, without
reading on a timer, see [Knowing when a run changes](#knowing-when-a-run-changes-the-runrunid-channel).

### What feeds a run: `feed`

`GET /live/{runId}` and `GET /strategy/{strategyId}/live` carry `feed`, which says whether the run has
anything to read and which of your [signal channel](signals.md) subscriptions deliver sources to it:

```json
"feed": {
  "fed": true,
  "subscriptions": [
    {"subscriptionId": "7Qw2eRt5yUi8oPa1sDf4Gh", "channelId": "1Zx9cVb3nMq6wEr8tYu2Io", "channelName": "alpha", "maxRuns": 3, "runsFed": 1, "slotsLeft": 2}
  ]
}
```

`fed` is `true` when a subscription feeds the run or it has a source of its own. `subscriptions` lists your
active subscriptions that feed it, the oldest first, each with the runs it can feed at once (`maxRuns`), the
runs it feeds now, this one included (`runsFed`), and the ones it can still take (`slotsLeft`). A run that
waits for a source (`state: WAITING`) and that nothing feeds also carries a `warning`: it will go on waiting
until a subscription delivers to it or a source is attached. `feed` is absent when it cannot be read at that
moment, which does not change the run.

## Visibility

A run is `private` by default — only you can read its state or receive its signals. Setting
`visibility: public` (via `PATCH /live/{runId}`) does two things:

- it appears in `GET /live/public`'s catalogue, listed without revealing who owns it or which
  strategy runs it;
- its signal channel (see below) accepts a WebSocket subscription from anyone, not only you.

`public` is what you ask for, and it takes effect when the run is in the `live` stage: when it is promoted, or at once for a run that starts there. Until then —
while it is a `sandbox` trial — only you can read it, over the channel and through the read routes,
and it is not listed in the catalogue; nothing you did needs repeating at promotion.

Who can read what, by run:

| The run | Subscribe to its channel, and read `.../signals`, `.../paper` | Listed in `GET /live/public` |
|---|---|---|
| Any run of yours | You, always | — |
| `private` | Only you | No |
| `public`, still in the `sandbox` | Only you (`public` takes effect at the promotion) | No |
| `public`, promoted to `live` | Anyone | Yes, while it is running |

A [stream URL](#a-plain-websocket-stream-of-a-run) is separate from all of this: it is a secret you
create for one run, and whoever holds it can read that run's signals in either stage, whatever its
`visibility` says. You decide who holds it.

`relay` is separate: it only decides whether a run's signals are *pushed* over the WebSocket
channel (opt-in, in either stage) and never who may read them. `GET /live/{runId}/signals` serves
a run's signals whether or not you asked for `relay`.

Switching back to `private` also disconnects anyone else currently subscribed to that channel —
best-effort, and it does not undo the visibility change if the disconnect itself fails.

### Changing a run's visibility, name or description

`PATCH /live/{runId}` changes any of the three on a run of yours, in any stage. Send only what changes:

| Field | Type | Effect |
|---|---|---|
| `visibility` | `private` \| `public` | as above. Left out, it stays as it was; any other value is `400` |
| `name`, `description` | string | the run's labels. Left out, each stays as it was; there is no way to clear one |

```
PATCH /v1/live/6TzAPiPpsOWwBLdLBZCxwH
{"visibility": "public", "name": "EMA cross, BTC"}

200
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "name": "EMA cross, BTC", "visibility": "public", "stage": "SANDBOX", "state": "RUNNING",
 "sources": [{"venueType": "cex", "exchange": "binance", "segment": "spot", "type": "ticker", "instruments": ["BTC/USDT"]}]}
```

A run that is not yours, or does not exist, answers `404`.

## Runtime parameters

`params` on `POST /strategy/{strategyId}/live` only sets the values a run **starts** with. To
change one while the run keeps running, call `PUT /live/{runId}/params` (or the equivalent
`live.params` WebSocket call below — both go through the same validation and land on the identical
value at the identical moment). Every key must be one your strategy declares; an undeclared key is
`400`.

A `409` means this run's compiled strategy has no record of the parameters it declares, so they
cannot be changed while it runs. A run keeps the compiled version it started with: register the
strategy again (`POST /strategy` with the same source, which compiles it afresh) and start a new
run.

The response's `effectiveAtMs` is not "now" — it is a few seconds out, the earliest moment the new
value is guaranteed to be applied. This margin exists so that every execution of the run picks up the
change at the same point rather than one applying it a few events before the other.

```
PUT /live/6TzAPiPpsOWwBLdLBZCxwH/params
{"params": {"emaFastPeriod": "12"}}

200
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "paramsVersion": 2, "effectiveAtMs": 1758330015000}
```

A run that reads no source (`state: WAITING`) is not running anywhere, so there is no moment to apply the change at. The
new values are kept for the run and it starts with them when its first source is attached; the answer has no
`effectiveAtMs`:

```
PUT /live/6TzAPiPpsOWwBLdLBZCxwH/params
{"params": {"emaFastPeriod": "12"}}

200
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "paramsVersion": 2}
```

## Commands

`POST /live/{runId}/commands` tells a running strategy something without restarting it, for a strategy that
implements the engine's `CommandRequestHandler` — a Java strategy directly (see [Coding Java
strategies](strategy_coding.md#receiving-commands)), or a QTScript strategy through `onCommand { }` (see
[QTScript](qtscript.md#handling-a-command)). It takes
`{"command": "<text>"}` — a plain string — and an optional `properties` object of your own choosing alongside
it, which travels unchanged to the strategy's own handler; `command` and `properties` are the only keys the
body may carry. It answers `202` with `commandId` and `effectiveAtMs`, the market position every execution
behind the run applies it at.

**A command is transient**, unlike a parameter: it is an event, not a stored value, and nothing about it is written
to the run. It is not replayed when an execution restarts, so a command from before a restart
never reaches the restarted execution — one that was already running when it arrived applies it, one that starts later does not.
Anything the strategy needs to remember across a restart belongs in a parameter (`PUT /live/{runId}/params`), which
does have a stored value.

A `409` means one of four things, each its own message: the run is not running; the run has no market-data source attached, so there is nothing to deliver the command to (see [Attaching and detaching a source](#attaching-and-detaching-a-source)); this run's compiled strategy has
no record of whether it handles commands (register the strategy again and start a new run, same as the `409` on
`params`); or the strategy does not implement `CommandRequestHandler` at all. A `503` means the command could not be
delivered right now and was **not** sent — there is no fallback path for an event the way there is for a parameter
row, so retry the request itself.

```
POST /live/6TzAPiPpsOWwBLdLBZCxwH/commands
{"command": "flatten", "properties": {"instrument": "BTC/USDT"}}

202
{"runId": "6TzAPiPpsOWwBLdLBZCxwH", "commandId": "0e3f2f1a-9c4b-4d3e-8a2f-6b7c5d4e3f21", "effectiveAtMs": 1758330015000}
```

## Receiving signals and updating parameters live: the WebSocket connection

Polling `GET .../live` tells you the run's *state*; it does not stream its output. To receive a
run's signals as they happen, or to send a parameter update over the same connection instead of a
separate REST call, open a WebSocket connection.

The connection speaks the [Centrifugo](https://centrifugal.dev) v6 client protocol (JSON). Its
machine-readable contract is [`asyncapi.yaml`](https://github.com/QTSurfer/qtsurfer-api/blob/main/asyncapi.yaml), next to the OpenAPI spec: the
URL, every frame, the channel names, the `live.params` call and the error codes, with the signal
payload shared with the REST schema `LiveSignal`.

The Java and TypeScript SDKs already wrap this connection (`connectLive`) — see
[Clients and SDKs](https://www.qtsurfer.com/docs/developers/clients-and-sdks) — so with one of them
you may not need to speak the protocol directly at all. The Python SDK does not: it covers the REST
side of a live run, retained signals included, and a Python program receives signals as they happen
through a [stream URL](#a-plain-websocket-stream-of-a-run). Going direct, the easiest client is an official Centrifugo
library — [`centrifuge`](https://github.com/centrifugal/centrifuge-js) (JavaScript/TypeScript),
[`centrifuge-java`](https://github.com/centrifugal/centrifuge-java),
[`centrifuge-python`](https://github.com/centrifugal/centrifuge-python) and
[others](https://centrifugal.dev/docs/transports/client_sdk) — since it already does the pings,
token refresh and reconnection described below. With one, you only supply the URL, a function
that mints a token, the channel name and the RPC method.

Signals only reach this channel for a run started with `relay: true` (`POST .../live`'s own field,
default `false`). They reach it from the run's first signal, in the `sandbox` stage too, where only
you can subscribe to it; the same channel carries on unchanged once the run is promoted to `live`,
on the same subscription: `stage` flips from `sandbox` to `live` and nothing needs redoing. The run
takes a while to start in the `live` stage, so the channel can stay quiet for several minutes around
the promotion; what the run produced meanwhile then arrives in order, and each signal arrives once.
`GET`/`PATCH .../live` echo back what was requested as the run's own `relay` field.

1. **Mint a token.** `POST /live/token` (JWT bearer, same as any other endpoint) returns a
   short-lived `token` and its `expiresAtMs`.
2. **Connect.** Open a WebSocket to `wss://rt.qtsurfer.net/connection/websocket` and send, as your
   first message:
   ```json
   {"id": 1, "connect": {"token": "<the token from step 1>"}}
   ```
   A successful connect replies with your own `client` id, and how long the token has left:
   ```json
   {"id": 1, "connect": {"client": "<client-id>", "expires": true, "ttl": 600, "ping": 25, "pong": true}}
   ```
   `ttl` and `ping` are in seconds. A token that is not accepted closes the socket with close code
   `3500` (`invalid token`). From a client that is neither a browser nor Node, a Python WebSocket library for
   example, this endpoint may be refused at the network edge with a `403`, and a `User-Agent` or an `Origin` of
   your own does not change that. It is not the `403 error code: 1010` of the REST routes, which a `User-Agent` of your own
   does fix ([Authentication](auth.md#getting-a-token)): that one concerns the REST requests, this one the connection. Such a
   client reads the run through a [stream URL](#a-plain-websocket-stream-of-a-run) instead.
3. **Subscribe to the run's signal channel**, named `sig:<runId>` — for example `sig:6TzAPiPpsOWwBLdLBZCxwH`:
   ```json
   {"id": 2, "subscribe": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH"}}
   ```
   You may subscribe to any run's channel this way, but the connection is only actually allowed
   onto it if you own that run, or it is `public` **and** has reached the `live` stage — a foreign
   private run's channel, and a public run that is still in the `sandbox`, refuse the subscription
   with `{"id": 2, "error": {"code": 103, "message": "permission denied"}}`. Each
   signal then arrives as a `push` frame, with no `id`; the signal itself is its `pub.data`, in the
   shape below:
   ```json
   {"push": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH", "pub": {"data": {"v": 1, "signalId": "…", …}, "offset": 42}}}
   ```
   If the run is made private while you are subscribed and it is not yours, the server removes you
   with `{"push": {"channel": "sig:…", "unsubscribe": {"code": 2000, "reason": "server unsubscribe"}}}`,
   and you are not resubscribed.
4. **Call `live.params`** (the WebSocket form of `PUT /live/{runId}/params`, owner-only):
   ```json
   {"id": 3, "rpc": {"method": "live.params", "data": {"runId": "6TzAPiPpsOWwBLdLBZCxwH", "params": {"emaFastPeriod": "12"}}}}
   ```
   Success:
   ```json
   {"id": 3, "rpc": {"data": {"runId": "6TzAPiPpsOWwBLdLBZCxwH", "paramsVersion": 2, "effectiveAtMs": 1758330015000}}}
   ```
   Failure (mirrors the REST endpoint's own 400/404/409):
   ```json
   {"id": 3, "error": {"code": 404, "message": "no such run"}}
   ```
5. **Keep the connection alive.** The server sends an empty frame `{}` as a ping; answer each one
   with `{}` (that is what `"pong": true` in the connect reply asks for). If nothing arrives for
   well over `ping` seconds, treat the connection as dead and reconnect.
6. **Refresh the token before `ttl` runs out**, on the same connection — mint a new one with
   `POST /live/token` and send it:
   ```json
   {"id": 4, "refresh": {"token": "<a new token>"}}
   ```
   which answers `{"id": 4, "refresh": {"expires": true, "ttl": 600}}`. Your subscriptions are
   untouched. A connection whose token is not refreshed in time is closed with close code `3005`
   (`connection expired`); reconnect with a new token.

Some protocol details to know if you write the client yourself: every reply carries the `id` of the
command it answers, frames the server sends on its own (pushes, pings) carry none, and one
WebSocket frame may hold several replies, one JSON object per line. A browser page served from
another site's origin is refused at the WebSocket upgrade (`403`); a client that sends no `Origin`
header, such as a server-side program or an SDK, is not affected.

After a disconnect, the channel does not replay what you missed on its own: read it back with `history`
while the run is in the `sandbox` stage ([next section](#reading-earlier-signals-over-the-connection)), or
with `GET /live/{runId}/signals` (below) in either stage, deduplicating on `signalId`.

### Reading earlier signals over the connection

A client that connects late, or that was disconnected for a moment, can read the signals a run in the
`sandbox` stage has just produced from the same connection, without a REST call. Send `history` on a
channel you are subscribed to:
```json
{"id": 5, "history": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH", "limit": 300}}
```
It answers with the signals, oldest first, each with the `offset` it was pushed with, and the `epoch` and
the newest `offset` the channel holds:
```json
{"id": 5, "history": {"publications": [{"data": {"v": 1, "signalId": "…", …}, "offset": 41}, {"data": {"v": 1, "signalId": "…", …}, "offset": 42}], "epoch": "SQRGfEAq", "offset": 42}}
```

- **What it holds.** The most recent signals of the `sandbox` stage only, for a limited time after the run's
  last `sandbox` signal, when it empties. Nothing from the `live` stage is kept: once a run is promoted the
  history stops growing, and it empties a little after the last `sandbox` signal. To read further back, or any
  `live` signal, use `GET /live/{runId}/signals` (below).
  A run that starts in `live` (see [Starting again does not repeat the trial](#starting-again-does-not-repeat-the-trial))
  never has a history here; start it with `"sandbox": true` if you need one.
- **Nothing is replayed on its own.** Subscribing, and resubscribing after a disconnect, never delivers
  past signals; `history` is the only way to read them.
- **Who can read it.** A connection that is subscribed to the channel; while a run is in the `sandbox`
  stage that is its owner. A connection that is not subscribed gets error `103`.
- **How to use it.** Subscribe first, so that nothing is missed, then call `history` with `limit` `300`.
  The signals pushed meanwhile and the ones in the reply overlap: keep one copy per `signalId`.
- **After a disconnect.** Resubscribe, then call `history` with `since`: the `offset` of the last signal
  you have and the `epoch` of a previous `history` reply:
  ```json
  {"id": 6, "history": {"channel": "sig:6TzAPiPpsOWwBLdLBZCxwH", "limit": 300, "since": {"offset": 42, "epoch": "SQRGfEAq"}}}
  ```
  The reply holds only the signals after that position. A client that has not called `history` yet has
  no `epoch`: call it once without `since`.
- **When the history is lost.** If the platform loses the channel's history (for example when the
  real-time service restarts) its `epoch` changes, and a `since` with the old one answers
  `{"id": 6, "error": {"code": 112, "message": "unrecoverable position"}}`. Call `history` again without
  `since`; what was produced before the loss is only available from `GET /live/{runId}/signals`.
- `limit` `0` returns no signals, only the position (`epoch` and `offset`).

### Signal shape

Each signal pushed on a `sig:<runId>` channel (the `pub.data` of the `push` frame):

```json
{
  "v": 1,
  "signalId": "…",
  "runId": "6TzAPiPpsOWwBLdLBZCxwH",
  "stage": "live",
  "paramsVersion": 2,
  "type": "hint",
  "kind": "BUY",
  "eventTsMs": 1758330012000,
  "emittedAtMs": 1758330012040,
  "instrument": {"exchange": "binance", "segment": "spot", "symbol": "BTC/USDT"},
  "order": {"orderKind": "MARKET", "price": null, "amount": null, "stopPrice": null, "trailPct": null},
  "data": {},
  "regenerated": false,
  "digest": "…"
}
```

| field | meaning |
|---|---|
| `signalId` | Stable id for this exact signal — dedupe on it if your connection ever reconnects mid-stream. |
| `stage` | `sandbox` or `live`, in lower case (the `stage` of the run itself is `SANDBOX` or `LIVE`: the same two stages): the stage the run was in when it produced the signal. Only you receive a `sandbox` signal on this channel; everyone allowed onto the channel receives `live` ones. |
| `paramsVersion` | The parameter set in force when this signal was produced. |
| `type` | `hint`, `info`, `marker`, or `command` — plus `paper` when reading a `mix` run's history, and `system` when a strategy asks the platform to detach a source (never pushed on this channel, see [A strategy that leaves a source](#a-strategy-that-leaves-a-source)); the history carries `system` only when `type` asks for it (see [Paper trading](live_paper.md#output-separate-or-mix); paper items are never pushed on this channel). |
| `kind` | `BUY`/`SELL` for a `hint`; the command name for a `command`; `DETACH` for a `system`; absent otherwise. |
| `eventTsMs` | Market time the signal was produced: the instant of the market data the strategy was reading. It is the clock of everything the run records about the market, so a [paper](live_paper.md) trade is opened and closed at the `eventTsMs` of the `BUY` and the `SELL` hints that made it: its `openedAtMs` and `closedAtMs` in `GET /live/{runId}/trades` are those values, to the millisecond. To match a hint with a trade, compare `eventTsMs`. |
| `emittedAtMs` | The moment the signal was published, by the platform's clock, always ≥ `eventTsMs`. It follows `eventTsMs` closely while the run reads the market as it happens. It is later when the run was catching up, for instance after a promotion or a restart, when it re-reads data it had not processed: the signals of the stretch it catches up are published together, well after the market time they are about. Never match a hint with a trade on `emittedAtMs`. |
| `instrument` | The instrument the signal is about: `exchange`, `segment` and `symbol` (`BTC/USDT`). For a `dex` run also `id`, the contract: the address of the pool, or the mint of the token. The `symbol` is the pair as the candles name it and does not identify a token, so act on `id`. |
| `order` | Present only for a `hint`. |
| `data` | The signal's own free-form payload: what the strategy put there with `signal.set(...)`. Whoever may read the run may read it, so on a `public` run it is public. A signal whose `data` is over 8 KiB (8,192 bytes of its JSON) is not pushed on this channel; [the history route](#reading-signals-a-run-already-produced) returns it whole. |
| `regenerated` | `true` only for a signal republished to fill a gap in the historical record — always `false` for a signal you are seeing for the first time. |
| `digest` | Content hash, for verifying two independent deliveries of the same signal agree. |

Who owns the run, which strategy or compilation produced a signal, and the exact market-data
position behind it are never included on this channel, whether the run is public or private.

## Knowing when a run changes: the `run:<runId>` channel

A page or a program that follows a run does not have to read it on a timer to notice that it started, was
promoted, failed, or took or let go a source. On the same [WebSocket connection](#receiving-signals-and-updating-parameters-live-the-websocket-connection),
subscribe to `run:<runId>`:
```json
{"id": 7, "subscribe": {"channel": "run:6TzAPiPpsOWwBLdLBZCxwH"}}
```
Only the run's owner may, whatever the run's `visibility`; anyone else gets `{"id": 7, "error": {"code": 103,
"message": "permission denied"}}`. It does not depend on `relay`, and it works in every stage, for a run that is
waiting for a source too.

When something of the run changes, a notice arrives:
```json
{"push": {"channel": "run:6TzAPiPpsOWwBLdLBZCxwH", "pub": {"data": {"v": 1, "runId": "6TzAPiPpsOWwBLdLBZCxwH", "changed": ["attachments"], "atMs": 1790000000000}}}}
```
A notice says that something changed, not what it is now. Read it again:

| In `changed` | Read again |
|---|---|
| `run` | `GET /live/{runId}`: its state, `stage`, `desired`, `reason`, parameters, name and visibility |
| `attachments` | `GET /live/{runId}`: the `attachments`, with their `state`, `reason` and `transitions` |
| `deliveries` | `GET /live/{runId}/deliveries` |

- `changed` may gain values: ignore those you do not know.
- Several changes may arrive in one notice, and the same change may be announced twice. Reading again is
  always safe; with the `ETag` of your last `GET /live/{runId}` in `If-None-Match` it costs a `304` when what
  you would read is what you hold.
- Delivery is best effort and the channel keeps nothing. Read the run once after you subscribe and after every
  reconnection, and if you cannot afford to miss a change, keep a slow read of the run as well.
- Signals are not announced here: they arrive on [`sig:<runId>`](#receiving-signals-and-updating-parameters-live-the-websocket-connection).
  Nor are the figures of `stats` or the results of a paper run, which change all the time while a run reads a
  market.

## A plain WebSocket stream of a run

The connection above is a protocol: a token, a subscription, frames of its own. A **stream URL** is the
simple alternative. It is one address that you open as an ordinary WebSocket — from a script, a command-line
tool such as [`websocat`](https://github.com/vi/websocat), or a service of your own that passes your signals on
to others — and each signal of the run arrives as **one JSON text frame**. There is no token to mint, nothing
to subscribe to and nothing to send.

It is also the way in for a client that is not a browser or Node. The connection with a token, above, may be refused
to such a client, a Python WebSocket library for one, at the network edge; a stream URL carries no key and no token
and is accepted from any client.

It is meant for your own tests, for simple clients, and for services that pass your signals on to many
connections themselves: this address is limited in how many connections it accepts (see below), so a service
that serves many readers holds one connection and fans the signals out itself.

It is available from the `sandbox` stage on, so you can try it before the run is promoted, on the plans that
may broadcast (the Pro and Elite plans: your plan is the `tier` that [`GET /account`](account.md) returns).
Any other plan is refused with `402`, naming the plan.

### Getting one

Ask for it **when you start the run**, with `stream: true` in `POST /strategy/{strategyId}/live`. It turns
`relay` on, and it cannot be added to a run later. The response carries the address as `streamUrl`:

```json
{
  "runId": "5t5oAmQ4PD0lQRoCU58uE0",
  "stage": "SANDBOX",
  "relay": true,
  "streamUrl": "wss://…"
}
```

`GET /strategy/{strategyId}/live` returns the same `streamUrl` for as long as the run is running and your plan
allows it. It is in no other response: not when the run is stopped, not in `GET /live/{runId}`, and not in the
public catalogue. Use the address exactly as it is returned; it is opaque.

**Treat it like a password.** Anyone who holds it can read the run's signals, sandbox ones included. Do not put
it in a repository, a log, a screenshot or a shared chat. If it may have leaked, [rotate it](#rotating-and-revoking-it).
You are responsible for who you give it to and for what is done with the signals you pass on.

### What arrives

Each text frame is exactly one signal, the same object as the `pub.data` of a `sig:<runId>` channel push (see
[Signal shape](#signal-shape)), `stage` included, so a receiver can tell a sandbox trial from the real thing.
There is no connect message and no wrapper around it, and nothing to answer: your WebSocket library answers
the pings the service sends. A signal whose `data` is over 8 KiB is not sent, as on the channel.

```bash
websocat "$STREAM_URL"
```

Anything you send is ignored, and a frame from you over 1 KiB closes the connection.

### Reconnecting

Connections do end (a restart of the service, a network blip), so a client reconnects. To resume without
gaps, add the `signalId` of the last signal you received as a query parameter, `?after=<signalId>`: the service
sends the signals that came after that one, then carries on live, each signal once.

It keeps only the most recent signals of a run, **about the last few minutes** and fewer for a run whose
signals are large. If the signal you name is no longer held, the connection is closed with `4001` before any
frame is sent: read what you missed with [`GET /live/{runId}/signals`](#reading-signals-a-run-already-produced),
then connect again without `after`. Whatever you do, de-duplicate by `signalId`.

### Limits, and why a connection closes

- Plan on **2** connections open at once on one URL (the second covers the overlap while you reconnect), and
  **10** from one client address. They are the numbers to design for, not exact walls: the service counts connections
  in more than one place, so one past them is sometimes accepted. A connection that is refused is closed with `1013` once it is
  open, or turned away before it opens, when the handshake itself fails (with `429`, or with a gateway error such as `502`).
- A reader that does not keep up is disconnected; it never slows anyone else down.
- A client address that keeps presenting URLs that do not work is refused for a while (`429`).

An address that is not a valid stream URL, or one that has stopped working, answers `404` to the connection
attempt, never saying which; `503` means try again in a moment. Once open, a connection can be closed with:

| Code | Meaning | What to do |
|---|---|---|
| `1008` | The URL no longer works: it was rotated or revoked, the run stopped, or your plan no longer lets you broadcast. | Do not retry the same URL. Read `GET /strategy/{strategyId}/live` for the current one. |
| `1013` | Too many connections on this URL or from this address, the connection could not keep up, or the service could not confirm the URL for a moment. | Wait and reconnect, with `after`. |
| `4001` | The signal in `after` is no longer held. | Read the history, then connect without `after`. |
| `1001` | The service is restarting. | Reconnect right away, with `after`. |
| `1009` | You sent a frame over 1 KiB. | Do not send frames. |

If your plan stops letting you broadcast, the URL is no longer shown and open connections are closed with
`1008`, typically within a minute; if the plan lets you broadcast again, the same URL works again.

### Rotating and revoking it

- `POST /live/{runId}/stream` gives the run a **new** address and retires the old one: connections on the old
  address close with `1008` shortly afterwards. Only for a running run that was started with a stream.
- `DELETE /live/{runId}/stream` revokes it **for good**: connections close and the address answers `404`. The
  run itself keeps running, and a stream cannot be added to it again: start the run again with `stream: true`
  for a new one. It is always allowed, whatever your plan, and repeating it is not an error.

## Reading signals a run already produced

The channel above is live only: it carries what happens while you are connected, and only for a run
that asked for `relay`. `GET /live/{runId}/signals` serves the record instead — a run's signals are
kept either way, so this works whether or not `relay` was ever on, and in both stages. Use it to
catch up after a disconnect, to read a run you never relayed, or simply to page back over what has
already happened.

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?sinceMs=1758330000000&limit=20

200
{
  "signals": [ { "signalId": "…", "eventTsMs": 1758330012000, … } ],
  "availableSinceMs": 1757725212000,
  "_links": {"next": {"href": "/v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?cursor=eyJzZXEiOjQyfQ&limit=20"}}
}
```

Each entry is the same shape the channel pushes — the table above applies unchanged, except that
`stage` here is whichever stage the run was in when the signal was produced, so a sandbox run's
signals read back as `sandbox`. Page with `_links.next` while it is present; `limit` defaults to 20
and caps at 500. Readable by the run's owner, and by anyone if the run is `public` — the same rule
the channel applies to a subscription.

### Newest first

`order=desc` gives the newest signals first, and its `_links.next` goes back in time: the next page
holds the signals before the oldest of this one. It is the way to show "the latest N" in one request:

```
GET /v1/live/6TzAPiPpsOWwBLdLBZCxwH/signals?order=desc&limit=30
```

A newest-first read answers with what is there, without holding, and `sinceMs` is then how far back
to go. A cursor continues in the order it was given in: passing it with the other `order` is a `400`.

### Filtering by instrument

`instrument` is optional and narrows the page without changing anything else:

| `instrument` | returns |
|---|---|
| omitted, or `*` | every instrument the run covers |
| `BTC/USDT` | just that pair |
| `*/USDT` | any base against that quote |
| `BTC/*` | that base against any quote |
| `BTC/USDT,ETH/EUR` | each pair in the list |

Symbols match exactly, case included — pass them as this API reports them (as they appear in the
run's own `sources`, or in a signal's `instrument.symbol`).

### Filtering by type

`type` narrows to one or more signal types, comma-separated: `hint`, `info`, `marker`, `command`,
`paper`, `system`. With no `type` the first five are returned and `system` is not. It combines with `instrument` — `?type=hint&instrument=*/USDT` is every hint on a USDT pair.
Both filters are carried over into `_links.next`, so following it keeps the same selection.

### Filtering by instrument id and kind

`instrumentId` keeps the signals of one or more instruments by the `instrument.id` they carry,
comma-separated and matched exactly. For a pool, whose symbol is a short form of its address, this is
the way to ask for one instrument: pass the address. It cannot be combined with `instrument`.
`kind` keeps one or more kinds (`?type=hint&kind=BUY,SELL`).

These two are checked on each signal rather than on the record as a whole, so when few of the
signals read match, a page can come back short, or even empty, and still carry `_links.next`.
Follow it: it goes on from where the read stopped.

### The window moves, and cursors expire

Signals are kept for a limited span, and the oldest are discarded continuously as new ones arrive. (A run that waits can
[record them into files](#recording-the-signals-of-an-attachment).)
How far back you can read is therefore not a fixed number of hours: a run producing a lot of signals
consumes that span faster, and so do other runs sharing it. Two consequences worth designing for:

- **`availableSinceMs`** in a response is the oldest moment still answerable (it is absent while
  nothing is retained yet). Asking for a
  `sinceMs` older than that is not an error: you are served from `availableSinceMs` onwards, and
  the field tells you that is what happened.
- **A cursor can expire**, and on a busy run it can expire within minutes. When the position it
  points at has already been discarded, the next page answers `410` rather than quietly serving a
  shortened page that looks complete:

  ```json
  {"code": 410, "message": "the cursor's position is no longer retained by the signal stream (it now starts at availableSinceMs=1757725212000)"}
  ```

  Treat it as an ordinary outcome of paging a live system, not as a failure: read the
  `availableSinceMs` it names and start again from there. If you are paging to display a long
  history, fetch the pages you need in one pass rather than holding a cursor across a user's
  think-time.

### What a read waits for, and how to follow a run

A read answers with the signals that are there. It does not wait until `limit` of them exist, so a
page can be short, and `_links.next` is present whenever there may be more. When the
run is running and has nothing to show yet, the answer may be held for a moment so that a signal
arriving right then is not missed: it comes back as soon as one does, or empty if none arrived. The
hold is the server's, and a request can neither lengthen it nor ask for it to be shorter. A run
that is not running (stopped, failed, waiting for a source, still starting) is answered at once,
because nothing is going to arrive.

An empty answer is therefore not a reason to ask again immediately. To follow a run, keep a pause of
your own between reads and start each one where the last ended (`sinceMs`, or the `cursor` of
`_links.next`).

## Paper trading

Start a run with a `paper` block and its hints are executed in simulation from its first tick, as a
backtest would execute them — fills, closed trades, equity and the same KPIs a backtest reports:

```json
"paper": {"initialFunding": 1000, "feeRate": 0.001, "percentAmountToLock": 20}
```

Read it back with `GET /live/{runId}/paper` and `GET /live/{runId}/paper/equity`, and the trades it closed, newest
first and by instrument, with `GET /live/{runId}/trades`: those are kept with the run, unlike its signals. Everything about it
— the configuration, one account per quote currency, the equity curve, `mix` output and gaps — is in
**[Paper trading on live runs](live_paper.md)**.

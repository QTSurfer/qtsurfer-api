# Coding Java strategies

A QTSurfer strategy consumes market data, updates indicators and state, and emits signals. This guide
covers signal emission — the point where an observation becomes either an instruction to trade or data
to inspect later — and [receiving a command](#receiving-commands) from outside a live run.

For the complete class API, use the [Engine Javadoc][engine-javadoc], particularly the [strategy
signal package][signal-javadoc]. For agent-assisted authoring, install the maintained
[`qtsurfer-java-strategy` skill][strategy-skill]:

```bash
npx skills add QTSurfer/strategy-skills --skill qtsurfer-java-strategy
```

The skill also covers choosing a strategy base class, configuring indicators, and managing
per-instrument state. Once the source is ready, [compile and validate it through the
API](strategy.md).

The signal helpers in this guide are not tied to a Java class: the `{ }` bodies of a
[QTScript](qtscript.md) strategy (beta) — a compact way to write a strategy that leaves out the
class, imports and listener — call `emitBuy`, `emitSell`, `emitInfo` and `emitSignal` exactly as
shown here.

## Execution signals and information signals

These signal families have different effects:

| Signal | Purpose | Causes a trade? |
|---|---|---|
| `BuySignal` | Expresses a buy instruction and its order configuration | Yes |
| `SellSignal` | Expresses a sell instruction and its order configuration | Yes |
| `InfoStrategySignal` | Records indicators, diagnostics, or visualization metadata | No |

All three are in `com.wualabs.qtsurfer.engine.strategy.event.signal`, and a strategy that names one imports it
from there: `import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;`, the same way as
`BuySignal` below. Using only `emitBuy`, `emitSell` and `emitInfo`, which never name the type, needs no import.

An information signal labelled `BUY` is still only information. Conversely, `emitBuy(price)`
emits an executable buy signal even if no chart metadata is attached.

The [README example](../README.md#strategy-example) deliberately emits both. It publishes an
information signal on every window update so the indicator series can be inspected, but emits a
buy or sell only when the moving averages cross. `createInfoSignal()` and the `emit` helpers belong to the window listener,
so this is the `onChange` of a listener that extends `AbstractWindowListener` (see [Signal helpers](#signal-helpers)):

```java
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;

@Override
public void onChange(StateStore store, double prev, double actual) {
    double price = indicators.getValue("price");
    double fast = indicators.getValue("fast");
    double slow = indicators.getValue("slow");

    InfoStrategySignal signal = createInfoSignal();
    signal.set("fast", fast);
    signal.set("slow", slow);

    boolean wasBullish = store.is("bullish");
    boolean isBullish = fast > slow;

    if (isBullish && !wasBullish) {
        store.set("bullish");
        emitBuy(price);
    } else if (!isBullish && wasBullish) {
        store.unset("bullish");
        emitSell(price);
    }

    emitSignal(signal);
}
```

## Signal helpers

Inside an `AbstractWindowListener`, the listener already knows its strategy and instrument:

| Helper | Result |
|---|---|
| `emitBuy(price)` | Creates and immediately emits a market `BuySignal` |
| `emitSell(price)` | Creates and immediately emits a market `SellSignal` |
| `emitBuy(price, sizePercent)` | As `emitBuy(price)`, the entry taking `sizePercent` of the account's funds (see [Sizing](#sizing)) |
| `emitSell(price, sizePercent)` | As `emitSell(price)`, closing `sizePercent` of the open position in multiple-long execution (see [Sizing](#sizing)) |
| `createBuySignal(price)` | Creates a buy signal to customize before emission |
| `createSellSignal(price)` | Creates a sell signal to customize before emission |
| `createInfoSignal()` | Creates an information signal to populate before emission |
| `emitInfo(key, values...)` | Creates, populates, and immediately emits one information signal |
| `emitSignal(signal)` | Emits a signal created or customized by the listener |

At strategy-class level the equivalent trade helpers take the instrument explicitly:
`emitBuy(instrument, price)`, `emitSell(instrument, price)`, `createBuySignal(instrument, price)`,
and `createSellSignal(instrument, price)`. Use `createInfoStrategySignal(instrument)` when building
an information signal there.

The `price` passed to the basic trade helpers is the strategy's current reference price. The
signal defaults to `market`; when a signal is changed to `limit`, that price becomes its limit
price.

## Customizing buy and sell signals

The immediate helpers intentionally accept only a price. To configure an order, create its signal,
set the required options, and emit it exactly once:

```java
import com.wualabs.qtsurfer.engine.exchange.trade.OrderFlag;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.MarketHintSignal.OrderKind;

BuySignal buy = createBuySignal(price);
buy.setOrderKind(OrderKind.limit);
buy.setMaxTries(3);
buy.setFlags(OrderFlag.GTC);
buy.set("reason", "ema-cross");
emitSignal(buy);
```

`BuySignal` and `SellSignal` inherit these options from
[`MarketHintSignal`][market-hint-javadoc], the common base class and authoritative method reference:

| Method | Meaning |
|---|---|
| `setOrderKind(OrderKind.market)` | Market order; this is the default |
| `setOrderKind(OrderKind.limit)` | Limit order at the signal's `price` |
| `setMaxTries(n)` | Maximum attempts for a limit buy; `n` must be positive |
| `setFlags(flags...)` | Order flags such as `FOK`, `IOC`, or `GTC`; actual support depends on the venue |
| `setSellPercent(percent)` | Percentage of the position to close; intended for multiple-long execution, default `100` |
| `setSizePercent(percent)` | Share of the account's funds this entry locks, above 0 and up to 100; on a sell, the same as `setSellPercent` |
| `setStopPrice(price)` | Fixed protective stop to arm after the entry fills |
| `setStopLimitPrice(price)` | Optional limit price for that fixed stop; without it the stop exits at market |
| `setTrailPercent(percent)` | Trailing protective stop, expressed as a percentage from the running favourable price extreme |
| `setStopCondition(condition)` | Live predicate that gates an engine-managed fixed or trailing stop |
| `set(key, values...)` | Arbitrary analytics, provenance, or visualization metadata carried with the signal |

Treat `stop` and `stopTrailing` as engine-managed order kinds. Strategy code should express
protective risk on the entry signal with `setStopPrice` or `setTrailPercent`, rather than emitting a
standalone stop order.

### Protective stops

A long entry can arm a fixed stop as part of the same signal:

```java
BuySignal buy = createBuySignal(price);
buy.setStopPrice(price * 0.95);
emitSignal(buy);
```

Use `setStopLimitPrice` as well when the protective exit must be stop-limit rather than
stop-market. A trailing stop follows the favourable extreme and triggers after the configured
percentage retracement:

```java
BuySignal buy = createBuySignal(price);
buy.setTrailPercent(2.0);
emitSignal(buy);
```

The same fields apply symmetrically to a short entry. A stop condition is evaluated repeatedly by
the engine and can suppress the stop until a wider strategy condition permits it. It is live
strategy logic, not serializable signal data.

## Sizing

A strategy says when and which way, and may say how much of the account an entry takes. `emitBuy(price)` and
`emitSell(price)` carry a price and nothing else, and then the size of each entry is a setting of the run,
`percentAmountToLock`: the share of the account's funds that an entry locks, in percent, above 0 and up to 100, and
never more than the balance that is free. Entries opened on one account lock the same share each: with `10` on an
account of 100, two open entries lock 10 each.

Inside a window listener, `emitBuy(price, sizePercent)` is the same call with a size of its own for that entry, in
percent of the account's funds, above 0 and up to 100 (a value outside that range throws an `IllegalArgumentException`).
It wins over `percentAmountToLock` for that entry, and it never locks more than the balance that is free:

```java
emitBuy(price, 5);   // this entry takes 5% of the account's funds
```

At strategy-class level there is no size form: create the signal with `createBuySignal(instrument, price)`, call
`setSizePercent(percent)` on it and emit it with `emitSignal`.

`emitSell(price, sizePercent)` says how much of the open position that sell closes, in percent (it is `setSellPercent`).
It matters only in multiple-long execution (`ExecutionMode.LONG_MULTI`), where entries stack: each sell closes that
share of what is still open, so two sells of 50 close a half and then a half of the rest, three quarters in all. In
the default long execution a sell closes the position whatever size it carries.

Where you give it depends on the run: `baseConfig` for a [backtest](backtest_execute.md) or a
[sweep](backtest_sweep.md), the `paper` block for a [paper live run](live_paper.md). Left out, a backtest puts the
whole free balance into each entry (all-in) and a live run's paper account locks 10%. To see how a strategy behaves
at another size, run it again with another `percentAmountToLock`; the class does not change.

## Information and chart metadata

`createInfoSignal()` is listener-local syntactic sugar: it creates an `InfoStrategySignal` already
bound to the current strategy and instrument. Populate it with `set` and emit it when ready:

```java
import com.wualabs.qtsurfer.engine.strategy.event.signal.InfoStrategySignal;

// in the onChange of a listener that extends AbstractWindowListener,
// with price, fast and slow read from the indicators
InfoStrategySignal signal = createInfoSignal();
signal.set("price", price);
signal.set("fast", fast);
signal.set("slow", slow);
emitSignal(signal);
```

`set` stores one value directly. An even list of name/value pairs creates a nested object under the
given key, which is why chart markers use this form:

```java
signal.set("_m",
    "position", "belowBar",
    "shape", "arrowUp",
    "color", "#26a69a",
    "text", "BUY");
```

The marker positions used by the standard visualization are `aboveBar`, `belowBar`, and `inBar`;
the portable shapes are `circle`, `arrowUp`, `arrowDown`, and `square`. Prefixing a property with
`_` reserves it as control metadata rather than a normal plotted series, as `_m` does here.

Everything you `set` on a signal is its `data`, and it is published with the signal in a live run: whoever may read the run
may read it, so on a `public` run it is public. A signal whose `data` is over 8 KiB (8,192 bytes of its JSON) is not pushed
on the WebSocket channel; `GET /live/{runId}/signals` still returns it whole.

For a single value, `emitInfo` is the shortest form:

```java
emitInfo("zscore", zscore);
```

It also accepts nested name/value pairs:

```java
emitInfo("averages", "fast", fast, "slow", slow);
```

`emitInfo` takes the same arguments in a [QTScript](qtscript.md#inside-a-body) body — the
[README](../README.md#the-same-strategy-in-qtscript) shows the moving-average example above with its
chart markers written that way.

Use the longer `createInfoSignal()` form when one event needs several top-level values or marker
metadata. Information signals are useful for explaining a decision, but they never replace the
corresponding `emitBuy` or `emitSell` when the strategy is meant to trade.

## Window listeners and the previous value

A window listener fires once when its period closes, and `onChange` receives the indicator's value then, `actual`,
and the value it had when the **previous** window closed, `prev`: the `close[1]` of other tools. A crossing, or
anything else that compares one close with the one before, needs nothing kept in the `StateStore`.

This enters when the RSI climbs back through 30, once, on the window where it happens:

```java
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class RsiReentry extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .window("rsi14", WindowTime.m1, new Reentry(this, indicators));
    }

    private class Reentry extends AbstractWindowListener {

        public Reentry(AbstractTickerStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            if (prev < 30 && actual >= 30) emitBuy(indicators.getValue("price"));
        }
    }
}
```

On a kline strategy a window on `close` hands you the previous bar's close as `prev`, which is what the true range
needs next to the bar's own `high` and `low`. The bar's fields are indicators too, registered from a
`KlineValueSource`:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.core.KlineValueSource;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class TrueRange extends AbstractKlineStrategy {

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;
    }

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .add("high", KlineValueSource.High)
            .add("low", KlineValueSource.Low)
            .add("close", KlineValueSource.Close)
            .window("close", WindowTime.m1, new Range(this, indicators));
    }

    private class Range extends AbstractWindowListener {

        public Range(AbstractKlineStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            double high = indicators.getValue("high");
            double low = indicators.getValue("low");
            double trueRange = Math.max(high - low, Math.max(Math.abs(high - prev), Math.abs(low - prev)));
            emitInfo("trueRange", trueRange);
        }
    }
}
```

A Java kline strategy has to override `getInterval()`: the base class leaves it abstract, and a source without it is
rejected. In a backtest the bar width is not what it returns but the `cadence` the data was prepared at, so
`KlineInterval.s1` serves any run; a [QTScript](qtscript.md#candles) `kline` strategy gets this method written for it.

The first time a window fires there is no earlier window to compare with: `prev` is the value the indicator had when
that first window opened. A rule that needs two real closes should let the first firing pass, and an indicator with a
warm-up period, such as an RSI or an EMA, has not settled in its first windows either. Keep the `StateStore` for what
a window cannot hand you: a flag, a counter, a value from several windows ago. A listener that only needs the
store, `prev` and `actual` can be a lambda; one that emits a signal extends `AbstractWindowListener`, as above.

## Conditions and `isValue`

A comparison that a listener reads as true or false is written in `setupIndicators` with `isEqual`, `isNotEqual`, `isGreatThan`,
`isGreatOrEqual`, `isLessThan` or `isLessOrEqual`. Each takes three arguments: the name it registers, the indicator it reads, and
the number it compares with. `isLessThan("oversold", "rsi14", 30)` registers `oversold`, which holds while `rsi14` is below 30.
`isTrue(name, indicator, predicate)` registers a condition from a function instead of a number.

In an `AbstractWindowListener`, `isValue("oversold")` is `true` when the condition holds and `false` when it does not. It is `false`
too until `rsi14` has a value, and in that stretch `indicators.getValue("oversold")` can already read 1: read a condition with
`isValue`. `isValue` takes the name of any indicator, not only a condition, and is `true` when the indicator has a value and that
value is not 0.

```java
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.strategy.AbstractTickerStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class OversoldTouch extends AbstractTickerStrategy {

    @Override
    protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
        indicators
            .addPrice()
            .rsi(14)
            .isLessThan("oversold", "rsi14", 30)
            .isTrue("calm", "rsi14", v -> v > 40 && v < 60)
            .window("oversold", WindowTime.m1, new Touch(this, indicators));
    }

    private class Touch extends AbstractWindowListener {

        public Touch(AbstractTickerStrategy strategy, InstrumentGroupRTIndicator indicators) {
            super(strategy, indicators);
        }

        @Override
        public void onChange(StateStore store, double prev, double actual) {
            if (isValue("oversold") && !store.is("long")) {
                store.set("long");
                emitBuy(indicators.getValue("price"));
            }
            if (!isValue("oversold") && store.is("long")) {
                store.unset("long");
                emitSell(indicators.getValue("price"));
            }
        }
    }
}
```

The same strategy in QTScript, without `isTrue`, is in [A condition: `isValue`](qtscript.md#a-condition-isvalue).

## The global store

`store` is one instrument's. State of the strategy as a whole (a count across every instrument, a flag that a command sets) goes in the
**global store**: `getStateStore()` with no argument, on the strategy, returns it. It is never `null` and never an `Optional`, unlike
`getStateStore(Instrument)`, which is an instrument's. A window listener that extends `AbstractWindowListener` reaches the same store
with `getGlobalState()`.

It is a namespace of its own: a key set in one is never seen through the other. It is memory, like any `StateStore`: a restart empties
it. The platform binds it when it starts the strategy, so read it from a listener, `update()`, `handle(CommandRequest)`, `onAttach` or
`onDetach`, not from the constructor.

```java
@Override
public void handle(CommandRequest request) {
    getStateStore().set("flatten");            // the strategy's own store
}

// in a listener that extends AbstractWindowListener
@Override
public void onChange(StateStore store, double prev, double actual) {
    if (getGlobalState().is("flatten")) {
        return;
    }
    store.set("seen");                         // this instrument's store
}
```

[QTScript](qtscript.md#the-global-store-globalstore) writes the same store as `$globalStore`.

## Reading indicators from update()

A strategy that overrides `update()` instead of using windows advances the indicators itself with
`updateIndicators(instrument, source)`. It returns the instrument's indicator map, an `InstrumentMapRTIndicator`,
not an indicator: write `var`, or this type, and read each indicator from it by name.

```java
import com.wualabs.qtsurfer.engine.core.Ticker;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentMapRTIndicator;

@Override
public void update(Ticker ticker) {
    Instrument instrument = ticker.instrument();
    updateInstrument(instrument, ticker.timestamp());
    InstrumentMapRTIndicator indicators = updateIndicators(instrument, ticker);

    if (!indicators.getReadOnlyExisting("emaSlow").isReady()) return;   // wait for warm-up

    double fast = indicators.getValue("emaFast");
    double slow = indicators.getValue("emaSlow");
    // ...
}
```

`getReadOnlyExisting(name)` returns a read-only view: it reads the live indicator's value and ignores `update(...)`,
without an error, so nothing in `update()` can change a shared indicator's value by accident, which is what a
strategy that only reads values wants. `getExisting(name)` returns the live indicator: an `update` or `reset` called
on it changes the series for everyone who reads it, and nothing reports it. Both throw if there is no indicator of
that name. Do not spell the map's type as `RichRTIndicator`, the
interface for writing an indicator of your own: the map does not implement it, and the compiler answers incompatible
types. The `cannot find symbol` for `getExisting` that follows it is a consequence, and the answer says so under it.
`RTIndicator` does compile, since the map is one, but it hides `getExisting` and `getReadOnlyExisting`, which only the
map has.

`updateIndicators` on its own publishes no signals: a strategy that calls it from its own `update()` trades normally
and leaves the signals that a backtest stores empty. To keep them, call `super.update(ticker)` first, which already
does `updateInstrument` and `updateIndicators`, and read the indicators with `getRTIndicator(instrument, name)`. It
returns the live indicator in an `Optional`, not a read-only view; `.map(RTIndicator::ro)` gives the view.

## Receiving commands

A live run's owner can tell it a command from outside — `POST /live/{runId}/commands` — while it keeps
running, without restarting it. To act on one, implement `CommandRequestHandler`:

```java
import com.wualabs.qtsurfer.engine.strategy.event.request.CommandRequest;
import com.wualabs.qtsurfer.engine.strategy.event.request.CommandRequestHandler;

public class MyStrategy extends AbstractTickerStrategy implements CommandRequestHandler {

    @Override
    public void handle(CommandRequest request) {
        if ("flatten".equals(request.getCommand())) {
            // close the position, cancel pending orders, whatever "flatten" means for this strategy
        }
    }
}
```

`handle` runs on the same thread as `update()`, right before the market event the command targets, so it
sees the strategy's state exactly as it was at that point and can call anything `update()` can — read
indicators, emit a signal, change internal fields. A `RuntimeException` it throws is caught and counted,
the same as one from `update()`; an `Error` unwinds the run.

A command is always a plain string, and it is transient. It may also carry a `properties` object of your
own choosing, alongside `command` in the request body — not `params`, which stays what a run starts with
and `PUT /live/{runId}/params` changes. Each property lands as a top-level entry on `CommandRequest`'s own
map, so read one straight off `request` by name — `request.get("<key>")` — no key is off limits, since the
command's own text is kept separately (`getCommand()` reads it, unaffected by any of it). A
value keeps whatever JSON type it arrived as, so assigning it to a `String` field when the caller sent a
number or an object throws a `ClassCastException` inside `handle`; a QTScript `onCommand` body reads the
same value with `$command.<key>` instead, which always widens it to a `String` (`null` for an absent key,
never a cast failure). A command, and its properties, are not stored as part of the run: a restarted execution
does not replay them, and a command from before the restart simply never
reaches it.

A command has no instrument attached the way `update()` does; when its own properties name one, reach that
instrument's store with `getStateStore(String)`:

```java
@Override
public void handle(CommandRequest request) {
    String instrument = request.get("instrument");
    if (instrument != null) {
        getStateStore(instrument).set("flattened");
    }
}
```

**Neither a `@StrategyProperty` field nor a `StateStore` written from inside `handle` is durable.** Both
change immediately, in memory, the same as any other assignment, but neither is written to the run's
stored parameter set — an execution that restarts (or one that starts later, and never ran `handle` for that
command) starts from whatever `PUT /live/{runId}/params` last set, not from what a command assigned. The
only durable write is a real `PUT /live/{runId}/params` call, from outside the run — a strategy cannot
call its own REST API from inside `handle`.

A run whose strategy does not implement `CommandRequestHandler` answers every command with a `409` —
implementing the interface is what makes `POST /live/{runId}/commands` do anything at all.

A QTScript strategy implements it too, through its own `onCommand { }` section (see
[QTScript](qtscript.md#handling-a-command)) — the platform recognizes the generated class as
`CommandRequestHandler` the same way it recognizes this one.

See [Commands](live.md#commands) for the request/response shape and error codes.

## Attaching and detaching a source

A live run can start with no market-data source and have one attached, detached and attached again by its owner
([Attaching and detaching a source](live.md#attaching-and-detaching-a-source)). A strategy is told of each through two
methods of `Strategy`, empty unless you override them:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import java.util.HashSet;
import java.util.Set;

public class Watcher extends AbstractKlineStrategy {

    private final Set<String> watching = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;
    }

    @Override
    public void onAttach(StrategyContext context) {
        for (int i = 0; i < context.getInstrumentCount(); i++) {
            watching.add(context.getInstrument(i));
        }
    }

    @Override
    public void onDetach(StrategyContext context) {
        for (int i = 0; i < context.getInstrumentCount(); i++) {
            watching.remove(context.getInstrument(i));
        }
    }
}
```

`StrategyContext` is immutable. It carries the attachment's `getId()`, `getExchange()` and `getSegment()` (`""` for a venue
without segments); `getVenueType()` (the enum `VenueType`: `CEX`, `DEX`) and `getType()` (the enum `MarketDataSource`:
`Ticker`, `KLine`, `FundingRate`), with `getVenueTypeName()` (`"cex"` or `"dex"`) and `getTypeName()` (`"ticker"`,
`"kline"` or `"funding"`) as the same values in text; `getInstrumentCount()`, `getInstrument(int)` (the symbol),
`hasInstrument(String)` and `instrumentList()`; `isWarmingUp()`; `getData(String)` (the text the notice that made the
attachment carried under that exact key, case included, `""` when it carried none), `hasData(String)`, `getDataCount()` and `getDataKey(int)` (the
keys, in ascending order of their characters, upper case before lower case), all empty for an attachment that does not come from a notice (see [What the
strategy reads from a notice](signals.md#what-the-strategy-reads-from-a-notice)); in a backtest or a sweep they answer from the
request's `attachContext`, and are empty without it (see [Notice data in a backtest or a sweep](#notice-data-in-a-backtest-or-a-sweep));
and `getReason()`, never `null`: `""` on an attach and, on
a detach, one of `REASON_OWNER`, `REASON_REFUSED`, `REASON_POOL_GONE`, `REASON_CAPACITY`, `REASON_FUNDS` or `REASON_STRATEGY` (as text:
`"OWNER"`, ...). A source dropped for lack of data, and a `dex` pool of a pair the run already reads (`SAME_PAIR` on the attachment), arrive as `REASON_REFUSED`.

The `data` is what the provider of a [signal channel](signals.md) put in the notice that attached the source: values that
are read as text, also a number or a boolean ([how they are written](signals.md#the-values-of-data)). A strategy that reads a score the provider sends, enters only the sources that pass its threshold, sizes
the entry by the score, and leaves on a target or a stop:

```java
import com.wualabs.qtsurfer.engine.core.Kline;
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.SellSignal;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class ScoreGate extends AbstractKlineStrategy {

    private final double minScore = 60;            // lowest signal.score worth entering
    private final double minSizePct = 2;           // entry size at the lowest score that enters, percent of the funds
    private final double maxSizePct = 10;          // entry size at a score of 100, percent of the funds
    private final double takeProfitPct = 5;        // gain over the entry that sells and detaches
    private final double stopLossPct = 3;          // loss under the entry that sells and detaches

    private final Map<String, Integer> scores = new HashMap<>();   // by instrument symbol
    private final Map<String, Double> entries = new HashMap<>();   // the price of each open entry
    private final Set<String> done = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;                   // the candles the strategy reads
    }

    // The notice's data reaches the strategy here. A notice without a readable score keeps -1, which never enters.
    @Override
    public void onAttach(StrategyContext context) {
        if (context.getInstrumentCount() == 0) {
            return;
        }
        int score = -1;
        try {
            score = (int) Double.parseDouble(context.getData("signal.score"));
        } catch (NumberFormatException notANumber) {
            // the provider sent text (or nothing) there: not a score
        }
        scores.put(context.getInstrument(0), score);
    }

    @Override
    public void onDetach(StrategyContext context) {
        if (context.getInstrumentCount() > 0) {
            scores.remove(context.getInstrument(0));
        }
    }

    // Enters once, with a size that follows the score, and leaves on a target or a stop.
    @Override
    public void update(Kline kline) {
        super.update(kline);
        Instrument instrument = kline.getInstrument();
        String symbol = instrument.symbol();
        if (done.contains(symbol)) {
            return;
        }
        double price = kline.getClose().doubleValue();
        Double entry = entries.get(symbol);

        if (entry == null) {
            int score = scores.getOrDefault(symbol, -1);
            if (score < minScore) {
                return;
            }
            double share = (Math.min(score, 100) - minScore) / Math.max(1.0, 100.0 - minScore);
            emitSignal(new BuySignal(this, instrument, price)
                    .setSizePercent(minSizePct + (maxSizePct - minSizePct) * share));
            entries.put(symbol, price);
            return;
        }

        double gainPct = (price / entry - 1.0) * 100.0;
        if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
            emitSignal(new SellSignal(this, instrument, price));   // close what the strategy holds first
            entries.remove(symbol);
            done.add(symbol);
            detach(instrument);                                    // then leave the source
        }
    }
}
```

For a `dex` source the attachment reads one instrument, the pair the pool's candles carry (`Rocco/WETH`): `getInstrument(0)` is
its symbol and `instrumentList().get(0)` the `Instrument`, which `createInfoStrategySignal` takes. `onAttach` runs when the pool
delivers its first candle, just before it ([The instrument of a pool](live.md#the-instrument-of-a-pool)). Attached with
`resolveInstrument: false`, it runs at once and the instrument is a stand-in, `<address>/<exchange>:<segment>`; `onDetach` then
carries the pair if the pool delivered one. Pair the two methods by `getId()`, the same in both.

Both methods run on the same thread as `update()`, right before the first market event of the new source (or, for a
detach, before the first event the run no longer reads), so they see the strategy's state exactly as it was at that point
and can call anything `update()` can, an `emitBuy`/`emitSell` included. A signal emitted while `isWarmingUp()` is true is
dropped, like any signal about replayed time. A `RuntimeException` they throw is caught and counted, as in `update()`.

Indicators of a new instrument start empty: a source attached with `warmFrom` replays that many seconds of the feed to the
strategy before its first live event, as at start, and `isWarmingUp()` tells you it is coming. The strategy's memory
(fields, a `StateStore`) lasts while the run has at least one source attached; when the last one is detached it is
released, and the next attach starts clean. A backtest calls `onAttach` once before its first event, with its own source
(and the request's `attachContext`, if it sent one), and `onDetach` once after its last, also when it ends before its data does
(cancelled, out of time or failed).

`onDetach` runs when a source is detached while the run goes on: by you, or by the platform, with the reason that says
why. It does **not** run when the run stops or fails: a stop is not a point in the run's data, so nothing a hook emitted
then could be tied to the events the run had read. To act before a run ends, closing its open positions for instance, send
it a command ([Receiving commands](#receiving-commands)) and stop the run once the command has been applied.

### Notice data in a backtest or a sweep

A backtest has no notice, so the data comes from its request: `attachContext`, a map with the rules of a notice's
`data` (up to 32 entries, keys such as `risk.score`; a value sent as a number or a boolean is
[read as text](signals.md#the-values-of-data)). The strategy reads it in `onAttach`
through the same four methods as live, `getData`, `hasData`, `getDataCount` and `getDataKey`, and a sweep gives the same map
to every run of its grid, at every offset and in every fold ([a backtest](backtest_execute.md#notice-data-in-a-backtest),
[a sweep](backtest_sweep.md#notice-data-in-a-sweep)). Without `attachContext` they answer `""`, `false` and `0`. The other fields of the
context (`getId()`, `getExchange()`, the instruments) are what a backtest gives them, with or without it.

A strategy that does not trade a source its provider scored as too risky reads `risk.score` and keeps it per instrument,
enters once, and leaves on a target or a stop. A score above `maxRisk` keeps it out. A request without `attachContext`, or with
a score that is missing or not a number, keeps `-1`, which does not gate, so the same strategy runs unchanged without the data:

```java
import com.wualabs.qtsurfer.engine.core.Kline;
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.instrument.Instrument;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.StrategyContext;
import com.wualabs.qtsurfer.engine.strategy.event.signal.BuySignal;
import com.wualabs.qtsurfer.engine.strategy.event.signal.SellSignal;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Map;
import java.util.Set;

public class RiskGate extends AbstractKlineStrategy {

    private final double maxRisk = 70;             // highest risk.score the strategy trades
    private final double sizePct = 5;              // entry size, percent of the funds
    private final double takeProfitPct = 5;        // gain over the entry that sells and detaches
    private final double stopLossPct = 3;          // loss under the entry that sells and detaches

    private final Map<String, Integer> risks = new HashMap<>();    // by instrument symbol
    private final Map<String, Double> entries = new HashMap<>();   // the price of each open entry
    private final Set<String> done = new HashSet<>();

    @Override
    public KlineInterval getInterval() {
        return KlineInterval.s1;                   // the candles the strategy reads
    }

    // The request's attachContext reaches the strategy here, as a notice's data does live. A missing or
    // unreadable score keeps -1, which does not gate.
    @Override
    public void onAttach(StrategyContext context) {
        if (context.getInstrumentCount() == 0) {
            return;
        }
        int risk = -1;
        try {
            risk = (int) Double.parseDouble(context.getData("risk.score"));
        } catch (NumberFormatException notANumber) {
            // no score, or text that is not one: the strategy is not gated
        }
        risks.put(context.getInstrument(0), risk);
    }

    @Override
    public void onDetach(StrategyContext context) {
        if (context.getInstrumentCount() > 0) {
            risks.remove(context.getInstrument(0));
        }
    }

    // Enters once, unless the score is above maxRisk, and leaves on a target or a stop.
    @Override
    public void update(Kline kline) {
        super.update(kline);
        Instrument instrument = kline.getInstrument();
        String symbol = instrument.symbol();
        if (done.contains(symbol)) {
            return;
        }
        double price = kline.getClose().doubleValue();
        Double entry = entries.get(symbol);

        if (entry == null) {
            if (risks.getOrDefault(symbol, -1) > maxRisk) {
                return;                            // too risky: this run never enters
            }
            emitSignal(new BuySignal(this, instrument, price).setSizePercent(sizePct));
            entries.put(symbol, price);
            return;
        }

        double gainPct = (price / entry - 1.0) * 100.0;
        if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
            emitSignal(new SellSignal(this, instrument, price));   // close what the strategy holds first
            entries.remove(symbol);
            done.add(symbol);
            detach(instrument);                                    // then leave the source
        }
    }
}
```

Run it with `"attachContext": {"risk.score": "72"}` and it never enters; with `"risk.score": "40"`, or with no
`attachContext`, it trades. The same strategy in QTScript is under [Notice data in a backtest or a
sweep](qtscript.md#notice-data-in-a-backtest-or-a-sweep).

### A strategy that leaves a source

A strategy that has finished with a source asks the platform to detach it ([A strategy that leaves a
source](live.md#a-strategy-that-leaves-a-source)):

```java
@Override
public void update(Kline kline) {
    super.update(kline);
    if (seenLongEnough(kline)) {
        detach(kline.getInstrument()); // the source that reads this instrument
    }
}
```

`detach(Instrument)` ends the source that reads the instrument; `detach(StrategyContext)`, called from `onAttach` or `onDetach`, ends
the attachment the context describes, by its id; in a window listener, `detach()` ends the source of the window's instrument. The
request is applied before the next event and `onDetach` is told `REASON_STRATEGY`. A backtest, or a sweep run, stops reading there too and
ends `Completed` with the results of what it read ([Backtests](backtest_execute.md#a-strategy-can-end-its-backtest-early)). Called from
`onDetach`, `detach` is allowed and does nothing: the source is already going.

`detach` closes nothing and cancels nothing: the strategy closes its position, and deals with its orders, before it leaves. Sell first, detach after:

```java
Instrument instrument = kline.getInstrument();
emitSignal(new SellSignal(this, instrument, price)); // close what the strategy holds first
detach(instrument);                                  // then leave the source
```

A QTScript strategy does the same with `onAttach { }` and `onDetach { }` - see
[QTScript](qtscript.md#attaching-and-detaching-a-source).

## The pro indicators

The [pro indicators](qtscript.md#the-pro-indicators-uses) come with the Pro and Elite plans. In Java they are the methods of
`Pro`, in `com.wualabs.qtsurfer.engine.indicators.pro`: `Pro.on(indicators)` takes the indicator group that `setupIndicators`
receives, and each call registers one pro indicator with the same names, forms and ids as the
[QTScript table](qtscript.md#the-pro-indicators-uses) lists. `Pro.on(indicators).adx(14)` registers `adx14` and, beside it,
`adx14PlusDI` and `adx14MinusDI`. A window goes on the main one (`adx14`), and the listener reads the others by name.

Thirty-six of the seventy-six read whole bars (the [QTScript table](qtscript.md#the-pro-indicators-uses) says which), so use them in a kline strategy. This one buys when the ADX says there is a trend and the plus line is
above the minus line, and sells when it is below:

```java
import com.wualabs.qtsurfer.engine.core.KlineInterval;
import com.wualabs.qtsurfer.engine.core.state.StateStore;
import com.wualabs.qtsurfer.engine.indicators.core.KlineValueSource;
import com.wualabs.qtsurfer.engine.indicators.helpers.WindowTimeRTIndicator.WindowTime;
import com.wualabs.qtsurfer.engine.indicators.helpers.group.InstrumentGroupRTIndicator;
import com.wualabs.qtsurfer.engine.indicators.pro.Pro;
import com.wualabs.qtsurfer.engine.strategy.AbstractKlineStrategy;
import com.wualabs.qtsurfer.engine.strategy.AbstractWindowListener;

public class AdxTrend extends AbstractKlineStrategy {

  @Override
  public KlineInterval getInterval() {
    return KlineInterval.s1;
  }

  @Override
  protected void setupIndicators(InstrumentGroupRTIndicator indicators) {
    indicators.addPrice();
    indicators.add("open", KlineValueSource.Open);
    indicators.add("high", KlineValueSource.High);
    indicators.add("low", KlineValueSource.Low);
    indicators.add("close", KlineValueSource.Close);
    indicators.add("volume", KlineValueSource.Volume);
    Pro.on(indicators).adx(14);
    indicators.window("adx14", WindowTime.m1, new TrendListener(this, indicators));
  }

  private class TrendListener extends AbstractWindowListener {

    TrendListener(AbstractKlineStrategy strategy, InstrumentGroupRTIndicator indicators) {
      super(strategy, indicators);
    }

    @Override
    public void onChange(StateStore store, double prev, double actual) {
      double close = indicators.getValue("close");
      double plus = indicators.getValue("adx14PlusDI");
      double minus = indicators.getValue("adx14MinusDI");
      if (actual > 20 && plus > minus) emitBuy(close);
      if (actual > 20 && plus < minus) emitSell(close);
    }
  }
}
```

On a `ticker` strategy a pro indicator is not refused. For the thirty-six that read whole bars the values are not the bar's and
mean nothing, and validating or running the strategy returns an engine notice that says so; the other forty read the close,
so they mean something there and raise no notice.

Registering a strategy that uses them is accepted on every plan, and the answer of `POST /strategy` carries
`requires: ["indicators.pro"]`. Running it on a plan that does not include them is refused with `402`, when validating it,
starting a backtest or a sweep with it and starting a live run with it. The message names the first call the strategy makes and
the line of your source, here `strategy uses pro indicators (Pro.adx, line 25); your plan: free`. The check reads the compiled
strategy, so any other mention of a class of the pro package counts the same, and the message then names the class. The status,
the body and the `upgradeUrl` are the ones [the QTScript guide](qtscript.md#the-pro-indicators-and-your-plan) describes.

## See also

- [QTScript (beta)](qtscript.md) — the same strategies written with the ceremony left out.
- [Strategies](strategy.md) — compile, validate, list and read back a strategy, in either language.

[engine-javadoc]: https://www.qtsurfer.com/docs/developers/java-api
[market-hint-javadoc]: https://www.qtsurfer.com/docs/developers/java-api/reference/latest/com/wualabs/qtsurfer/engine/strategy/event/signal/MarketHintSignal.html
[signal-javadoc]: https://www.qtsurfer.com/docs/developers/java-api/reference/latest/com/wualabs/qtsurfer/engine/strategy/event/signal/package-summary.html
[strategy-skill]: https://github.com/QTSurfer/strategy-skills

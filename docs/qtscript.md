# QTScript (beta)

QTScript is a compact way to write a strategy: you keep the part that is yours — indicators, windows,
signals — and leave out the ceremony of a Java class (package, imports, class, base class, property
annotations, listener boilerplate). **Every `{ }` body is plain Java**, so everything the [Java
strategy API](strategy_coding.md) offers inside a body works unchanged. A QTScript file becomes exactly
one Java class and goes through the same server-side compilation as a Java strategy.

It is **in beta** and will gain syntax. Java remains the established route, with the full engine API;
anything QTScript cannot express is written in Java (see [what it does not do](#what-it-does-not-do)).

## Submit it like any strategy

There is no separate endpoint and no header to set: send the raw source to
[`POST /strategy`](strategy.md#compiling-a-strategy) with `Content-Type: text/plain`, exactly as for
Java. The platform tells the two apart by the text — a QTScript source starts with `strategy`, and
whitespace or comments (`//`, `/* */`) before it are ignored, so a description can sit on top of the
file. `.qtscript` is the conventional file extension; only the text is sent.

```bash
curl -X POST https://api.qtsurfer.net/v1/strategy \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/plain" \
  --data-binary @rsi-reversion.qtscript
```

The answer is the same as for Java: a `strategyId` and the `declaredProperties` — every `param` you
declared is listed there.

## A whole strategy

This is the complete file: no imports, no class, no listener.

```
strategy "RSI reversion"

param rsiLow  = 30  "Oversold"
param rsiHigh = 70  "Overbought"

instruments */usdt

setup:
  rsi(14) window m1 {
    if (actual < rsiLow)  emitBuy(price);
    if (actual > rsiHigh) emitSell(price);
  }
```

It declares two parameters, accepts any base quoted in USDT, registers a 14-period RSI and watches it
on a one-minute window, emitting a signal on each threshold.

## The parts of a file

| Part | What it does | Example |
|---|---|---|
| `strategy` | The first line: the name and, optionally, the data source (`ticker` by default, `kline`, `funding`). The name is a quoted text, or one identifier without quotes (`Bars`); a name with spaces needs the quotes | `strategy "RSI reversion"` · `strategy Bars kline` |
| `param` | A configurable value. The type comes from the literal (`9` → `int`, `0.5` → `double`, `true` → `boolean`, `"text"` → `String`). **The name is the key** that a run's `params` and a sweep axis use | `param rsiLow = 30 "Oversold"` |
| `init { }` | Optional. Plain Java run once when the strategy is built — engine setters | `init { setPercentGain(0.5); }` |
| `instruments` | Optional. Which markets: pairs (`BASE/QUOTE`, either side may be `*`), regular expressions (`~"..."`, matched against the whole symbol), or a Java body for full control | `instruments */usdt` · `instruments btc/usdt, eth/*` |
| `uses` | Optional. Brings the [pro indicators](#the-pro-indicators-uses) into the file, so `setup:` can call them by their bare name. Several `uses` lines add up | `uses pro.*` · `uses pro.adx, pro.ichimoku` |
| `setup:` | The indicators, **one builder call per line** (the catalogue of the builder a Java strategy uses, [listed below](#what-goes-under-setup)). The lines under `setup:` are indented, and the first line back at column 0 ends the section | `ema(12)` · `bollinger(20, 2)` |
| Windows | Where the logic goes — see below | `rsi(14) window m1 { ... }` |
| `onCommand { }` | Optional, at most one per file. Runs when the run receives a [command](live.md#commands) — see below | `onCommand { if ("flatten".equals($command)) ... }` |

### What goes under `setup:`

Each line is a call on the indicator builder that a Java strategy configures in `setupIndicators`,
[`InstrumentGroupRTIndicator`](https://www.qtsurfer.com/docs/developers/java-api/reference/latest/com/wualabs/qtsurfer/engine/indicators/helpers/group/InstrumentGroupRTIndicator.html),
written without the dot. These are the names that work:

`add` `bollinger` `bollingerBandwidth` `cci` `clamp` `diff` `distance` `distanceMa` `ema` `equal`
`gain` `greatOrEqual` `greatThan` `lessOrEqual` `lessThan` `loss` `macd` `max` `min` `mul` `notEqual`
`percentChange` `rateChange` `round` `rsi` `sma` `stochRsi` `sum` `wma` `tema` `hma` `mma` `kama` `stdDev` `variance`
`volatility` `percentVolatility` `bollingerPercentB` `atr` `isEqual` `isNotEqual` `isGreatThan` `isGreatOrEqual` `isLessThan` `isLessOrEqual`

These are the forms of each name that a QTScript line can write: a `String` is the name of an indicator, either one it reads or
the one it registers, and a `Number` is a whole number or a decimal. What each argument means is in the builder's Javadoc.

| Indicator | The forms QTScript can write |
|---|---|
| `add` | `add(String, String)` · `add(String, String, String)` |
| `bollinger` | `bollinger()` · `bollinger(int)` · `bollinger(int, Number)` · `bollinger(String, int, Number)` |
| `bollingerBandwidth` | `bollingerBandwidth(String)` |
| `cci` | `cci(int)` · `cci(String, int)` |
| `clamp` | `clamp(String, Number, Number)` · `clamp(String, String, Number, Number)` |
| `diff` | `diff(String, String)` · `diff(String, String, String)` |
| `distance` | `distance(String, String)` · `distance(String, String, String)` |
| `distanceMa` | `distanceMa(String)` · `distanceMa(String, String)` |
| `ema` | `ema(int)` · `ema(String, int)` · `ema(String, String, int)` |
| `equal` | `equal(String, String, Number)` · `equal(String, String, Number, String)` · `equal(String, String, Number, String, String)` |
| `gain` | `gain(String)` · `gain(String, String)` · `gain(String, String, boolean)` |
| `greatOrEqual` | `greatOrEqual(String, String, Number)` · `greatOrEqual(String, String, Number, String)` · `greatOrEqual(String, String, Number, String, String)` |
| `greatThan` | `greatThan(String, String, Number)` · `greatThan(String, String, Number, String)` · `greatThan(String, String, Number, String, String)` |
| `lessOrEqual` | `lessOrEqual(String, String, Number)` · `lessOrEqual(String, String, Number, String)` · `lessOrEqual(String, String, Number, String, String)` |
| `lessThan` | `lessThan(String, String, Number)` · `lessThan(String, String, Number, String)` · `lessThan(String, String, Number, String, String)` |
| `loss` | `loss(String)` · `loss(String, String)` · `loss(String, String, boolean)` |
| `macd` | `macd()` · `macd(String)` · `macd(String, int, int)` · `macd(String, String, int, int)` |
| `max` | `max(String)` · `max(String, String)` |
| `min` | `min(String)` · `min(String, String)` |
| `mul` | `mul(String, Number)` · `mul(String, String)` · `mul(String, String, Number)` · `mul(String, String, String)` |
| `notEqual` | `notEqual(String, String, Number)` · `notEqual(String, String, Number, String)` · `notEqual(String, String, Number, String, String)` |
| `percentChange` | `percentChange(String)` · `percentChange(String, String)` |
| `rateChange` | `rateChange(String)` · `rateChange(String, String, boolean)` |
| `round` | `round(String, int)` · `round(String, String, int)` |
| `rsi` | `rsi(int)` · `rsi(int, boolean)` · `rsi(String, int, boolean)` |
| `sma` | `sma(int)` · `sma(String, int)` · `sma(String, String, int)` · `sma(String, int, boolean)` |
| `stochRsi` | `stochRsi(int)` · `stochRsi(String, int)` |
| `sum` | `sum(String)` · `sum(String, String)` |
| `wma` | `wma(int)` · `wma(String, int)` |
| `tema` | `tema(int)` · `tema(String, int)` |
| `hma` | `hma(int)` · `hma(String, int)` |
| `mma` | `mma(int)` · `mma(String, int)` · `mma(String, String, int)` |
| `kama` | `kama()` · `kama(int, int, int)` · `kama(String, int, int, int)` |
| `stdDev` | `stdDev(int)` · `stdDev(String, int)` · `stdDev(String, String, int)` |
| `variance` | `variance(int)` · `variance(String, int)` · `variance(String, String, int)` |
| `volatility` | `volatility(int)` · `volatility(String, int)` |
| `percentVolatility` | `percentVolatility(int)` · `percentVolatility(String, int)` |
| `bollingerPercentB` | `bollingerPercentB()` · `bollingerPercentB(int)` · `bollingerPercentB(int, Number)` · `bollingerPercentB(String, int, Number)` |
| `atr` | `atr()` · `atr(int)` · `atr(String, int)` |
| `isEqual` | `isEqual(String, String, Number)` |
| `isNotEqual` | `isNotEqual(String, String, Number)` |
| `isGreatThan` | `isGreatThan(String, String, Number)` |
| `isGreatOrEqual` | `isGreatOrEqual(String, String, Number)` |
| `isLessThan` | `isLessThan(String, String, Number)` |
| `isLessOrEqual` | `isLessOrEqual(String, String, Number)` |

A call whose arguments match none of them is rejected with
the forms that do exist: `ema(1, 2, 3)` answers that its forms are `ema(int)`, `ema(String, int)` and `ema(String,
String, int)`. The builder's methods that take a function (`predicate`, `fun`, `decorate`, `periodCount`, `isTrue`) and `conditional`,
which takes a function and indicators as objects, can only be written in Java. To compare an indicator with a number, use
`equal`, `notEqual`, `greatThan`, `greatOrEqual`, `lessThan` or `lessOrEqual`. To read the comparison as true or false
inside a `{ }` body, use `isEqual`, `isNotEqual`, `isGreatThan`, `isGreatOrEqual`, `isLessThan` or `isLessOrEqual`:
[a condition](#a-condition-isvalue).

Called with no name of its own, the newer ones register `atr14`, `wma5`, `tema4`, `hma6`, `mma7`, `kama10_2_30`,
`stdDev5`, `variance5`, `vol5` (`volatility`), `pvol5` (`percentVolatility`) and `pctB20_2` (`bollingerPercentB`); a whole
multiplier drops its decimal part, as in `bollinger`.

`atr` reads whole bars, like the pro indicators do: use it in a [`kline`](#candles) strategy. On a `ticker` strategy its
values are not the bar's and mean nothing.

A name that is not on the list, and that no `uses` line brings in ([next section](#the-pro-indicators-uses)), is not an
indicator you can use here, and the strategy is rejected with `unknown indicator '<name>'`: `zscore` is
among the names that answer this way, and so are `adx` and `kurtosis` unless the file brings them in with `uses`. The same
goes for `value("name")`, which reads an indicator inside a `{ }` body and has no meaning on a `setup:` line.

### The pro indicators: `uses`

The pro indicators are not in the list above. A file brings them in with a `uses` line, and then calls them in `setup:` by
their bare name, like any other indicator.

- `uses pro.*` brings in all seventy-six. `uses pro.adx, pro.ichimoku` brings in only those. Several `uses` lines add up.
  Write them with `param` and `instruments`, before `setup:`.
- Only the names that a `uses` line brings in are pro. With `uses pro.obv`, a call to `adx(14)` is still `unknown
  indicator 'adx'`, reported on the line of the call. The builder's own names (`ema`, `rsi` and the rest of the list
  above) are never pro.
- `pro` is the only set there is. `uses` is a reserved word: a file cannot have a `param` or a section called `uses`.
- Thirty-six of the seventy-six pro indicators read whole bars (the last column of the table says which), so use them in a
  [`kline`](#candles) strategy. On a `ticker` strategy their values are not the bar's and mean nothing, and validating or running
  the strategy returns an engine notice that says so. The other forty read the close, so they mean something on a `ticker`
  strategy and raise no notice.
- A pro line is an ordinary `setup:` line: one call per line, with a window after it as usual.
- Backtests, sweeps (walk-forward included), [`validate`](strategy.md#checking-it-actually-runs) and live runs run the pro
  indicators.

| Indicator | Forms | Registers, with the default arguments | Also registers | Reads |
|---|---|---|---|---|
| `acceleratorOscillator` | `acceleratorOscillator()` · `acceleratorOscillator(String)` · `acceleratorOscillator(String, boolean)` | `acc` |  | bars |
| `adaptiveFisherTransform` | `adaptiveFisherTransform()` · `adaptiveFisherTransform(String)` · `adaptiveFisherTransform(int, int, int)` · `adaptiveFisherTransform(String, int, int, int)` | `afisher10_5_20` |  | close |
| `adl` | `adl()` · `adl(String)` | `adl` |  | bars |
| `adx` | `adx()` · `adx(int)` · `adx(String, int)` | `adx14` | `adx14PlusDI` · `adx14MinusDI` | bars |
| `alma` | `alma(int)` · `alma(String, int)` · `alma(String, int, double, double)` | `alma14`, from `alma(14)` (no form without arguments) |  | close |
| `aroon` | `aroon()` · `aroon(String)` · `aroon(int)` · `aroon(String, int)` | `aroon25` | `aroon25Up` · `aroon25Down` | bars |
| `autocorrelation` | `autocorrelation(int)` · `autocorrelation(String, int)` | `acf14`, from `autocorrelation(14)` (no form without arguments) |  | close |
| `awesomeOscillator` | `awesomeOscillator()` · `awesomeOscillator(String)` · `awesomeOscillator(int, int)` · `awesomeOscillator(String, int, int)` · `awesomeOscillator(String, int, int, boolean)` | `ao5_34` |  | bars |
| `balanceOfPower` | `balanceOfPower()` · `balanceOfPower(String)` | `bop` |  | bars |
| `bullBearPower` | `bullBearPower()` · `bullBearPower(String)` · `bullBearPower(int)` · `bullBearPower(String, int)` | `bbp13` | `bbp13Bull` · `bbp13Bear` | bars |
| `calmarRatio` | `calmarRatio(int)` · `calmarRatio(String, int)` · `calmarRatio(String, int, double)` | `calmar14`, from `calmarRatio(14)` (no form without arguments) |  | close |
| `chaikinOscillator` | `chaikinOscillator()` · `chaikinOscillator(String)` · `chaikinOscillator(int, int)` · `chaikinOscillator(String, int, int)` | `chaikin3_10` |  | bars |
| `chandeForecastOscillator` | `chandeForecastOscillator()` · `chandeForecastOscillator(String)` · `chandeForecastOscillator(int)` · `chandeForecastOscillator(String, int)` | `cfo14` |  | close |
| `chandeKrollStop` | `chandeKrollStop()` · `chandeKrollStop(String)` · `chandeKrollStop(int, double, int, int)` · `chandeKrollStop(String, int, double, int, int)` | `cks10_1_9_9` | `cks10_1_9_9StopShort` | bars |
| `chandelierExit` | `chandelierExit()` · `chandelierExit(String)` · `chandelierExit(int, double)` · `chandelierExit(String, int, double)` | `chand22_3` | `chand22_3ShortExit` | bars |
| `choppinessIndex` | `choppinessIndex()` · `choppinessIndex(String)` · `choppinessIndex(int)` · `choppinessIndex(String, int)` | `chop14` |  | bars |
| `cmf` | `cmf()` · `cmf(int)` · `cmf(String, int)` | `cmf20` |  | bars |
| `cmo` | `cmo()` · `cmo(String)` · `cmo(int)` · `cmo(String, int)` | `cmo14` |  | close |
| `connorsRsi` | `connorsRsi()` · `connorsRsi(String)` · `connorsRsi(int, int, int)` · `connorsRsi(String, int, int, int)` · `connorsRsi(String, int, int, int, boolean)` | `crsi3_2_100` |  | close |
| `coppockCurve` | `coppockCurve()` · `coppockCurve(String)` · `coppockCurve(int, int, int)` · `coppockCurve(String, int, int, int)` | `coppock14_11_10` |  | close |
| `dema` | `dema(int)` · `dema(String, int)` | `dema14`, from `dema(14)` (no form without arguments) |  | close |
| `detrendedPriceOscillator` | `detrendedPriceOscillator()` · `detrendedPriceOscillator(String)` · `detrendedPriceOscillator(int)` · `detrendedPriceOscillator(String, int)` | `dpo20` |  | close |
| `donchianChannel` | `donchianChannel()` · `donchianChannel(String)` · `donchianChannel(int)` · `donchianChannel(String, int)` | `donch20` | `donch20Upper` · `donch20Lower` | bars |
| `easeOfMovement` | `easeOfMovement()` · `easeOfMovement(String)` · `easeOfMovement(int)` · `easeOfMovement(String, int)` | `eom14` |  | bars |
| `efficiencyRatio` | `efficiencyRatio()` · `efficiencyRatio(String)` · `efficiencyRatio(int)` · `efficiencyRatio(String, int)` | `er10` |  | close |
| `elderForceIndex` | `elderForceIndex()` · `elderForceIndex(String)` · `elderForceIndex(int)` · `elderForceIndex(String, int)` | `efi13` |  | bars |
| `envelopes` | `envelopes()` · `envelopes(String)` · `envelopes(int, double)` · `envelopes(String, int, double)` | `env20_2.5` | `env20_2.5Upper` · `env20_2.5Lower` | close |
| `ewmaVolatility` | `ewmaVolatility()` · `ewmaVolatility(String)` · `ewmaVolatility(double)` · `ewmaVolatility(String, double)` · `ewmaVolatility(String, double, double)` | `ewma0.94` |  | close |
| `exactStdDev` | `exactStdDev(int)` · `exactStdDev(String, int)` · `exactStdDev(String, int, boolean)` | `xstd14`, from `exactStdDev(14)` (no form without arguments) |  | close |
| `exactVariance` | `exactVariance(int)` · `exactVariance(String, int)` · `exactVariance(String, int, boolean)` | `xvar14`, from `exactVariance(14)` (no form without arguments) |  | close |
| `fisherTransform` | `fisherTransform()` · `fisherTransform(String)` · `fisherTransform(int)` · `fisherTransform(String, int)` | `fisher10` |  | close |
| `frama` | `frama()` · `frama(String)` · `frama(int)` · `frama(String, int)` | `frama20` |  | close |
| `garmanKlass` | `garmanKlass(int)` · `garmanKlass(String, int)` · `garmanKlass(String, int, double)` | `gk14`, from `garmanKlass(14)` (no form without arguments) |  | bars |
| `hurstExponent` | `hurstExponent(int)` · `hurstExponent(String, int)` | `hurst14`, from `hurstExponent(14)` (no form without arguments) |  | close |
| `ichimoku` | `ichimoku()` · `ichimoku(String)` · `ichimoku(int, int, int)` · `ichimoku(String, int, int, int)` | `ichi9_26_52` | `ichi9_26_52Kijun` · `ichi9_26_52SenkouA` · `ichi9_26_52SenkouB` · `ichi9_26_52Chikou` | bars |
| `keltnerChannel` | `keltnerChannel()` · `keltnerChannel(String)` · `keltnerChannel(int, int, double)` · `keltnerChannel(String, int, int, double)` | `kc20_10_1.5` | `kc20_10_1.5Upper` · `kc20_10_1.5Lower` | bars |
| `klingerOscillator` | `klingerOscillator()` · `klingerOscillator(String)` | `klinger` | `klingerSignal` | bars |
| `knowSureThing` | `knowSureThing()` · `knowSureThing(String)` · `knowSureThing(String, int[], int[], double[], int)` · `knowSureThing(String, int[], int[], double[], int, boolean)` | `kst` | `kstSignal` | close |
| `kurtosis` | `kurtosis(int)` · `kurtosis(String, int)` | `kurt14`, from `kurtosis(14)` (no form without arguments) |  | close |
| `leastSquaresMovingAverage` | `leastSquaresMovingAverage()` · `leastSquaresMovingAverage(String)` · `leastSquaresMovingAverage(int)` · `leastSquaresMovingAverage(String, int)` | `lsma25` |  | close |
| `linearRegressionSlope` | `linearRegressionSlope(int)` · `linearRegressionSlope(String, int)` | `lrs14`, from `linearRegressionSlope(14)` (no form without arguments) | `lrs14Intercept` | close |
| `massIndex` | `massIndex()` · `massIndex(String)` · `massIndex(int, int)` · `massIndex(String, int, int)` | `mass25_9` |  | bars |
| `maxDrawdown` | `maxDrawdown()` · `maxDrawdown(String)` | `maxDd` | `maxDdCurrent` | close |
| `mcGinleyDynamic` | `mcGinleyDynamic()` · `mcGinleyDynamic(String)` · `mcGinleyDynamic(int)` · `mcGinleyDynamic(String, int)` | `mcg14` |  | close |
| `mfi` | `mfi()` · `mfi(int)` · `mfi(String, int)` | `mfi14` |  | bars |
| `momentum` | `momentum()` · `momentum(String)` · `momentum(int)` · `momentum(String, int)` | `mom10` |  | close |
| `natr` | `natr(int)` · `natr(String, int)` | `natr14`, from `natr(14)` (no form without arguments) |  | bars |
| `negativeVolumeIndex` | `negativeVolumeIndex()` · `negativeVolumeIndex(String)` | `nvi` |  | bars |
| `obv` | `obv()` · `obv(String)` | `obv` |  | bars |
| `omegaRatio` | `omegaRatio(int)` · `omegaRatio(String, int)` · `omegaRatio(String, int, double)` | `omega14`, from `omegaRatio(14)` (no form without arguments) |  | close |
| `parabolicSar` | `parabolicSar()` · `parabolicSar(String)` · `parabolicSar(double, double)` · `parabolicSar(String, double, double)` | `psar0.02_0.2` |  | bars |
| `parkinson` | `parkinson(int)` · `parkinson(String, int)` · `parkinson(String, int, double)` | `park14`, from `parkinson(14)` (no form without arguments) |  | bars |
| `pvt` | `pvt()` · `pvt(String)` | `pvt` |  | bars |
| `realizedVolatility` | `realizedVolatility(int)` · `realizedVolatility(String, int)` · `realizedVolatility(String, int, double)` | `rvol14`, from `realizedVolatility(14)` (no form without arguments) |  | close |
| `relativeVigorIndex` | `relativeVigorIndex()` · `relativeVigorIndex(String)` · `relativeVigorIndex(int)` · `relativeVigorIndex(String, int)` · `relativeVigorIndex(String, int, boolean)` | `rvgi10` |  | bars |
| `relativeVolatilityIndex` | `relativeVolatilityIndex()` · `relativeVolatilityIndex(String)` · `relativeVolatilityIndex(int, int)` · `relativeVolatilityIndex(String, int, int)` | `rvi10_14` |  | close |
| `roc` | `roc()` · `roc(String)` · `roc(int)` · `roc(String, int)` | `roc12` |  | close |
| `rogersSatchell` | `rogersSatchell(int)` · `rogersSatchell(String, int)` · `rogersSatchell(String, int, double)` | `rs14`, from `rogersSatchell(14)` (no form without arguments) |  | bars |
| `rollingPercentile` | `rollingPercentile(int, double)` · `rollingPercentile(String, int, double)` | `pctl14_0.5`, from `rollingPercentile(14, 0.5)` (no form without arguments) | `pctl14_0.5Median` · `pctl14_0.5Min` · `pctl14_0.5Max` | close |
| `sharpeRatio` | `sharpeRatio(int)` · `sharpeRatio(String, int)` · `sharpeRatio(String, int, double)` · `sharpeRatio(String, int, double, double)` | `sharpe14`, from `sharpeRatio(14)` (no form without arguments) |  | close |
| `simpleLinearRegression` | `simpleLinearRegression(int)` · `simpleLinearRegression(String, int)` | `slr14`, from `simpleLinearRegression(14)` (no form without arguments) | `slr14Intercept` · `slr14RSquared` · `slr14StandardError` | close |
| `skewness` | `skewness(int)` · `skewness(String, int)` | `skew14`, from `skewness(14)` (no form without arguments) |  | close |
| `sortinoRatio` | `sortinoRatio(int)` · `sortinoRatio(String, int)` · `sortinoRatio(String, int, double)` · `sortinoRatio(String, int, double, double)` | `sortino14`, from `sortinoRatio(14)` (no form without arguments) |  | close |
| `stochasticOscillator` | `stochasticOscillator()` · `stochasticOscillator(String)` · `stochasticOscillator(int, int, int)` · `stochasticOscillator(String, int, int, int)` · `stochasticOscillator(String, int, int, int, boolean)` | `stoch14_3_3` | `stoch14_3_3D` | bars |
| `superTrend` | `superTrend()` · `superTrend(String)` · `superTrend(int, double)` · `superTrend(String, int, double)` | `st10_3` | `st10_3Upper` · `st10_3Lower` | bars |
| `tailRatio` | `tailRatio(int)` · `tailRatio(String, int)` · `tailRatio(String, int, double, double)` | `tail14`, from `tailRatio(14)` (no form without arguments) |  | close |
| `trix` | `trix()` · `trix(String)` · `trix(int)` · `trix(String, int)` | `trix15` |  | close |
| `trueStrengthIndex` | `trueStrengthIndex()` · `trueStrengthIndex(String)` · `trueStrengthIndex(int, int)` · `trueStrengthIndex(String, int, int)` | `tsi25_13` |  | close |
| `ulcerIndex` | `ulcerIndex(int)` · `ulcerIndex(String, int)` | `ulcer14`, from `ulcerIndex(14)` (no form without arguments) |  | close |
| `ultimateOscillator` | `ultimateOscillator()` · `ultimateOscillator(String)` | `uo` |  | bars |
| `valueAtRisk` | `valueAtRisk(int)` · `valueAtRisk(String, int)` · `valueAtRisk(String, int, double)` · `valueAtRisk(String, int, double, double)` | `valRisk14`, from `valueAtRisk(14)` (no form without arguments) |  | close |
| `vortex` | `vortex()` · `vortex(String)` · `vortex(int)` · `vortex(String, int)` | `vortex14` | `vortex14ViPlus` · `vortex14ViMinus` | bars |
| `vwap` | `vwap()` · `vwap(String)` | `vwap` |  | bars |
| `williamsR` | `williamsR()` · `williamsR(String)` · `williamsR(int)` · `williamsR(String, int)` | `willr14` |  | bars |
| `yangZhang` | `yangZhang(int)` · `yangZhang(String, int)` · `yangZhang(String, int, double)` | `yz14`, from `yangZhang(14)` (no form without arguments) |  | bars |
| `zScore` | `zScore(int)` · `zScore(String, int)` | `zscore14`, from `zScore(14)` (no form without arguments) |  | close |

`Reads` says what the indicator is given: `bars` are whole bars (open, high, low, close, volume), `close` is the close of the bar, or the
last price on a `ticker` strategy. A row that says "no form without arguments" has no call with nothing in the parentheses: the id shown
is the one the call written there registers.

Five of them, `knowSureThing`, `acceleratorOscillator`, `awesomeOscillator`, `relativeVigorIndex` and `stochasticOscillator`, smooth with
moving averages by default. Their form with a `boolean` at the end keeps the discrete averages instead when the value is `true`, and `false`
is the default. `connorsRsi` smooths its two RSIs with Wilder's averages by default; its form with a `boolean` at the end takes Cutler's simple averages instead when
the value is `true`, and `false` is the default. In its percent rank it counts only the values strictly less than the current one.

The `double` of the four volatility estimators is the annualization factor. With other arguments the name follows the same
pattern: `mfi(20)` registers `mfi20`, `kurtosis(30)` registers `kurt30`, `ichimoku(7, 22, 44)` registers `ichi7_22_44`, and
`superTrend(10, 2.5)` registers `st10_2.5` (a whole multiplier loses its decimal: `superTrend(7, 3)` registers `st7_3`).
With a name as the first argument the indicator registers under that name, and the other indicators it registers take it
as their prefix: `adx("trend", 14)` registers `trend`, `trendPlusDI` and `trendMinusDI`.

Some of them register more than one indicator under one name, as `bollinger` does (see
[Which indicator a window is on](#which-indicator-a-window-is-on)). A window written on such a line attaches to the main
one, so `actual` is its value, and the body reads the others with `value($indicator + "<suffix>")`, using the suffixes of
the last column. `$indicator` is the name the window is attached to, so it also works when you gave the indicator a name
of your own. The main one of `adx` is the ADX, that of `superTrend` is the SuperTrend line, and that of `ichimoku` is the Tenkan line.

This reads the ADX with the two directional lines beside it:

```
strategy "ADX trend" kline
uses pro.adx

param adxLevel = 25 "ADX level"

setup:
  ema(20)
  atr(14)
  adx(14) window m1 {
    if (actual > adxLevel && value("adx14PlusDI") > value("adx14MinusDI")) emitBuy(close);
    if (actual > adxLevel && value("adx14PlusDI") < value("adx14MinusDI")) emitSell(close);
  }
```

And this one brings in all of them and uses bands and a cloud:

```
strategy "Cloud and bands" kline
uses pro.*

setup:
  superTrend(10, 3) window m5 {
    if (close > value($indicator + "Upper")) emitSell(close);
    if (close < value($indicator + "Lower")) emitBuy(close);
  }
  ichimoku() window m5 {
    if (close > value($indicator + "SenkouA") && close > value($indicator + "SenkouB")) emitBuy(close);
  }
  vwap()
  yangZhang(20)
```

A file that brings in only `obv` and then calls `adx(14)` does not compile. The line of the call is rejected with
`unknown indicator 'adx'`:

```
uses pro.obv

setup:
  adx(14)
```

A `uses` line that is not well formed is rejected, against your file like the other errors of QTScript, with one of
these messages:

- `uses needs the indicators to bring in: uses pro.* or uses pro.adx, pro.ichimoku`, when nothing follows `uses`.
- `expected pro.* or pro.<indicator>, found 'pro'`, for `uses pro`.
- `unknown set 'ta': the only set is pro`, for a set that does not exist.
- `unknown pro indicator 'zscore': the pro indicators are acceleratorOscillator, adaptiveFisherTransform, adl, adx, …, yangZhang, zScore`,
  for a member that does not exist. The message lists every pro indicator (it is cut here), and the names are case-sensitive:
  the one asked for above is `zScore`, with a capital `S`, not `zscore`.
- `expected pro.* or pro.<indicator> here`, for a comma with nothing after it, as in `uses pro.adx,`.
- `expected pro.* or pro.<indicator>, found 'pro.adx pro.obv'`, for two members with no comma between them.

### The pro indicators and your plan

The pro indicators come with the Pro and Elite plans (your plan is the `tier` that [`GET /account`](account.md) returns).
Registering a strategy that uses them is accepted on every plan; what a plan without them cannot do is run it.

- **`POST /strategy` says what the strategy needs.** The answer carries `requires`, a list: `["indicators.pro"]` when the
  strategy uses the pro indicators and `[]` when it does not. [`GET /strategy/{strategyId}`](strategy.md#getting-a-strategy)
  does not show it.
- **A plan that does not include them is refused with `402 Payment Required`**, without a `Retry-After` header, since waiting
  does not change the plan. That is the answer to validating the strategy, to starting a backtest with it, to starting a
  sweep with it (walk-forward included) and to starting a live run with it. The message names the first pro indicator the
  strategy asks for, the line of your file and your plan (on the Basic plan it ends `your plan: basic`). The body is the usual
  error, with `retryable` set to `false`, so a client that retries on `retryable` does not retry this one. When the platform
  has a page where you change plan, the body also carries its address as `upgradeUrl`; no other error does:

```json
{"code": 402, "message": "strategy uses pro indicators (pro.adx, QTScript line 7); your plan: free", "retryable": false, "upgradeUrl": "https://example.com/upgrade"}
```

## Windows

A window fires when its period closes, not on every tick, and wraps one indicator. A period is one of
`s1 s5 s10 s30 m1 m3 m5`, or a whole number of seconds (`window 900 { ... }`); omitted, it is `s1`.
Five ways to write one:

```
setup:
  rsi(14) window m1 { ... }      // inline, on the indicator this line registers
  rsi(33) window Oversold        // same, with the body in a named section below
  window price m5 { ... }        // inline, on an indicator by name
  window ema12 Trend             // by name, body in a named section

window Oversold m1 { ... }       // a named section, at column 0
Trend s5 { ... }                 // `window` is optional here
```

A section called `Main` that nothing references watches the primary value (`price`, or `rate` on
funding), which makes the shortest useful file:

```
strategy Simple

Main m1 {
  if (actual > prev) emitBuy(price);
}
```

### The window gives you the previous value

A window fires when its period closes, so `prev` is the value the indicator had when the **previous** window
closed and `actual` is its value now: the `close[1]` of other tools. A crossing, or anything else that compares one
close with the one before, needs nothing kept in the [store](#inside-a-body); the previous value is already in
scope.

This enters when the RSI climbs back through a level, once, on the window where it happens:

```
strategy "RSI re-entry"

param level = 30 "Level to climb back through"

setup:
  rsi(14) window m1 {
    if (prev < level && actual >= level) emitBuy(price);
  }
```

On a `kline` strategy a window on `close` hands you the previous bar's close as `prev`, which is what the true range
needs next to the bar's own `high` and `low`:

```
strategy "True range" kline

setup:
  window close m1 {
    double trueRange = Math.max(high - low, Math.max(Math.abs(high - prev), Math.abs(low - prev)));
    emitInfo("trueRange", trueRange);
  }
```

The first time a window fires there is no earlier window to compare with: `prev` is the value the indicator had when
that first window opened. A rule that needs two real closes should let the first firing pass, and an indicator with a
warm-up period, such as an RSI or an EMA, has not settled in its first windows either. Keep the store for what a
window cannot hand you: a flag, a counter, a value from several windows ago.

### Which indicator a window is on

Inside any window body, `$indicator` is the name of the indicator that window is attached to, as a
`String`: `"ema12"` for a window written on the line `ema(12)`, `"price"` on a `Main` (`"rate"` on
funding). The `$` marks a name QTScript provides; the names you declare cannot start with one. A named
section attached to several indicators sees, each time it fires, the indicator that fired.

It is also how a body reaches an indicator that the same builder call registered beside the one it is on.
`bollinger(20, 2)` registers three under one name: the middle band, `blgr20_2`, and the outer bands, that
name followed by `Upper` and `Lower`. A window written on that line attaches to the middle band, so
`actual` is the middle band's value, and `value($indicator + "Upper")` and `value($indicator + "Lower")`
read the other two:

```
setup:
  bollinger(20, 2) window m1 {
    if (price > value($indicator + "Upper")) emitSell(price);
    if (price < value($indicator + "Lower")) emitBuy(price);
  }
```

A window that names an indicator which is not registered, such as `window nosuch m1 { ... }`, is not
rejected when you register the source. Whether the name exists can depend on your `param`s (a `param
fast` used as `ema(fast)` registers a different name for each value) and on indicators registered from
Java, so it is only found when the strategy is [validated](strategy.md#checking-it-actually-runs), which
then fails on the window's line: `QTScript line 4: unknown indicator 'nosuch'`.

## Inside a body

Your Java, plus what is already in scope — nothing needs importing:

| In scope | What it is |
|---|---|
| `actual`, `prev` | the window's new value and the one it had when the previous window closed — [see above](#the-window-gives-you-the-previous-value) |
| `price` (ticker) · `price open high low close volume` (kline) · `rate` (funding) | the current values, as plain variables |
| `value("name")` | any other indicator's current value |
| `isValue("name")` | whether an indicator has a value that is not 0, `false` until it has one — [a condition](#a-condition-isvalue) |
| `$indicator` | the name of the indicator this window is on, as a `String` — [see above](#which-indicator-a-window-is-on) |
| `store` | the per-instrument state shared by every window of that instrument |
| `$globalStore` | the strategy's own state, for what belongs to no single instrument — [see below](#the-global-store-globalstore) |
| `emitBuy(price)`, `emitSell(price)`, `emitInfo(key, values…)`, `emitSignal(signal)` | signal emission |
| `createBuySignal(price)`, `createSellSignal(price)` | a signal to configure before you emit it — [see below](#configuring-an-order-before-emitting-it) |
| `BuySignal`, `SellSignal`, `MarketHintSignal`, `OrderKind` | the types of those signals and of their order kind (`OrderKind.limit`, `OrderKind.market`), in scope without an import |
| every `param` | readable by its name |

### Configuring an order before emitting it

`emitBuy(price)` and `emitSell(price)` send a market order. To send a limit order, or to arm a protective stop with the
entry, create the signal, set its options and pass it to `emitSignal` exactly once:

```
BuySignal buy = createBuySignal(close * 0.995);
buy.setOrderKind(OrderKind.limit);
buy.setStopPrice(close * 0.97);
emitSignal(buy);
```

The options are the ones of the Java strategy API, listed in
[Customizing buy and sell signals](strategy_coding.md#customizing-buy-and-sell-signals), and the signal types and
`OrderKind` need no import.

A position flag in the store, emitting on the crossing only once:

```
strategy "EMA cross"

param fast = 9  "Fast EMA"
param slow = 21 "Slow EMA"

setup:
  ema(fast)
  ema(slow)
  window price s5 {
    double f = value("ema" + fast);
    double s = value("ema" + slow);
    if (f > s && !store.is("long")) {
      store.set("long");
      emitBuy(price);
    }
    if (f < s && store.is("long")) {
      store.unset("long");
      emitSell(price);
    }
  }
```

`value("ema" + fast)` reads any registered indicator by name; `store` is the same store every window of
the instrument shares.

### A condition: `isValue`

A comparison that a body reads as true or false is written on a `setup:` line with `isEqual`, `isNotEqual`, `isGreatThan`,
`isGreatOrEqual`, `isLessThan` or `isLessOrEqual`. Each takes three arguments: the name it registers, the indicator it reads, and
the number it compares with. `isLessThan("oversold", "rsi14", 30)` registers `oversold`, which holds while `rsi14` is below 30.

In a body, `isValue("oversold")` is `true` when the condition holds and `false` when it does not. It is `false` too until `rsi14` has
a value, and in that stretch `value("oversold")` can already read 1: read a condition with `isValue`. `isValue` takes the name of
any indicator, not only a condition, and is `true` when the indicator has a value and that value is not 0.

```
strategy "Oversold touch"

setup:
  rsi(14)
  isLessThan("oversold", "rsi14", 30)
  window oversold m1 {
    if (isValue("oversold") && !store.is("long")) {
      store.set("long");
      emitBuy(price);
    }
    if (!isValue("oversold") && store.is("long")) {
      store.unset("long");
      emitSell(price);
    }
  }
```

`isTrue`, which takes a function, can only be written in Java: [see the Java guide](strategy_coding.md#conditions-and-isvalue).

### The global store: `$globalStore`

`store` is one instrument's. State that belongs to the strategy as a whole (a count across every instrument, a flag that a command
sets) goes in the **global store**, `$globalStore`: one store for the strategy, the same object in every window of every instrument
and in the hooks.

- It is in scope in a window body, in `onCommand { }`, in `onAttach { }` and in `onDetach { }`.
- It is a namespace of its own: a key set through `$globalStore` is never seen through `store` or through
  `getStateStore("<symbol>")`, and the other way round.
- It is not in scope in `init { }` or `instruments { }`, which run before the platform starts the strategy: using it there is a
  compile error that says so.
- Like any `StateStore` it is memory: a restart empties it.

```
setup:
  rsi(14) window m5 {
    if (actual < 30 && !$globalStore.is("long")) {
      $globalStore.set("long");
      emitBuy(price);
    }
  }
onCommand {
  if ("flatten".equals($command)) $globalStore.set("flat");
}
```

## Candles

`strategy … kline` gives the bar's fields as plain variables. A kline strategy never takes an
interval: the bar width is the `cadence` you [prepare the data at](backtest_execute.md#kline-you-choose-the-bar-width),
so the same file runs at any of them.

```
strategy "Range breakout" kline

param minRange = 0.5 "Minimum range, percent"

setup:
  window close m1 {
    double range = (high - low) / low * 100.0;
    if (range < minRange) return;
    if (close > open) emitBuy(close);
    else              emitSell(close);
  }
```

## Handling a command

`onCommand { }` is a special section, at most one per file, that runs when the platform delivers a
[command](live.md#commands) to a live run — `POST /live/{runId}/commands`, applied without restarting the
strategy. It has no period and no indicator: it is not a window, it runs once per command, not once per
market event, and a file has at most one of it, the same way it has at most one `init { }`.

Inside its body, `$command` is the command's text, as a `String` — nothing else a window body has (`actual`,
`$indicator`, `value(...)`, the ambient `store`) is in scope, because a command is not tied to a market tick
or, unlike a window, to one instrument already chosen for you. Every `param` is still readable and settable.

A command may carry a `properties` object of your own choosing, alongside `command` in the request body.
Read a value from it with `$command.<key>` — a `String`, `null` when the command carried no such key.
`$command.<key>` fires only when `<key>` is not itself a call, so `$command.equals(...)`,
`$command.startsWith(...)` and the rest still read as ordinary `String` methods on `$command` itself.

A window body gets its instrument's `store` handed to it; `onCommand` does not, since a command names no
instrument on its own — but `getStateStore("<symbol>")` takes one directly, so a command whose own
properties name an instrument can still reach that instrument's store:

```
strategy "Manual flatten"

onCommand {
  if ("flatten".equals($command)) {
    getStateStore($command.instrument).set("flattened");
  }
}
```

A strategy with no `onCommand { }` does not implement the engine's `CommandRequestHandler`, so a command sent
to one of its runs is rejected with `409` (see [Commands](live.md#commands)). `$command` and `$command.<key>`
are not visible outside `onCommand`'s body, the same way `$indicator` is not visible outside a window's.

Setting a `param` or writing to a `StateStore` from inside `onCommand` both take effect immediately, but
neither survives a restart: a `StateStore` is memory, gone on a restart the same as a field. Only
[`PUT /live/{runId}/params`](live.md#runtime-parameters) writes something a restarted run actually
starts from. `getStateStore(...)` here is not about durability — it is how `onCommand` reaches the
per-instrument state a window body already reads, since a command carries no instrument of its own.

A Java strategy implements the same contract directly, through `CommandRequestHandler` — see [Coding Java
strategies](strategy_coding.md#receiving-commands).

## Attaching and detaching a source

`onAttach { }` and `onDetach { }` are special sections, at most one of each per file, that run when the platform
attaches a market-data source to a live run or detaches one ([Attaching and detaching a
source](live.md#attaching-and-detaching-a-source)). Like `onCommand { }` they are not windows: no period, no
indicator, and they run once per attach or detach, not once per market event. A run started with a source gets its
first `onAttach` before the first market event; a run that waits has none until a source is attached.

Inside either body `$context` is the attachment, with these accessors and nothing else:

| Accessor | Returns |
|---|---|
| `$context.getId()` | the attachment's id, a `String` |
| `$context.getVenueTypeName()` | `"cex"` or `"dex"` |
| `$context.getExchange()`, `$context.getSegment()` | `String`s (`getSegment()` is `""` for a venue without segments) |
| `$context.getTypeName()` | `"ticker"`, `"kline"` or `"funding"` |
| `$context.getInstrumentCount()`, `$context.getInstrument(i)` | how many instruments the attachment reads, and the `i`th as a symbol |
| `$context.hasInstrument("BTC/USDT")` | whether it reads that instrument |
| `$context.isWarmingUp()` | whether the attachment has a warm-up to replay (`warmFrom` above `0`) |
| `$context.getReason()` | never `null`: `""` in `onAttach`; in `onDetach` one of `"OWNER"`, `"REFUSED"`, `"POOL_GONE"`, `"CAPACITY"`, `"FUNDS"` or `"STRATEGY"`. A source dropped for lack of data, and a `dex` pool of a pair the run already reads (`SAME_PAIR` on the attachment), arrive as `"REFUSED"` |
| `$context.getData("signal.score")` | the value the notice that made this attachment carried under that exact key (case included), a `String`; `""` when it carried none, and for an attachment that does not come from a notice. In a backtest or a sweep, the value of that key in the request's `attachContext`, and `""` without one |
| `$context.hasData("signal.score")` | whether the notice (in a backtest or a sweep, the `attachContext`) carried that key |
| `$context.getDataCount()`, `$context.getDataKey(i)` | how many entries the notice (or the `attachContext`) carried, and the `i`th key, in ascending order of its characters (upper case before lower case) |

The `data` is what the provider of a [signal channel](signals.md) put in the notice that attached the source: values that are
read as text, also a number or a boolean (see [What the strategy reads from a notice](signals.md#what-the-strategy-reads-from-a-notice)). A strategy that
reads a score the provider sends, enters only the sources that pass its threshold, sizes the entry by the score, and leaves
on a target or a stop:

```
strategy "Score gate" kline

param minScore      = 60  "Lowest signal.score worth entering"
param minSizePct    = 2   "Entry size at the lowest score that enters, percent of the funds"
param maxSizePct    = 10  "Entry size at a score of 100, percent of the funds"
param takeProfitPct = 5   "Gain over the entry that sells and detaches (percent)"
param stopLossPct   = 3   "Loss under the entry that sells and detaches (percent)"

// The notice's data reaches the strategy here. The score is kept per instrument in the global store
// as an integer; a notice without a readable score keeps -1, which never enters.
onAttach {
  if ($context.getInstrumentCount() == 0) return;
  int score = -1;
  try {
    score = (int) Double.parseDouble($context.getData("signal.score"));
  } catch (NumberFormatException notANumber) {
    // the provider sent text (or nothing) there: not a score
  }
  $globalStore.setState("score:" + $context.getInstrument(0), score);
}

onDetach {
  if ($context.getInstrumentCount() > 0) {
    $globalStore.clear("score:" + $context.getInstrument(0));
  }
}

// One-second window on the price: enters once, with a size that follows the score, and leaves on a target or a stop.
Main s1 {
  if (store.is("done")) return;
  int score = (Integer) $globalStore.getState("score:" + instrument.symbol(), -1);

  if (!store.is("long")) {
    if (score < minScore) return;
    double share = (Math.min(score, 100) - minScore) / Math.max(1.0, 100.0 - minScore);
    emitBuy(price, minSizePct + (maxSizePct - minSizePct) * share);
    store.set("long");
    store.setState("entry", price);
    return;
  }

  double gainPct = (price / (Double) store.getState("entry", 0.0) - 1.0) * 100.0;
  if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
    emitSell(price);
    store.unset("long");
    store.set("done");
    detach();
  }
}
```

For a `dex` source the attachment reads one instrument, the pair the pool's candles carry (`Rocco/WETH`), and `onAttach`
runs when the pool delivers its first candle, just before it ([The instrument of a pool](live.md#the-instrument-of-a-pool)).
Attached with `resolveInstrument: false`, `onAttach` runs at once and `$context.getInstrument(0)` is a stand-in,
`<address>/<exchange>:<segment>`; `onDetach` then carries the pair if the pool delivered one. Pair the two hooks by
`$context.getId()`, the same in both.

Compare with `"OWNER".equals($context.getReason())`, which reads the same whatever the value. As in `onCommand`, nothing
a window body has (`actual`, `$indicator`, `value(...)`, the ambient `store`) is in scope, because the attachment is
not one instrument already chosen for you; every `param` is readable and settable, `getStateStore("<symbol>")` reaches
an instrument's store, and the signal calls that take a symbol work. A signal emitted from either body while
`$context.isWarmingUp()` is true is dropped, like any signal about replayed time.

```
strategy "Pump watcher" kline

onAttach {
  if ($context.getInstrumentCount() > 0) {
    getStateStore($context.getInstrument(0)).set("watching");
  }
}

onDetach {
  if ("OWNER".equals($context.getReason()) && $context.getInstrumentCount() > 0) {
    getStateStore($context.getInstrument(0)).set("released");
  }
}
```

The strategy's memory (a `param` you changed, a `StateStore`) lasts while the run has at least one source attached; when
the last one is detached it is released, and the next attach starts clean. A backtest calls `onAttach` once before its
first event, with its own source (and the request's `attachContext`, if it sent one), and `onDetach` once after its last,
also when it ends before its data does (cancelled, out of time, failed, or because the strategy detached, which tells it
`"STRATEGY"`).

`onDetach` runs when a source is detached while the run goes on: by you, or by the platform, with the reason that says
why. It does **not** run when the run stops or fails: a stop is not a point in the run's data, so nothing a hook emitted
then could be tied to the events the run had read. To act before a run ends, closing its open positions for instance, send
it a command ([Handling a command](#handling-a-command)) and stop the run once the command has been applied.

### Notice data in a backtest or a sweep

A backtest has no notice, so the data comes from its request: `attachContext`, a map with the rules of a notice's
`data` (up to 32 entries, keys such as `risk.score`; a value sent as a number or a boolean is
[read as text](signals.md#the-values-of-data)). The strategy reads it in `onAttach`
through the same four accessors as live, `$context.getData`, `$context.hasData`, `$context.getDataCount` and
`$context.getDataKey`, and a sweep gives the same map to every run of its grid, at every offset and in every fold
([a backtest](backtest_execute.md#notice-data-in-a-backtest), [a sweep](backtest_sweep.md#notice-data-in-a-sweep)). Without
`attachContext` they answer `""`, `false` and `0`. The other fields of `$context` (`getId()`, `getExchange()`, the
instruments) are what a backtest gives them, with or without it.

A strategy that does not trade a source its provider scored as too risky reads `risk.score` and keeps it per instrument,
enters once, and leaves on a target or a stop. A score above `maxRisk` keeps it out. A request without `attachContext`, or with
a score that is missing or not a number, keeps `-1`, which does not gate, so the same strategy runs unchanged without the data:

```
strategy "Risk gate" kline

param maxRisk       = 70  "Highest risk.score the strategy trades"
param sizePct       = 5   "Entry size, percent of the funds"
param takeProfitPct = 5   "Gain over the entry that sells and detaches (percent)"
param stopLossPct   = 3   "Loss under the entry that sells and detaches (percent)"

// The request's attachContext reaches the strategy here, as a notice's data does live. The score is kept per
// instrument in the global store as an integer; a missing or unreadable score keeps -1, which does not gate.
onAttach {
  if ($context.getInstrumentCount() == 0) return;
  int risk = -1;
  try {
    risk = (int) Double.parseDouble($context.getData("risk.score"));
  } catch (NumberFormatException notANumber) {
    // no score, or text that is not one: the strategy is not gated
  }
  $globalStore.setState("risk:" + $context.getInstrument(0), risk);
}

onDetach {
  if ($context.getInstrumentCount() > 0) {
    $globalStore.clear("risk:" + $context.getInstrument(0));
  }
}

// One-second window on the price: enters once, unless the score is above maxRisk, and leaves on a target or a stop.
Main s1 {
  if (store.is("done")) return;
  int risk = (Integer) $globalStore.getState("risk:" + instrument.symbol(), -1);

  if (!store.is("long")) {
    if (risk > maxRisk) return;                // too risky: this run never enters
    emitBuy(price, sizePct);
    store.set("long");
    store.setState("entry", price);
    return;
  }

  double gainPct = (price / (Double) store.getState("entry", 0.0) - 1.0) * 100.0;
  if (gainPct >= takeProfitPct || gainPct <= -stopLossPct) {
    emitSell(price);
    store.unset("long");
    store.set("done");
    detach();
  }
}
```

Run it with `"attachContext": {"risk.score": "72"}` and it never enters; with `"risk.score": "40"`, or with no
`attachContext`, it trades. The same strategy in Java is under [Notice data in a backtest or a
sweep](strategy_coding.md#notice-data-in-a-backtest-or-a-sweep).

### A strategy that leaves a source

`detach();` asks the platform to detach a source, because the strategy has finished with it ([A strategy that leaves a
source](live.md#a-strategy-that-leaves-a-source)):

- in a **window** body it ends the source that reads the instrument the window is about;
- in `onAttach { }` it ends the attachment the hook is told of: `detach();` is the same as `detach($context);`;
- in `onDetach { }` it may be called and does nothing: the source is already going.

```
strategy "Quick look" kline

setup:
  window close m5 { emitInfo("seen", close); detach(); }
```

The request is applied before the next event and the strategy's `onDetach` is told `"STRATEGY"`. A backtest, or a sweep run, stops reading
there too and ends `Completed` with the results of what it read ([Backtests](backtest_execute.md#a-strategy-can-end-its-backtest-early)).

`detach` closes nothing and cancels nothing: the position the strategy holds, and the orders it has placed, are its own to deal with before it
leaves. A strategy that takes its profit and does not want to hear of the token again sells first and detaches after, in that order:

```
strategy "Take profit and leave"

param takeProfit = 1.25 "Price at which it sells and leaves"

setup:
  window price m1 {
    if (price >= takeProfit) {
      emitSell(price);
      detach();
    }
  }
```

A Java strategy overrides the same two methods of `Strategy` - see [Coding Java
strategies](strategy_coding.md#attaching-and-detaching-a-source).

## Sizing

A strategy says when and which way, and may say how much of the account an entry takes. `emitBuy(price)` and
`emitSell(price)` carry a price and nothing else, and then the size of each entry is a setting of the run,
`percentAmountToLock`: the share of the account's funds that an entry locks, in percent, above 0 and up to 100, and
never more than the balance that is free. Entries opened on one account lock the same share each: with `10` on an
account of 100, two open entries lock 10 each.

`emitBuy(price, sizePercent)` is the same call with a size of its own for that entry, in percent of the account's
funds, above 0 and up to 100 (a value outside that range is an error in the strategy). It wins over
`percentAmountToLock` for that entry, and it never locks more than the balance that is free:

```
emitBuy(price, 5);   // this entry takes 5% of the account's funds
```

`emitSell(price, sizePercent)` says how much of the open position that sell closes, in percent. It matters only in
multiple-long execution (`setExecutionMode(ExecutionMode.LONG_MULTI)`), where entries stack: each sell closes that
share of what is still open, so two sells of 50 close a half and then a half of the rest, three quarters in all. In
the default long execution a sell closes the position whatever size it carries.

Where you give it depends on the run: `baseConfig` for a [backtest](backtest_execute.md) or a
[sweep](backtest_sweep.md), the `paper` block for a [paper live run](live_paper.md). Left out, a backtest puts the
whole free balance into each entry (all-in) and a live run's paper account locks 10%. To see how a strategy behaves
at another size, run it again with another `percentAmountToLock`; the file does not change.

## Running it

A registered QTScript strategy is prepared, executed and swept like any other:
[`prepare`, `execute`](backtest_execute.md) and [`executeSweep`](backtest_sweep.md), with the
`strategyId` you got back. Sweep axes and `params` use the names of your `param` lines.

| `strategy …` | Prepare | Execute | Sweep |
|---|---|---|---|
| ticker (default) | yes | yes | yes |
| `kline` | yes | yes | yes |
| `funding` | yes | no | no |

See [Data sources](backtest_execute.md#data-sources) for the details, including why a `funding`
strategy can be registered and its data prepared but not run.

## When something is wrong

Errors are reported against **your** file, never the generated Java. Registering a source with a
mistake is a `400` whose message carries `Line N, Column M:` entries, for QTScript's own errors (an
unknown section, a bad period, a duplicate parameter, a malformed instrument pattern) and for Java
errors from inside a body.

**A `200` from `POST /strategy` means the source parsed and compiled, not that it will run.**
Registering does not set the strategy up, so what only shows when it does is found by
[`validate`](strategy.md#checking-it-actually-runs), which reports it against your file the same way. The
case to know is a window on an indicator that is not registered, `window nosuch m1 { ... }`: it
registers, and `validate` ends `failed` on the window's line, `QTScript line 4: unknown indicator
'nosuch'` (see [Which indicator a window is on](#which-indicator-a-window-is-on)). Call `validate`
before you run a strategy you have just written.

A failure while the strategy runs is recorded on the job the same way, on the line the body came
from:

```
QTScript line 6: Index 2 out of bounds for length 1
```

## The strategy id

`POST /strategy` returns the same `strategyId` for the same source. For QTScript the id comes from
the text, because indentation is part of the grammar: a byte-order mark, the style of line endings,
whitespace at the end of a line and blank lines before the first and after the last line are ignored;
anything else — a comment, the indentation, a blank line in between — gives a different id. (Java
strategies are more forgiving; see [Strategies](strategy.md#compiling-a-strategy).)

## What it does not do

By design, and each one is a reason to write the strategy in Java instead:

- **No `update()`.** Windows are the model; a strategy that has to see every tick belongs in Java.
- **No cross-instrument logic** — reading other instruments' indicators needs the full class.
- **No custom indicator classes**, no extra fields or methods beyond what the sections declare, and
  no multi-source strategies.
- **One class.** Anything that wants helper types is a Java strategy.

Switching is never a dead end: a `.qtscript` file is a Java class with the ceremony left out.

## Going further

The maintained **`qtsurfer-qtscript-strategy`** skill has the full language reference — every section,
the instrument filter in detail, reserved names, and more examples — and works with agents that read
skills:

```bash
npx skills add QTSurfer/strategy-skills --skill qtsurfer-qtscript-strategy
```

The bodies are written against the strategy API documented in the
[`qtsurfer-java-strategy`](https://github.com/QTSurfer/strategy-skills) skill and in
[Coding Java strategies](strategy_coding.md).

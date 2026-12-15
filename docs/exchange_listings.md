# Exchange listings — what happens to an exchange's instruments

Follow the instruments of an exchange as they appear and change: a new pair listed, opened for trading, halted, trading
again, removed. The events come in one line, newest first, and your plan decides how old an event has to be before you
see it.

| Method | Path | What it returns |
|---|---|---|
| `GET` | `/listings/{exchangeId}` | The events of an exchange, newest first, held back by your plan's delay |

The route is for accounts with an API key, with the `exchanges:read` scope, and the answer is the same for every client
of a plan: nothing in it depends on who asks but the plan.

## The events

Each event is one thing the platform saw happen to one instrument.

| `kind` | What it says |
|---|---|
| `listed` | The instrument was first seen in the exchange's list. It may not trade yet |
| `trading` | The instrument was first seen open for trading. `precisionMs` says how far from `atMs` it may have opened (see the fields) |
| `halted` | It stopped trading |
| `resumed` | It trades again |
| `removed` | It is no longer in the exchange's list |

An instrument that is already open the first time it is seen has a `listed` and a `trading` event at the same moment.

| Field | Notes |
|---|---|
| `exchange`, `segment`, `symbol` | where it is. `symbol` is the one the exchange gives the instrument, as it reports it (`ANTBUSDT`); `segment` is `spot` or `futures` |
| `base`, `quote` | the two assets of the pair |
| `kind` | one of the kinds above |
| `atMs` | when the platform saw it, in epoch milliseconds. It is never the exchange's own time. A `historical` event has no sighting: its `atMs` is the open time of the instrument's first candle |
| `precisionMs` | how far from `atMs` it may really have happened. A `detected` event may have happened up to this much **earlier**. A `historical` one may have happened up to this much **later**: the first trade can fall anywhere inside the first candle. Absent when not known |
| `newBase` | on `listed` and `trading`: whether no other instrument of the base asset had been listed before. Absent when not known |
| `origin` | `detected` when the platform saw it happen, `historical` when it was taken from the exchange's past and has no sighting of its own |

## The delay of your plan

An event is in the answer once its time is at least your plan's delay behind the clock. Until then it is in no page and
in no count: the answer has no total, and nothing in it hints at an event it does not show.

The delay depends on your plan and may change, so read it instead of assuming it: it is `listingDelaySeconds` in
[`GET /account`](account.md), and every answer repeats it as `delaySeconds` next to `visibleUntilMs`, the last moment an
event may have to be in that answer. A plan with no delay (`0`) sees an event at once.

## Reading the line

```
GET /v1/listings/binance?kind=trading&limit=20
```

| Parameter | Notes |
|---|---|
| `segment` | `spot` or `futures`. Omitted, every segment |
| `kind` | one or more kinds, comma-separated. Omitted, every kind |
| `symbol` | one instrument, matched exactly |
| `sinceMs` | only events at or after this moment (epoch ms), inclusive |
| `limit` | page size, 1 to 200, 50 by default |
| `cursor` | the cursor of the previous page's `_links.next` |

```json
{
  "events": [
    {
      "exchange": "binance",
      "segment": "spot",
      "symbol": "ANTBUSDT",
      "base": "ANTB",
      "quote": "USDT",
      "kind": "trading",
      "atMs": 1795111200000,
      "precisionMs": 1000,
      "newBase": true,
      "origin": "detected"
    }
  ],
  "delaySeconds": 3600,
  "visibleUntilMs": 1795111300000,
  "_links": {
    "next": { "href": "/v1/listings/binance?limit=20&cursor=MTc5NTEwNzYwMDAwMHxzcG90fEFOVEJVU0RUfGxpc3RlZA&kind=trading" }
  }
}
```

`_links.next` is present only when there is another page, and it carries the cursor and every filter of the request, so
following it is enough. A cursor that is not one this route gave is refused with `400`, and so is an exchange the
platform does not carry.

### Following an exchange

An event is recorded a little after it happens, and the platform may add events from an exchange's past, so a new event
can carry a time older than the newest one you hold. Ask again from time to time with `sinceMs` a few minutes before the
`atMs` of your newest event, and skip what you already have: an event is the same `exchange`, `segment`, `symbol`, `kind`
and `atMs`.

Keep a pause of your own between reads: an empty answer is not a reason to ask again at once.

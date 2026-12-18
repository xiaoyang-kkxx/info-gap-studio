# Data sync architecture

## Goal

The dashboard must agree with the apps on the user's phone. "Close enough"
fails: a funding rate that differs in the third decimal reads as broken.
So every displayed figure is pulled from the same public source the
corresponding app displays, and labelled with source + timestamp.

## Source map

| Figure | Source (public) | Cadence | Cross-check |
|---|---|---|---|
| Spot price / 24h change | OKX public ticker | 1 min | OKX app |
| Perpetual funding rate | OKX public funding | 1 min | OKX / CoinGlass |
| Open interest | OKX public OI | 5 min | CoinGlass |
| Liquidations (long/short) | Public liquidation streams / aggregates | 5 min | CoinGlass |
| RSI / MA | Computed locally from OKX candles | per candle | TradingView (same exchange feed) |
| Cross-check price | Bitget public ticker | 1 min | Bitget app |

Rules:

- **One primary source per figure.** Never blend two exchanges into one
  number; show the second source as a labelled cross-check instead.
- **Indicators computed from the same candles the chart shows.** An RSI
  from a different feed than the visible K-line will disagree at the edges.
- **Timestamp = source data time, not fetch time.** The label answers
  "how old is this number", not "when did we last poll".

## Refresh design

- Single-flight refresh: a run that finds fresher data than its interval
  returns without writing.
- Payload + source + timestamp commit together; an interrupted run leaves
  either the whole new snapshot or the whole old one.
- On source failure: keep the last good snapshot, mark its age, never
  blank the screen.
- Interval at least twice the slowest run duration; fast figures (price)
  and slow aggregates (liquidations) ride separate cadences.

## Presentation contract

- Big numbers, colour for direction, one plain-language conclusion per
  card ("多头爆仓占优，短线偏空" beats a table of liquidation buckets).
- Hero number first; supporting detail below the fold.
- Every figure carries `source · HH:MM:SS` in small type.

## Hard limits

- Public endpoints only. No exchange logins, no API keys, no order paths.
- Display and education only — no trade execution, no signals sold as advice.

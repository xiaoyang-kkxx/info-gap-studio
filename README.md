# Info Gap Studio （信息差工作室）

A real-time crypto "information gap" dashboard built with [Muse](https://muse.ai): a 3D signal-tower hall where an on-duty officer reads the market in plain language — big numbers, colour, and one clear conclusion instead of a pile of raw data.

> 一个用 Muse 搭的加密信息差工作室：3D 信号塔大厅，乌萨奇值班汇报。核心要求只有一条——数据必须和你手机里 CoinGlass、Binance、OKX、Bitget、TradingView、X 上看到的一致：同一公开数据源、同一口径，带来源和数据时间戳，随时能对账。

## The same-source rule

Most dashboards fail one test: the number on screen doesn't match the number in the app you actually trade with. This studio is built around fixing that:

- **Same public sources the apps display** — exchange public market data (OKX, Bitget), derivatives aggregates (open interest, liquidations, funding), locally computed indicators (RSI etc. from the same candles).
- **Every figure stamped** with source + data timestamp, so any number can be cross-checked against the app in seconds.
- **No account access, ever** — public endpoints only. No logins, no API keys.
- **Plain-language layer on top** — BTC move, long/short liquidation skew, funding rate, RSI, distilled into one sentence a non-trader can act on.

## What's inside

- `companion/ccxt_market.py` — minimal [CCXT](https://github.com/ccxt/ccxt) example pulling same-source tickers + funding rates from OKX/Bitget public APIs.
- `docs/data-sync-architecture.md` — the sync design: sources, cadences, staleness rules, and the presentation contract (big numbers + colour + one conclusion).

## Presentation contract

1. 3D hall first screen, officer visibly on duty and reporting first.
2. One hero number per screen; colour carries direction (green up / red down).
3. Every card ends in a plain-language conclusion — never a raw data dump.
4. Stale data is labelled with its age; a failed source never blanks the screen.

## Try Muse

Built and operated by a Muse personal agent. New Muse users who redeem an invite code within 48 hours of signup receive bonus tokens — invite code: **G17I3T** (muse.ai/join).

## Disclaimer

Market data display and education only. Not investment advice.

## License

MIT — see [LICENSE](LICENSE).

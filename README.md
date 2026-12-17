# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T11:40:05.000132+00:00 · 101504 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.97 (-25.03%)

Closed trades 348, win rate 39.1%, fees £8.76, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 10395 decisions in 2079 calls, $0.1448 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T11:40 | 3 / 1 / 1 | cash |  |
| Breezy | 2026-12-17T11:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-17T11:40 | 3 / 2 / 0 | ETH-USD 60% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.54 | 14.54 | 0 | — | 4.84 | 1.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.16 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.89 | 3.30 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.03 | -0.97 | 0 | — | -5.46 | -1.24 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.94 | -2.06 | 0 | — | -1.44 | -0.14 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 95.43 | -4.57 | 85 | 44.7 | -2.64 | -0.24 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 95.43 | -4.57 | 35 | 25.7 | -0.41 | -0.27 | -4.14 | 22 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.60 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.76 | -6.25 | 0 | — | -9.89 | -2.39 | -11.08 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 90.87 | -9.13 | 223 | 31.8 | -6.55 | -5.04 | -7.86 | 45 |
| 14 | Agent (rotation) | meta | 90.35 | -9.65 | 349 | 32.1 | -12.68 | -2.54 | -12.98 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.88 | -10.12 | 0 | — | -11.36 | -2.27 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.52 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.29 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.07 | -14.93 | 619 | 35.2 | -5.36 | -1.55 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.83 | -15.17 | 135 | 22.2 | -10.40 | -7.72 | -10.55 | 23 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.21 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.54 | -19.46 | 101 | 19.8 | -15.21 | -4.85 | -16.19 | 65 |
| 23 | Agent (aggressive) | meta | 79.26 | -20.74 | 160 | 40.6 | -5.52 | -1.50 | -11.73 | 92 |
| 24 | Daily: Bullish score | daily | 79.24 | -20.76 | 27 | 22.2 | -14.97 | -3.77 | -15.43 | 18 |
| 25 | Agent | meta | 74.97 | -25.03 | 348 | 39.1 | -19.37 | -4.06 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.77 | -24.36 | 136 |
| 27 | Opening range 15m | breakout | 74.28 | -25.72 | 808 | 32.8 | -16.15 | -4.42 | -18.79 | 639 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.45 | -26.55 | 3 | 0.0 | -15.71 | -1.67 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 73.04 | -26.96 | 293 | 39.6 | -12.63 | -6.36 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 71.95 | -28.05 | 239 | 33.9 | -19.33 | -8.40 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 69.64 | -30.36 | 288 | 28.8 | -30.46 | -6.40 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.52 | -31.48 | 182 | 24.7 | -31.15 | -6.98 | -32.57 | 137 |
| 33 | Donchian 55/20 · 1h | breakout | 68.00 | -32.00 | 120 | 13.3 | -32.00 | -8.27 | -32.84 | 82 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.34 | -7.07 | -27.43 | 92 |
| 35 | ADX DI cross · 1h | trend | 65.13 | -34.87 | 345 | 20.3 | -41.14 | -7.10 | -42.98 | 292 |
| 36 | Daily: Momentum burst | daily | 64.73 | -35.27 | 40 | 15.0 | -37.01 | -4.97 | -37.69 | 31 |
| 37 | Max aggression: 1-day momentum | meta | 62.32 | -37.68 | 45 | 28.9 | -56.82 | -3.31 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 61.91 | -38.09 | 274 | 21.5 | -34.31 | -5.79 | -37.87 | 193 |
| 39 | Bollinger breakout · 1h | breakout | 61.39 | -38.61 | 266 | 24.8 | -35.63 | -8.61 | -37.53 | 192 |
| 40 | MACD zero-line · 1h | trend | 60.76 | -39.24 | 246 | 21.5 | -28.41 | -6.44 | -30.05 | 175 |
| 41 | Max aggression: 5-day momentum | meta | 59.60 | -40.40 | 36 | 33.3 | -66.76 | -3.51 | -70.70 | 24 |
| 42 | Stochastic reversion · 1h | reversion | 59.33 | -40.67 | 582 | 36.4 | -39.66 | -4.20 | -41.96 | 443 |
| 43 | RSI momentum · 1h | momentum | 59.05 | -40.95 | 252 | 16.7 | -38.52 | -7.55 | -40.03 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 58.96 | -41.04 | 172 | 9.9 | -37.67 | -8.75 | -38.00 | 112 |
| 45 | Donchian 20/10 · 1h | breakout | 58.92 | -41.08 | 237 | 19.4 | -36.67 | -7.04 | -38.87 | 180 |
| 46 | Hold BTC | benchmark | 58.70 | -41.30 | 7 | 14.3 | -44.57 | -4.94 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.48 | -44.52 | 226 | 13.7 | -40.24 | -8.15 | -40.45 | 147 |
| 48 | Heikin-Ashi · 1h | trend | 55.39 | -44.61 | 734 | 24.4 | -43.93 | -7.54 | -45.00 | 615 |
| 49 | OBV trend · 1h | momentum | 53.98 | -46.02 | 439 | 18.9 | -45.87 | -9.68 | -45.92 | 206 |
| 50 | ROC + volume · 1h | momentum | 53.64 | -46.36 | 582 | 26.6 | -42.86 | -7.76 | -44.35 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.08 | -46.92 | 383 | 13.3 | -40.95 | -8.05 | -42.53 | 281 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.14 | -9.91 | -62.38 | 675 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.66 | -9.18 | -57.02 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.04 | -35.35 | -99.07 | 5435 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.00 | -25.52 | -84.05 | 1375 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.56 | -35.18 | -92.91 | 2258 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.69 | -24.26 | -90.30 | 1820 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.11 | -27.93 | -89.58 | 2126 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.64 | -22.48 | -84.31 | 1719 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.63 | -38.43 | -97.73 | 3284 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.82 | -37.99 | -95.93 | 3178 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.17 | -31.13 | -92.18 | 2116 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.44 | -26.73 | -79.25 | 1469 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -50.16 | -99.74 | 6209 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -52.78 | -8.09 | -54.59 | 500 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.79 | -28.46 | -92.14 | 2374 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.06 | -31.83 | -93.06 | 2920 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.85 | -99.77 | 5826 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.10 | -34.65 | -92.24 | 2108 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.13 | -20.92 | -52.21 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.78 | -23.51 | -82.89 | 1794 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.73 | -11.77 | -62.71 | 1164 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.58 | -43.24 | -96.61 | 3024 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -39.25 | -4.06 | -41.38 | 225 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.16 | -6.86 | -48.15 | 494 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -49.98 | -99.19 | 5037 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.94 | -20.74 | -70.02 | 1207 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.11 | -35.96 | -94.15 | 2605 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.22 | -4.70 | -42.17 | 434 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.78 | -4.76 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.11 | -27.31 | -82.49 | 1538 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -54.65 | -99.75 | 6305 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.79 | -28.38 | -92.90 | 2504 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.01 | -22.09 | -87.17 | 2001 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.68 | -28.60 | -91.93 | 2115 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -44.74 | -98.38 | 3994 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.65 | -38.81 | -90.94 | 2212 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.82 | -27.50 | -66.89 | 785 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.33 | -17.52 | -66.82 | 1063 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.97 | -16.52 | -87.32 | 1870 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -42.61 | -98.29 | 4359 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -94.63 | -99.92 | 7869 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.48 | -5.35 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.65 | -5.63 | -45.78 | 295 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T11:01 | Keltner breakout · 1h | buy | SOL-USD | 3.42 | — | rebalance up |
| 2026-12-17T11:01 | Keltner breakout · 1h | sell | DOGE-USD | 3.42 | -0.00 | rebalance down |
| 2026-12-17T11:00 | Keltner breakout · 1h | buy | SOL-USD | 6.58 | — | entry signal |
| 2026-12-17T11:00 | Keltner breakout · 1h | buy | ETH-USD | 13.69 | — | entry signal |
| 2026-12-17T11:00 | Keltner breakout · 1h | sell | XRP-USD | 3.50 | 0.01 | rebalance down |
| 2026-12-17T11:00 | Donchian 55/20 · 1h | buy | XRP-USD | 6.07 | — | entry signal |
| 2026-12-17T11:00 | Donchian 55/20 · 1h | buy | SOL-USD | 13.60 | — | entry signal |
| 2026-12-17T11:00 | Donchian 55/20 · 1h | buy | ETH-USD | 13.60 | — | entry signal |
| 2026-12-17T07:00 | Keltner breakout · 1h | buy | XRP-USD | 17.08 | — | entry signal |
| 2026-12-17T07:00 | Keltner breakout · 1h | buy | DOGE-USD | 17.08 | — | entry signal |
| 2026-12-17T06:00 | MACD zero-line · 1h | buy | DOGE-USD | 4.50 | — | rebalance up |
| 2026-12-17T06:00 | MACD zero-line · 1h | sell | BTC-USD | 4.50 | -0.03 | rebalance down |
| 2026-12-17T04:00 | MACD zero-line · 1h | buy | DOGE-USD | 2.66 | — | entry signal |
| 2026-12-17T04:00 | MACD zero-line · 1h | buy | BTC-USD | 12.13 | — | entry signal |
| 2026-12-17T02:00 | Stochastic reversion · 1h | sell | XRP-USD | 3.15 | 0.03 | exit signal |
| 2026-12-17T02:00 | Stochastic reversion · 1h | sell | SOL-USD | 3.17 | 0.05 | exit signal |
| 2026-12-17T02:00 | Bollinger breakout · 1h | buy | DOGE-USD | 2.81 | — | entry signal |
| 2026-12-17T02:00 | Bollinger breakout · 1h | buy | BTC-USD | 12.26 | — | entry signal |
| 2026-12-17T01:00 | Stochastic reversion · 1h | sell | ETH-USD | 2.67 | 0.09 | exit signal |
| 2026-12-17T01:00 | Stochastic reversion · 1h | sell | BTC-USD | 2.84 | 0.08 | exit signal |
| 2026-12-16T23:00 | Stochastic reversion · 1h | sell | DOGE-USD | 2.81 | 0.05 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | XRP-USD | 18.47 | 0.14 | exit signal |
| 2026-12-16T23:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.48 | 0.09 | exit signal |
| 2026-12-16T21:00 | VWAP reversion · 1h | sell | ETH-USD | 18.64 | 0.42 | exit signal |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | TECL | 22.78 | 0.32 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | SOXL | 23.16 | 0.70 | target is flat |
| 2026-12-16T20:55 | Day trade: Stocks in Play ORB | sell | BITX | 22.49 | -0.01 | target is flat |
| 2026-12-16T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | TQQQ | 88.23 | -0.20 | target is flat |
| 2026-12-16T20:55 | Agent (aggressive) | sell | SQQQ | 79.26 | -0.85 | selected signal exited |
| 2026-12-16T20:55 | Agent | sell | SQQQ | 29.80 | -0.35 | selected signal exited |
| 2026-12-16T20:55 | Opening range 30m | sell | UPRO | 12.28 | 0.23 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | TNA | 11.57 | 0.11 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | SPY | 12.15 | 0.07 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | MSFT | 12.16 | -0.02 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | LABU | 12.29 | 0.21 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | IWM | 12.12 | 0.03 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 30m | sell | GOOGL | 12.20 | 0.10 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | UPRO | 8.36 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | TNA | 10.58 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | SPY | 8.27 | 0.05 | end-of-day flatten |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 11:40:05.000132+00:00 -> 2026-12-17 11:50:05.000132+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

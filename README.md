# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T09:40:05.000126+00:00 · 101384 ticks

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

Today: 8595 decisions in 1719 calls, $0.1197 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T09:40 | 1 / 3 / 1 | cash |  |
| Breezy | 2026-12-17T09:40 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-17T09:40 | 4 / 1 / 0 | ETH-USD 64% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.58 | 14.58 | 0 | — | 4.84 | 1.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 11.26 | 2.16 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 102.44 | 2.44 | 36 | 52.8 | -2.94 | -0.23 | -20.83 | 25 |
| 4 | Gap and go | momentum | 101.50 | 1.50 | 280 | 32.5 | 10.89 | 3.30 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.06 | -0.94 | 0 | — | -5.46 | -1.24 | -10.18 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.97 | -2.03 | 0 | — | -1.44 | -0.14 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 95.46 | -4.54 | 85 | 44.7 | -2.64 | -0.24 | -13.58 | 67 |
| 10 | Three white soldiers · 1h | momentum | 95.44 | -4.56 | 35 | 25.7 | -0.41 | -0.27 | -4.14 | 22 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.77 | -2.60 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.78 | -6.22 | 0 | — | -9.89 | -2.39 | -11.08 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 90.87 | -9.13 | 223 | 31.8 | -6.55 | -5.04 | -7.86 | 45 |
| 14 | Agent (rotation) | meta | 90.37 | -9.63 | 349 | 32.1 | -12.68 | -2.54 | -12.98 | 212 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.91 | -10.09 | 0 | — | -11.36 | -2.27 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.52 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.29 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -8.13 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.07 | -14.93 | 619 | 35.2 | -5.36 | -1.55 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 84.83 | -15.17 | 135 | 22.2 | -10.40 | -7.72 | -10.55 | 23 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -17.21 | -1.21 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.55 | -19.45 | 101 | 19.8 | -15.21 | -4.85 | -16.19 | 65 |
| 23 | Agent (aggressive) | meta | 79.26 | -20.74 | 160 | 40.6 | -5.52 | -1.50 | -11.73 | 92 |
| 24 | Daily: Bullish score | daily | 79.25 | -20.75 | 27 | 22.2 | -14.97 | -3.77 | -15.43 | 18 |
| 25 | Agent | meta | 74.97 | -25.03 | 348 | 39.1 | -19.37 | -4.06 | -23.45 | 214 |
| 26 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.77 | -24.36 | 136 |
| 27 | Opening range 15m | breakout | 74.28 | -25.72 | 808 | 32.8 | -16.15 | -4.42 | -18.79 | 639 |
| 28 | Copy: Cathie Wood (ARKK) | copy | 73.47 | -26.53 | 3 | 0.0 | -15.71 | -1.67 | -27.46 | 1 |
| 29 | Connors RSI(2) · 1h | reversion | 73.04 | -26.96 | 293 | 39.6 | -12.63 | -6.36 | -13.91 | 70 |
| 30 | Volume breakout · 1h | breakout | 71.96 | -28.04 | 239 | 33.9 | -19.33 | -8.40 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 69.65 | -30.35 | 288 | 28.8 | -30.46 | -6.40 | -33.64 | 194 |
| 32 | Keltner breakout · 1h | breakout | 68.30 | -31.70 | 182 | 24.7 | -31.39 | -7.06 | -32.57 | 135 |
| 33 | Donchian 55/20 · 1h | breakout | 68.00 | -32.00 | 120 | 13.3 | -32.00 | -8.27 | -32.84 | 79 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.34 | -7.07 | -27.43 | 92 |
| 35 | ADX DI cross · 1h | trend | 65.15 | -34.85 | 345 | 20.3 | -41.18 | -7.13 | -42.98 | 290 |
| 36 | Daily: Momentum burst | daily | 64.73 | -35.27 | 40 | 15.0 | -37.01 | -4.97 | -37.69 | 31 |
| 37 | Max aggression: 1-day momentum | meta | 62.32 | -37.68 | 45 | 28.9 | -56.82 | -3.31 | -61.17 | 35 |
| 38 | Supertrend · 1h | trend | 61.93 | -38.07 | 274 | 21.5 | -34.71 | -5.90 | -37.87 | 193 |
| 39 | Bollinger breakout · 1h | breakout | 61.19 | -38.81 | 266 | 24.8 | -35.98 | -8.75 | -37.53 | 192 |
| 40 | MACD zero-line · 1h | trend | 60.60 | -39.40 | 246 | 21.5 | -28.91 | -6.62 | -30.05 | 175 |
| 41 | Max aggression: 5-day momentum | meta | 59.60 | -40.40 | 36 | 33.3 | -66.76 | -3.51 | -70.70 | 24 |
| 42 | Stochastic reversion · 1h | reversion | 59.34 | -40.66 | 582 | 36.4 | -39.66 | -4.20 | -41.96 | 443 |
| 43 | RSI momentum · 1h | momentum | 59.07 | -40.93 | 252 | 16.7 | -39.09 | -7.73 | -40.03 | 182 |
| 44 | EMA 20/50 cross · 1h | trend | 58.97 | -41.03 | 172 | 9.9 | -37.70 | -8.75 | -38.08 | 112 |
| 45 | Donchian 20/10 · 1h | breakout | 58.94 | -41.06 | 237 | 19.4 | -36.98 | -7.14 | -38.87 | 179 |
| 46 | Hold BTC | benchmark | 57.77 | -42.23 | 7 | 14.3 | -45.41 | -5.13 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.50 | -44.50 | 226 | 13.7 | -40.47 | -8.20 | -40.68 | 148 |
| 48 | Heikin-Ashi · 1h | trend | 55.40 | -44.60 | 734 | 24.4 | -44.41 | -7.65 | -45.34 | 618 |
| 49 | OBV trend · 1h | momentum | 53.99 | -46.01 | 439 | 18.9 | -45.81 | -9.70 | -45.81 | 206 |
| 50 | ROC + volume · 1h | momentum | 53.66 | -46.34 | 582 | 26.6 | -42.86 | -7.76 | -44.35 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.10 | -46.91 | 383 | 13.3 | -41.44 | -8.22 | -42.66 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.51 | -9.75 | -61.77 | 668 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.62 | -9.17 | -56.99 | 595 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.06 | -36.28 | -99.09 | 5441 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.25 | -26.52 | -84.13 | 1376 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.65 | -36.08 | -92.94 | 2257 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.70 | -24.55 | -90.24 | 1816 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.29 | -28.69 | -89.66 | 2127 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.77 | -22.77 | -84.31 | 1718 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.64 | -38.92 | -97.73 | 3281 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -38.47 | -95.92 | 3175 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.15 | -30.94 | -92.15 | 2110 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.44 | -26.68 | -79.31 | 1466 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -50.31 | -99.75 | 6212 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.69 | -8.32 | -55.25 | 505 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.89 | -29.06 | -92.16 | 2374 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.04 | -31.77 | -93.05 | 2918 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -56.15 | -99.78 | 5824 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.15 | -35.03 | -92.25 | 2107 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.13 | -20.92 | -52.21 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.95 | -23.72 | -83.12 | 1794 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.94 | -11.85 | -62.83 | 1165 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.60 | -43.64 | -96.60 | 3023 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.80 | -4.71 | -39.95 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.14 | -6.85 | -48.15 | 494 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -50.29 | -99.19 | 5039 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.79 | -20.59 | -70.02 | 1204 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.09 | -35.76 | -94.16 | 2600 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.22 | -4.70 | -42.17 | 434 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.78 | -4.76 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.01 | -26.99 | -82.49 | 1533 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -55.08 | -99.76 | 6308 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.87 | -28.51 | -92.97 | 2508 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.98 | -22.09 | -87.15 | 2002 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.71 | -28.64 | -91.95 | 2116 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -44.92 | -98.39 | 3996 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.68 | -39.41 | -90.92 | 2210 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.59 | -27.22 | -66.59 | 781 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.51 | -17.84 | -66.82 | 1061 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.92 | -16.49 | -87.29 | 1864 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -42.86 | -98.31 | 4361 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.54 | -99.92 | 7865 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -37.48 | -5.35 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.86 | -5.12 | -45.78 | 284 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-16T20:55 | Opening range 15m | sell | MSFT | 8.18 | -0.05 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | LABU | 8.28 | 0.16 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | IWM | 10.60 | 0.04 | end-of-day flatten |
| 2026-12-16T20:55 | Opening range 15m | sell | GOOGL | 8.32 | 0.07 | end-of-day flatten |
| 2026-12-16T20:35 | Opening range 30m | buy | MSFT | 10.21 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 30m | sell | AAPL | 10.51 | -0.04 | stop-loss |
| 2026-12-16T20:35 | Opening range 15m | buy | TNA | 4.66 | — | rebalance up |
| 2026-12-16T20:35 | Opening range 15m | sell | AAPL | 8.18 | -0.05 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 09:40:05.000126+00:00 -> 2026-12-17 09:50:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

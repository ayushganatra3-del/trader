# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-19T22:51:05.000131+00:00 · 105011 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 356, win rate 39.9%, fees £8.89, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, BHVN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 20340 decisions in 4068 calls, $0.2817 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-19T22:51 | 2 / 3 / 0 | DOGE-USD 14% |  |
| Breezy | 2026-12-19T22:51 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-19T22:51 | 3 / 2 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.36 | +15.72% | 9 |
| RSI(14) reversion | ETHU | 3.34 | +11.57% | 6 |
| RSI(14) reversion | BITX | 2.36 | +8.40% | 6 |
| CCI reversion | ETHU | 1.93 | +7.43% | 15 |
| Opening range 15m | GOOGL | 1.93 | +3.26% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.65 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 13.85 | 4.00 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.27 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 7.13 | 1.78 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 10.18 | 1.67 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.12 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.46 | -3.54 | 382 | 36.1 | 2.23 | 0.64 | -9.49 | 239 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.34 | -0.10 | -7.18 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.26 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.76 | -10.11 | 517 |
| 20 | Trend pullback · 1h | trend | 85.37 | -14.63 | 137 | 22.6 | -9.29 | -6.22 | -9.98 | 28 |
| 21 | Squeeze breakout · 1h | breakout | 85.36 | -14.64 | 103 | 20.4 | -6.82 | -1.86 | -13.12 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.55 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.38 | -15.90 | 19 |
| 26 | Parabolic SAR · 1h | trend | 76.67 | -23.33 | 296 | 29.4 | -24.77 | -4.08 | -32.94 | 192 |
| 27 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.42 | -18.79 | 675 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.24 | -4.05 | -23.53 | 213 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -15.31 | -6.18 | -18.16 | 65 |
| 31 | Keltner breakout · 1h | breakout | 72.31 | -27.69 | 191 | 25.7 | -22.58 | -4.60 | -29.36 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 71.15 | -28.86 | 301 | 40.2 | -14.01 | -6.83 | -14.48 | 77 |
| 33 | ADX DI cross · 1h | trend | 70.82 | -29.18 | 354 | 20.9 | -35.20 | -5.56 | -40.73 | 307 |
| 34 | Donchian 55/20 · 1h | breakout | 70.38 | -29.62 | 124 | 12.9 | -27.56 | -6.86 | -31.68 | 91 |
| 35 | Ichimoku · 1h | trend | 70.07 | -29.93 | 145 | 14.5 | -19.13 | -4.83 | -23.10 | 88 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.50 | -4.10 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 275 | 26.2 | -27.11 | -5.13 | -35.19 | 202 |
| 38 | MACD zero-line · 1h | trend | 67.81 | -32.19 | 253 | 23.3 | -22.41 | -4.12 | -29.64 | 187 |
| 39 | Supertrend · 1h | trend | 67.15 | -32.85 | 280 | 22.1 | -31.71 | -4.98 | -38.01 | 214 |
| 40 | RSI momentum · 1h | momentum | 66.06 | -33.94 | 258 | 17.1 | -34.49 | -6.07 | -41.62 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 65.38 | -34.62 | 245 | 20.0 | -30.81 | -5.37 | -36.57 | 186 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -40.00 | -1.46 | -57.01 | 35 |
| 43 | EMA 20/50 cross · 1h | trend | 63.53 | -36.47 | 175 | 10.3 | -25.98 | -5.94 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.30 | -37.70 | 600 | 38.3 | -34.69 | -3.40 | -40.60 | 438 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 61.24 | -38.76 | 754 | 25.6 | -36.80 | -5.35 | -42.91 | 617 |
| 47 | Hold BTC | benchmark | 60.64 | -39.36 | 7 | 14.3 | -42.65 | -4.63 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 59.91 | -40.09 | 231 | 14.7 | -31.58 | -6.49 | -37.55 | 161 |
| 49 | ROC + volume · 1h | momentum | 59.73 | -40.27 | 608 | 28.5 | -34.55 | -5.31 | -42.07 | 327 |
| 50 | OBV trend · 1h | momentum | 57.84 | -42.16 | 450 | 19.3 | -42.40 | -8.32 | -46.71 | 214 |
| 51 | EMA 9/21 cross · 1h | trend | 57.52 | -42.48 | 391 | 13.8 | -32.71 | -5.74 | -38.92 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.10 | -8.05 | -60.74 | 648 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.39 | -8.14 | -57.57 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -34.42 | -98.94 | 5434 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.30 | -25.04 | -83.27 | 1356 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.44 | -37.07 | -92.45 | 2286 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -24.41 | -89.71 | 1823 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.07 | -28.44 | -89.28 | 2161 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.87 | -21.81 | -83.36 | 1783 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.48 | -38.97 | -97.50 | 3311 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -40.54 | -95.85 | 3255 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.93 | -31.26 | -91.96 | 2167 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.30 | -27.49 | -78.37 | 1529 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.33 | -99.71 | 6125 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.72 | -6.55 | -54.68 | 494 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.63 | -28.64 | -91.77 | 2440 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.31 | -32.03 | -93.31 | 3004 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.78 | -99.77 | 5845 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -36.38 | -92.21 | 2113 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.85 | -21.11 | -51.99 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.83 | -25.21 | -83.88 | 1881 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.34 | -8.96 | -60.09 | 1136 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.42 | -45.90 | -96.42 | 3110 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.57 | -3.41 | -41.22 | 241 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.50 | -5.07 | -48.15 | 483 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.10 | -50.03 | -99.11 | 4993 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.75 | -20.68 | -69.78 | 1238 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.16 | -37.43 | -94.17 | 2675 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.82 | -3.88 | -41.29 | 420 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.72 | -29.55 | -82.74 | 1589 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -54.70 | -99.72 | 6287 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.23 | -27.55 | -92.32 | 2479 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.05 | -21.65 | -86.23 | 1950 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.60 | -26.73 | -90.72 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.28 | -45.25 | -98.28 | 3975 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.59 | -41.29 | -90.60 | 2247 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.23 | -28.86 | -68.23 | 822 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.33 | -16.61 | -65.78 | 1108 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.27 | -16.08 | -86.56 | 1776 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.18 | -43.68 | -98.18 | 4325 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -97.72 | -99.91 | 7967 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.17 | -4.21 | -42.93 | 197 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.98 | -5.07 | -44.98 | 267 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | XRP-USD | 6.07 | 0.00 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | SOL-USD | 11.89 | 0.06 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | ETH-USD | 11.89 | 0.06 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 11.85 | 0.02 | exit signal |
| 2026-12-19T22:00 | Connors RSI(2) · 1h | sell | BTC-USD | 11.85 | 0.02 | exit signal |
| 2026-12-19T22:00 | Trend pullback · 1h | buy | XRP-USD | 21.26 | — | entry signal |
| 2026-12-19T22:00 | Trend pullback · 1h | buy | DOGE-USD | 21.37 | — | entry signal |
| 2026-12-19T22:00 | ADX DI cross · 1h | buy | XRP-USD | 3.94 | — | entry signal |
| 2026-12-19T21:00 | Trend pullback · 1h | buy | SOL-USD | 21.31 | — | entry signal |
| 2026-12-19T21:00 | Trend pullback · 1h | buy | ETH-USD | 21.31 | — | entry signal |
| 2026-12-19T21:00 | ADX DI cross · 1h | sell | XRP-USD | 3.94 | 0.13 | exit signal |
| 2026-12-19T19:00 | Agent (rotation) | sell | XRP-USD | 8.16 | 0.13 | selected signal exited |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | XRP-USD | 6.07 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | SOL-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | ETH-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Connors RSI(2) · 1h | buy | BTC-USD | 11.83 | — | entry signal |
| 2026-12-19T19:00 | Squeeze breakout · 1h | sell | XRP-USD | 19.78 | 0.19 | exit signal |
| 2026-12-19T19:00 | Bollinger breakout · 1h | sell | SOL-USD | 2.73 | 0.10 | exit signal |
| 2026-12-19T19:00 | Bollinger breakout · 1h | sell | DOGE-USD | 3.93 | 0.19 | exit signal |
| 2026-12-19T19:00 | Bollinger breakout · 1h | sell | BTC-USD | 3.39 | -0.01 | exit signal |
| 2026-12-19T19:00 | Donchian 20/10 · 1h | buy | BTC-USD | 3.63 | — | entry |
| 2026-12-19T19:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.55 | 0.13 | exit signal |
| 2026-12-19T19:00 | OBV trend · 1h | sell | ETH-USD | 4.16 | 0.10 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | XRP-USD | 2.57 | -0.04 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | SOL-USD | 2.57 | 0.11 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | DOGE-USD | 3.45 | 0.23 | exit signal |
| 2026-12-19T19:00 | ROC + volume · 1h | sell | BTC-USD | 2.63 | 0.07 | exit signal |
| 2026-12-19T19:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 5.02 | -0.09 | exit signal |
| 2026-12-19T19:00 | Parabolic SAR · 1h | sell | SOL-USD | 10.80 | -0.20 | exit signal |
| 2026-12-19T19:00 | Parabolic SAR · 1h | sell | DOGE-USD | 11.10 | 0.53 | exit signal |
| 2026-12-19T18:15 | Keltner breakout · 1h | buy | DOGE-USD | 1.42 | — | entry |
| 2026-12-19T18:15 | Keltner breakout · 1h | buy | BTC-USD | 3.44 | — | entry |
| 2026-12-19T18:15 | Keltner breakout · 1h | sell | ETH-USD | 4.58 | 0.10 | stop-loss |
| 2026-12-19T18:15 | Bollinger breakout · 1h | buy | BTC-USD | 3.41 | — | entry |
| 2026-12-19T18:15 | Bollinger breakout · 1h | sell | ETH-USD | 4.04 | 0.09 | stop-loss |
| 2026-12-19T18:00 | ROC + volume · 1h | buy | XRP-USD | 2.60 | — | entry |
| 2026-12-19T18:00 | ROC + volume · 1h | sell | ETH-USD | 3.42 | 0.21 | exit signal |
| 2026-12-19T18:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 5.11 | — | entry signal |
| 2026-12-19T16:00 | Connors RSI(2) · 1h | sell | ETH-USD | 17.70 | -0.06 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-21 22:51:05.000131+00:00 -> 2026-12-19 23:01:05.000131+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

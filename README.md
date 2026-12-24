# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-24T10:45:05.000109+00:00 · 111414 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 371, win rate 40.4%, fees £9.14, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, PRLD 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-23)

**Correction** since 2026-11-13 · level correction · 1 distribution days in 25 sessions · timing exposure 0% · VXN 21.07 · VIX 15.68 · last follow-through day 2026-11-11

Best bullish scores: AMZN 6.5, TSLA 6.2, PLTR 5.9, QQQ 5.6, META 5.2, AMD 4.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 9585 decisions in 1917 calls, $0.1334 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-24T10:45 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-24T10:45 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-24T10:45 | 2 / 3 / 0 | ETH-USD 65% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.82 | +18.38% | 14 |
| CCI reversion | AMZN | 2.71 | +2.19% | 10 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| RSI(14) reversion | BITX | 2.25 | +7.91% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.33 | 20.33 | 0 | — | 7.37 | 2.59 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.70 | 6.70 | 40 | 55.0 | 2.46 | 0.54 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.60 | 3.60 | 91 | 45.1 | 18.00 | 2.43 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.40 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.53 | 3.59 | -4.07 | 217 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.63 | 1.63 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.03 | -0.97 | 0 | — | -3.46 | -0.66 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.67 | -3.33 | 248 | 35.5 | -4.76 | -3.91 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 96.06 | -3.94 | 398 | 35.9 | -2.45 | -0.54 | -9.40 | 245 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.13 | -4.87 | 62 | 27.4 | -8.91 | -1.04 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 95.05 | -4.95 | 0 | — | -5.23 | -0.88 | -14.03 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 86.07 | -13.93 | 110 | 24.5 | -5.37 | -1.44 | -12.87 | 62 |
| 20 | Opening range 30m | breakout | 84.31 | -15.69 | 680 | 36.5 | -7.54 | -1.86 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.77 | -2.06 | -14.62 | 88 |
| 23 | Daily: Bullish score | daily | 80.54 | -19.46 | 28 | 21.4 | -9.67 | -2.55 | -15.17 | 19 |
| 24 | Trend pullback · 1h | trend | 80.34 | -19.66 | 154 | 20.1 | -12.59 | -4.78 | -14.50 | 44 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 79.47 | -20.53 | 3 | 0.0 | -5.96 | -0.47 | -27.46 | 1 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.81 | -3.71 | -22.73 | 198 |
| 27 | Parabolic SAR · 1h | trend | 74.84 | -25.16 | 305 | 29.5 | -28.43 | -4.91 | -34.32 | 204 |
| 28 | Opening range 15m | breakout | 73.74 | -26.26 | 880 | 34.3 | -16.39 | -4.17 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 72.88 | -27.12 | 247 | 40.5 | -21.70 | -3.82 | -22.82 | 125 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.55 | -6.48 | -16.61 | 61 |
| 31 | Keltner breakout · 1h | breakout | 71.03 | -28.96 | 212 | 28.8 | -24.50 | -5.46 | -28.77 | 151 |
| 32 | ADX DI cross · 1h | trend | 70.12 | -29.88 | 372 | 21.8 | -31.16 | -4.80 | -36.41 | 303 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.35 | -31.65 | 150 | 16.0 | -21.79 | -5.20 | -23.59 | 99 |
| 35 | Bollinger breakout · 1h | breakout | 68.12 | -31.88 | 296 | 29.1 | -28.30 | -5.42 | -35.74 | 195 |
| 36 | Donchian 55/20 · 1h | breakout | 67.84 | -32.16 | 133 | 13.5 | -27.00 | -6.51 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.83 | -32.17 | 41 | 14.6 | -31.48 | -4.00 | -37.58 | 35 |
| 38 | Supertrend · 1h | trend | 65.91 | -34.09 | 298 | 24.8 | -29.34 | -4.70 | -33.75 | 205 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.90 | -4.67 | -28.31 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.96 | -35.04 | 270 | 18.9 | -29.64 | -5.49 | -35.58 | 188 |
| 41 | Donchian 20/10 · 1h | breakout | 64.49 | -35.52 | 259 | 23.6 | -31.92 | -5.49 | -37.29 | 181 |
| 42 | Max aggression: 1-day momentum | meta | 63.00 | -37.00 | 48 | 29.2 | -23.49 | -0.50 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.94 | -37.06 | 623 | 38.8 | -34.30 | -3.29 | -40.88 | 434 |
| 44 | Hold BTC | benchmark | 62.11 | -37.89 | 7 | 14.3 | -41.02 | -4.13 | -49.83 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 61.51 | -38.49 | 185 | 10.8 | -24.44 | -5.04 | -27.76 | 116 |
| 46 | Heikin-Ashi · 1h | trend | 60.27 | -39.73 | 790 | 25.9 | -35.75 | -5.29 | -39.48 | 615 |
| 47 | ROC + volume · 1h | momentum | 58.93 | -41.07 | 640 | 29.5 | -33.77 | -5.24 | -40.62 | 318 |
| 48 | Max aggression: 5-day momentum | meta | 57.96 | -42.04 | 38 | 34.2 | -58.04 | -2.25 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.71 | -42.29 | 251 | 15.1 | -27.09 | -5.28 | -30.71 | 160 |
| 50 | EMA 9/21 cross · 1h | trend | 56.70 | -43.30 | 407 | 15.2 | -28.94 | -4.94 | -34.78 | 277 |
| 51 | OBV trend · 1h | momentum | 55.59 | -44.41 | 479 | 20.3 | -39.34 | -8.08 | -41.05 | 224 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.99 | -7.67 | -59.56 | 627 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.60 | -8.52 | -57.50 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -33.60 | -98.91 | 5408 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.01 | -24.57 | -83.35 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -91.92 | -35.54 | -92.04 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.87 | -23.34 | -89.09 | 1800 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.20 | -26.64 | -88.36 | 2138 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.39 | -22.52 | -82.40 | 1754 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.36 | -36.19 | -97.40 | 3253 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.48 | -37.48 | -95.50 | 3238 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.70 | -31.15 | -91.75 | 2223 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.46 | -26.04 | -76.56 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.55 | -99.71 | 6029 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -47.45 | -6.47 | -53.37 | 482 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.59 | -26.48 | -90.59 | 2373 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.31 | -33.05 | -93.31 | 2951 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -52.88 | -99.74 | 5749 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.73 | -32.44 | -91.76 | 2094 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.72 | -22.83 | -53.81 | 668 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.85 | -23.99 | -84.17 | 1906 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -56.59 | -9.49 | -59.49 | 1148 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.98 | -43.01 | -95.98 | 3078 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.61 | -4.41 | -41.97 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.45 | -5.55 | -49.04 | 481 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -49.42 | -99.15 | 4904 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.85 | -18.56 | -68.14 | 1229 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.23 | -33.60 | -93.24 | 2633 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.02 | -3.68 | -40.87 | 412 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.05 | -26.34 | -81.60 | 1573 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -53.39 | -99.72 | 6172 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.41 | -27.63 | -92.45 | 2411 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.30 | -22.17 | -86.36 | 1906 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.51 | -27.61 | -91.64 | 2078 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.35 | -44.51 | -98.35 | 3902 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.76 | -38.38 | -90.76 | 2242 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -64.47 | -22.92 | -65.44 | 816 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -61.73 | -15.41 | -63.18 | 1085 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.61 | -16.47 | -86.70 | 1793 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.21 | -43.02 | -98.22 | 4242 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -96.21 | -99.90 | 7830 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.56 | -4.24 | -42.06 | 187 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.10 | -4.52 | -44.18 | 243 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-24T10:00 | Supertrend · 1h | buy | BTC-USD | 3.47 | — | entry signal |
| 2026-12-24T09:00 | Agent (rotation) | buy | SOL-USD | 8.00 | — | entry |
| 2026-12-24T09:00 | Squeeze breakout · 1h | buy | SOL-USD | 21.36 | — | entry signal |
| 2026-12-24T09:00 | Supertrend · 1h | buy | DOGE-USD | 3.66 | — | entry signal |
| 2026-12-24T08:00 | Agent (rotation) | buy | BTC-USD | 7.99 | — | entry |
| 2026-12-24T08:00 | Squeeze breakout · 1h | buy | BTC-USD | 21.42 | — | entry signal |
| 2026-12-24T08:00 | Keltner breakout · 1h | buy | XRP-USD | 3.42 | — | entry signal |
| 2026-12-24T08:00 | Supertrend · 1h | buy | ETH-USD | 3.88 | — | entry signal |
| 2026-12-24T06:00 | Agent (rotation) | buy | XRP-USD | 7.99 | — | entry |
| 2026-12-24T06:00 | Agent (rotation) | buy | ETH-USD | 7.99 | — | entry |
| 2026-12-24T06:00 | Squeeze breakout · 1h | buy | XRP-USD | 21.39 | — | entry signal |
| 2026-12-24T06:00 | Squeeze breakout · 1h | buy | ETH-USD | 21.39 | — | entry signal |
| 2026-12-24T06:00 | Bollinger breakout · 1h | buy | ETH-USD | 5.50 | — | entry signal |
| 2026-12-24T06:00 | Bollinger breakout · 1h | buy | BTC-USD | 11.32 | — | entry signal |
| 2026-12-24T05:00 | Supertrend · 1h | buy | XRP-USD | 4.12 | — | entry signal |
| 2026-12-24T04:00 | Donchian 20/10 · 1h | buy | XRP-USD | 2.69 | — | entry signal |
| 2026-12-23T21:00 | Stochastic reversion · 1h | sell | ETH-USD | 3.81 | 0.04 | exit signal |
| 2026-12-23T21:00 | VWAP reversion · 1h | sell | ETH-USD | 18.27 | 0.14 | exit signal |
| 2026-12-23T21:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.32 | 0.19 | exit signal |
| 2026-12-23T20:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.29 | 0.07 | target is flat |
| 2026-12-23T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 106.70 | 1.84 | target is flat |
| 2026-12-23T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 95.13 | 3.46 | target is flat |
| 2026-12-23T20:55 | OBV trend · 1h | buy | COIN | 2.64 | — | entry |
| 2026-12-23T20:55 | OBV trend · 1h | sell | AMD | 2.54 | 0.02 | target is flat |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | TSLA | 8.41 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | SPY | 8.42 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | buy | MSTR | 8.42 | — | entry |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | NVDA | 9.01 | 0.05 | target is flat |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | ETHU | 3.38 | 0.13 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | BITX | 3.27 | 0.10 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | AMZN | 6.15 | 0.09 | rebalance down |
| 2026-12-23T20:55 | ROC + volume · 1h | sell | AMD | 3.45 | 0.03 | rebalance down |
| 2026-12-23T20:55 | Opening range 30m | sell | TSLA | 10.48 | 0.05 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | TQQQ | 6.42 | 0.09 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | SPY | 8.41 | 0.02 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | QQQ | 10.50 | 0.05 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | PLTR | 10.46 | -0.03 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | NVDA | 10.71 | 0.28 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | ETHU | 8.43 | 0.17 | end-of-day flatten |
| 2026-12-23T20:55 | Opening range 30m | sell | COIN | 8.41 | 0.01 | end-of-day flatten |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

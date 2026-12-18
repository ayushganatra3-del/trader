# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T07:05:05.000180+00:00 · 102656 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.69 (-25.31%)

Closed trades 353, win rate 39.4%, fees £8.83, max drawdown -26.28%.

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

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.11 · VIX 20.38 · last follow-through day 2026-11-11

Best bullish scores: AMD 4.3, QQQ 3.4, AMZN 3.4, TQQQ 2.2, SOXL 1.8, TECL 1.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 6285 decisions in 1257 calls, $0.0878 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T07:05 | 1 / 4 / 0 | DOGE-USD 18% |  |
| Breezy | 2026-12-18T07:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-18T07:05 | 2 / 3 / 0 | DOGE-USD 60% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 2.48 | +12.44% | 9 |
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 116.31 | 16.31 | 0 | — | 6.48 | 2.13 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.97 | 12.97 | 52 | 42.3 | 8.49 | 1.80 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 37 | 54.1 | -0.08 | 0.19 | -20.87 | 26 |
| 4 | Three white soldiers · 1h | momentum | 104.47 | 4.47 | 35 | 25.7 | 8.87 | 2.19 | -4.14 | 22 |
| 5 | Gap and go | momentum | 103.91 | 3.91 | 302 | 36.1 | 13.42 | 3.83 | -4.07 | 223 |
| 6 | Copy: Insider buying | copy | 101.82 | 1.82 | 86 | 45.3 | 9.91 | 1.62 | -13.58 | 66 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.10 | 0.10 | 0 | — | 1.36 | 0.41 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.57 | -0.43 | 0 | — | -4.41 | -0.97 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.72 | -3.28 | 0 | — | -6.34 | -1.38 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.23 | -3.77 | 370 | 35.1 | -9.28 | -1.41 | -14.47 | 262 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.60 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.51 | -6.49 | 58 | 25.9 | -12.27 | -1.61 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 92.84 | -7.16 | 229 | 33.6 | -3.54 | -1.99 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.67 | -7.33 | 0 | — | -8.53 | -1.58 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.54 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.91 | -14.09 | 636 | 36.2 | -4.19 | -1.16 | -10.11 | 497 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -8.83 | -5.90 | -9.98 | 23 |
| 21 | Squeeze breakout · 1h | breakout | 83.64 | -16.36 | 101 | 19.8 | -8.66 | -2.44 | -13.28 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.07 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.54 | -2.12 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 77.79 | -22.20 | 27 | 22.2 | -15.01 | -3.89 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.38 | -22.61 | 3 | 0.0 | -9.35 | -0.82 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 75.50 | -24.50 | 291 | 28.5 | -24.76 | -4.05 | -33.80 | 195 |
| 27 | Opening range 15m | breakout | 75.45 | -24.55 | 829 | 33.8 | -14.71 | -3.88 | -18.79 | 653 |
| 28 | Agent | meta | 74.69 | -25.31 | 353 | 39.4 | -19.75 | -4.17 | -23.53 | 220 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.77 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 74.28 | -25.72 | 241 | 34.0 | -15.57 | -6.26 | -18.18 | 58 |
| 31 | Connors RSI(2) · 1h | reversion | 71.27 | -28.73 | 295 | 39.3 | -13.76 | -6.65 | -13.76 | 70 |
| 32 | Keltner breakout · 1h | breakout | 71.26 | -28.74 | 187 | 25.7 | -25.11 | -5.25 | -29.44 | 151 |
| 33 | ADX DI cross · 1h | trend | 68.74 | -31.26 | 350 | 20.6 | -37.52 | -6.08 | -41.82 | 305 |
| 34 | Max aggression: 1-day momentum | meta | 68.61 | -31.39 | 45 | 28.9 | -39.81 | -1.44 | -57.01 | 34 |
| 35 | Ichimoku · 1h | trend | 68.60 | -31.40 | 145 | 14.5 | -23.34 | -6.16 | -24.63 | 88 |
| 36 | Donchian 55/20 · 1h | breakout | 68.14 | -31.86 | 123 | 13.0 | -30.68 | -7.86 | -32.31 | 87 |
| 37 | Daily: Momentum burst | daily | 67.06 | -32.95 | 41 | 14.6 | -33.72 | -4.30 | -38.38 | 31 |
| 38 | Bollinger breakout · 1h | breakout | 66.61 | -33.39 | 269 | 25.3 | -28.86 | -5.57 | -35.19 | 197 |
| 39 | MACD zero-line · 1h | trend | 66.20 | -33.80 | 251 | 23.1 | -24.48 | -4.63 | -30.20 | 187 |
| 40 | Supertrend · 1h | trend | 65.65 | -34.35 | 279 | 21.9 | -31.97 | -5.02 | -38.09 | 211 |
| 41 | Max aggression: 5-day momentum | meta | 65.62 | -34.38 | 36 | 33.3 | -55.16 | -2.03 | -67.77 | 23 |
| 42 | RSI momentum · 1h | momentum | 64.44 | -35.56 | 255 | 16.5 | -36.08 | -6.46 | -41.62 | 183 |
| 43 | Donchian 20/10 · 1h | breakout | 64.06 | -35.94 | 241 | 19.5 | -30.60 | -5.33 | -36.38 | 179 |
| 44 | Stochastic reversion · 1h | reversion | 61.83 | -38.17 | 595 | 37.8 | -34.58 | -3.36 | -40.68 | 445 |
| 45 | EMA 20/50 cross · 1h | trend | 61.53 | -38.47 | 174 | 9.8 | -29.33 | -6.76 | -33.87 | 112 |
| 46 | Heikin-Ashi · 1h | trend | 60.50 | -39.50 | 740 | 24.6 | -38.93 | -5.75 | -44.00 | 610 |
| 47 | ROC + volume · 1h | momentum | 58.26 | -41.74 | 591 | 27.1 | -36.71 | -5.75 | -42.60 | 323 |
| 48 | Triple EMA stack · 1h | trend | 58.07 | -41.93 | 230 | 14.3 | -35.82 | -7.64 | -38.30 | 159 |
| 49 | Hold BTC | benchmark | 57.53 | -42.47 | 7 | 14.3 | -45.22 | -5.11 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 56.08 | -43.92 | 388 | 13.9 | -35.14 | -6.28 | -40.07 | 286 |
| 51 | OBV trend · 1h | momentum | 55.81 | -44.19 | 444 | 19.1 | -45.51 | -9.12 | -47.11 | 217 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.88 | -8.19 | -61.03 | 653 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.16 | -7.99 | -57.27 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -36.26 | -99.05 | 5435 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.70 | -25.24 | -83.75 | 1346 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.45 | -36.00 | -92.64 | 2233 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.61 | -24.64 | -89.86 | 1812 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.15 | -28.38 | -89.43 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.76 | -22.50 | -84.29 | 1734 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.59 | -39.24 | -97.61 | 3288 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.73 | -37.89 | -95.73 | 3173 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.45 | -30.06 | -92.45 | 2138 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.31 | -26.78 | -78.83 | 1487 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -49.44 | -99.74 | 6142 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.22 | -7.11 | -55.12 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.67 | -27.98 | -91.99 | 2403 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -31.58 | -93.38 | 2943 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.12 | -99.77 | 5783 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.16 | -35.22 | -92.17 | 2101 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.87 | -20.75 | -51.97 | 645 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.16 | -23.89 | -83.16 | 1828 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.10 | -9.69 | -61.68 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.47 | -42.78 | -96.47 | 3039 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -23.38 | -2.19 | -33.72 | 227 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.96 | -4.92 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -49.74 | -99.17 | 4980 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.78 | -20.37 | -69.88 | 1220 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.16 | -36.15 | -94.17 | 2631 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.38 | -3.78 | -41.29 | 427 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.66 | -3.63 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.26 | -28.10 | -82.31 | 1551 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -55.24 | -99.75 | 6265 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.65 | -28.19 | -92.69 | 2493 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.02 | -22.46 | -87.07 | 1970 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.22 | -27.50 | -91.47 | 2072 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -45.00 | -98.36 | 3965 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.66 | -40.51 | -90.67 | 2230 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.71 | -27.25 | -67.71 | 798 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.37 | -16.45 | -66.25 | 1079 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.85 | -16.46 | -87.02 | 1802 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -44.12 | -98.32 | 4320 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.21 | -99.91 | 7882 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.89 | -3.94 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.73 | -4.99 | -45.51 | 277 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T07:00 | Stochastic reversion · 1h | buy | XRP-USD | 5.41 | — | entry signal |
| 2026-12-18T07:00 | Stochastic reversion · 1h | buy | DOGE-USD | 10.31 | — | entry signal |
| 2026-12-18T07:00 | Stochastic reversion · 1h | sell | SOL-USD | 5.15 | -0.01 | rebalance down |
| 2026-12-18T07:00 | Stochastic reversion · 1h | sell | ETH-USD | 5.10 | -0.03 | rebalance down |
| 2026-12-18T07:00 | Stochastic reversion · 1h | sell | BTC-USD | 5.15 | -0.01 | rebalance down |
| 2026-12-18T07:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 2.33 | -0.04 | exit signal |
| 2026-12-18T06:00 | Triple EMA stack · 1h | sell | ETH-USD | 6.26 | -0.05 | exit signal |
| 2026-12-18T06:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.34 | -0.02 | exit signal |
| 2026-12-18T05:00 | Stochastic reversion · 1h | buy | ETH-USD | 15.46 | — | entry signal |
| 2026-12-18T05:00 | Stochastic reversion · 1h | buy | BTC-USD | 15.46 | — | entry signal |
| 2026-12-18T05:00 | Triple EMA stack · 1h | sell | DOGE-USD | 4.67 | -0.05 | exit signal |
| 2026-12-18T04:00 | Stochastic reversion · 1h | buy | SOL-USD | 15.47 | — | entry signal |
| 2026-12-18T03:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.61 | -0.08 | exit signal |
| 2026-12-18T03:00 | OBV trend · 1h | sell | XRP-USD | 5.49 | -0.11 | exit signal |
| 2026-12-18T03:00 | RSI momentum · 1h | sell | ETH-USD | 3.09 | -0.07 | exit signal |
| 2026-12-18T03:00 | ADX DI cross · 1h | sell | ETH-USD | 3.30 | -0.07 | exit signal |
| 2026-12-18T03:00 | Supertrend · 1h | sell | SOL-USD | 2.41 | -0.08 | exit signal |
| 2026-12-18T03:00 | Supertrend · 1h | sell | BTC-USD | 2.44 | -0.06 | exit signal |
| 2026-12-18T03:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 2.32 | -0.08 | exit signal |
| 2026-12-18T03:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.35 | -0.06 | exit signal |
| 2026-12-18T02:20 | Donchian 55/20 · 1h | sell | SOL-USD | 8.23 | -0.23 | stop-loss |
| 2026-12-18T01:00 | OBV trend · 1h | buy | XRP-USD | 5.60 | — | entry signal |
| 2026-12-18T00:00 | Donchian 20/10 · 1h | sell | SOL-USD | 3.64 | -0.06 | exit signal |
| 2026-12-18T00:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.64 | -0.04 | exit signal |
| 2026-12-18T00:00 | Donchian 20/10 · 1h | sell | BTC-USD | 3.67 | -0.06 | exit signal |
| 2026-12-18T00:00 | OBV trend · 1h | sell | XRP-USD | 6.95 | 0.00 | exit signal |
| 2026-12-18T00:00 | OBV trend · 1h | sell | DOGE-USD | 4.54 | -0.07 | exit signal |
| 2026-12-18T00:00 | RSI momentum · 1h | sell | SOL-USD | 3.12 | -0.05 | exit signal |
| 2026-12-18T00:00 | RSI momentum · 1h | sell | BTC-USD | 3.14 | -0.05 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | XRP-USD | 3.37 | 0.00 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | SOL-USD | 3.33 | -0.06 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | DOGE-USD | 3.33 | -0.03 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | BTC-USD | 3.36 | -0.05 | exit signal |
| 2026-12-18T00:00 | Parabolic SAR · 1h | sell | XRP-USD | 10.79 | -0.14 | exit signal |
| 2026-12-18T00:00 | Parabolic SAR · 1h | sell | BTC-USD | 9.14 | -0.23 | exit signal |
| 2026-12-18T00:00 | Supertrend · 1h | sell | ETH-USD | 2.45 | -0.02 | exit signal |
| 2026-12-18T00:00 | Supertrend · 1h | sell | DOGE-USD | 2.44 | -0.03 | exit signal |
| 2026-12-18T00:00 | MACD zero-line · 1h | sell | XRP-USD | 3.82 | 0.00 | exit signal |
| 2026-12-18T00:00 | MACD zero-line · 1h | sell | SOL-USD | 3.75 | -0.07 | exit signal |
| 2026-12-18T00:00 | MACD zero-line · 1h | sell | ETH-USD | 3.73 | -0.04 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 07:05:05.000180+00:00 -> 2026-12-18 07:15:05.000180+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

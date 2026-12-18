# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T16:00:05.000127+00:00 · 103184 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.68 (-24.32%)

Closed trades 355, win rate 39.7%, fees £8.88, max drawdown -26.28%.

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

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 20862 decisions in 2841 calls, $0.2730 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T16:00 | 8 / 17 / 5 | ETHU 15%, ETH-USD 15%, BITX 14% |  |
| Breezy | 2026-12-18T16:00 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-18T16:00 | 7 / 21 / 2 | ETHU 82% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| MFI reversion | BITX | 2.00 | +9.64% | 8 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.19 | 18.20 | 0 | — | 7.96 | 2.56 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.97 | 12.97 | 52 | 42.3 | 8.49 | 1.82 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 37 | 54.1 | -0.08 | 0.19 | -20.87 | 26 |
| 4 | Gap and go | momentum | 104.14 | 4.14 | 302 | 36.1 | 13.77 | 3.93 | -4.07 | 221 |
| 5 | Copy: Insider buying | copy | 102.76 | 2.76 | 86 | 45.3 | 10.57 | 1.73 | -13.58 | 66 |
| 6 | Daily: SMA 20/50 cross · AAPL | daily | 102.00 | 2.00 | 0 | — | -2.31 | -0.43 | -10.18 | 0 |
| 7 | Three white soldiers · 1h | momentum | 101.72 | 1.72 | 36 | 27.8 | 6.19 | 1.54 | -4.14 | 22 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.34 | 0.34 | 0 | — | 0.87 | 0.32 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 97.69 | -2.31 | 0 | — | -5.62 | -1.21 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.95 | -4.05 | 229 | 33.6 | -0.54 | -0.18 | -7.39 | 53 |
| 13 | Agent (rotation) | meta | 95.72 | -4.28 | 379 | 35.6 | 0.65 | 0.27 | -9.58 | 244 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.68 | -6.32 | 0 | — | -7.76 | -1.42 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.70 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.48 | -13.52 | 637 | 36.1 | -3.55 | -0.97 | -10.11 | 511 |
| 20 | Trend pullback · 1h | trend | 85.78 | -14.22 | 136 | 22.8 | -8.87 | -5.99 | -9.98 | 24 |
| 21 | Squeeze breakout · 1h | breakout | 84.53 | -15.47 | 102 | 19.6 | -7.90 | -2.21 | -13.28 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -4.80 | -1.24 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 79.48 | -20.52 | 28 | 21.4 | -13.31 | -3.33 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 78.43 | -21.57 | 3 | 0.0 | -8.34 | -0.70 | -27.46 | 1 |
| 26 | Opening range 15m | breakout | 76.48 | -23.52 | 830 | 33.7 | -13.94 | -3.65 | -18.79 | 672 |
| 27 | Agent | meta | 75.68 | -24.32 | 355 | 39.7 | -19.37 | -4.08 | -23.53 | 214 |
| 28 | Parabolic SAR · 1h | trend | 75.35 | -24.65 | 292 | 28.8 | -25.45 | -4.22 | -33.80 | 197 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.85 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 73.19 | -26.81 | 254 | 35.4 | -17.26 | -7.74 | -17.88 | 59 |
| 31 | Keltner breakout · 1h | breakout | 71.57 | -28.43 | 190 | 25.3 | -24.54 | -5.14 | -29.39 | 152 |
| 32 | Connors RSI(2) · 1h | reversion | 71.27 | -28.73 | 295 | 39.3 | -13.76 | -6.71 | -13.76 | 70 |
| 33 | ADX DI cross · 1h | trend | 69.55 | -30.45 | 353 | 20.7 | -36.82 | -5.96 | -41.82 | 309 |
| 34 | Donchian 55/20 · 1h | breakout | 68.69 | -31.31 | 124 | 12.9 | -30.49 | -7.86 | -32.31 | 89 |
| 35 | Ichimoku · 1h | trend | 68.60 | -31.40 | 145 | 14.5 | -23.33 | -6.21 | -24.63 | 88 |
| 36 | Daily: Momentum burst | daily | 67.18 | -32.82 | 41 | 14.6 | -33.71 | -4.33 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 67.10 | -32.90 | 271 | 25.5 | -28.19 | -5.43 | -35.19 | 198 |
| 38 | MACD zero-line · 1h | trend | 66.95 | -33.05 | 251 | 23.1 | -23.90 | -4.52 | -30.28 | 187 |
| 39 | Supertrend · 1h | trend | 66.06 | -33.94 | 280 | 22.1 | -31.60 | -4.98 | -38.09 | 213 |
| 40 | RSI momentum · 1h | momentum | 65.04 | -34.96 | 257 | 17.1 | -35.61 | -6.39 | -41.62 | 185 |
| 41 | Donchian 20/10 · 1h | breakout | 64.55 | -35.45 | 243 | 19.8 | -30.25 | -5.29 | -36.38 | 181 |
| 42 | Max aggression: 1-day momentum ⏸ | meta | 64.23 | -35.77 | 46 | 30.4 | -41.87 | -1.59 | -57.01 | 35 |
| 43 | Stochastic reversion · 1h | reversion | 62.68 | -37.32 | 599 | 38.2 | -34.14 | -3.32 | -40.68 | 446 |
| 44 | EMA 20/50 cross · 1h | trend | 62.35 | -37.65 | 175 | 10.3 | -28.13 | -6.68 | -31.57 | 109 |
| 45 | Max aggression: 5-day momentum ⏸ | meta | 61.43 | -38.57 | 37 | 35.1 | -58.11 | -2.27 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.67 | -39.33 | 745 | 25.1 | -37.66 | -5.54 | -43.39 | 604 |
| 47 | ROC + volume · 1h | momentum | 58.79 | -41.21 | 602 | 28.1 | -35.83 | -5.53 | -42.08 | 325 |
| 48 | Triple EMA stack · 1h | trend | 58.69 | -41.31 | 231 | 14.7 | -34.32 | -7.37 | -37.14 | 158 |
| 49 | Hold BTC | benchmark | 58.28 | -41.72 | 7 | 14.3 | -44.28 | -4.99 | -51.56 | 1 |
| 50 | OBV trend · 1h | momentum | 56.71 | -43.29 | 445 | 19.1 | -43.02 | -8.58 | -46.34 | 214 |
| 51 | EMA 9/21 cross · 1h | trend | 56.58 | -43.42 | 390 | 13.8 | -35.12 | -6.33 | -40.04 | 288 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.43 | -8.14 | -60.74 | 657 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.77 | -7.97 | -57.27 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.01 | -35.93 | -99.02 | 5451 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.69 | -25.79 | -83.53 | 1355 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.44 | -36.91 | -92.56 | 2251 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.42 | -24.66 | -89.75 | 1818 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.99 | -28.44 | -89.29 | 2148 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.64 | -22.67 | -84.32 | 1748 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.56 | -39.61 | -97.62 | 3300 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -40.42 | -95.89 | 3210 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.23 | -31.21 | -92.29 | 2144 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.27 | -27.22 | -78.80 | 1502 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.72 | -49.57 | -99.73 | 6129 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.50 | -7.00 | -54.68 | 497 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.55 | -27.93 | -91.89 | 2420 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.17 | -31.41 | -93.28 | 2942 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -56.75 | -99.77 | 5806 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.10 | -35.86 | -92.20 | 2107 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.56 | -20.73 | -51.90 | 650 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.01 | -24.04 | -83.32 | 1853 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.45 | -9.60 | -61.18 | 1145 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.48 | -44.96 | -96.52 | 3058 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.97 | -3.53 | -38.75 | 238 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -38.97 | -4.96 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.14 | -51.26 | -99.16 | 4984 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.42 | -20.08 | -69.80 | 1226 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.04 | -35.96 | -94.15 | 2647 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.67 | -3.85 | -41.31 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -37.42 | -3.76 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.12 | -28.04 | -82.33 | 1577 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.50 | -99.74 | 6265 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.44 | -28.24 | -92.57 | 2494 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.45 | -22.09 | -86.77 | 1967 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.93 | -27.15 | -91.23 | 2068 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -46.11 | -98.35 | 3969 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -40.56 | -90.68 | 2243 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.79 | -28.24 | -68.07 | 821 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.10 | -16.21 | -66.27 | 1101 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.45 | -16.38 | -86.69 | 1785 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.61 | -98.29 | 4315 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -90.59 | -99.91 | 7922 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.77 | -3.93 | -42.25 | 201 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.34 | -4.95 | -45.06 | 273 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T16:00 | Stochastic reversion · 1h | buy | XRP-USD | 5.22 | — | rebalance up |
| 2026-12-18T16:00 | Stochastic reversion · 1h | buy | SQQQ | 5.71 | — | rebalance up |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | SOL-USD | 10.41 | 0.10 | exit signal |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | ETH-USD | 10.79 | 0.46 | exit signal |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | DOGE-USD | 10.50 | 0.19 | exit signal |
| 2026-12-18T16:00 | Stochastic reversion · 1h | sell | BTC-USD | 10.42 | 0.12 | exit signal |
| 2026-12-18T16:00 | Keltner breakout · 1h | buy | ETH-USD | 4.47 | — | entry signal |
| 2026-12-18T16:00 | Bollinger breakout · 1h | buy | ETH-USD | 3.95 | — | entry signal |
| 2026-12-18T16:00 | RSI momentum · 1h | buy | ETH-USD | 1.69 | — | entry signal |
| 2026-12-18T16:00 | RSI momentum · 1h | buy | DOGE-USD | 3.25 | — | entry signal |
| 2026-12-18T16:00 | ROC + volume · 1h | buy | BTC-USD | 2.56 | — | entry signal |
| 2026-12-18T16:00 | ROC + volume · 1h | sell | ETHU | 2.96 | 0.13 | rebalance down |
| 2026-12-18T16:00 | Supertrend · 1h | buy | ETH-USD | 2.87 | — | entry signal |
| 2026-12-18T16:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 1.90 | — | entry signal |
| 2026-12-18T15:50 | Agent (aggressive) | sell | ETHU | 40.17 | 1.02 | selected signal exited |
| 2026-12-18T15:50 | Agent | sell | ETHU | 30.54 | 0.56 | selected signal exited |
| 2026-12-18T15:45 | Agent (aggressive) | sell | BITX | 40.27 | 1.11 | selected signal exited |
| 2026-12-18T15:45 | Agent | sell | BITX | 15.36 | 0.43 | selected signal exited |
| 2026-12-18T15:45 | Volume breakout · 1h | buy | IWM | 9.12 | — | entry |
| 2026-12-18T15:45 | Volume breakout · 1h | sell | NVDA | 9.15 | 0.10 | target is flat |
| 2026-12-18T15:40 | Opening range 30m | buy | PLTR | 7.18 | — | entry signal |
| 2026-12-18T15:36 | Agent (rotation) | sell | UTI | 5.19 | 0.86 | selected signal exited |
| 2026-12-18T15:36 | Agent (rotation) | sell | TEAM | 3.79 | -0.29 | selected signal exited |
| 2026-12-18T15:36 | Agent (rotation) | sell | SKYD | 5.37 | 1.04 | selected signal exited |
| 2026-12-18T15:36 | Agent (rotation) | sell | RBCAA | 3.83 | -0.04 | selected signal exited |
| 2026-12-18T15:36 | Agent (rotation) | sell | PROK | 3.76 | -0.03 | selected signal exited |
| 2026-12-18T15:36 | Agent (rotation) | sell | HOOD | 4.24 | 0.45 | selected signal exited |
| 2026-12-18T15:36 | Agent (rotation) | sell | FLG | 3.83 | 0.03 | selected signal exited |
| 2026-12-18T15:36 | Agent (rotation) | sell | BHVN | 4.11 | -0.28 | selected signal exited |
| 2026-12-18T15:35 | Opening range 30m | sell | PLTR | 7.73 | -0.10 | stop-loss |
| 2026-12-18T15:30 | Agent (rotation) | sell | SOXL | 7.51 | 0.26 | selected signal exited |
| 2026-12-18T15:30 | Three white soldiers · 1h | sell | SOXL | 27.13 | 3.09 | exit signal |
| 2026-12-18T15:30 | Volume breakout · 1h | buy | TSLA | 9.13 | — | entry signal |
| 2026-12-18T15:30 | Volume breakout · 1h | buy | PLTR | 9.14 | — | entry signal |
| 2026-12-18T15:30 | Volume breakout · 1h | buy | MSFT | 9.14 | — | entry signal |
| 2026-12-18T15:30 | Volume breakout · 1h | buy | META | 9.14 | — | entry signal |
| 2026-12-18T15:30 | Volume breakout · 1h | buy | AMZN | 9.14 | — | entry signal |
| 2026-12-18T15:30 | Volume breakout · 1h | buy | AAPL | 9.14 | — | entry signal |
| 2026-12-18T15:30 | Volume breakout · 1h | sell | TNA | 5.84 | 0.12 | rebalance down |
| 2026-12-18T15:30 | Volume breakout · 1h | sell | NVDA | 9.44 | 0.08 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 16:00:05.000127+00:00 -> 2026-12-18 16:10:05.000127+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

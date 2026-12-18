# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T14:32:05.000126+00:00 · 103098 ticks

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

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 13065 decisions in 2583 calls, $0.1822 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T14:32 | 4 / 13 / 13 | AMZN 20%, META 20% |  |
| Breezy | 2026-12-18T14:32 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-18T14:32 | 5 / 21 / 4 | ETH-USD 63% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 116.30 | 16.30 | 0 | — | 6.48 | 2.13 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.97 | 12.97 | 52 | 42.3 | 8.49 | 1.80 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 37 | 54.1 | -0.08 | 0.19 | -20.87 | 26 |
| 4 | Three white soldiers · 1h | momentum | 104.46 | 4.46 | 35 | 25.7 | 8.87 | 2.19 | -4.14 | 22 |
| 5 | Gap and go | momentum | 103.91 | 3.91 | 302 | 36.1 | 13.42 | 3.83 | -4.07 | 223 |
| 6 | Copy: Insider buying | copy | 101.81 | 1.81 | 86 | 45.3 | 9.91 | 1.62 | -13.58 | 66 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.09 | 0.09 | 0 | — | 1.36 | 0.41 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.56 | -0.44 | 0 | — | -4.41 | -0.97 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.71 | -3.29 | 0 | — | -6.34 | -1.38 | -11.08 | 1 |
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
| 24 | Daily: Bullish score | daily | 77.79 | -22.21 | 27 | 22.2 | -15.01 | -3.89 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.38 | -22.62 | 3 | 0.0 | -9.35 | -0.82 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 75.50 | -24.50 | 291 | 28.5 | -24.76 | -4.05 | -33.80 | 195 |
| 27 | Opening range 15m | breakout | 75.45 | -24.55 | 829 | 33.8 | -14.71 | -3.88 | -18.79 | 653 |
| 28 | Agent | meta | 74.69 | -25.31 | 353 | 39.4 | -19.75 | -4.17 | -23.53 | 220 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.82 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 74.27 | -25.73 | 241 | 34.0 | -15.57 | -6.26 | -18.18 | 58 |
| 31 | Connors RSI(2) · 1h | reversion | 71.27 | -28.73 | 295 | 39.3 | -13.76 | -6.65 | -13.76 | 70 |
| 32 | Keltner breakout · 1h | breakout | 71.26 | -28.74 | 187 | 25.7 | -24.94 | -5.20 | -29.39 | 151 |
| 33 | ADX DI cross · 1h | trend | 68.73 | -31.27 | 350 | 20.6 | -37.52 | -6.08 | -41.82 | 305 |
| 34 | Max aggression: 1-day momentum | meta | 68.60 | -31.39 | 45 | 28.9 | -39.81 | -1.44 | -57.01 | 34 |
| 35 | Ichimoku · 1h | trend | 68.59 | -31.41 | 145 | 14.5 | -23.34 | -6.16 | -24.63 | 88 |
| 36 | Donchian 55/20 · 1h | breakout | 68.03 | -31.97 | 124 | 12.9 | -30.79 | -7.90 | -32.31 | 87 |
| 37 | Daily: Momentum burst | daily | 67.05 | -32.95 | 41 | 14.6 | -33.72 | -4.30 | -38.38 | 31 |
| 38 | Bollinger breakout · 1h | breakout | 66.60 | -33.40 | 269 | 25.3 | -28.73 | -5.53 | -35.19 | 196 |
| 39 | MACD zero-line · 1h | trend | 66.19 | -33.80 | 251 | 23.1 | -24.42 | -4.62 | -30.20 | 187 |
| 40 | Supertrend · 1h | trend | 65.62 | -34.38 | 280 | 22.1 | -32.00 | -5.03 | -38.09 | 211 |
| 41 | Max aggression: 5-day momentum | meta | 65.61 | -34.39 | 36 | 33.3 | -55.16 | -2.03 | -67.77 | 23 |
| 42 | RSI momentum · 1h | momentum | 64.36 | -35.64 | 257 | 17.1 | -36.82 | -6.63 | -41.62 | 184 |
| 43 | Donchian 20/10 · 1h | breakout | 64.02 | -35.98 | 242 | 19.8 | -30.42 | -5.29 | -36.38 | 178 |
| 44 | EMA 20/50 cross · 1h | trend | 61.46 | -38.54 | 175 | 10.3 | -29.15 | -6.69 | -33.87 | 111 |
| 45 | Stochastic reversion · 1h | reversion | 61.46 | -38.54 | 595 | 37.8 | -35.21 | -3.44 | -40.68 | 446 |
| 46 | Heikin-Ashi · 1h | trend | 60.49 | -39.51 | 740 | 24.6 | -37.84 | -5.53 | -43.39 | 604 |
| 47 | ROC + volume · 1h | momentum | 58.26 | -41.74 | 591 | 27.1 | -36.05 | -5.61 | -42.08 | 320 |
| 48 | Triple EMA stack · 1h | trend | 58.03 | -41.97 | 231 | 14.7 | -34.77 | -7.44 | -37.15 | 155 |
| 49 | Hold BTC | benchmark | 56.66 | -43.34 | 7 | 14.3 | -45.92 | -5.23 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 56.07 | -43.93 | 389 | 13.9 | -35.21 | -6.30 | -40.07 | 286 |
| 51 | OBV trend · 1h | momentum | 55.77 | -44.23 | 445 | 19.1 | -43.98 | -8.75 | -46.83 | 210 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.09 | -8.24 | -60.91 | 656 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.70 | -8.10 | -57.27 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.04 | -36.26 | -99.04 | 5431 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.04 | -25.86 | -83.78 | 1352 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.55 | -36.78 | -92.64 | 2239 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.74 | -24.65 | -89.75 | 1814 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.20 | -28.58 | -89.34 | 2132 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.76 | -22.50 | -84.29 | 1733 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.62 | -39.47 | -97.62 | 3289 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.84 | -39.20 | -95.84 | 3184 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.41 | -30.43 | -92.41 | 2136 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.43 | -27.04 | -78.80 | 1489 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -48.75 | -99.73 | 6127 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -49.85 | -7.03 | -54.68 | 494 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.68 | -28.08 | -91.89 | 2401 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.28 | -31.28 | -93.28 | 2935 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -54.65 | -99.77 | 5782 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.19 | -35.25 | -92.19 | 2101 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.79 | -20.66 | -51.90 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.23 | -23.96 | -83.23 | 1830 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.62 | -9.57 | -61.18 | 1138 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.52 | -43.87 | -96.52 | 3046 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.05 | -3.53 | -42.45 | 228 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.33 | -4.98 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.16 | -49.32 | -99.16 | 4978 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.65 | -20.24 | -69.73 | 1218 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.14 | -36.08 | -94.14 | 2630 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.04 | -3.88 | -41.31 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.66 | -3.63 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.26 | -28.17 | -82.26 | 1550 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -54.88 | -99.75 | 6261 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.43 | -27.46 | -92.49 | 2482 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.68 | -21.93 | -86.74 | 1960 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.12 | -27.36 | -91.30 | 2069 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -44.31 | -98.34 | 3957 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.73 | -40.51 | -90.73 | 2234 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.81 | -27.46 | -67.81 | 800 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.56 | -16.59 | -66.25 | 1081 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.68 | -16.34 | -86.73 | 1792 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -43.77 | -98.31 | 4317 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.74 | -99.91 | 7885 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.86 | -3.94 | -42.25 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.42 | -4.93 | -44.98 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T14:00 | Donchian 55/20 · 1h | sell | XRP-USD | 8.26 | -0.15 | exit signal |
| 2026-12-18T14:00 | OBV trend · 1h | sell | ETH-USD | 5.60 | -0.07 | exit signal |
| 2026-12-18T14:00 | RSI momentum · 1h | sell | DOGE-USD | 3.10 | -0.05 | exit signal |
| 2026-12-18T13:20 | EMA 20/50 cross · 1h | sell | XRP-USD | 4.26 | -0.06 | stop-loss |
| 2026-12-18T10:00 | Donchian 20/10 · 1h | sell | XRP-USD | 3.65 | -0.03 | exit signal |
| 2026-12-18T10:00 | RSI momentum · 1h | sell | XRP-USD | 3.12 | -0.02 | exit signal |
| 2026-12-18T09:00 | Supertrend · 1h | sell | XRP-USD | 2.45 | -0.01 | exit signal |
| 2026-12-18T09:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 1.23 | -0.01 | exit signal |
| 2026-12-18T08:00 | Triple EMA stack · 1h | sell | XRP-USD | 4.05 | -0.02 | exit signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 14:32:05.000126+00:00 -> 2026-12-18 14:42:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

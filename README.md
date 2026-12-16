# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T11:51:05.000175+00:00 · 100091 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.79 (-25.21%)

Closed trades 344, win rate 39.0%, fees £8.64, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.72 · VIX 24.61 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 10605 decisions in 2121 calls, $0.1481 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T11:51 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-16T11:51 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-16T11:51 | 2 / 3 / 0 | ETH-USD 56% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.04 | 14.04 | 0 | — | 4.63 | 1.84 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 11.37 | 3.47 | -4.07 | 203 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.56 | -0.45 | 0 | — | -5.60 | -0.93 | -9.02 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.48 | -3.52 | 0 | — | -3.75 | -0.62 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.21 | -4.79 | 82 | 45.1 | -1.74 | -0.10 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.36 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.90 | -7.10 | 0 | — | -10.41 | -2.67 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.81 | -9.19 | 343 | 32.1 | -3.16 | -0.82 | -8.96 | 208 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.06 | -9.94 | 56 | 25.0 | -11.84 | -1.38 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.97 | -11.03 | 0 | — | -13.08 | -2.74 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.96 | -2.71 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.88 | -14.12 | 133 | 21.8 | -9.62 | -6.75 | -10.68 | 24 |
| 20 | Opening range 30m | breakout | 85.74 | -14.26 | 606 | 35.0 | -3.58 | -1.48 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -1.28 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -18.25 | -5.58 | -18.25 | 65 |
| 23 | Daily: Bullish score | daily | 79.95 | -20.05 | 27 | 22.2 | -13.56 | -3.56 | -15.43 | 19 |
| 24 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 25 | Opening range 15m | breakout | 75.19 | -24.81 | 794 | 32.6 | -14.10 | -4.29 | -17.90 | 639 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.43 | -3.83 | -23.45 | 212 |
| 27 | VWAP reversion · 1h | reversion | 73.53 | -26.47 | 235 | 39.6 | -23.18 | -4.15 | -24.36 | 135 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.18 | -8.33 | -19.42 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.97 | -28.03 | 3 | 0.0 | -16.59 | -2.12 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.76 | -30.24 | 286 | 29.0 | -28.97 | -6.03 | -31.10 | 196 |
| 32 | Donchian 55/20 · 1h | breakout | 68.62 | -31.38 | 120 | 13.3 | -31.42 | -7.89 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -30.72 | -7.24 | -30.72 | 134 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | Max aggression: 1-day momentum | meta | 67.29 | -32.71 | 43 | 27.9 | -57.20 | -3.37 | -61.17 | 35 |
| 36 | Daily: Momentum burst | daily | 65.89 | -34.12 | 40 | 15.0 | -36.44 | -4.80 | -37.87 | 32 |
| 37 | ADX DI cross · 1h | trend | 64.73 | -35.27 | 345 | 20.3 | -41.82 | -7.31 | -42.48 | 291 |
| 38 | Max aggression: 5-day momentum | meta | 64.04 | -35.96 | 34 | 35.3 | -65.24 | -3.35 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.82 | -37.18 | 273 | 21.6 | -34.75 | -5.97 | -37.11 | 188 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -35.97 | -8.89 | -37.11 | 192 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -30.26 | -7.03 | -30.26 | 171 |
| 42 | RSI momentum · 1h | momentum | 60.11 | -39.89 | 250 | 16.8 | -37.82 | -7.67 | -38.33 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 58.80 | -41.20 | 172 | 9.9 | -37.34 | -8.91 | -37.41 | 109 |
| 44 | Donchian 20/10 · 1h | breakout | 58.73 | -41.27 | 236 | 19.5 | -37.34 | -7.26 | -38.53 | 176 |
| 45 | Stochastic reversion · 1h | reversion | 58.14 | -41.86 | 561 | 36.0 | -38.48 | -4.03 | -40.40 | 442 |
| 46 | Hold BTC | benchmark | 56.48 | -43.52 | 7 | 14.3 | -45.72 | -5.41 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.47 | -44.53 | 225 | 13.8 | -37.93 | -8.15 | -37.97 | 147 |
| 48 | Heikin-Ashi · 1h | trend | 55.35 | -44.65 | 732 | 24.3 | -44.42 | -7.73 | -44.42 | 614 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -45.57 | -9.77 | -45.61 | 205 |
| 50 | ROC + volume · 1h | momentum | 53.71 | -46.29 | 577 | 26.7 | -41.97 | -7.52 | -41.98 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 53.24 | -46.76 | 382 | 13.4 | -40.13 | -8.18 | -40.45 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.69 | -10.39 | -61.76 | 650 |
| 53 | MFI reversion · 1h | reversion | 50.69 | -49.31 | 709 | 32.4 | -38.24 | -5.57 | -41.02 | 186 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.74 | -9.20 | -56.53 | 593 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.10 | -39.03 | -99.12 | 5413 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.81 | -29.79 | -83.81 | 1356 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.06 | -39.50 | -93.08 | 2291 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.37 | -26.91 | -90.60 | 1826 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.66 | -30.48 | -89.69 | 2139 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.73 | -24.90 | -84.75 | 1761 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.72 | -42.08 | -97.77 | 3295 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.03 | -41.10 | -96.03 | 3199 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.06 | -31.63 | -92.06 | 2064 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.42 | -28.44 | -79.42 | 1475 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.07 | -99.75 | 6203 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.87 | -8.66 | -54.95 | 495 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.34 | -31.54 | -92.46 | 2404 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.24 | -33.58 | -93.24 | 2935 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.66 | -99.78 | 5829 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.16 | -36.23 | -92.29 | 2101 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.32 | -21.21 | -52.04 | 634 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.85 | -23.90 | -83.19 | 1783 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.66 | -11.67 | -59.93 | 1153 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.79 | -46.33 | -96.80 | 3032 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -43.59 | -4.77 | -45.19 | 250 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.34 | -7.20 | -47.49 | 479 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -52.31 | -99.21 | 5059 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.35 | -21.42 | -70.55 | 1194 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.25 | -37.28 | -94.35 | 2612 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.95 | -4.69 | -40.44 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.65 | -5.18 | -45.75 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.40 | -28.92 | -82.70 | 1535 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -58.02 | -99.76 | 6348 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.98 | -29.12 | -93.02 | 2530 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.20 | -22.30 | -87.26 | 2007 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.04 | -29.67 | -92.14 | 2123 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -47.17 | -98.37 | 4007 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.81 | -42.96 | -90.97 | 2217 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.99 | -28.02 | -67.18 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.33 | -20.19 | -67.52 | 1068 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.81 | -16.54 | -86.86 | 1872 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -44.99 | -98.32 | 4393 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.49 | -99.92 | 7862 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.39 | -6.04 | -43.71 | 257 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T11:00 | VWAP reversion · 1h | buy | DOGE-USD | 18.39 | — | entry signal |
| 2026-12-16T10:00 | Supertrend · 1h | sell | BTC-USD | 15.05 | -0.75 | exit signal |
| 2026-12-16T09:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 13.02 | -0.33 | stop-loss |
| 2026-12-16T07:00 | Heikin-Ashi · 1h | sell | SOL-USD | 13.62 | -0.20 | exit signal |
| 2026-12-16T07:00 | Heikin-Ashi · 1h | sell | ETH-USD | 13.71 | -0.24 | exit signal |
| 2026-12-16T07:00 | ADX DI cross · 1h | sell | ETH-USD | 15.97 | -0.24 | exit signal |
| 2026-12-16T06:00 | Heikin-Ashi · 1h | buy | SOL-USD | 13.82 | — | entry |
| 2026-12-16T06:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 13.79 | -0.17 | exit signal |
| 2026-12-16T06:00 | ADX DI cross · 1h | buy | ETH-USD | 16.21 | — | entry signal |
| 2026-12-16T05:00 | Heikin-Ashi · 1h | buy | ETH-USD | 13.95 | — | entry signal |
| 2026-12-16T05:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 13.95 | — | entry signal |
| 2026-12-16T05:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 13.35 | — | entry signal |
| 2026-12-16T00:00 | ROC + volume · 1h | sell | ETH-USD | 13.18 | -0.29 | exit signal |
| 2026-12-16T00:00 | ADX DI cross · 1h | sell | XRP-USD | 15.51 | -0.30 | exit signal |
| 2026-12-15T23:15 | MFI reversion · 1h | buy | SOL-USD | 2.85 | — | rebalance up |
| 2026-12-15T23:15 | MFI reversion · 1h | buy | BTC-USD | 2.87 | — | rebalance up |
| 2026-12-15T23:00 | ROC + volume · 1h | sell | BTC-USD | 13.36 | -0.14 | exit signal |
| 2026-12-15T23:00 | Heikin-Ashi · 1h | sell | XRP-USD | 13.98 | -0.09 | exit signal |
| 2026-12-15T22:00 | ROC + volume · 1h | buy | BTC-USD | 10.85 | — | rebalance up |
| 2026-12-15T22:00 | ROC + volume · 1h | sell | SOL-USD | 13.30 | -0.17 | exit signal |
| 2026-12-15T22:00 | Heikin-Ashi · 1h | sell | ETH-USD | 13.90 | -0.17 | exit signal |
| 2026-12-15T22:00 | ADX DI cross · 1h | sell | ETH-USD | 16.21 | -0.13 | exit signal |
| 2026-12-15T21:00 | MFI reversion · 1h | sell | ETH-USD | 5.62 | 0.04 | exit signal |
| 2026-12-15T21:00 | ROC + volume · 1h | buy | BTC-USD | 2.65 | — | entry signal |
| 2026-12-15T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | SQQQ | 90.06 | 2.91 | target is flat |
| 2026-12-15T20:55 | MFI reversion · 1h | sell | AAPL | 5.08 | -0.01 | target is flat |
| 2026-12-15T20:55 | Opening range 30m | sell | SQQQ | 17.36 | 0.28 | end-of-day flatten |
| 2026-12-15T20:55 | Opening range 30m | sell | ETHU | 21.30 | -0.01 | end-of-day flatten |
| 2026-12-15T20:55 | Opening range 30m | sell | BITX | 21.45 | 0.03 | end-of-day flatten |
| 2026-12-15T20:55 | Opening range 30m | sell | AMD | 21.48 | -0.01 | end-of-day flatten |
| 2026-12-15T20:55 | Opening range 15m | sell | SQQQ | 15.34 | 0.37 | end-of-day flatten |
| 2026-12-15T20:55 | Opening range 15m | sell | ETHU | 15.08 | 0.23 | end-of-day flatten |
| 2026-12-15T20:55 | Opening range 15m | sell | BITX | 18.81 | 0.03 | end-of-day flatten |
| 2026-12-15T20:55 | Opening range 15m | sell | AMD | 18.83 | -0.01 | end-of-day flatten |
| 2026-12-15T20:50 | ROC + volume · 1h | buy | ETH-USD | 2.69 | — | rebalance up |
| 2026-12-15T20:40 | MFI reversion · 1h | buy | TNA | 5.06 | — | entry |
| 2026-12-15T20:40 | MFI reversion · 1h | buy | AAPL | 5.09 | — | entry |
| 2026-12-15T20:30 | ROC + volume · 1h | buy | SQQQ | 2.72 | — | rebalance up |
| 2026-12-15T20:30 | ROC + volume · 1h | buy | SOL-USD | 5.31 | — | rebalance up |
| 2026-12-15T20:30 | ROC + volume · 1h | sell | AMZN | 13.37 | -0.15 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 11:51:05.000175+00:00 -> 2026-12-16 12:01:05.000175+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

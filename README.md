# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T09:24:05.000126+00:00 · 97094 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 8430 decisions in 1686 calls, $0.1178 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T09:24 | 0 / 3 / 2 | cash |  |
| Breezy | 2026-12-14T09:24 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T09:24 | 1 / 4 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.14% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| RSI(14) reversion | ETHU | 1.64 | +6.40% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.21 | 14.21 | 0 | — | 8.46 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.02 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.59 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.81 | 1.81 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.03 | -2.97 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.24 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.22 | -5.78 | 0 | — | -9.37 | -2.28 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.49 | -7.51 | 80 | 46.2 | -2.13 | -0.17 | -13.58 | 63 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.42 | -7.91 | -8.83 | 51 |
| 14 | Agent (rotation) | meta | 90.40 | -9.60 | 331 | 32.6 | -1.96 | -0.44 | -9.34 | 243 |
| 15 | Copy: Congress Democrats (NANC) | copy | 90.08 | -9.92 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.58 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.19 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.25 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.15 | -13.85 | 131 | 22.1 | -7.26 | -5.99 | -8.89 | 18 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.19 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.13 | -1.08 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.65 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.36 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.29 | -3.85 | -24.36 | 155 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.87 | -4.39 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.93 | -27.07 | 291 | 39.5 | -16.75 | -6.70 | -17.82 | 79 |
| 29 | Volume breakout · 1h | breakout | 71.85 | -28.15 | 235 | 33.6 | -21.03 | -8.66 | -21.52 | 55 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.08 | -28.92 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 31 | Parabolic SAR · 1h | trend | 70.77 | -29.23 | 282 | 29.1 | -28.11 | -5.89 | -28.89 | 196 |
| 32 | Max aggression: 5-day momentum | meta | 69.46 | -30.54 | 32 | 37.5 | -60.64 | -2.94 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.22 | -31.78 | 181 | 24.3 | -29.39 | -6.68 | -30.42 | 136 |
| 34 | Donchian 55/20 · 1h | breakout | 67.86 | -32.14 | 120 | 13.3 | -32.30 | -8.01 | -32.48 | 81 |
| 35 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -28.57 | -6.89 | -28.71 | 97 |
| 36 | ADX DI cross · 1h | trend | 67.21 | -32.79 | 339 | 20.6 | -40.45 | -6.80 | -41.79 | 304 |
| 37 | Daily: Momentum burst | daily | 64.84 | -35.16 | 39 | 15.4 | -37.10 | -5.01 | -37.54 | 31 |
| 38 | Max aggression: 1-day momentum | meta | 63.47 | -36.53 | 41 | 26.8 | -63.66 | -4.13 | -64.47 | 35 |
| 39 | Supertrend · 1h | trend | 63.36 | -36.64 | 269 | 21.6 | -38.38 | -6.38 | -39.00 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 61.42 | -38.58 | 264 | 24.2 | -36.61 | -9.01 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 60.73 | -39.27 | 249 | 16.5 | -40.62 | -8.17 | -40.90 | 188 |
| 42 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.22 | -7.38 | -32.44 | 190 |
| 43 | Stochastic reversion · 1h | reversion | 60.33 | -39.67 | 531 | 36.7 | -38.59 | -3.98 | -40.01 | 442 |
| 44 | Hold BTC | benchmark | 59.92 | -40.09 | 7 | 14.3 | -43.81 | -4.96 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.77 | -40.23 | 169 | 9.5 | -37.30 | -9.22 | -37.92 | 119 |
| 46 | Donchian 20/10 · 1h | breakout | 59.60 | -40.40 | 235 | 19.1 | -38.01 | -7.35 | -38.01 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 57.12 | -42.88 | 712 | 24.7 | -43.02 | -7.26 | -43.62 | 615 |
| 48 | Triple EMA stack · 1h | trend | 56.08 | -43.92 | 224 | 13.8 | -40.02 | -9.14 | -40.14 | 153 |
| 49 | OBV trend · 1h | momentum | 55.37 | -44.63 | 430 | 18.8 | -44.47 | -10.10 | -44.69 | 219 |
| 50 | ROC + volume · 1h | momentum | 55.36 | -44.64 | 567 | 26.8 | -40.74 | -7.20 | -41.28 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 54.86 | -45.14 | 376 | 13.6 | -39.38 | -7.87 | -39.81 | 287 |
| 52 | MFI reversion · 1h | reversion | 51.84 | -48.16 | 675 | 32.7 | -41.36 | -5.92 | -43.26 | 192 |
| 53 | MACD cross · 1h | trend | 51.29 | -48.71 | 617 | 22.4 | -53.57 | -8.22 | -53.58 | 510 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.62 | -9.83 | -61.95 | 688 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.90 | -9.16 | -57.14 | 594 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.17 | -39.71 | -99.17 | 5499 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.40 | -30.06 | -84.40 | 1409 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.52 | -41.99 | -93.52 | 2328 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.92 | -26.61 | -90.93 | 1866 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -90.01 | -30.53 | -90.01 | 2178 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.68 | -24.28 | -84.68 | 1747 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.96 | -42.85 | -97.96 | 3366 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.24 | -42.83 | -96.24 | 3241 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.29 | -31.28 | -92.35 | 2158 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.56 | -29.89 | -79.56 | 1514 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.28 | -99.73 | 6298 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -93.00 | -32.26 | -93.00 | 2447 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.41 | -32.65 | -93.41 | 2956 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -55.87 | -99.79 | 5941 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.70 | -36.85 | -92.71 | 2155 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.83 | -18.57 | -51.39 | 651 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.87 | -23.70 | -82.87 | 1777 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.39 | -11.31 | -59.39 | 1158 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.90 | -48.10 | -96.91 | 3075 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -29.18 | -3.11 | -38.86 | 215 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.40 | -7.33 | -50.18 | 510 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -52.35 | -99.18 | 5134 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -71.07 | -21.75 | -71.08 | 1214 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.50 | -37.54 | -94.50 | 2654 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.60 | -4.31 | -44.59 | 259 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.67 | -4.64 | -42.32 | 433 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.99 | -29.09 | -83.00 | 1562 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.25 | -99.75 | 6462 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.56 | -28.78 | -92.61 | 2541 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.51 | -20.68 | -85.53 | 2049 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.95 | -28.86 | -91.96 | 2138 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.32 | -45.58 | -98.32 | 4070 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.69 | -40.42 | -90.69 | 2216 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.22 | -28.06 | -67.23 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.20 | -19.76 | -67.20 | 1078 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.70 | -16.08 | -85.97 | 1857 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.51 | -98.25 | 4451 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -84.92 | -99.92 | 8004 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.65 | -5.29 | -44.93 | 288 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T09:00 | OBV trend · 1h | sell | XRP-USD | 13.76 | -0.19 | exit signal |
| 2026-12-14T09:00 | OBV trend · 1h | sell | ETH-USD | 13.77 | -0.16 | exit signal |
| 2026-12-14T09:00 | Heikin-Ashi · 1h | sell | SOL-USD | 13.71 | -0.19 | exit signal |
| 2026-12-14T09:00 | Parabolic SAR · 1h | buy | SOL-USD | 14.22 | — | rebalance up |
| 2026-12-14T09:00 | Parabolic SAR · 1h | sell | XRP-USD | 17.18 | -0.31 | exit signal |
| 2026-12-14T09:00 | Parabolic SAR · 1h | sell | DOGE-USD | 17.00 | -0.25 | exit signal |
| 2026-12-14T09:00 | MACD zero-line · 1h | sell | SOL-USD | 14.95 | -0.20 | exit signal |
| 2026-12-14T09:00 | MACD cross · 1h | sell | SOL-USD | 4.61 | -0.06 | exit signal |
| 2026-12-14T08:25 | OBV trend · 1h | buy | ETH-USD | 2.78 | — | rebalance up |
| 2026-12-14T08:00 | OBV trend · 1h | sell | DOGE-USD | 11.07 | -0.09 | exit signal |
| 2026-12-14T08:00 | MACD cross · 1h | sell | DOGE-USD | 4.23 | -0.05 | exit signal |
| 2026-12-14T08:00 | Triple EMA stack · 1h | sell | DOGE-USD | 13.92 | -0.16 | exit signal |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 6.71 | — | rebalance up |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 13.78 | — | entry |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 11.00 | -0.07 | exit signal |
| 2026-12-14T08:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 10.93 | -0.13 | exit signal |
| 2026-12-14T07:00 | OBV trend · 1h | buy | ETH-USD | 11.15 | — | entry signal |
| 2026-12-14T07:00 | OBV trend · 1h | sell | DOGE-USD | 2.91 | -0.01 | rebalance down |
| 2026-12-14T07:00 | MACD cross · 1h | buy | ETH-USD | 3.95 | — | entry signal |
| 2026-12-14T07:00 | Triple EMA stack · 1h | buy | ETH-USD | 14.07 | — | entry signal |
| 2026-12-14T06:30 | Parabolic SAR · 1h | buy | SOL-USD | 3.56 | — | entry |
| 2026-12-14T06:30 | Parabolic SAR · 1h | sell | ETH-USD | 3.56 | -0.02 | rebalance down |
| 2026-12-14T06:00 | OBV trend · 1h | buy | XRP-USD | 13.95 | — | entry signal |
| 2026-12-14T06:00 | Heikin-Ashi · 1h | buy | SOL-USD | 13.90 | — | entry signal |
| 2026-12-14T06:00 | MACD zero-line · 1h | buy | SOL-USD | 15.15 | — | entry signal |
| 2026-12-14T06:00 | MACD cross · 1h | buy | DOGE-USD | 4.28 | — | entry signal |
| 2026-12-14T06:00 | Triple EMA stack · 1h | buy | DOGE-USD | 14.09 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 7.10 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | buy | DOGE-USD | 11.06 | — | entry signal |
| 2026-12-14T06:00 | EMA 9/21 cross · 1h | sell | XRP-USD | 2.79 | -0.01 | rebalance down |
| 2026-12-14T05:00 | MACD cross · 1h | buy | SOL-USD | 4.67 | — | entry signal |
| 2026-12-14T04:00 | OBV trend · 1h | sell | XRP-USD | 13.83 | -0.17 | exit signal |
| 2026-12-14T03:01 | Connors RSI(2) · 1h | sell | BTC-USD | 18.20 | -0.07 | exit signal |
| 2026-12-14T03:01 | OBV trend · 1h | buy | XRP-USD | 14.00 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | XRP-USD | 17.49 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | ETH-USD | 17.89 | — | entry signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | XRP-USD | 3.02 | -0.06 | stop-loss |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | ETH-USD | 13.98 | -0.18 | exit signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | DOGE-USD | 12.06 | -0.20 | exit signal |
| 2026-12-14T02:00 | ROC + volume · 1h | sell | XRP-USD | 13.68 | -0.20 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 09:24:05.000126+00:00 -> 2026-12-14 09:34:05.000126+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

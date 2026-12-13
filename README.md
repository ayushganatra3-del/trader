# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-13T15:10:05.000161+00:00 · 96007 ticks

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

Today: 13620 decisions in 2724 calls, $0.1898 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-13T15:10 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-13T15:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-13T15:10 | 1 / 3 / 1 | ETH-USD 68% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SOXL | 2.03 | +13.14% | 5 |
| RSI(14) reversion | ETHU | 1.98 | +7.71% | 8 |
| Supertrend | TNA | 1.88 | +2.21% | 4 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| MACD zero-line | UPRO | 1.81 | +2.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.46 | 2.75 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.03 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.62 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.59 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.27 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.30 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.16 | -0.18 | -13.58 | 65 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.42 | -7.99 | -8.83 | 51 |
| 14 | Agent (rotation) | meta | 90.34 | -9.66 | 331 | 32.6 | -1.91 | -0.43 | -9.30 | 236 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.68 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.59 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.37 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.23 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.25 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.24 | -5.98 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.24 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.22 | -1.12 | -11.99 | 92 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.69 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.60 | -3.42 | -17.13 | 669 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.29 | -3.88 | -24.36 | 155 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -21.09 | -4.49 | -23.45 | 216 |
| 28 | Connors RSI(2) · 1h | reversion | 73.13 | -26.87 | 286 | 39.9 | -16.68 | -6.72 | -17.99 | 79 |
| 29 | Parabolic SAR · 1h | trend | 72.28 | -27.72 | 278 | 29.5 | -26.37 | -5.54 | -27.32 | 190 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.75 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.41 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.97 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.19 | -31.82 | 181 | 24.3 | -29.39 | -6.74 | -30.42 | 136 |
| 34 | Ichimoku · 1h | trend | 67.98 | -32.02 | 144 | 14.6 | -28.24 | -6.86 | -28.39 | 96 |
| 35 | Donchian 55/20 · 1h | breakout | 67.79 | -32.21 | 120 | 13.3 | -32.30 | -8.09 | -32.48 | 81 |
| 36 | ADX DI cross · 1h | trend | 67.17 | -32.83 | 339 | 20.6 | -40.37 | -6.84 | -41.79 | 303 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.06 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.86 | -36.14 | 266 | 21.8 | -37.75 | -6.29 | -38.54 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.66 | -4.16 | -64.47 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.39 | -38.61 | 264 | 24.2 | -36.61 | -9.10 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 61.27 | -38.73 | 245 | 16.7 | -39.84 | -8.01 | -40.38 | 187 |
| 42 | Hold BTC | benchmark | 60.99 | -39.01 | 7 | 14.3 | -42.25 | -4.57 | -51.56 | 1 |
| 43 | MACD zero-line · 1h | trend | 60.76 | -39.23 | 244 | 21.7 | -32.15 | -7.43 | -32.15 | 190 |
| 44 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -38.52 | -4.00 | -40.01 | 441 |
| 45 | EMA 20/50 cross · 1h | trend | 60.10 | -39.90 | 168 | 9.5 | -36.70 | -9.07 | -37.82 | 119 |
| 46 | Donchian 20/10 · 1h | breakout | 59.53 | -40.47 | 235 | 19.1 | -38.01 | -7.41 | -38.01 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 57.35 | -42.65 | 710 | 24.8 | -42.66 | -7.23 | -43.39 | 613 |
| 48 | Triple EMA stack · 1h | trend | 56.99 | -43.01 | 218 | 14.2 | -39.00 | -8.87 | -39.35 | 149 |
| 49 | OBV trend · 1h | momentum | 56.45 | -43.55 | 421 | 19.2 | -42.48 | -9.55 | -42.68 | 211 |
| 50 | EMA 9/21 cross · 1h | trend | 55.91 | -44.09 | 369 | 13.8 | -39.64 | -7.98 | -40.12 | 290 |
| 51 | ROC + volume · 1h | momentum | 55.73 | -44.27 | 565 | 26.9 | -40.52 | -7.23 | -40.85 | 312 |
| 52 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.84 | -5.88 | -42.76 | 191 |
| 53 | MACD cross · 1h | trend | 51.47 | -48.53 | 613 | 22.5 | -53.85 | -8.37 | -53.93 | 509 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.64 | -9.96 | -62.16 | 690 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.68 | -9.21 | -57.15 | 589 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -36.94 | -99.05 | 5420 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.67 | -28.78 | -83.79 | 1400 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.12 | -40.16 | -93.13 | 2309 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.38 | -25.59 | -90.58 | 1858 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.38 | -29.12 | -89.50 | 2168 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.07 | -24.77 | -85.07 | 1759 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.77 | -40.54 | -97.78 | 3342 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.03 | -41.64 | -96.03 | 3228 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.30 | -31.96 | -92.30 | 2153 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.06 | -29.33 | -79.06 | 1501 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -52.65 | -99.73 | 6294 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.67 | -31.54 | -92.73 | 2443 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.56 | -34.44 | -93.56 | 2971 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -57.13 | -99.78 | 5940 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.39 | -36.13 | -92.43 | 2146 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.66 | -18.78 | -51.05 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.35 | -23.32 | -82.56 | 1771 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.96 | -11.27 | -59.14 | 1151 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.82 | -47.26 | -96.83 | 3067 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -31.30 | -3.18 | -38.87 | 207 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.33 | -7.38 | -50.22 | 506 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.19 | -53.73 | -99.19 | 5132 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.71 | -21.53 | -70.72 | 1210 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.33 | -37.24 | -94.33 | 2650 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.57 | -4.66 | -42.38 | 430 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.18 | -4.84 | -47.14 | 266 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.37 | -28.49 | -82.56 | 1560 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.65 | -99.75 | 6460 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.87 | -29.39 | -92.91 | 2547 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.16 | -21.19 | -86.18 | 2057 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.93 | -28.81 | -91.93 | 2144 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -46.91 | -98.37 | 4063 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.53 | -40.25 | -90.60 | 2223 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.36 | -28.54 | -67.38 | 760 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.10 | -19.76 | -67.20 | 1081 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.23 | -16.32 | -86.48 | 1863 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.26 | -44.58 | -98.26 | 4446 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -91.03 | -99.92 | 7999 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.72 | -5.35 | -45.13 | 289 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-13T15:05 | OBV trend · 1h | sell | ETH-USD | 2.82 | -0.01 | rebalance down |
| 2026-12-13T15:00 | OBV trend · 1h | buy | BTC-USD | 11.29 | — | entry signal |
| 2026-12-13T14:00 | Connors RSI(2) · 1h | sell | XRP-USD | 18.29 | -0.02 | exit signal |
| 2026-12-13T14:00 | Connors RSI(2) · 1h | sell | BTC-USD | 18.27 | -0.03 | exit signal |
| 2026-12-13T14:00 | OBV trend · 1h | buy | XRP-USD | 14.14 | — | entry signal |
| 2026-12-13T14:00 | OBV trend · 1h | buy | ETH-USD | 14.14 | — | entry signal |
| 2026-12-13T13:00 | OBV trend · 1h | sell | ETH-USD | 11.45 | 0.01 | exit signal |
| 2026-12-13T13:00 | OBV trend · 1h | sell | DOGE-USD | 14.09 | -0.14 | exit signal |
| 2026-12-13T13:00 | Parabolic SAR · 1h | sell | ETH-USD | 18.07 | -0.09 | exit signal |
| 2026-12-13T13:00 | MACD cross · 1h | sell | DOGE-USD | 4.65 | -0.05 | exit signal |
| 2026-12-13T12:30 | Donchian 55/20 · 1h | sell | DOGE-USD | 16.85 | -0.30 | stop-loss |
| 2026-12-13T12:30 | Donchian 20/10 · 1h | sell | DOGE-USD | 14.79 | -0.26 | stop-loss |
| 2026-12-13T12:25 | Donchian 55/20 · 1h | sell | ETH-USD | 16.43 | -0.25 | stop-loss |
| 2026-12-13T12:25 | Donchian 20/10 · 1h | sell | ETH-USD | 13.53 | -0.22 | stop-loss |
| 2026-12-13T12:25 | RSI momentum · 1h | buy | BTC-USD | 3.52 | — | rebalance up |
| 2026-12-13T12:25 | RSI momentum · 1h | sell | SOL-USD | 3.52 | -0.08 | stop-loss |
| 2026-12-13T12:10 | ROC + volume · 1h | sell | ETH-USD | 13.89 | -0.23 | stop-loss |
| 2026-12-13T12:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.28 | — | entry signal |
| 2026-12-13T12:00 | OBV trend · 1h | buy | DOGE-USD | 2.84 | — | rebalance up |
| 2026-12-13T12:00 | OBV trend · 1h | sell | BTC-USD | 11.36 | -0.10 | exit signal |
| 2026-12-13T12:00 | Ichimoku · 1h | sell | DOGE-USD | 16.84 | -0.36 | stop-loss |
| 2026-12-13T12:00 | Parabolic SAR · 1h | sell | DOGE-USD | 14.48 | -0.06 | exit signal |
| 2026-12-13T12:00 | MACD zero-line · 1h | sell | SOL-USD | 15.02 | -0.23 | exit signal |
| 2026-12-13T12:00 | MACD cross · 1h | sell | XRP-USD | 3.65 | -0.03 | exit signal |
| 2026-12-13T12:00 | MACD cross · 1h | sell | SOL-USD | 3.64 | -0.04 | exit signal |
| 2026-12-13T12:00 | MACD cross · 1h | sell | ETH-USD | 4.28 | -0.02 | exit signal |
| 2026-12-13T11:00 | Agent (rotation) | sell | ETH-USD | 7.50 | -0.04 | selected signal exited |
| 2026-12-13T11:00 | Agent (rotation) | sell | DOGE-USD | 7.51 | -0.03 | selected signal exited |
| 2026-12-13T11:00 | Connors RSI(2) · 1h | buy | XRP-USD | 18.31 | — | entry signal |
| 2026-12-13T11:00 | Connors RSI(2) · 1h | buy | BTC-USD | 18.31 | — | entry signal |
| 2026-12-13T11:00 | Three white soldiers · 1h | sell | ETH-USD | 24.01 | -0.12 | exit signal |
| 2026-12-13T11:00 | Three white soldiers · 1h | sell | DOGE-USD | 24.05 | -0.08 | exit signal |
| 2026-12-13T11:00 | Ichimoku · 1h | sell | ETH-USD | 16.95 | -0.25 | exit signal |
| 2026-12-13T11:00 | ADX DI cross · 1h | sell | BTC-USD | 16.66 | -0.17 | exit signal |
| 2026-12-13T11:00 | Parabolic SAR · 1h | buy | ETH-USD | 3.63 | — | rebalance up |
| 2026-12-13T11:00 | Parabolic SAR · 1h | sell | XRP-USD | 10.11 | -0.08 | exit signal |
| 2026-12-13T11:00 | Parabolic SAR · 1h | sell | BTC-USD | 14.36 | -0.17 | exit signal |
| 2026-12-13T10:50 | Donchian 55/20 · 1h | buy | ETH-USD | 5.43 | — | rebalance up |
| 2026-12-13T10:50 | Donchian 55/20 · 1h | buy | DOGE-USD | 5.71 | — | rebalance up |
| 2026-12-13T10:50 | Donchian 55/20 · 1h | sell | XRP-USD | 11.14 | -0.08 | stop-loss |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-15 15:10:05.000161+00:00 -> 2026-12-13 15:20:05.000161+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

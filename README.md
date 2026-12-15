# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T18:05:05.000150+00:00 · 99032 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 343, win rate 38.8%, fees £8.62, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-15 | UTI 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12%, BPRE 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.72 · VIX 24.61 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 32088 decisions in 3222 calls, $0.4048 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T18:05 | 11 / 16 / 3 | AMD 21%, SOXL 16%, BITX 16%, TNA 15% |  |
| Breezy | 2026-12-15T18:05 | 0 / 30 / 0 | cash |  |
| Boozy | 2026-12-15T18:05 | 7 / 22 / 1 | BITX 80% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |
| Candlestick reversal | SQQQ | 1.65 | +9.21% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.20 | 13.20 | 0 | — | 5.24 | 1.74 | -7.06 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 1.53 | 0.42 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.71 | 3.27 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.59 | -0.41 | 0 | — | -3.69 | -0.86 | -8.76 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.36 | -2.64 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 96.08 | -3.92 | 81 | 45.7 | -0.41 | 0.12 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.39 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.12 | -6.88 | 0 | — | -9.57 | -2.41 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.07 | -8.93 | 342 | 32.2 | -3.85 | -1.03 | -8.94 | 250 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.66 | -7.25 | -8.66 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 88.84 | -11.16 | 0 | — | -12.27 | -2.49 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 17 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 88.22 | -11.78 | 55 | 23.6 | -13.72 | -1.87 | -27.00 | 43 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -9.88 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.66 | -14.34 | 601 | 34.9 | -2.66 | -0.67 | -10.11 | 499 |
| 20 | Trend pullback · 1h | trend | 85.15 | -14.85 | 133 | 21.8 | -8.96 | -6.99 | -10.67 | 21 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -14.98 | -5.37 | -14.98 | 59 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.29 | -20.71 | 27 | 22.2 | -15.60 | -4.05 | -16.35 | 19 |
| 25 | Opening range 15m | breakout | 75.09 | -24.91 | 789 | 32.4 | -13.54 | -3.51 | -17.90 | 651 |
| 26 | Agent | meta | 74.65 | -25.35 | 343 | 38.8 | -18.76 | -3.91 | -23.45 | 208 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.98 | -28.02 | 3 | 0.0 | -17.02 | -1.87 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.12 | -30.88 | 286 | 29.0 | -29.68 | -6.23 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.04 | -31.96 | 120 | 13.3 | -31.76 | -8.02 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.26 | -6.78 | -29.70 | 138 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.63 | -34.37 | 342 | 20.5 | -42.35 | -7.48 | -42.89 | 292 |
| 36 | Daily: Momentum burst | daily | 65.08 | -34.92 | 40 | 15.0 | -37.03 | -5.04 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 64.45 | -35.55 | 43 | 27.9 | -58.75 | -3.60 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 64.18 | -35.82 | 34 | 35.3 | -64.95 | -3.31 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.88 | -37.12 | 272 | 21.7 | -36.61 | -6.17 | -39.34 | 205 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.33 | -9.00 | -37.12 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.11 | -7.82 | -33.11 | 178 |
| 42 | RSI momentum · 1h | momentum | 59.80 | -40.20 | 250 | 16.8 | -38.21 | -7.77 | -38.71 | 175 |
| 43 | Stochastic reversion · 1h | reversion | 59.00 | -41.00 | 561 | 36.0 | -36.85 | -3.80 | -39.37 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 58.98 | -41.02 | 172 | 9.9 | -40.59 | -8.65 | -40.88 | 116 |
| 45 | Donchian 20/10 · 1h | breakout | 58.93 | -41.06 | 236 | 19.5 | -37.98 | -7.39 | -38.86 | 179 |
| 46 | Hold BTC | benchmark | 58.02 | -41.98 | 7 | 14.3 | -44.57 | -5.06 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.63 | -43.37 | 725 | 24.6 | -42.99 | -7.44 | -43.42 | 611 |
| 48 | Triple EMA stack · 1h | trend | 55.63 | -44.37 | 225 | 13.8 | -39.15 | -8.27 | -39.42 | 151 |
| 49 | OBV trend · 1h | momentum | 54.46 | -45.55 | 437 | 19.0 | -46.29 | -9.66 | -46.52 | 209 |
| 50 | ROC + volume · 1h | momentum | 53.86 | -46.14 | 573 | 26.9 | -40.84 | -7.29 | -41.52 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.31 | -46.69 | 380 | 13.4 | -40.52 | -7.94 | -41.76 | 285 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.97 | -9.65 | -61.11 | 656 |
| 53 | MFI reversion · 1h | reversion | 50.96 | -49.04 | 699 | 32.6 | -37.00 | -5.32 | -41.02 | 186 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.13 | -9.18 | -56.16 | 593 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.85 | -99.16 | 5476 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.69 | -29.26 | -83.83 | 1376 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.04 | -39.25 | -93.09 | 2293 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.18 | -26.18 | -90.30 | 1831 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.41 | -30.06 | -89.48 | 2140 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.93 | -25.05 | -84.98 | 1754 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -42.39 | -97.80 | 3307 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.94 | -40.48 | -95.96 | 3186 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.96 | -31.38 | -92.03 | 2077 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.94 | -28.43 | -79.07 | 1492 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.26 | -99.75 | 6226 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.06 | -8.48 | -54.53 | 497 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.52 | -32.04 | -92.60 | 2414 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.74 | -93.40 | 2951 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.05 | -99.79 | 5831 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.25 | -36.28 | -92.30 | 2126 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.33 | -18.39 | -51.33 | 640 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.40 | -23.67 | -82.69 | 1779 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.83 | -11.46 | -59.07 | 1150 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.93 | -96.79 | 3042 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -47.54 | -4.86 | -50.27 | 251 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.72 | -6.87 | -47.04 | 478 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -54.49 | -99.22 | 5075 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.44 | -21.50 | -70.57 | 1194 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.27 | -37.58 | -94.31 | 2618 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.22 | -4.56 | -40.84 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.68 | -5.02 | -45.76 | 259 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.28 | -28.43 | -82.37 | 1538 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -59.83 | -99.76 | 6373 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.12 | -29.25 | -93.21 | 2530 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.31 | -21.13 | -86.72 | 2010 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.73 | -29.11 | -91.83 | 2091 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.72 | -98.38 | 4024 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.56 | -41.54 | -90.56 | 2198 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.49 | -28.19 | -66.49 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.54 | -19.56 | -67.00 | 1071 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.54 | -16.64 | -86.76 | 1864 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -45.11 | -98.28 | 4393 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.90 | -99.91 | 7853 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.53 | -5.28 | -42.63 | 265 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T18:05 | Opening range 30m | buy | ETHU | 12.98 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | buy | BITX | 17.14 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | buy | AMD | 17.14 | — | entry signal |
| 2026-12-15T18:05 | Opening range 30m | sell | PLTR | 4.42 | 0.03 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | buy | BITX | 15.02 | — | entry signal |
| 2026-12-15T18:05 | Opening range 15m | buy | AMD | 15.02 | — | entry signal |
| 2026-12-15T18:05 | Opening range 15m | sell | SQQQ | 3.89 | 0.01 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | sell | PLTR | 3.84 | 0.03 | rebalance down |
| 2026-12-15T18:05 | Opening range 15m | sell | ETHU | 3.94 | 0.04 | rebalance down |
| 2026-12-15T17:55 | Agent | sell | MSTR | 14.98 | 0.06 | selected signal exited |
| 2026-12-15T17:50 | Opening range 15m | buy | ETHU | 18.74 | — | entry signal |
| 2026-12-15T17:40 | Agent | sell | SQQQ | 14.98 | 0.13 | selected signal exited |
| 2026-12-15T17:35 | Agent | buy | MSTR | 14.92 | — | following MFI reversion |
| 2026-12-15T17:30 | Heikin-Ashi · 1h | buy | PLTR | 14.13 | — | entry signal |
| 2026-12-15T17:25 | Agent | sell | SQQQ | 14.92 | 0.04 | rebalance down |
| 2026-12-15T17:20 | MFI reversion · 1h | buy | TSLA | 5.11 | — | rebalance up |
| 2026-12-15T17:20 | MFI reversion · 1h | sell | MSFT | 10.10 | -0.13 | stop-loss |
| 2026-12-15T17:20 | Stochastic reversion · 1h | buy | TQQQ | 3.66 | — | entry |
| 2026-12-15T17:20 | Stochastic reversion · 1h | sell | MSFT | 3.43 | -0.09 | stop-loss |
| 2026-12-15T17:10 | MFI reversion · 1h | buy | TSLA | 5.03 | — | entry |
| 2026-12-15T16:45 | Agent | buy | SQQQ | 14.85 | — | rebalance up |
| 2026-12-15T16:45 | MFI reversion · 1h | buy | MSFT | 2.96 | — | rebalance up |
| 2026-12-15T16:45 | MFI reversion · 1h | buy | GOOGL | 2.91 | — | rebalance up |
| 2026-12-15T16:45 | MFI reversion · 1h | sell | AMZN | 7.24 | -0.03 | target is flat |
| 2026-12-15T16:40 | Opening range 30m | buy | SQQQ | 21.39 | — | entry signal |
| 2026-12-15T16:30 | Agent | buy | SQQQ | 14.88 | — | following Z-score reversion, RSI(14) reversion, CCI reversion |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | TNA | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | SOXL | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | QQQ | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | NVDA | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | IWM | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | buy | AAPL | 3.46 | — | entry signal |
| 2026-12-15T16:30 | Stochastic reversion · 1h | sell | TSLA | 3.05 | 0.06 | rebalance down |
| 2026-12-15T16:30 | Stochastic reversion · 1h | sell | TECL | 3.09 | -0.06 | rebalance down |
| 2026-12-15T16:30 | Stochastic reversion · 1h | sell | PLTR | 3.28 | 0.07 | rebalance down |
| 2026-12-15T16:30 | Stochastic reversion · 1h | sell | MSFT | 3.03 | -0.05 | rebalance down |
| 2026-12-15T16:30 | Stochastic reversion · 1h | sell | LABU | 3.01 | -0.06 | rebalance down |
| 2026-12-15T16:30 | Stochastic reversion · 1h | sell | BITX | 3.09 | -0.10 | rebalance down |
| 2026-12-15T16:30 | Stochastic reversion · 1h | sell | AMZN | 3.09 | 0.02 | rebalance down |
| 2026-12-15T16:30 | OBV trend · 1h | sell | SQQQ | 13.74 | 0.17 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 18:05:05.000150+00:00 -> 2026-12-15 18:15:05.000150+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

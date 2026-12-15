# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T17:35:05.000162+00:00 · 99002 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.57 (-25.43%)

Closed trades 341, win rate 38.4%, fees £8.61, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSTR | 14.91 | -0.01 |
| SQQQ | 14.97 | +0.12 |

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

Today: 29385 decisions in 3132 calls, $0.3733 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T17:35 | 1 / 6 / 23 | cash |  |
| Breezy | 2026-12-15T17:35 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-15T17:35 | 5 / 20 / 5 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |
| MFI reversion | MSTR | 1.69 | +3.02% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.31 | 13.31 | 0 | — | 5.59 | 1.78 | -7.06 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 1.53 | 0.42 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.71 | 3.27 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.36 | -0.65 | 0 | — | -4.01 | -0.92 | -8.76 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.36 | -2.64 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.37 | -0.24 | -4.14 | 21 |
| 10 | Copy: Insider buying | copy | 95.91 | -4.09 | 81 | 45.7 | -0.60 | 0.09 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.53 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.87 | -7.13 | 0 | — | -9.83 | -2.48 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.01 | -8.99 | 342 | 32.2 | -3.91 | -1.05 | -8.94 | 250 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.66 | -7.25 | -8.66 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.19 | -10.81 | 0 | — | -11.65 | -2.34 | -14.29 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.02 | -10.98 | 55 | 23.6 | -12.93 | -1.73 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -10.28 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.73 | -14.27 | 601 | 34.9 | -2.62 | -0.66 | -10.11 | 496 |
| 20 | Trend pullback · 1h | trend | 85.34 | -14.66 | 133 | 21.8 | -8.76 | -6.82 | -10.67 | 21 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -15.97 | -5.64 | -15.97 | 60 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.41 | -20.59 | 27 | 22.2 | -15.75 | -4.00 | -16.50 | 19 |
| 25 | Opening range 15m | breakout | 74.93 | -25.07 | 789 | 32.4 | -13.72 | -3.56 | -17.90 | 648 |
| 26 | Agent | meta | 74.57 | -25.43 | 341 | 38.4 | -19.00 | -3.98 | -23.45 | 209 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 72.00 | -28.00 | 3 | 0.0 | -17.00 | -1.87 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.22 | -30.78 | 286 | 29.0 | -29.57 | -6.20 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.15 | -31.85 | 120 | 13.3 | -31.65 | -7.98 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.25 | -6.73 | -29.94 | 137 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.56 | -34.44 | 342 | 20.5 | -42.54 | -7.52 | -43.15 | 293 |
| 36 | Daily: Momentum burst | daily | 65.25 | -34.75 | 40 | 15.0 | -36.89 | -5.02 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 65.03 | -34.97 | 43 | 27.9 | -58.38 | -3.55 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 64.09 | -35.91 | 34 | 35.3 | -64.99 | -3.31 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.64 | -37.36 | 272 | 21.7 | -36.68 | -6.25 | -39.00 | 203 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.39 | -9.01 | -37.18 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.12 | -7.82 | -33.12 | 178 |
| 42 | RSI momentum · 1h | momentum | 59.73 | -40.27 | 250 | 16.8 | -38.28 | -7.80 | -38.71 | 175 |
| 43 | EMA 20/50 cross · 1h | trend | 58.94 | -41.06 | 172 | 9.9 | -40.63 | -8.67 | -40.88 | 116 |
| 44 | Donchian 20/10 · 1h | breakout | 58.87 | -41.13 | 236 | 19.5 | -38.03 | -7.40 | -38.84 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.51 | -41.49 | 561 | 36.0 | -37.43 | -3.88 | -39.36 | 436 |
| 46 | Hold BTC | benchmark | 57.29 | -42.71 | 7 | 14.3 | -45.23 | -5.17 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.49 | -43.51 | 725 | 24.6 | -43.12 | -7.47 | -43.42 | 611 |
| 48 | Triple EMA stack · 1h | trend | 55.59 | -44.41 | 225 | 13.8 | -39.20 | -8.29 | -39.42 | 151 |
| 49 | OBV trend · 1h | momentum | 54.41 | -45.59 | 437 | 19.0 | -46.33 | -9.67 | -46.52 | 209 |
| 50 | ROC + volume · 1h | momentum | 53.92 | -46.08 | 573 | 26.9 | -40.78 | -7.27 | -41.52 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.32 | -46.68 | 380 | 13.4 | -40.55 | -7.95 | -41.76 | 285 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.31 | -9.78 | -61.11 | 655 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.20 | -9.20 | -55.95 | 592 |
| 54 | MFI reversion · 1h | reversion | 50.66 | -49.34 | 699 | 32.6 | -37.67 | -5.46 | -41.02 | 187 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.17 | -39.86 | -99.17 | 5476 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.88 | -29.60 | -83.92 | 1379 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.01 | -39.46 | -93.04 | 2290 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.23 | -26.28 | -90.34 | 1824 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.53 | -30.30 | -89.54 | 2137 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.91 | -24.97 | -84.98 | 1751 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -42.53 | -97.81 | 3308 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.95 | -40.68 | -95.96 | 3186 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.98 | -31.57 | -92.05 | 2080 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.95 | -28.38 | -79.06 | 1491 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.20 | -99.75 | 6223 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.26 | -8.53 | -54.47 | 496 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.58 | -32.25 | -92.58 | 2411 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.39 | -33.74 | -93.41 | 2951 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.26 | -99.79 | 5829 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.28 | -36.35 | -92.28 | 2121 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.40 | -18.56 | -51.33 | 638 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.44 | -23.71 | -82.69 | 1771 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.06 | -11.54 | -59.06 | 1151 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.94 | -96.78 | 3033 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -52.13 | -5.36 | -54.12 | 252 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.19 | -6.98 | -47.04 | 478 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.43 | -99.22 | 5078 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.47 | -21.41 | -70.47 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -37.72 | -94.33 | 2614 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.75 | -4.65 | -40.84 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.63 | -5.17 | -46.15 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.22 | -28.40 | -82.35 | 1531 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.92 | -99.76 | 6383 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.18 | -29.33 | -93.21 | 2529 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.59 | -21.19 | -86.73 | 2037 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.91 | -29.22 | -91.91 | 2098 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.77 | -98.38 | 4022 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.58 | -41.05 | -90.58 | 2200 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.46 | -28.15 | -66.46 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.51 | -19.51 | -66.91 | 1071 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.66 | -16.67 | -86.79 | 1869 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -45.20 | -98.28 | 4395 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.45 | -99.91 | 7856 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.98 | -5.35 | -42.63 | 264 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-15T16:30 | Heikin-Ashi · 1h | buy | META | 14.15 | — | entry signal |
| 2026-12-15T16:30 | EMA 9/21 cross · 1h | buy | AMZN | 13.34 | — | entry signal |
| 2026-12-15T16:30 | Opening range 15m | sell | ETHU | 18.47 | -0.27 | exit signal |
| 2026-12-15T16:25 | Opening range 15m | buy | ETHU | 18.74 | — | entry signal |
| 2026-12-15T16:20 | Opening range 30m | buy | PLTR | 21.41 | — | entry signal |
| 2026-12-15T16:20 | Opening range 30m | sell | SQQQ | 21.10 | -0.41 | stop-loss |
| 2026-12-15T16:20 | Opening range 15m | buy | PLTR | 18.73 | — | entry signal |
| 2026-12-15T16:15 | MFI reversion · 1h | buy | SOL-USD | 3.41 | — | rebalance up |
| 2026-12-15T16:15 | MFI reversion · 1h | buy | ETH-USD | 3.36 | — | rebalance up |
| 2026-12-15T16:15 | MFI reversion · 1h | buy | BTC-USD | 3.33 | — | rebalance up |
| 2026-12-15T16:15 | MFI reversion · 1h | sell | TQQQ | 7.28 | -0.24 | target is flat |
| 2026-12-15T16:01 | Agent (rotation) | sell | XRP-USD | 7.51 | -0.08 | selected signal exited |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 17:35:05.000162+00:00 -> 2026-12-15 17:45:05.000162+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

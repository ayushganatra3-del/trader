# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T16:35:05.000135+00:00 · 98942 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.47 (-25.53%)

Closed trades 341, win rate 38.4%, fees £8.59, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 14.93 | +0.05 |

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

Today: 24006 decisions in 2952 calls, $0.3104 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T16:35 | 1 / 4 / 25 | cash |  |
| Breezy | 2026-12-15T16:35 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-15T16:35 | 3 / 21 / 6 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| VWAP reversion | ETHU | 2.26 | +5.77% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.39 | 13.39 | 0 | — | 5.95 | 1.80 | -7.06 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 6.20 | 1.06 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.75 | 3.28 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.94 | -0.06 | 0 | — | -4.11 | -0.78 | -8.76 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.37 | -2.63 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.20 | -3.80 | 81 | 45.7 | -0.28 | 0.14 | -13.58 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.37 | -0.24 | -4.14 | 21 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.62 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.18 | -6.82 | 0 | — | -9.59 | -2.40 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.13 | -8.87 | 342 | 32.2 | -3.18 | -0.83 | -8.94 | 249 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.24 | -10.76 | 0 | — | -12.44 | -2.53 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 17 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 88.42 | -11.58 | 55 | 23.6 | -13.53 | -1.84 | -27.00 | 43 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -10.54 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.58 | -14.42 | 601 | 34.9 | -2.74 | -0.69 | -10.11 | 495 |
| 20 | Trend pullback · 1h | trend | 85.20 | -14.80 | 133 | 21.8 | -8.92 | -6.96 | -10.67 | 21 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.33 | -5.75 | -16.33 | 61 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.40 | -20.60 | 27 | 22.2 | -15.97 | -4.01 | -16.89 | 19 |
| 25 | Opening range 15m | breakout | 74.75 | -25.25 | 789 | 32.4 | -13.92 | -3.62 | -17.83 | 648 |
| 26 | Agent | meta | 74.47 | -25.53 | 341 | 38.4 | -18.97 | -3.97 | -23.45 | 208 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.54 | -27.46 | 3 | 0.0 | -16.81 | -1.78 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.20 | -8.50 | -19.40 | 53 |
| 31 | Parabolic SAR · 1h | trend | 69.18 | -30.82 | 286 | 29.0 | -29.62 | -6.21 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.14 | -31.86 | 120 | 13.3 | -31.66 | -7.98 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.10 | -6.68 | -29.96 | 136 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.66 | -34.34 | 342 | 20.5 | -42.24 | -7.45 | -42.80 | 292 |
| 36 | Daily: Momentum burst | daily | 65.12 | -34.88 | 40 | 15.0 | -37.00 | -5.04 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 64.59 | -35.41 | 43 | 27.9 | -58.66 | -3.59 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 64.01 | -35.99 | 34 | 35.3 | -65.04 | -3.32 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.46 | -37.54 | 272 | 21.7 | -38.45 | -6.62 | -39.00 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.41 | -9.01 | -37.19 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.13 | -7.79 | -33.13 | 179 |
| 42 | RSI momentum · 1h | momentum | 59.82 | -40.18 | 250 | 16.8 | -38.03 | -7.70 | -38.55 | 175 |
| 43 | EMA 20/50 cross · 1h | trend | 59.04 | -40.96 | 172 | 9.9 | -40.10 | -8.50 | -40.45 | 114 |
| 44 | Donchian 20/10 · 1h | breakout | 58.95 | -41.05 | 236 | 19.5 | -37.85 | -7.34 | -38.75 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.69 | -41.31 | 560 | 36.1 | -36.49 | -3.73 | -39.36 | 444 |
| 46 | Hold BTC | benchmark | 57.32 | -42.68 | 7 | 14.3 | -45.33 | -5.16 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.60 | -43.40 | 725 | 24.6 | -43.04 | -7.45 | -43.33 | 610 |
| 48 | Triple EMA stack · 1h | trend | 55.68 | -44.32 | 225 | 13.8 | -38.72 | -8.18 | -39.04 | 149 |
| 49 | OBV trend · 1h | momentum | 54.51 | -45.49 | 437 | 19.0 | -46.33 | -9.61 | -46.61 | 207 |
| 50 | ROC + volume · 1h | momentum | 53.87 | -46.13 | 573 | 26.9 | -40.98 | -7.32 | -41.66 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.37 | -46.63 | 380 | 13.4 | -40.64 | -7.93 | -41.95 | 289 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.48 | -9.78 | -61.08 | 668 |
| 53 | MFI reversion · 1h | reversion | 50.76 | -49.24 | 697 | 32.7 | -37.41 | -5.41 | -41.02 | 186 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.57 | -8.95 | -55.78 | 592 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.80 | -99.14 | 5443 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.91 | -29.59 | -83.96 | 1385 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.00 | -39.20 | -93.05 | 2289 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.35 | -26.39 | -90.47 | 1830 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.48 | -30.17 | -89.50 | 2136 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.89 | -24.92 | -84.94 | 1747 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -42.31 | -97.82 | 3305 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -40.87 | -95.99 | 3187 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.06 | -31.91 | -92.15 | 2093 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.17 | -28.60 | -79.18 | 1494 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.24 | -99.74 | 6218 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.25 | -8.52 | -54.45 | 493 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.57 | -32.14 | -92.57 | 2410 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.81 | -93.39 | 2951 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.14 | -99.79 | 5828 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.28 | -36.22 | -92.31 | 2122 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.51 | -18.56 | -51.33 | 639 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.40 | -23.64 | -82.59 | 1763 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.09 | -11.55 | -59.09 | 1148 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -47.87 | -96.80 | 3036 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -47.96 | -5.22 | -51.24 | 249 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.22 | -6.98 | -47.04 | 478 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.47 | -99.22 | 5088 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.37 | -21.39 | -70.40 | 1190 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -37.66 | -94.32 | 2615 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.41 | -4.59 | -40.86 | 427 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.21 | -5.10 | -45.75 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.25 | -28.47 | -82.36 | 1532 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.87 | -99.76 | 6381 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.05 | -29.25 | -93.08 | 2532 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.51 | -21.38 | -86.71 | 2016 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.88 | -29.23 | -91.88 | 2122 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.76 | -98.38 | 4033 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.57 | -41.50 | -90.57 | 2207 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.39 | -28.04 | -66.39 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.55 | -19.55 | -66.90 | 1070 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.64 | -16.66 | -86.78 | 1863 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.28 | -45.15 | -98.28 | 4405 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.13 | -99.91 | 7853 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -37.01 | -4.57 | -41.47 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-15T16:01 | Three white soldiers · 1h | sell | XRP-USD | 23.84 | -0.24 | exit signal |
| 2026-12-15T16:01 | Bollinger breakout · 1h | sell | TSLA | 15.46 | 0.13 | stop-loss |
| 2026-12-15T16:01 | Heikin-Ashi · 1h | sell | XRP-USD | 14.04 | -0.23 | exit signal |
| 2026-12-15T15:50 | Stochastic reversion · 1h | buy | UPRO | 1.71 | — | entry |
| 2026-12-15T15:50 | Stochastic reversion · 1h | buy | SPY | 4.82 | — | rebalance up |
| 2026-12-15T15:50 | Stochastic reversion · 1h | sell | AAPL | 6.53 | -0.09 | stop-loss |
| 2026-12-15T15:45 | MFI reversion · 1h | buy | AMZN | 7.27 | — | entry |
| 2026-12-15T15:45 | MFI reversion · 1h | sell | QQQ | 7.27 | -0.09 | target is flat |
| 2026-12-15T15:30 | MFI reversion · 1h | buy | MSFT | 7.27 | — | entry signal |
| 2026-12-15T15:30 | MFI reversion · 1h | sell | TSLA | 6.51 | 0.11 | exit signal |
| 2026-12-15T15:30 | Stochastic reversion · 1h | buy | SPY | 1.06 | — | entry signal |
| 2026-12-15T15:30 | Stochastic reversion · 1h | buy | MSTR | 5.34 | — | entry signal |
| 2026-12-15T15:30 | Connors RSI(2) · 1h | sell | META | 18.47 | 0.28 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 16:35:05.000135+00:00 -> 2026-12-15 16:45:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

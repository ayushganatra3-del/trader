# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T17:05:05.000162+00:00 · 98972 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.45 (-25.55%)

Closed trades 341, win rate 38.4%, fees £8.59, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 29.76 | +0.03 |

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

Today: 26706 decisions in 3042 calls, $0.3419 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T17:05 | 4 / 6 / 20 | AMD 14% |  |
| Breezy | 2026-12-15T17:05 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-15T17:05 | 2 / 21 / 7 | MSTR 62% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.28 | 13.28 | 0 | — | 5.69 | 1.76 | -7.06 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 6.20 | 1.06 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.75 | 3.28 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.59 | -0.41 | 0 | — | -4.05 | -0.86 | -8.76 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.37 | -2.63 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.34 | -3.66 | 81 | 45.7 | -0.17 | 0.16 | -13.58 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.37 | -0.24 | -4.14 | 21 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.67 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.12 | -6.88 | 0 | — | -9.57 | -2.41 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.17 | -8.82 | 342 | 32.2 | -3.14 | -0.82 | -8.94 | 249 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.47 | -10.53 | 0 | — | -12.21 | -2.48 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 17 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 88.41 | -11.59 | 55 | 23.6 | -13.53 | -1.84 | -27.00 | 43 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -10.68 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.58 | -14.42 | 601 | 34.9 | -2.74 | -0.69 | -10.11 | 496 |
| 20 | Trend pullback · 1h | trend | 85.19 | -14.80 | 133 | 21.8 | -8.92 | -6.96 | -10.67 | 21 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -15.19 | -5.44 | -15.19 | 60 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.41 | -20.59 | 27 | 22.2 | -16.04 | -4.00 | -16.80 | 19 |
| 25 | Opening range 15m | breakout | 74.79 | -25.21 | 789 | 32.4 | -13.88 | -3.60 | -17.90 | 648 |
| 26 | Agent | meta | 74.45 | -25.55 | 341 | 38.4 | -18.91 | -3.95 | -23.45 | 208 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.20 | -8.50 | -19.40 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 72.24 | -27.76 | 3 | 0.0 | -16.79 | -1.83 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.16 | -30.84 | 286 | 29.0 | -29.62 | -6.21 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.15 | -31.85 | 120 | 13.3 | -31.65 | -7.98 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -28.89 | -6.61 | -29.84 | 135 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.71 | -34.29 | 342 | 20.5 | -42.33 | -7.46 | -43.06 | 293 |
| 36 | Daily: Momentum burst | daily | 65.12 | -34.88 | 40 | 15.0 | -37.00 | -5.04 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 64.59 | -35.41 | 43 | 27.9 | -58.67 | -3.59 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 64.16 | -35.84 | 34 | 35.3 | -64.96 | -3.31 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.55 | -37.45 | 272 | 21.7 | -36.72 | -6.22 | -39.15 | 204 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.41 | -9.02 | -37.17 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.10 | -7.79 | -33.10 | 179 |
| 42 | RSI momentum · 1h | momentum | 59.86 | -40.14 | 250 | 16.8 | -37.99 | -7.69 | -38.55 | 175 |
| 43 | EMA 20/50 cross · 1h | trend | 59.05 | -40.95 | 172 | 9.9 | -40.44 | -8.60 | -40.79 | 115 |
| 44 | Donchian 20/10 · 1h | breakout | 59.00 | -41.00 | 236 | 19.5 | -37.80 | -7.32 | -38.75 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.67 | -41.33 | 560 | 36.1 | -36.52 | -3.73 | -39.36 | 444 |
| 46 | Hold BTC | benchmark | 57.40 | -42.60 | 7 | 14.3 | -45.10 | -5.15 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.61 | -43.39 | 725 | 24.6 | -43.00 | -7.44 | -43.32 | 610 |
| 48 | Triple EMA stack · 1h | trend | 55.69 | -44.31 | 225 | 13.8 | -39.17 | -8.27 | -39.49 | 151 |
| 49 | OBV trend · 1h | momentum | 54.51 | -45.49 | 437 | 19.0 | -46.47 | -9.70 | -46.76 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.89 | -46.11 | 573 | 26.9 | -40.89 | -7.30 | -41.59 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.39 | -46.61 | 380 | 13.4 | -40.67 | -7.94 | -41.95 | 289 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.67 | -9.83 | -61.37 | 668 |
| 53 | MFI reversion · 1h | reversion | 50.77 | -49.23 | 698 | 32.7 | -37.24 | -5.37 | -41.02 | 186 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.12 | -9.18 | -55.95 | 592 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.85 | -99.15 | 5463 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.69 | -29.23 | -83.75 | 1380 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.90 | -39.07 | -92.94 | 2283 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.25 | -26.33 | -90.35 | 1824 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.45 | -30.15 | -89.47 | 2135 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.94 | -24.99 | -84.99 | 1750 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -42.36 | -97.80 | 3304 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.91 | -40.59 | -95.93 | 3184 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.95 | -31.37 | -92.02 | 2081 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.01 | -28.31 | -79.03 | 1492 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.24 | -99.74 | 6230 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.34 | -8.54 | -54.47 | 494 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.59 | -32.21 | -92.59 | 2412 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.74 | -93.40 | 2952 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.18 | -99.78 | 5826 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.28 | -36.28 | -92.31 | 2122 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.51 | -18.56 | -51.33 | 639 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.52 | -23.75 | -82.76 | 1764 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.04 | -11.53 | -59.08 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.82 | -96.78 | 3034 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.71 | -4.69 | -46.08 | 257 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.15 | -6.97 | -47.04 | 478 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.46 | -99.22 | 5082 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.41 | -21.41 | -70.42 | 1192 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -37.64 | -94.33 | 2615 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.49 | -4.61 | -40.84 | 427 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.09 | -5.09 | -45.75 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.24 | -28.45 | -82.37 | 1532 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.91 | -99.76 | 6385 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.17 | -29.31 | -93.21 | 2527 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.56 | -21.23 | -86.71 | 2029 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.83 | -29.30 | -91.84 | 2115 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.78 | -98.38 | 4033 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.69 | -41.28 | -90.69 | 2222 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.52 | -28.22 | -66.52 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.42 | -19.41 | -66.91 | 1069 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.80 | -16.69 | -86.86 | 1871 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -45.23 | -98.29 | 4395 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -89.68 | -99.91 | 7857 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -36.46 | -4.48 | -41.47 | 271 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-15T16:01 | Three white soldiers · 1h | sell | XRP-USD | 23.84 | -0.24 | exit signal |
| 2026-12-15T16:01 | Bollinger breakout · 1h | sell | TSLA | 15.46 | 0.13 | stop-loss |
| 2026-12-15T16:01 | Heikin-Ashi · 1h | sell | XRP-USD | 14.04 | -0.23 | exit signal |
| 2026-12-15T15:50 | Stochastic reversion · 1h | buy | UPRO | 1.71 | — | entry |
| 2026-12-15T15:50 | Stochastic reversion · 1h | buy | SPY | 4.82 | — | rebalance up |
| 2026-12-15T15:50 | Stochastic reversion · 1h | sell | AAPL | 6.53 | -0.09 | stop-loss |
| 2026-12-15T15:45 | MFI reversion · 1h | buy | AMZN | 7.27 | — | entry |
| 2026-12-15T15:45 | MFI reversion · 1h | sell | QQQ | 7.27 | -0.09 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 17:05:05.000162+00:00 -> 2026-12-15 17:15:05.000162+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

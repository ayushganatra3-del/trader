# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T14:50:05.000138+00:00 · 100268 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.89 (-25.11%)

Closed trades 344, win rate 39.0%, fees £8.65, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| SQQQ | 29.95 | +0.10 |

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

Today: 14769 decisions in 2652 calls, $0.2022 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T14:50 | 1 / 9 / 20 | cash |  |
| Breezy | 2026-12-16T14:50 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-16T14:50 | 3 / 22 / 5 | cash |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.57 | 13.57 | 0 | — | 4.53 | 1.70 | -7.27 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 8.31 | 1.64 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.52 | 1.52 | 279 | 32.6 | 10.91 | 3.33 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 98.76 | -1.24 | 0 | — | -5.67 | -1.12 | -10.02 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.45 | -3.55 | 0 | — | -3.75 | -0.62 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.99 | -4.01 | 82 | 45.1 | -1.25 | -0.02 | -13.58 | 67 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.64 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.99 | -7.01 | 0 | — | -10.48 | -2.64 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.97 | -9.03 | 344 | 32.0 | -3.70 | -1.13 | -9.01 | 211 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 89.88 | -10.12 | 219 | 31.5 | -7.86 | -6.83 | -7.86 | 42 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.09 | -10.91 | 57 | 24.6 | -11.82 | -1.53 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.95 | -11.05 | 0 | — | -13.08 | -2.74 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.80 | -2.71 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.74 | -14.26 | 606 | 35.0 | -5.06 | -1.48 | -10.11 | 477 |
| 20 | Trend pullback · 1h | trend | 85.50 | -14.50 | 134 | 22.4 | -10.21 | -7.14 | -10.68 | 24 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.40 | -1.28 | -26.65 | 3 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -17.91 | -5.31 | -17.99 | 64 |
| 23 | Agent (aggressive) | meta | 79.97 | -20.03 | 157 | 40.8 | -3.61 | -0.93 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.66 | -20.34 | 27 | 22.2 | -13.84 | -3.63 | -15.43 | 18 |
| 25 | Opening range 15m | breakout | 75.18 | -24.82 | 794 | 32.6 | -15.54 | -4.29 | -17.90 | 629 |
| 26 | Agent | meta | 74.89 | -25.11 | 344 | 39.0 | -18.46 | -3.83 | -23.45 | 213 |
| 27 | VWAP reversion · 1h | reversion | 73.37 | -26.63 | 235 | 39.6 | -23.35 | -4.19 | -24.36 | 135 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Copy: Cathie Wood (ARKK) | copy | 72.61 | -27.39 | 3 | 0.0 | -17.18 | -2.01 | -27.46 | 1 |
| 30 | Volume breakout · 1h | breakout | 72.28 | -27.72 | 237 | 34.2 | -19.22 | -8.42 | -19.42 | 52 |
| 31 | Parabolic SAR · 1h | trend | 69.08 | -30.92 | 287 | 28.9 | -31.22 | -6.67 | -32.85 | 192 |
| 32 | Donchian 55/20 · 1h | breakout | 68.36 | -31.64 | 120 | 13.3 | -31.62 | -7.96 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.16 | -6.71 | -29.86 | 135 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -27.49 | -6.98 | -27.64 | 95 |
| 35 | Daily: Momentum burst | daily | 65.37 | -34.63 | 40 | 15.0 | -36.58 | -4.88 | -37.69 | 31 |
| 36 | ADX DI cross · 1h | trend | 64.95 | -35.05 | 345 | 20.3 | -42.06 | -7.46 | -42.90 | 282 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 62.32 | -37.68 | 45 | 28.9 | -59.43 | -3.58 | -60.11 | 35 |
| 38 | Supertrend · 1h | trend | 62.25 | -37.75 | 274 | 21.5 | -35.99 | -6.29 | -38.44 | 190 |
| 39 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.04 | -8.89 | -37.18 | 192 |
| 40 | Max aggression: 5-day momentum | meta | 61.15 | -38.85 | 35 | 34.3 | -68.77 | -3.78 | -69.97 | 24 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -30.10 | -7.01 | -30.10 | 169 |
| 42 | RSI momentum · 1h | momentum | 59.82 | -40.18 | 251 | 16.7 | -39.22 | -7.90 | -39.82 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 59.02 | -40.98 | 172 | 9.9 | -39.93 | -7.99 | -40.17 | 111 |
| 44 | Donchian 20/10 · 1h | breakout | 58.91 | -41.09 | 236 | 19.5 | -36.66 | -7.09 | -38.47 | 175 |
| 45 | Stochastic reversion · 1h | reversion | 58.10 | -41.90 | 565 | 35.8 | -38.51 | -4.03 | -40.43 | 442 |
| 46 | Hold BTC | benchmark | 55.68 | -44.32 | 7 | 14.3 | -47.61 | -5.53 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.61 | -44.39 | 226 | 13.7 | -40.30 | -8.28 | -40.30 | 144 |
| 48 | Heikin-Ashi · 1h | trend | 55.09 | -44.91 | 734 | 24.4 | -44.42 | -7.76 | -44.42 | 614 |
| 49 | OBV trend · 1h | momentum | 54.62 | -45.38 | 438 | 18.9 | -46.58 | -9.62 | -46.85 | 205 |
| 50 | ROC + volume · 1h | momentum | 53.28 | -46.72 | 578 | 26.8 | -42.32 | -7.63 | -42.59 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 53.02 | -46.98 | 383 | 13.3 | -40.52 | -8.16 | -40.84 | 280 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.63 | -9.62 | -60.37 | 662 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.00 | -9.27 | -56.66 | 584 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.15 | -39.21 | -99.15 | 5477 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.93 | -30.01 | -84.02 | 1363 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.11 | -39.81 | -93.11 | 2276 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.56 | -27.01 | -90.59 | 1825 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.70 | -30.71 | -89.76 | 2134 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.38 | -24.63 | -84.38 | 1732 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -42.79 | -97.80 | 3312 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.04 | -41.42 | -96.07 | 3176 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.85 | -31.24 | -91.85 | 2050 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.25 | -28.56 | -79.28 | 1469 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.78 | -99.75 | 6219 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -55.95 | -8.92 | -55.99 | 495 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.49 | -31.81 | -92.49 | 2391 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.20 | -33.47 | -93.20 | 2925 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -58.53 | -99.79 | 5822 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.35 | -36.78 | -92.37 | 2111 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.71 | -21.21 | -52.04 | 631 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.18 | -24.21 | -83.19 | 1784 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.95 | -12.11 | -62.38 | 1157 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.74 | -46.54 | -96.77 | 3015 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.81 | -4.13 | -45.64 | 238 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.34 | -7.20 | -47.63 | 480 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -53.18 | -99.22 | 5057 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.61 | -21.55 | -70.66 | 1190 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.34 | -37.68 | -94.34 | 2608 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.49 | -4.94 | -41.71 | 433 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -45.28 | -5.32 | -45.43 | 260 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.64 | -29.04 | -82.66 | 1534 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.33 | -99.76 | 6356 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.11 | -29.30 | -93.11 | 2538 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.13 | -22.39 | -87.14 | 2006 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.04 | -29.69 | -92.08 | 2123 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.40 | -47.80 | -98.40 | 4013 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -91.07 | -43.00 | -91.08 | 2206 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.01 | -28.02 | -67.01 | 764 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.43 | -20.19 | -67.43 | 1061 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.82 | -16.72 | -86.92 | 1867 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -45.38 | -98.34 | 4396 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -95.61 | -99.92 | 7844 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -39.13 | -5.73 | -41.69 | 187 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.94 | -5.29 | -43.27 | 260 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T14:50 | Agent (rotation) | sell | META | 7.51 | -0.08 | selected signal exited |
| 2026-12-16T14:50 | Day trade: Stocks in Play ORB | sell | NVDA | 22.36 | -0.15 | target is flat |
| 2026-12-16T14:50 | Agent (aggressive) | buy | SQQQ | 39.85 | — | rebalance up |
| 2026-12-16T14:50 | Agent | buy | SQQQ | 14.89 | — | rebalance up |
| 2026-12-16T14:50 | Stochastic reversion · 1h | buy | XRP-USD | 3.23 | — | entry |
| 2026-12-16T14:50 | Stochastic reversion · 1h | sell | MSTR | 5.07 | -0.27 | stop-loss |
| 2026-12-16T14:50 | Opening range 15m | buy | SQQQ | 18.80 | — | entry signal |
| 2026-12-16T14:50 | Gap and go | sell | META | 25.19 | -0.26 | stop-loss |
| 2026-12-16T14:48 | Agent (rotation) | buy | PROK | 3.79 | — | entry |
| 2026-12-16T14:48 | Agent (rotation) | buy | HOOD | 3.79 | — | entry |
| 2026-12-16T14:48 | Agent (rotation) | buy | FLG | 3.79 | — | entry |
| 2026-12-16T14:45 | Max aggression: 1-day momentum | sell | SOXL | 62.32 | -1.91 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-16T14:45 | Day trade: Stocks in Play ORB | buy | NVDA | 22.51 | — | entry |
| 2026-12-16T14:45 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 89.09 | -0.98 | target is flat |
| 2026-12-16T14:45 | Agent (aggressive) | buy | SQQQ | 39.85 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T14:45 | Agent | buy | SQQQ | 14.96 | — | following Z-score reversion, CCI reversion, RSI(14) reversion |
| 2026-12-16T14:45 | Stochastic reversion · 1h | buy | SOL-USD | 2.90 | — | entry |
| 2026-12-16T14:45 | Stochastic reversion · 1h | sell | ETHU | 2.90 | -0.04 | stop-loss |
| 2026-12-16T14:40 | Agent (rotation) | buy | META | 7.59 | — | entry |
| 2026-12-16T14:40 | Gap and go | buy | META | 25.44 | — | entry signal |
| 2026-12-16T14:35 | Max aggression: 5-day momentum | buy | SOXL | 63.73 | — | entry |
| 2026-12-16T14:35 | Max aggression: 5-day momentum | sell | TSLA | 63.73 | -1.24 | target is flat |
| 2026-12-16T14:35 | Max aggression: 1-day momentum | buy | SOXL | 64.23 | — | entry |
| 2026-12-16T14:35 | Max aggression: 1-day momentum | sell | SQQQ | 64.23 | 0.56 | target is flat |
| 2026-12-16T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | TQQQ | 90.06 | — | entry |
| 2026-12-16T14:35 | MFI reversion · 1h | sell | TNA | 5.06 | 0.00 | Kill switch: down 50% from peak |
| 2026-12-16T14:35 | MFI reversion · 1h | sell | SQQQ | 5.10 | -0.05 | Kill switch: down 50% from peak |
| 2026-12-16T14:35 | MFI reversion · 1h | sell | SOL-USD | 8.34 | -0.11 | Kill switch: down 50% from peak |
| 2026-12-16T14:35 | MFI reversion · 1h | sell | MSTR | 7.03 | -0.23 | Kill switch: down 50% from peak |
| 2026-12-16T14:35 | MFI reversion · 1h | sell | COIN | 5.52 | -0.10 | Kill switch: down 50% from peak |
| 2026-12-16T14:35 | MFI reversion · 1h | sell | BTC-USD | 8.23 | -0.23 | Kill switch: down 50% from peak |
| 2026-12-16T14:35 | MFI reversion · 1h | sell | AMZN | 5.56 | -0.11 | Kill switch: down 50% from peak |
| 2026-12-16T14:35 | Stochastic reversion · 1h | buy | MSFT | 1.47 | — | entry |
| 2026-12-16T14:35 | Stochastic reversion · 1h | buy | GOOGL | 2.94 | — | entry |
| 2026-12-16T14:35 | Stochastic reversion · 1h | buy | ETHU | 2.94 | — | entry |
| 2026-12-16T14:35 | Stochastic reversion · 1h | sell | BITX | 3.27 | -0.31 | stop-loss |
| 2026-12-16T14:35 | Stochastic reversion · 1h | sell | AAPL | 3.41 | -0.05 | stop-loss |
| 2026-12-16T14:35 | Volume breakout · 1h | buy | TSLA | 18.06 | — | entry |
| 2026-12-16T14:35 | OBV trend · 1h | buy | SQQQ | 13.59 | — | entry |
| 2026-12-16T14:35 | RSI momentum · 1h | sell | META | 15.26 | -0.05 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 14:50:05.000138+00:00 -> 2026-12-16 15:00:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

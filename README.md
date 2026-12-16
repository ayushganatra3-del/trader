# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T13:20:05.000124+00:00 · 100178 ticks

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

Today: 11910 decisions in 2382 calls, $0.1663 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T13:20 | 3 / 1 / 1 | cash |  |
| Breezy | 2026-12-16T13:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-16T13:20 | 1 / 4 / 0 | ETH-USD 53% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.14 | 14.14 | 0 | — | 4.63 | 1.84 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 11.36 | 3.47 | -4.07 | 203 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.64 | -0.36 | 0 | — | -5.60 | -0.93 | -9.02 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.56 | -3.44 | 0 | — | -3.75 | -0.62 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.29 | -4.71 | 82 | 45.1 | -1.74 | -0.10 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.36 | -2.75 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.98 | -7.02 | 0 | — | -10.41 | -2.67 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.83 | -9.17 | 343 | 32.1 | -3.16 | -0.83 | -8.96 | 208 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.06 | -9.94 | 56 | 25.0 | -11.84 | -1.38 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.05 | -10.95 | 0 | — | -13.08 | -2.74 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.96 | -2.71 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.91 | -14.09 | 133 | 21.8 | -9.62 | -6.75 | -10.68 | 24 |
| 20 | Opening range 30m | breakout | 85.74 | -14.26 | 606 | 35.0 | -3.42 | -1.43 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -1.28 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -18.25 | -5.58 | -18.25 | 65 |
| 23 | Daily: Bullish score | daily | 79.98 | -20.02 | 27 | 22.2 | -13.56 | -3.56 | -15.43 | 19 |
| 24 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 25 | Opening range 15m | breakout | 75.19 | -24.81 | 794 | 32.6 | -14.10 | -4.29 | -17.91 | 639 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.43 | -3.83 | -23.45 | 212 |
| 27 | VWAP reversion · 1h | reversion | 73.59 | -26.41 | 235 | 39.6 | -22.91 | -4.10 | -24.36 | 135 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.18 | -8.33 | -19.42 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 72.03 | -27.97 | 3 | 0.0 | -16.59 | -2.12 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.79 | -30.21 | 286 | 29.0 | -29.39 | -6.15 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.65 | -31.35 | 120 | 13.3 | -31.42 | -7.89 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -30.43 | -7.15 | -30.68 | 133 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | Max aggression: 1-day momentum | meta | 67.35 | -32.65 | 43 | 27.9 | -57.20 | -3.37 | -61.17 | 35 |
| 36 | Daily: Momentum burst | daily | 65.90 | -34.10 | 40 | 15.0 | -36.44 | -4.80 | -37.87 | 32 |
| 37 | ADX DI cross · 1h | trend | 64.76 | -35.24 | 345 | 20.3 | -41.82 | -7.31 | -42.48 | 291 |
| 38 | Max aggression: 5-day momentum | meta | 64.09 | -35.91 | 34 | 35.3 | -65.24 | -3.35 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.77 | -37.23 | 274 | 21.5 | -34.85 | -5.99 | -37.14 | 188 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.03 | -8.90 | -37.11 | 192 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -30.26 | -7.03 | -30.26 | 171 |
| 42 | RSI momentum · 1h | momentum | 60.15 | -39.85 | 250 | 16.8 | -38.06 | -7.75 | -38.33 | 177 |
| 43 | EMA 20/50 cross · 1h | trend | 58.82 | -41.18 | 172 | 9.9 | -37.02 | -8.77 | -37.24 | 108 |
| 44 | Donchian 20/10 · 1h | breakout | 58.75 | -41.24 | 236 | 19.5 | -36.98 | -7.17 | -38.53 | 175 |
| 45 | Stochastic reversion · 1h | reversion | 58.19 | -41.81 | 561 | 36.0 | -38.50 | -4.03 | -40.40 | 442 |
| 46 | Hold BTC | benchmark | 56.51 | -43.49 | 7 | 14.3 | -46.10 | -5.41 | -51.56 | 1 |
| 47 | Triple EMA stack · 1h | trend | 55.48 | -44.52 | 225 | 13.8 | -38.20 | -8.24 | -38.23 | 148 |
| 48 | Heikin-Ashi · 1h | trend | 55.37 | -44.63 | 732 | 24.3 | -44.42 | -7.73 | -44.42 | 614 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -44.84 | -9.56 | -44.92 | 204 |
| 50 | ROC + volume · 1h | momentum | 53.73 | -46.27 | 577 | 26.7 | -42.06 | -7.53 | -42.06 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 53.28 | -46.72 | 382 | 13.4 | -40.10 | -8.17 | -40.43 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.51 | -9.98 | -60.57 | 638 |
| 53 | MFI reversion · 1h | reversion | 50.67 | -49.33 | 709 | 32.4 | -38.19 | -5.57 | -41.02 | 186 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.84 | -9.22 | -56.53 | 593 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.11 | -39.06 | -99.12 | 5414 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.92 | -29.94 | -83.92 | 1359 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.10 | -39.58 | -93.10 | 2293 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.50 | -26.95 | -90.56 | 1822 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.72 | -30.63 | -89.75 | 2139 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.72 | -24.88 | -84.72 | 1759 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.76 | -42.33 | -97.77 | 3292 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.03 | -41.25 | -96.03 | 3195 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.96 | -30.97 | -91.96 | 2058 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.31 | -28.56 | -79.31 | 1473 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.26 | -99.75 | 6199 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.88 | -8.66 | -54.92 | 495 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.43 | -31.69 | -92.48 | 2405 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.21 | -33.51 | -93.21 | 2932 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.32 | -99.79 | 5833 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.21 | -36.54 | -92.34 | 2102 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.75 | -21.27 | -52.10 | 633 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.30 | -24.01 | -83.30 | 1784 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.66 | -11.67 | -59.93 | 1153 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -46.55 | -96.79 | 3028 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -44.05 | -4.72 | -46.11 | 250 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.20 | -7.18 | -47.50 | 479 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -52.38 | -99.21 | 5051 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.52 | -21.47 | -70.54 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.36 | -37.48 | -94.37 | 2612 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.00 | -4.69 | -40.44 | 431 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.68 | -5.18 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -28.92 | -82.78 | 1534 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -58.26 | -99.76 | 6341 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.98 | -29.13 | -93.02 | 2530 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.06 | -22.29 | -87.17 | 2002 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.13 | -29.63 | -92.18 | 2120 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.22 | -98.38 | 4003 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.93 | -42.99 | -90.96 | 2215 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.13 | -28.02 | -67.13 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.23 | -20.19 | -67.52 | 1067 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.78 | -16.54 | -86.84 | 1865 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -45.02 | -98.31 | 4389 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.49 | -99.92 | 7862 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.54 | -5.66 | -42.93 | 249 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T13:00 | Supertrend · 1h | sell | XRP-USD | 14.70 | -0.45 | exit signal |
| 2026-12-16T12:00 | MFI reversion · 1h | buy | ETH-USD | 4.99 | — | entry signal |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 13:20:05.000124+00:00 -> 2026-12-16 13:30:05.000124+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

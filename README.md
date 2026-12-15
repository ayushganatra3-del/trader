# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T16:05:05.000168+00:00 · 98912 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.42 (-25.58%)

Closed trades 341, win rate 38.4%, fees £8.58, max drawdown -26.28%.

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

Today: 21258 decisions in 2862 calls, $0.2783 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T16:05 | 4 / 12 / 14 | cash |  |
| Breezy | 2026-12-15T16:05 | 0 / 23 / 7 | cash |  |
| Boozy | 2026-12-15T16:05 | 3 / 22 / 5 | MSTR 59% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.45 | 13.45 | 0 | — | 6.04 | 1.80 | -6.88 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 6.20 | 1.06 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 10.75 | 3.28 | -4.07 | 204 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.32 | -0.68 | 0 | — | -4.63 | -0.94 | -8.76 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.42 | -2.58 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.37 | -0.24 | -4.14 | 21 |
| 10 | Copy: Insider buying | copy | 95.87 | -4.13 | 81 | 45.7 | -0.67 | 0.08 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -3.77 | -3.12 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 93.16 | -6.84 | 0 | — | -9.82 | -2.42 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.02 | -8.98 | 342 | 32.2 | -3.92 | -1.05 | -8.94 | 250 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.27 | -10.73 | 0 | — | -12.46 | -2.53 | -14.29 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.00 | -11.00 | 55 | 23.6 | -13.01 | -1.75 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.19 | -11.21 | 19 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -10.99 | -3.07 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.92 | -14.08 | 600 | 35.0 | -2.37 | -0.58 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 85.34 | -14.66 | 133 | 21.8 | -8.19 | -6.63 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.16 | -5.75 | -16.16 | 60 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.46 | -20.54 | 27 | 22.2 | -16.02 | -4.00 | -16.89 | 19 |
| 25 | Opening range 15m | breakout | 75.19 | -24.81 | 788 | 32.5 | -13.44 | -3.48 | -17.63 | 646 |
| 26 | Agent | meta | 74.42 | -25.58 | 341 | 38.4 | -19.02 | -3.98 | -23.45 | 207 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -21.54 | -3.72 | -24.06 | 144 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.16 | -8.48 | -19.40 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.99 | -28.00 | 3 | 0.0 | -17.71 | -1.88 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.30 | -30.70 | 286 | 29.0 | -29.51 | -6.18 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.19 | -31.81 | 120 | 13.3 | -31.63 | -7.97 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -28.89 | -6.60 | -29.86 | 135 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.88 | -6.59 | -27.03 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.59 | -34.41 | 342 | 20.5 | -41.55 | -7.06 | -42.64 | 294 |
| 36 | Daily: Momentum burst | daily | 65.24 | -34.76 | 40 | 15.0 | -36.91 | -5.02 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 65.02 | -34.98 | 43 | 27.9 | -58.42 | -3.55 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 64.03 | -35.97 | 34 | 35.3 | -65.05 | -3.32 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.62 | -37.38 | 272 | 21.7 | -38.26 | -6.56 | -39.04 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -36.40 | -9.01 | -37.18 | 194 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -33.16 | -7.79 | -33.16 | 179 |
| 42 | RSI momentum · 1h | momentum | 59.76 | -40.24 | 250 | 16.8 | -38.44 | -7.68 | -38.89 | 175 |
| 43 | EMA 20/50 cross · 1h | trend | 58.98 | -41.02 | 172 | 9.9 | -41.80 | -8.14 | -42.07 | 113 |
| 44 | Donchian 20/10 · 1h | breakout | 58.90 | -41.10 | 236 | 19.5 | -37.89 | -7.35 | -38.72 | 179 |
| 45 | Stochastic reversion · 1h | reversion | 58.62 | -41.38 | 560 | 36.1 | -36.59 | -3.74 | -39.33 | 437 |
| 46 | Hold BTC | benchmark | 57.45 | -42.55 | 7 | 14.3 | -45.38 | -5.15 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.61 | -43.39 | 725 | 24.6 | -43.10 | -7.44 | -43.40 | 610 |
| 48 | Triple EMA stack · 1h | trend | 55.63 | -44.37 | 225 | 13.8 | -38.46 | -8.02 | -38.72 | 148 |
| 49 | OBV trend · 1h | momentum | 54.60 | -45.40 | 436 | 18.8 | -46.41 | -9.61 | -46.76 | 208 |
| 50 | ROC + volume · 1h | momentum | 53.97 | -46.03 | 573 | 26.9 | -40.79 | -7.28 | -41.56 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.42 | -46.58 | 380 | 13.4 | -39.39 | -7.49 | -40.76 | 287 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.86 | -9.96 | -61.40 | 664 |
| 53 | MFI reversion · 1h | reversion | 50.79 | -49.21 | 696 | 32.8 | -37.40 | -5.40 | -41.02 | 186 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.71 | -8.99 | -55.76 | 590 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.14 | -39.70 | -99.14 | 5421 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.91 | -29.61 | -83.92 | 1388 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.09 | -39.38 | -93.13 | 2289 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.35 | -26.38 | -90.47 | 1829 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.47 | -30.06 | -89.49 | 2142 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.81 | -24.80 | -84.87 | 1744 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.79 | -42.00 | -97.81 | 3296 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.95 | -40.69 | -95.96 | 3191 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.04 | -31.81 | -92.13 | 2086 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.33 | -28.81 | -79.35 | 1496 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.24 | -99.74 | 6224 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -53.90 | -8.43 | -54.06 | 493 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.55 | -31.99 | -92.57 | 2409 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -33.84 | -93.39 | 2950 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -59.14 | -99.79 | 5836 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.32 | -36.23 | -92.34 | 2123 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.51 | -18.56 | -51.33 | 639 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.35 | -23.59 | -82.52 | 1765 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.08 | -11.54 | -59.10 | 1149 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.78 | -47.47 | -96.79 | 3038 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -46.01 | -4.68 | -48.70 | 244 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.39 | -7.02 | -47.04 | 478 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.45 | -99.22 | 5090 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.39 | -21.36 | -70.39 | 1190 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.29 | -37.50 | -94.30 | 2613 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.00 | -4.70 | -41.21 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.22 | -5.11 | -45.75 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.24 | -28.30 | -82.33 | 1533 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -59.91 | -99.76 | 6384 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.07 | -29.28 | -93.10 | 2544 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.50 | -21.38 | -86.71 | 2021 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.03 | -29.02 | -92.03 | 2136 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -47.81 | -98.39 | 4044 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.53 | -41.07 | -90.55 | 2203 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.18 | -27.67 | -66.18 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.35 | -19.35 | -66.89 | 1069 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.70 | -16.68 | -86.77 | 1873 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -45.17 | -98.29 | 4409 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -87.80 | -99.91 | 7849 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.82 | -5.36 | -42.19 | 273 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-15T15:30 | OBV trend · 1h | buy | META | 13.64 | — | entry signal |
| 2026-12-15T15:30 | RSI momentum · 1h | buy | TSLA | 14.96 | — | entry signal |
| 2026-12-15T15:30 | ROC + volume · 1h | buy | SQQQ | 13.52 | — | entry signal |
| 2026-12-15T15:30 | ROC + volume · 1h | buy | AMZN | 13.52 | — | entry signal |
| 2026-12-15T15:30 | Parabolic SAR · 1h | buy | AMZN | 17.33 | — | entry signal |
| 2026-12-15T15:15 | Stochastic reversion · 1h | sell | COIN | 6.40 | -0.27 | stop-loss |
| 2026-12-15T15:15 | Opening range 30m | buy | SQQQ | 21.51 | — | entry signal |
| 2026-12-15T15:10 | MFI reversion · 1h | buy | TQQQ | 2.77 | — | rebalance up |
| 2026-12-15T15:10 | MFI reversion · 1h | buy | QQQ | 2.60 | — | rebalance up |
| 2026-12-15T15:10 | MFI reversion · 1h | buy | GOOGL | 2.61 | — | rebalance up |
| 2026-12-15T15:10 | MFI reversion · 1h | sell | MSTR | 5.65 | -0.05 | target is flat |
| 2026-12-15T15:05 | MFI reversion · 1h | sell | DOGE-USD | 6.32 | -0.14 | stop-loss |
| 2026-12-15T15:05 | Opening range 15m | sell | ETHU | 18.41 | -0.42 | stop-loss |
| 2026-12-15T15:00 | Agent (rotation) | sell | TSLA | 7.57 | -0.05 | selected signal exited |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | buy | XRP-USD | 2.87 | — | rebalance up |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | SOL-USD | 11.37 | -0.04 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | ETH-USD | 11.30 | -0.02 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 11.30 | -0.02 | exit signal |
| 2026-12-15T15:00 | Heikin-Ashi · 1h | sell | BTC-USD | 11.21 | -0.11 | exit signal |
| 2026-12-15T15:00 | ADX DI cross · 1h | sell | XRP-USD | 16.11 | -0.23 | exit signal |
| 2026-12-15T15:00 | Gap and go | sell | TSLA | 25.31 | -0.18 | exit signal |
| 2026-12-15T14:55 | Opening range 15m | buy | ETHU | 18.83 | — | entry signal |
| 2026-12-15T14:50 | VWAP reversion · 1h | sell | META | 18.40 | 0.01 | target is flat |
| 2026-12-15T14:50 | Opening range 15m | buy | SQQQ | 18.84 | — | entry signal |
| 2026-12-15T14:45 | Agent (rotation) | buy | TSLA | 7.62 | — | entry |
| 2026-12-15T14:45 | Agent (rotation) | buy | BPRE | 3.81 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 16:05:05.000168+00:00 -> 2026-12-15 16:15:05.000168+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

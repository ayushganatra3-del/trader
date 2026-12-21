# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-21T18:05:05.000112+00:00 · 107580 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.36 (-23.64%)

Closed trades 358, win rate 40.2%, fees £8.95, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| BITX | 15.27 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-21 | FLG 12%, RBCAA 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, JUSH 12%, NMM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 30732 decisions in 3222 calls, $0.3890 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-21T18:05 | 1 / 9 / 20 | cash |  |
| Breezy | 2026-12-21T18:05 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-21T18:05 | 3 / 20 / 7 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.16 | +15.83% | 7 |
| Donchian 20/10 | AMD | 2.38 | +7.82% | 6 |
| Z-score reversion | NVDA | 2.35 | +3.26% | 6 |
| RSI(14) reversion | ETHU | 2.27 | +6.98% | 4 |
| RSI(14) reversion | BITX | 2.24 | +8.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.37 | 18.37 | 0 | — | 6.92 | 2.25 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 10.41 | 2.22 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 3.83 | 0.73 | -20.87 | 27 |
| 4 | Gap and go | momentum | 103.51 | 3.51 | 306 | 35.9 | 13.68 | 3.91 | -4.07 | 226 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | 0.10 | 0.16 | -10.18 | 0 |
| 6 | Three white soldiers · 1h | momentum | 102.74 | 2.74 | 36 | 27.8 | 7.02 | 1.74 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.56 | 2.56 | 88 | 45.5 | 10.81 | 1.74 | -13.58 | 67 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.90 | 0.90 | 0 | — | 2.04 | 0.54 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.46 | -1.54 | 0 | — | -5.03 | -1.05 | -11.08 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -2.17 | -1.12 | -6.84 | 42 |
| 13 | Agent (rotation) | meta | 95.78 | -4.22 | 387 | 35.9 | 2.49 | 0.70 | -9.40 | 231 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.57 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.70 | -5.30 | 0 | — | -7.56 | -1.36 | -14.10 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 91.64 | -8.36 | 60 | 25.0 | -12.75 | -1.68 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.53 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.58 | -14.42 | 655 | 36.3 | -4.80 | -1.32 | -10.11 | 501 |
| 20 | Squeeze breakout · 1h | breakout | 84.24 | -15.76 | 105 | 21.0 | -8.06 | -2.29 | -13.47 | 58 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.70 | -1.09 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 80.60 | -19.40 | 164 | 41.5 | -5.40 | -1.41 | -11.73 | 87 |
| 23 | Trend pullback · 1h | trend | 80.59 | -19.41 | 150 | 20.7 | -12.50 | -4.86 | -12.73 | 32 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 80.36 | -19.64 | 3 | 0.0 | -7.45 | -0.58 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 80.10 | -19.90 | 28 | 21.4 | -12.94 | -3.20 | -15.90 | 19 |
| 26 | Agent | meta | 76.36 | -23.64 | 358 | 40.2 | -18.08 | -3.71 | -23.18 | 206 |
| 27 | Opening range 15m | breakout | 75.86 | -24.14 | 846 | 34.4 | -15.22 | -4.03 | -18.39 | 658 |
| 28 | Parabolic SAR · 1h | trend | 75.02 | -24.98 | 301 | 29.2 | -28.56 | -4.85 | -34.20 | 192 |
| 29 | VWAP reversion · 1h | reversion | 73.77 | -26.23 | 240 | 40.4 | -22.90 | -4.04 | -24.16 | 132 |
| 30 | Volume breakout · 1h | breakout | 73.77 | -26.23 | 261 | 36.0 | -13.23 | -5.30 | -16.91 | 65 |
| 31 | Keltner breakout · 1h | breakout | 72.19 | -27.81 | 198 | 25.8 | -21.40 | -4.18 | -29.33 | 154 |
| 32 | ADX DI cross · 1h | trend | 70.40 | -29.60 | 364 | 21.4 | -35.76 | -5.43 | -41.09 | 295 |
| 33 | Connors RSI(2) · 1h | reversion | 69.60 | -30.40 | 315 | 39.0 | -14.14 | -6.72 | -14.71 | 84 |
| 34 | Ichimoku · 1h | trend | 69.51 | -30.49 | 147 | 15.0 | -21.00 | -5.24 | -23.26 | 95 |
| 35 | Donchian 55/20 · 1h | breakout | 69.37 | -30.63 | 128 | 14.1 | -27.07 | -6.73 | -29.71 | 89 |
| 36 | Daily: Momentum burst | daily | 68.09 | -31.91 | 41 | 14.6 | -32.76 | -4.15 | -38.38 | 38 |
| 37 | Bollinger breakout · 1h | breakout | 68.08 | -31.92 | 279 | 26.5 | -25.24 | -4.73 | -33.16 | 197 |
| 38 | MACD zero-line · 1h | trend | 67.66 | -32.34 | 257 | 24.1 | -20.89 | -3.98 | -28.39 | 173 |
| 39 | Supertrend · 1h | trend | 66.91 | -33.09 | 284 | 23.2 | -30.00 | -4.76 | -35.20 | 213 |
| 40 | RSI momentum · 1h | momentum | 65.90 | -34.10 | 262 | 17.9 | -30.14 | -5.60 | -36.19 | 179 |
| 41 | Donchian 20/10 · 1h | breakout | 65.26 | -34.74 | 247 | 19.8 | -30.13 | -5.20 | -36.02 | 184 |
| 42 | Max aggression: 1-day momentum | meta | 63.03 | -36.97 | 46 | 30.4 | -29.29 | -0.84 | -55.29 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 62.74 | -37.26 | 179 | 11.2 | -26.94 | -5.98 | -31.83 | 114 |
| 44 | Heikin-Ashi · 1h | trend | 60.53 | -39.47 | 774 | 26.2 | -33.38 | -4.73 | -39.88 | 593 |
| 45 | Stochastic reversion · 1h | reversion | 60.29 | -39.71 | 606 | 38.0 | -37.54 | -3.73 | -41.11 | 440 |
| 46 | Max aggression: 5-day momentum | meta | 60.23 | -39.77 | 37 | 35.1 | -57.46 | -2.21 | -67.77 | 24 |
| 47 | ROC + volume · 1h | momentum | 59.52 | -40.48 | 616 | 28.6 | -33.39 | -5.03 | -40.92 | 319 |
| 48 | Triple EMA stack · 1h | trend | 59.09 | -40.91 | 240 | 15.4 | -30.70 | -6.19 | -35.29 | 156 |
| 49 | Hold BTC | benchmark | 57.59 | -42.41 | 7 | 14.3 | -45.84 | -5.12 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 57.28 | -42.72 | 398 | 14.3 | -31.33 | -5.40 | -37.37 | 282 |
| 51 | OBV trend · 1h | momentum | 56.62 | -43.38 | 466 | 19.7 | -41.00 | -8.66 | -43.70 | 216 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.03 | -9.02 | -63.22 | 659 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.87 | -8.57 | -57.15 | 596 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -33.35 | -98.91 | 5371 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.98 | -24.78 | -83.16 | 1326 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.47 | -36.21 | -92.47 | 2242 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.53 | -24.32 | -89.53 | 1799 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.05 | -28.18 | -89.06 | 2128 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.15 | -21.46 | -82.36 | 1741 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.55 | -37.96 | -97.57 | 3256 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.85 | -39.26 | -95.86 | 3202 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.06 | -30.82 | -92.06 | 2173 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.96 | -26.17 | -77.96 | 1482 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -47.01 | -99.73 | 6102 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.10 | -6.73 | -53.96 | 479 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.38 | -28.21 | -91.40 | 2372 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.98 | -30.94 | -92.99 | 2944 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -55.31 | -99.77 | 5771 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.31 | -35.65 | -92.31 | 2080 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -52.67 | -22.23 | -52.76 | 641 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.36 | -25.23 | -84.36 | 1871 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.41 | -8.72 | -59.30 | 1121 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.23 | -42.28 | -96.24 | 3057 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.67 | -5.09 | -42.97 | 201 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -44.88 | -6.04 | -49.17 | 476 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -48.55 | -99.17 | 4944 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.18 | -20.43 | -70.25 | 1224 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.91 | -36.73 | -93.91 | 2615 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.26 | -3.97 | -45.17 | 273 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.10 | -4.60 | -44.13 | 417 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.69 | -29.39 | -82.72 | 1560 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -52.50 | -99.74 | 6216 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.72 | -27.82 | -92.76 | 2466 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.71 | -21.87 | -86.88 | 1927 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.39 | -27.10 | -91.43 | 2087 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -44.04 | -98.39 | 3942 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.81 | -40.72 | -90.84 | 2219 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.60 | -29.44 | -68.60 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.89 | -16.63 | -64.90 | 1080 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.35 | -16.63 | -87.41 | 1810 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -42.80 | -98.25 | 4281 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -88.20 | -99.91 | 7819 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.80 | -4.43 | -42.06 | 194 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.98 | -5.00 | -46.38 | 279 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-21T18:05 | Agent (aggressive) | buy | BITX | 40.31 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-21T18:05 | Agent | buy | BITX | 15.27 | — | following MFI reversion, RSI(14) reversion |
| 2026-12-21T17:40 | Opening range 30m | sell | SQQQ | 21.29 | -0.24 | stop-loss |
| 2026-12-21T17:35 | Trend pullback · 1h | sell | LABU | 19.98 | -0.22 | target is flat |
| 2026-12-21T17:35 | Opening range 30m | buy | BITX | 4.30 | — | rebalance up |
| 2026-12-21T17:30 | Volume breakout · 1h | sell | GOOGL | 5.56 | -0.11 | stop-loss |
| 2026-12-21T17:30 | Donchian 55/20 · 1h | buy | TSLA | 5.22 | — | entry |
| 2026-12-21T17:30 | Donchian 55/20 · 1h | sell | GOOGL | 5.22 | -0.11 | stop-loss |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | PLTR | 3.25 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | MSTR | 4.50 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | MSFT | 4.06 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | META | 3.38 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | COIN | 10.10 | — | entry signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | buy | AMZN | 3.34 | — | rebalance up |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | UPRO | 5.31 | 0.68 | exit signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | SPY | 4.84 | 0.20 | exit signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | NVDA | 6.74 | 0.05 | exit signal |
| 2026-12-21T17:30 | Heikin-Ashi · 1h | sell | GOOGL | 6.68 | 0.03 | exit signal |
| 2026-12-21T17:30 | MACD zero-line · 1h | sell | ETHU | 4.31 | 0.22 | exit signal |
| 2026-12-21T17:25 | Opening range 30m | buy | SQQQ | 4.41 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 30m | sell | MSTR | 17.16 | -0.23 | stop-loss |
| 2026-12-21T17:25 | Opening range 15m | buy | SQQQ | 6.19 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 15m | buy | COIN | 6.04 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 15m | buy | BITX | 6.30 | — | rebalance up |
| 2026-12-21T17:25 | Opening range 15m | sell | MSTR | 12.64 | -0.22 | stop-loss |
| 2026-12-21T17:15 | Opening range 30m | buy | SQQQ | 17.12 | — | entry signal |
| 2026-12-21T17:15 | Opening range 30m | buy | ETHU | 8.47 | — | rebalance up |
| 2026-12-21T17:15 | Opening range 30m | sell | MSTR | 4.31 | -0.05 | rebalance down |
| 2026-12-21T17:15 | Opening range 30m | sell | LABU | 21.28 | -0.14 | exit signal |
| 2026-12-21T17:15 | Opening range 15m | buy | ETHU | 5.40 | — | rebalance up |
| 2026-12-21T17:15 | Opening range 15m | sell | LABU | 15.07 | -0.23 | exit signal |
| 2026-12-21T17:10 | OBV trend · 1h | sell | ETHU | 2.63 | 0.01 | target is flat |
| 2026-12-21T17:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 17.31 | -0.12 | exit signal |
| 2026-12-21T17:00 | Opening range 30m | buy | ETHU | 8.81 | — | entry signal |
| 2026-12-21T17:00 | Opening range 30m | sell | COIN | 4.35 | 0.08 | rebalance down |
| 2026-12-21T17:00 | Opening range 30m | sell | BITX | 4.46 | 0.03 | rebalance down |
| 2026-12-21T17:00 | Opening range 15m | buy | ETHU | 9.93 | — | entry signal |
| 2026-12-21T16:55 | ROC + volume · 1h | sell | GOOGL | 2.74 | 0.09 | stop-loss |
| 2026-12-21T16:55 | Opening range 30m | buy | MSTR | 7.23 | — | rebalance up |
| 2026-12-21T16:55 | Opening range 30m | buy | LABU | 7.10 | — | rebalance up |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

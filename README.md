# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-05T21:05:05.000174+00:00 · 85727 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.44 (-23.57%)

Closed trades 294, win rate 37.4%, fees £7.71, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-04 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 16125 decisions in 3225 calls, $0.2258 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-05T21:05 | 4 / 1 / 0 | SOL-USD 15%, ETH-USD 15%, XRP-USD 14%, DOGE-USD 14% |  |
| Breezy | 2026-12-05T21:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-05T21:05 | 5 / 0 / 0 | ETH-USD 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.83 | +17.20% | 10 |
| Connors RSI(2) | LABU | 2.98 | +9.56% | 19 |
| CCI reversion | TNA | 2.77 | +6.51% | 11 |
| Bollinger reversion | LABU | 2.50 | +7.83% | 9 |
| Bollinger reversion | TNA | 2.50 | +6.22% | 7 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 24.34 | 3.62 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 117.55 | 17.55 | 0 | — | 15.27 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.09 | 0.53 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.21 | 3.21 | 0 | — | 2.81 | 0.85 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.11 | 0.11 | 256 | 32.0 | 6.80 | 2.24 | -4.07 | 207 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Insider buying | copy | 99.58 | -0.42 | 72 | 47.2 | 6.99 | 1.34 | -14.79 | 64 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 98.57 | -1.43 | 0 | — | 0.05 | 0.15 | -12.24 | 1 |
| 10 | Hold SPY | benchmark | 96.54 | -3.46 | 0 | — | -5.77 | -1.42 | -11.71 | 1 |
| 11 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.90 | -1.33 | -6.05 | 25 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.67 | -4.33 | 49 | 26.5 | -5.79 | -0.67 | -20.12 | 44 |
| 13 | Agent (rotation) | meta | 95.40 | -4.60 | 291 | 35.1 | 1.61 | 0.57 | -4.98 | 205 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.07 | -4.23 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.97 | -5.03 | 191 | 33.5 | -4.44 | -4.09 | -5.80 | 53 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.71 | -7.29 | 0 | — | -10.12 | -2.09 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 89.75 | -10.25 | 549 | 36.4 | -1.28 | -0.30 | -10.32 | 536 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.84 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -5.46 | -4.07 | -7.21 | 20 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.53 | -4.26 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.14 | -16.86 | 24 | 20.8 | -18.23 | -4.36 | -19.08 | 17 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.18 | -1.00 | -26.65 | 5 |
| 23 | Squeeze breakout · 1h | breakout | 81.25 | -18.75 | 89 | 19.1 | -15.27 | -5.72 | -15.71 | 61 |
| 24 | Opening range 15m | breakout | 80.36 | -19.64 | 714 | 34.0 | -12.67 | -3.34 | -19.41 | 692 |
| 25 | Agent (aggressive) | meta | 78.79 | -21.21 | 133 | 36.8 | -12.79 | -3.12 | -16.83 | 95 |
| 26 | Max aggression: 5-day momentum | meta | 78.03 | -21.97 | 30 | 40.0 | -49.12 | -1.91 | -67.33 | 21 |
| 27 | Agent | meta | 76.44 | -23.57 | 294 | 37.4 | -23.28 | -4.93 | -26.03 | 214 |
| 28 | Parabolic SAR · 1h | trend | 75.46 | -24.54 | 252 | 30.6 | -25.37 | -5.40 | -25.74 | 179 |
| 29 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -24.24 | -4.42 | -26.27 | 157 |
| 30 | Connors RSI(2) · 1h | reversion | 74.30 | -25.70 | 269 | 39.4 | -15.83 | -7.14 | -16.17 | 73 |
| 31 | Max aggression: 1-day momentum | meta | 74.24 | -25.76 | 38 | 28.9 | -52.31 | -2.98 | -63.62 | 36 |
| 32 | Volume breakout · 1h | breakout | 74.11 | -25.89 | 225 | 34.2 | -18.24 | -8.19 | -20.18 | 59 |
| 33 | Keltner breakout · 1h | breakout | 73.90 | -26.10 | 163 | 25.2 | -24.44 | -5.50 | -24.76 | 134 |
| 34 | Ichimoku · 1h | trend | 73.38 | -26.62 | 129 | 15.5 | -24.11 | -5.91 | -24.75 | 89 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 73.28 | -26.72 | 3 | 0.0 | -21.24 | -2.42 | -33.66 | 1 |
| 36 | Donchian 55/20 · 1h | breakout | 72.48 | -27.52 | 107 | 13.1 | -30.64 | -7.77 | -30.74 | 78 |
| 37 | Daily: Momentum burst | daily | 72.02 | -27.98 | 32 | 18.8 | -30.75 | -4.06 | -35.32 | 28 |
| 38 | ADX DI cross · 1h | trend | 71.45 | -28.55 | 301 | 21.3 | -38.25 | -6.77 | -39.16 | 286 |
| 39 | Supertrend · 1h | trend | 66.74 | -33.26 | 247 | 21.1 | -37.16 | -6.49 | -37.16 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 65.28 | -34.72 | 236 | 24.6 | -34.19 | -8.74 | -34.32 | 188 |
| 41 | RSI momentum · 1h | momentum | 63.83 | -36.17 | 224 | 17.0 | -40.25 | -8.16 | -40.25 | 180 |
| 42 | OBV trend · 1h | momentum | 63.30 | -36.70 | 374 | 19.3 | -36.04 | -8.44 | -36.09 | 183 |
| 43 | EMA 20/50 cross · 1h | trend | 62.61 | -37.39 | 150 | 9.3 | -35.62 | -9.53 | -35.87 | 111 |
| 44 | MACD zero-line · 1h | trend | 62.30 | -37.70 | 223 | 20.6 | -35.27 | -8.63 | -35.28 | 186 |
| 45 | Donchian 20/10 · 1h | breakout | 61.87 | -38.13 | 210 | 18.6 | -38.98 | -7.98 | -38.99 | 183 |
| 46 | Triple EMA stack · 1h | trend | 61.51 | -38.49 | 197 | 14.7 | -34.57 | -7.82 | -35.10 | 134 |
| 47 | ROC + volume · 1h | momentum | 60.73 | -39.27 | 517 | 27.9 | -34.70 | -6.03 | -34.89 | 305 |
| 48 | Stochastic reversion · 1h | reversion | 59.86 | -40.14 | 486 | 36.8 | -42.46 | -4.60 | -43.60 | 452 |
| 49 | EMA 9/21 cross · 1h | trend | 59.16 | -40.84 | 345 | 13.3 | -40.69 | -8.53 | -41.53 | 295 |
| 50 | Heikin-Ashi · 1h | trend | 59.11 | -40.89 | 638 | 23.8 | -45.12 | -8.25 | -45.36 | 603 |
| 51 | Hold BTC ⏸ | benchmark | 54.86 | -45.14 | 6 | 0.0 | -49.87 | -7.11 | -52.73 | 1 |
| 52 | MFI reversion · 1h | reversion | 52.39 | -47.61 | 623 | 31.6 | -47.65 | -6.55 | -49.07 | 203 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -58.13 | -9.52 | -58.76 | 709 |
| 54 | MACD cross · 1h ⏸ | trend | 50.87 | -49.13 | 558 | 21.9 | -56.55 | -10.15 | -57.65 | 493 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -60.15 | -9.88 | -60.78 | 610 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -40.34 | -99.05 | 5382 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.58 | -32.58 | -83.58 | 1364 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.10 | -41.17 | -93.13 | 2307 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -91.15 | -28.87 | -91.19 | 1877 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.57 | -30.19 | -89.63 | 2189 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.74 | -23.29 | -84.79 | 1775 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.91 | -43.92 | -97.92 | 3343 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.87 | -42.13 | -95.88 | 3226 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.84 | -32.75 | -91.85 | 2113 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.97 | -27.73 | -78.04 | 1471 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.77 | -59.17 | -99.77 | 6331 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.29 | -31.72 | -92.37 | 2456 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -92.83 | -31.81 | -92.83 | 2954 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -60.88 | -99.80 | 5982 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.43 | -37.36 | -92.54 | 2173 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.05 | -17.88 | -49.05 | 648 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -78.87 | -21.62 | -79.15 | 1657 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -61.95 | -12.47 | -62.32 | 1156 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.87 | -48.56 | -96.87 | 3098 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -22.47 | -2.69 | -29.16 | 216 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -52.36 | -8.28 | -53.33 | 515 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.28 | -57.70 | -99.30 | 5130 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.66 | -21.07 | -68.78 | 1173 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.78 | -38.63 | -93.85 | 2636 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -44.07 | -5.23 | -45.12 | 456 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -48.86 | -6.16 | -50.59 | 295 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.67 | -27.87 | -81.67 | 1579 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.78 | -64.17 | -99.78 | 6467 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.59 | -30.66 | -93.77 | 2559 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.55 | -21.25 | -86.97 | 2079 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.88 | -30.32 | -93.16 | 2180 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.51 | -50.64 | -98.54 | 4099 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.50 | -43.08 | -90.50 | 2234 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.62 | -26.98 | -65.62 | 747 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.94 | -22.71 | -69.94 | 1116 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.19 | -17.78 | -88.07 | 1897 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.37 | -49.59 | -98.42 | 4430 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.39 | -99.92 | 8115 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -50.10 | -7.09 | -53.47 | 310 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-05T20:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.72 | -0.08 | exit signal |
| 2026-12-05T19:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.80 | — | entry signal |
| 2026-12-05T18:00 | VWAP reversion · 1h | sell | ETH-USD | 19.44 | 0.79 | exit signal |
| 2026-12-05T15:50 | MACD cross · 1h | sell | XRP-USD | 12.75 | -0.60 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T15:50 | MACD cross · 1h | sell | BTC-USD | 12.61 | -0.24 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T15:00 | MACD cross · 1h | buy | BTC-USD | 12.85 | — | entry signal |
| 2026-12-05T14:00 | VWAP reversion · 1h | buy | ETH-USD | 18.65 | — | entry signal |
| 2026-12-05T13:10 | MFI reversion · 1h | buy | XRP-USD | 4.10 | — | rebalance up |
| 2026-12-05T13:10 | MFI reversion · 1h | buy | SOL-USD | 4.34 | — | rebalance up |
| 2026-12-05T13:10 | MFI reversion · 1h | sell | DOGE-USD | 8.18 | -0.80 | stop-loss |
| 2026-12-05T13:10 | MFI reversion · 1h | sell | BTC-USD | 8.34 | -0.69 | stop-loss |
| 2026-12-05T13:00 | MACD cross · 1h | sell | SOL-USD | 12.59 | -0.98 | stop-loss |
| 2026-12-05T12:50 | MFI reversion · 1h | sell | ETH-USD | 8.41 | -0.68 | stop-loss |
| 2026-12-05T12:50 | MACD cross · 1h | sell | ETH-USD | 12.68 | -0.62 | stop-loss |
| 2026-12-05T12:25 | MACD cross · 1h | buy | XRP-USD | 2.67 | — | rebalance up |
| 2026-12-05T12:25 | MACD cross · 1h | buy | ETH-USD | 8.32 | — | rebalance up |
| 2026-12-05T12:25 | MACD cross · 1h | sell | BTC-USD | 12.65 | -0.92 | stop-loss |
| 2026-12-05T11:00 | Heikin-Ashi · 1h | sell | XRP-USD | 14.77 | 0.02 | exit signal |
| 2026-12-05T11:00 | MACD cross · 1h | buy | ETH-USD | 4.97 | — | entry signal |
| 2026-12-05T11:00 | MACD cross · 1h | sell | XRP-USD | 2.88 | 0.00 | rebalance down |
| 2026-12-05T10:35 | Hold BTC | sell | BTC-USD | 54.86 | -3.88 | Daily loss limit (6%) hit; paused until tomorrow (UTC) |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | XRP-USD | 4.64 | 0.07 | Kill switch: down 50% from peak |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | SOL-USD | 4.51 | -0.06 | Kill switch: down 50% from peak |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | ETH-USD | 4.52 | -0.06 | Kill switch: down 50% from peak |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | DOGE-USD | 4.49 | -0.08 | Kill switch: down 50% from peak |
| 2026-12-05T10:30 | CCI reversion · 1h | sell | BTC-USD | 4.45 | -0.12 | Kill switch: down 50% from peak |
| 2026-12-05T10:00 | Heikin-Ashi · 1h | sell | SOL-USD | 14.67 | -0.27 | exit signal |
| 2026-12-05T10:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 14.62 | -0.32 | exit signal |
| 2026-12-05T09:00 | MACD cross · 1h | buy | BTC-USD | 13.58 | — | entry signal |
| 2026-12-05T08:00 | MACD cross · 1h | buy | SOL-USD | 13.57 | — | entry signal |
| 2026-12-05T07:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.75 | — | entry signal |
| 2026-12-05T07:00 | Heikin-Ashi · 1h | buy | SOL-USD | 14.94 | — | entry signal |
| 2026-12-05T07:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 14.94 | — | entry signal |
| 2026-12-05T07:00 | MACD cross · 1h | buy | XRP-USD | 13.56 | — | entry signal |
| 2026-12-05T06:00 | MFI reversion · 1h | buy | SOL-USD | 9.03 | — | entry signal |
| 2026-12-05T06:00 | MFI reversion · 1h | buy | BTC-USD | 9.03 | — | entry signal |
| 2026-12-05T06:00 | MFI reversion · 1h | sell | XRP-USD | 4.67 | 0.06 | rebalance down |
| 2026-12-05T06:00 | MFI reversion · 1h | sell | ETH-USD | 4.41 | -0.04 | rebalance down |
| 2026-12-05T06:00 | MFI reversion · 1h | sell | DOGE-USD | 4.58 | 0.01 | rebalance down |
| 2026-12-05T05:00 | MFI reversion · 1h | buy | ETH-USD | 13.54 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-07 21:05:05.000174+00:00 -> 2026-12-05 21:15:05.000174+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

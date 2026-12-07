# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-07T16:36:05.000142+00:00 · 87994 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.41 (-24.59%)

Closed trades 296, win rate 37.2%, fees £7.76, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.08 | -0.01 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-07 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-04)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.33 · VIX 21.67 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.3, LABU 5.0, PLTR 4.6, SQQQ 4.4, IWM 4.2, AAPL 2.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 4020 decisions in 804 calls, $0.0561 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-07T04:56 | 1 / 3 / 1 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Breezy | 2026-12-07T04:56 | 0 / 5 / 0 | cash | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |
| Boozy | 2026-12-07T04:56 | 2 / 3 / 0 | ETH-USD 69% | HTTP 402: Insufficient credits. Add more using https://openrouter.ai/settings/credits |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Stochastic reversion | LABU | 3.13 | +14.04% | 9 |
| Connors RSI(2) | LABU | 2.50 | +8.31% | 17 |
| Bollinger reversion | LABU | 2.50 | +7.84% | 8 |
| CCI reversion | TNA | 2.33 | +5.63% | 10 |
| Opening range 30m | TECL | 2.26 | +7.25% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 120.68 | 20.68 | 31 | 61.3 | 22.76 | 3.38 | -7.99 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.51 | 16.51 | 0 | — | 14.10 | 4.61 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.10 | 0.53 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.38 | 3.38 | 0 | — | 4.37 | 1.25 | -6.60 | 0 |
| 5 | Gap and go | momentum | 100.00 | 0.00 | 257 | 31.9 | 7.88 | 2.57 | -4.07 | 200 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.53 | -1.47 | 0 | — | -0.28 | 0.08 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.67 | -3.33 | 75 | 49.3 | 1.34 | 0.39 | -13.91 | 68 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.70 | -1.19 | -5.59 | 24 |
| 11 | Hold SPY | benchmark | 95.49 | -4.51 | 0 | — | -7.66 | -1.92 | -11.58 | 1 |
| 12 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.37 | -4.63 | 50 | 26.0 | -6.47 | -0.77 | -20.12 | 43 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -7.23 | -5.22 | -7.22 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.34 | -5.66 | 195 | 33.3 | -5.67 | -5.34 | -6.12 | 46 |
| 15 | Agent (rotation) | meta | 92.70 | -7.30 | 300 | 34.7 | -1.44 | -0.30 | -6.95 | 220 |
| 16 | Copy: Congress Democrats (NANC) | copy | 91.41 | -8.59 | 0 | — | -11.38 | -2.35 | -16.33 | 1 |
| 17 | Opening range 30m | breakout | 89.20 | -10.80 | 552 | 36.2 | -0.62 | -0.10 | -10.11 | 514 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.47 | -11.53 | 31 | 16.1 | -10.91 | -7.76 | -11.53 | 21 |
| 19 | Trend pullback · 1h | trend | 87.32 | -12.68 | 128 | 22.7 | -4.07 | -3.19 | -6.61 | 18 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -20.48 | -5.21 | -20.53 | 1 |
| 21 | Squeeze breakout · 1h | breakout | 83.50 | -16.50 | 91 | 20.9 | -11.99 | -4.18 | -14.95 | 55 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 23 | Daily: Bullish score | daily | 80.95 | -19.05 | 24 | 20.8 | -20.16 | -4.75 | -20.71 | 17 |
| 24 | Opening range 15m | breakout | 80.18 | -19.82 | 717 | 33.9 | -12.23 | -3.21 | -18.20 | 673 |
| 25 | Max aggression: 5-day momentum | meta | 78.57 | -21.43 | 30 | 40.0 | -50.97 | -2.04 | -67.33 | 22 |
| 26 | Agent (aggressive) | meta | 77.65 | -22.35 | 134 | 36.6 | -8.28 | -2.23 | -12.23 | 91 |
| 27 | Agent | meta | 75.41 | -24.59 | 296 | 37.2 | -23.14 | -4.90 | -24.78 | 212 |
| 28 | VWAP reversion · 1h | reversion | 75.41 | -24.59 | 207 | 39.1 | -23.91 | -4.31 | -25.78 | 154 |
| 29 | Parabolic SAR · 1h | trend | 75.04 | -24.96 | 255 | 30.2 | -26.40 | -5.59 | -27.03 | 185 |
| 30 | Max aggression: 1-day momentum | meta | 74.76 | -25.24 | 38 | 28.9 | -52.86 | -3.01 | -63.62 | 35 |
| 31 | Volume breakout · 1h | breakout | 74.70 | -25.30 | 226 | 34.1 | -17.83 | -7.71 | -19.74 | 56 |
| 32 | Ichimoku · 1h | trend | 72.37 | -27.63 | 130 | 16.2 | -24.92 | -6.09 | -25.09 | 94 |
| 33 | Connors RSI(2) · 1h | reversion | 71.94 | -28.06 | 272 | 39.3 | -17.82 | -7.22 | -17.96 | 71 |
| 34 | ADX DI cross · 1h | trend | 71.75 | -28.25 | 306 | 22.2 | -38.29 | -6.61 | -39.77 | 294 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 71.65 | -28.35 | 3 | 0.0 | -22.51 | -2.60 | -31.10 | 1 |
| 36 | Keltner breakout · 1h | breakout | 71.49 | -28.51 | 169 | 25.4 | -26.53 | -5.88 | -27.34 | 143 |
| 37 | Donchian 55/20 · 1h | breakout | 69.98 | -30.02 | 112 | 13.4 | -33.15 | -8.02 | -33.18 | 81 |
| 38 | Daily: Momentum burst | daily | 68.58 | -31.42 | 35 | 17.1 | -34.71 | -4.62 | -34.96 | 28 |
| 39 | Supertrend · 1h | trend | 66.70 | -33.30 | 250 | 21.6 | -36.31 | -6.27 | -37.08 | 216 |
| 40 | Bollinger breakout · 1h | breakout | 66.45 | -33.55 | 243 | 25.5 | -30.77 | -7.39 | -33.42 | 187 |
| 41 | MACD zero-line · 1h | trend | 63.85 | -36.15 | 228 | 21.9 | -32.59 | -7.64 | -34.62 | 186 |
| 42 | RSI momentum · 1h | momentum | 63.79 | -36.21 | 227 | 18.1 | -40.01 | -7.99 | -40.68 | 185 |
| 43 | Donchian 20/10 · 1h | breakout | 63.28 | -36.72 | 215 | 20.0 | -35.29 | -6.79 | -37.17 | 180 |
| 44 | OBV trend · 1h | momentum | 62.42 | -37.59 | 380 | 19.2 | -38.38 | -8.92 | -38.54 | 191 |
| 45 | EMA 20/50 cross · 1h | trend | 61.68 | -38.32 | 154 | 9.1 | -37.46 | -9.94 | -37.50 | 118 |
| 46 | Heikin-Ashi · 1h | trend | 61.49 | -38.51 | 651 | 24.6 | -41.40 | -6.97 | -44.47 | 601 |
| 47 | Triple EMA stack · 1h | trend | 60.53 | -39.47 | 200 | 14.5 | -36.55 | -8.17 | -37.30 | 139 |
| 48 | Hold BTC | benchmark | 60.27 | -39.73 | 6 | 0.0 | -44.75 | -5.49 | -52.12 | 1 |
| 49 | Stochastic reversion · 1h | reversion | 60.02 | -39.98 | 491 | 36.7 | -44.98 | -4.95 | -45.18 | 430 |
| 50 | ROC + volume · 1h | momentum | 59.58 | -40.42 | 524 | 27.7 | -35.84 | -6.21 | -36.22 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 58.95 | -41.05 | 349 | 14.3 | -40.11 | -7.97 | -41.97 | 290 |
| 52 | MACD cross · 1h | trend | 54.09 | -45.91 | 564 | 22.3 | -52.13 | -8.28 | -56.30 | 488 |
| 53 | MFI reversion · 1h | reversion | 53.07 | -46.93 | 626 | 31.8 | -44.40 | -5.96 | -47.88 | 203 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.96 | -9.97 | -62.16 | 699 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -59.66 | -9.77 | -59.81 | 596 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.90 | -36.02 | -98.93 | 5305 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.55 | -28.26 | -82.79 | 1358 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.86 | -38.83 | -92.87 | 2288 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.51 | -25.85 | -90.51 | 1854 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.85 | -28.24 | -88.85 | 2158 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.88 | -22.88 | -84.90 | 1789 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.75 | -39.76 | -97.76 | 3305 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.71 | -40.51 | -95.71 | 3172 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.42 | -32.85 | -92.42 | 2146 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -77.99 | -27.13 | -78.12 | 1472 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.76 | -54.90 | -99.76 | 6275 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.09 | -30.84 | -92.09 | 2416 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.49 | -31.69 | -93.49 | 3010 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.65 | -99.78 | 5903 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -35.60 | -92.12 | 2135 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -49.29 | -18.00 | -49.32 | 637 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.46 | -21.43 | -79.49 | 1683 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.74 | -10.61 | -60.71 | 1138 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.64 | -44.20 | -96.64 | 3057 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.82 | -4.99 | -42.03 | 216 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -53.89 | -8.53 | -54.36 | 497 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.26 | -54.04 | -99.26 | 5087 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.10 | -21.04 | -69.10 | 1166 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.52 | -36.53 | -93.52 | 2603 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.29 | -4.71 | -48.33 | 272 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -45.55 | -5.43 | -45.70 | 442 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.36 | -27.13 | -81.37 | 1568 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.77 | -59.78 | -99.77 | 6410 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.37 | -29.01 | -93.39 | 2536 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.03 | -21.33 | -87.07 | 2089 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.48 | -27.99 | -92.73 | 2157 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.50 | -48.22 | -98.51 | 4054 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.10 | -40.14 | -90.10 | 2196 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.70 | -26.21 | -65.71 | 748 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.03 | -18.98 | -68.08 | 1080 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.02 | -17.35 | -87.86 | 1857 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.35 | -46.81 | -98.36 | 4399 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.00 | -99.91 | 8001 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.30 | -6.08 | -50.25 | 304 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-07T16:35 | Agent (rotation) | sell | MSTR | 4.34 | -0.12 | selected signal exited |
| 2026-12-07T16:35 | Agent (aggressive) | buy | LABU | 38.84 | — | following Stochastic reversion, Connors RSI(2), Bollinger reversion |
| 2026-12-07T16:35 | Agent | buy | LABU | 15.08 | — | following Stochastic reversion, Connors RSI(2), Bollinger reversion |
| 2026-12-07T16:35 | Opening range 30m | sell | MSTR | 12.62 | -0.34 | stop-loss |
| 2026-12-07T16:30 | Day trade: Stocks in Play ORB | sell | TQQQ | 23.28 | -0.40 | target is flat |
| 2026-12-07T16:30 | MFI reversion · 1h | buy | TSLA | 13.21 | — | entry signal |
| 2026-12-07T16:30 | Stochastic reversion · 1h | buy | TECL | 7.57 | — | rebalance up |
| 2026-12-07T16:30 | Stochastic reversion · 1h | sell | META | 8.56 | -0.01 | exit signal |
| 2026-12-07T16:30 | Keltner breakout · 1h | buy | META | 17.89 | — | entry signal |
| 2026-12-07T16:30 | Bollinger breakout · 1h | buy | META | 16.63 | — | entry signal |
| 2026-12-07T16:30 | Donchian 55/20 · 1h | sell | IWM | 17.86 | -0.22 | exit signal |
| 2026-12-07T16:30 | Heikin-Ashi · 1h | buy | META | 14.81 | — | entry signal |
| 2026-12-07T16:30 | Heikin-Ashi · 1h | buy | GOOGL | 15.38 | — | entry signal |
| 2026-12-07T16:30 | Heikin-Ashi · 1h | buy | AMZN | 15.38 | — | entry signal |
| 2026-12-07T16:30 | Supertrend · 1h | buy | ETH-USD | 3.98 | — | rebalance up |
| 2026-12-07T16:30 | Supertrend · 1h | sell | IWM | 7.31 | 0.11 | exit signal |
| 2026-12-07T16:30 | MACD cross · 1h | buy | META | 13.53 | — | entry signal |
| 2026-12-07T16:30 | MACD cross · 1h | buy | COIN | 13.53 | — | entry signal |
| 2026-12-07T16:30 | EMA 9/21 cross · 1h | buy | META | 8.43 | — | entry signal |
| 2026-12-07T16:30 | EMA 9/21 cross · 1h | sell | LABU | 6.32 | -0.02 | exit signal |
| 2026-12-07T16:25 | Agent (aggressive) | sell | LABU | 38.28 | -1.12 | selected signal exited |
| 2026-12-07T16:25 | Agent | sell | LABU | 14.92 | -0.49 | selected signal exited |
| 2026-12-07T16:25 | Donchian 55/20 · 1h | sell | TNA | 17.44 | -0.69 | stop-loss |
| 2026-12-07T16:01 | Agent | sell | LABU | 14.93 | -0.29 | rebalance down |
| 2026-12-07T16:01 | ROC + volume · 1h | buy | XRP-USD | 9.06 | — | entry signal |
| 2026-12-07T16:01 | ROC + volume · 1h | buy | BTC-USD | 11.95 | — | entry signal |
| 2026-12-07T16:01 | ROC + volume · 1h | sell | SQQQ | 3.02 | 0.00 | rebalance down |
| 2026-12-07T16:01 | ROC + volume · 1h | sell | META | 3.01 | 0.01 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | XRP-USD | 8.01 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | SOL-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | ETH-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | DOGE-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | buy | BTC-USD | 8.03 | — | entry signal |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | SQQQ | 10.75 | 0.50 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | META | 9.52 | 0.03 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | GOOGL | 9.95 | -0.04 | rebalance down |
| 2026-12-07T16:01 | ADX DI cross · 1h | sell | AAPL | 9.94 | -0.05 | rebalance down |
| 2026-12-07T15:55 | Agent (rotation) | sell | SOXL | 4.37 | -0.09 | selected signal exited |
| 2026-12-07T15:55 | Opening range 30m | sell | SOXL | 1.81 | -0.04 | target is flat |
| 2026-12-07T15:55 | Opening range 15m | sell | SOXL | 9.99 | -0.21 | target is flat |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-09 16:36:05.000142+00:00 -> 2026-12-07 16:46:05.000142+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

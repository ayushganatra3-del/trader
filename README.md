# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-01T19:46:05.000167+00:00 · 80690 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.59 (-24.41%)

Closed trades 266, win rate 35.7%, fees £7.19, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| IWM | 15.20 | -0.02 |
| LABU | 30.13 | -0.02 |
| TNA | 15.16 | -0.03 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-01 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 30.46 · VIX 21.96 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.3, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 34560 decisions in 3009 calls, $0.4285 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-01T19:46 | 7 / 13 / 10 | cash |  |
| Breezy | 2026-12-01T19:46 | 0 / 25 / 5 | cash |  |
| Boozy | 2026-12-01T19:46 | 4 / 20 / 6 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Williams %R | TNA | 2.63 | +3.19% | 11 |
| Stochastic reversion | LABU | 2.55 | +9.20% | 5 |
| CCI reversion | IWM | 2.53 | +1.22% | 8 |
| Triple EMA stack | LABU | 2.36 | +9.31% | 6 |
| VWAP momentum | LABU | 2.36 | +14.45% | 13 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 23.47 | 3.50 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.13 | 16.13 | 0 | — | 15.93 | 5.30 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 1.70 | 0.46 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.63 | 4.63 | 0 | — | 4.71 | 1.52 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 102.43 | 2.44 | 70 | 45.7 | 9.64 | 1.53 | -16.77 | 63 |
| 6 | Gap and go | momentum | 100.01 | 0.01 | 245 | 31.0 | 3.90 | 1.31 | -5.98 | 226 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 99.11 | -0.89 | 0 | — | -0.53 | 0.03 | -12.24 | 1 |
| 10 | Agent (rotation) | meta | 97.89 | -2.11 | 251 | 30.7 | 4.49 | 1.49 | -4.98 | 182 |
| 11 | Hold SPY | benchmark | 97.75 | -2.25 | 0 | — | -2.89 | -0.65 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.07 | -2.93 | 26 | 19.2 | -1.68 | -1.16 | -6.24 | 24 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 95.77 | -4.23 | 46 | 26.1 | -7.10 | -0.88 | -19.30 | 43 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.98 | -2.90 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 94.73 | -5.27 | 180 | 32.8 | -1.69 | -1.82 | -4.00 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.10 | -6.90 | 0 | — | -8.51 | -1.73 | -17.03 | 1 |
| 17 | Max aggression: 5-day momentum | meta | 92.02 | -7.98 | 28 | 39.3 | -43.03 | -1.67 | -67.33 | 22 |
| 18 | Trend pullback · 1h | trend | 90.90 | -9.10 | 120 | 24.2 | -3.22 | -2.69 | -6.06 | 20 |
| 19 | Opening range 30m | breakout | 90.53 | -9.47 | 515 | 35.1 | -2.32 | -0.60 | -12.40 | 545 |
| 20 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 21 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.76 | -2.97 | -20.94 | 1 |
| 22 | Daily: Bullish score | daily | 83.54 | -16.46 | 21 | 19.0 | -15.33 | -3.34 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.31 | -0.72 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.39 | -2.74 | -20.49 | 150 |
| 25 | Opening range 15m | breakout | 81.82 | -18.18 | 653 | 32.6 | -12.70 | -3.35 | -21.36 | 678 |
| 26 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.06 | -6.03 | -17.27 | 67 |
| 27 | Volume breakout · 1h | breakout | 79.29 | -20.71 | 200 | 34.0 | -17.85 | -7.48 | -20.24 | 65 |
| 28 | Parabolic SAR · 1h | trend | 79.10 | -20.90 | 230 | 28.7 | -24.73 | -5.74 | -28.40 | 179 |
| 29 | Agent (aggressive) | meta | 77.42 | -22.58 | 122 | 34.4 | -11.32 | -3.04 | -13.76 | 87 |
| 30 | Max aggression: 1-day momentum | meta | 75.72 | -24.28 | 36 | 30.6 | -50.43 | -2.91 | -63.62 | 36 |
| 31 | Keltner breakout · 1h | breakout | 75.61 | -24.39 | 148 | 23.6 | -24.33 | -5.97 | -27.47 | 159 |
| 32 | Agent | meta | 75.59 | -24.41 | 266 | 35.7 | -25.27 | -5.61 | -26.51 | 195 |
| 33 | Copy: Cathie Wood (ARKK) | copy | 75.49 | -24.51 | 3 | 0.0 | -17.04 | -1.82 | -33.66 | 1 |
| 34 | Connors RSI(2) · 1h | reversion | 75.43 | -24.57 | 257 | 39.7 | -15.28 | -6.90 | -15.63 | 63 |
| 35 | ADX DI cross · 1h | trend | 74.96 | -25.04 | 277 | 19.9 | -34.13 | -6.00 | -39.30 | 286 |
| 36 | Donchian 55/20 · 1h | breakout | 74.73 | -25.27 | 98 | 12.2 | -26.36 | -6.81 | -28.12 | 78 |
| 37 | Ichimoku · 1h | trend | 74.23 | -25.77 | 121 | 14.9 | -24.32 | -5.92 | -26.39 | 95 |
| 38 | Daily: Momentum burst | daily | 72.83 | -27.18 | 31 | 16.1 | -30.61 | -4.12 | -35.32 | 26 |
| 39 | Supertrend · 1h | trend | 71.11 | -28.89 | 225 | 18.7 | -34.34 | -6.21 | -39.98 | 218 |
| 40 | Hold BTC | benchmark | 70.70 | -29.30 | 3 | 0.0 | -27.63 | -4.73 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 69.29 | -30.71 | 225 | 23.1 | -30.73 | -8.09 | -33.24 | 207 |
| 42 | MACD zero-line · 1h | trend | 67.72 | -32.28 | 206 | 16.5 | -29.21 | -7.22 | -33.29 | 192 |
| 43 | Stochastic reversion · 1h | reversion | 67.03 | -32.97 | 436 | 40.4 | -32.98 | -3.44 | -42.20 | 414 |
| 44 | OBV trend · 1h | momentum | 67.00 | -33.00 | 344 | 19.2 | -35.39 | -8.68 | -37.44 | 205 |
| 45 | RSI momentum · 1h | momentum | 66.06 | -33.94 | 209 | 15.3 | -36.25 | -7.34 | -39.33 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 65.27 | -34.73 | 190 | 16.8 | -34.93 | -7.27 | -40.31 | 203 |
| 47 | EMA 20/50 cross · 1h | trend | 64.80 | -35.20 | 138 | 9.4 | -33.17 | -9.17 | -34.98 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.69 | -35.31 | 182 | 14.8 | -36.19 | -8.85 | -38.24 | 154 |
| 49 | ROC + volume · 1h | momentum | 64.27 | -35.73 | 483 | 26.5 | -34.77 | -6.42 | -38.51 | 335 |
| 50 | MFI reversion · 1h | reversion | 63.51 | -36.49 | 574 | 32.6 | -33.61 | -4.72 | -39.22 | 189 |
| 51 | Heikin-Ashi · 1h | trend | 63.48 | -36.52 | 596 | 23.5 | -40.43 | -7.35 | -45.36 | 618 |
| 52 | EMA 9/21 cross · 1h | trend | 61.69 | -38.31 | 323 | 12.7 | -40.51 | -8.37 | -45.94 | 300 |
| 53 | MACD cross · 1h | trend | 61.07 | -38.93 | 514 | 21.0 | -48.40 | -8.51 | -54.11 | 493 |
| 54 | Agent (ML meta-label) | meta | 56.09 | -43.91 | 2105 | 25.8 | -22.43 | -3.01 | -25.95 | 277 |
| 55 | CCI reversion · 1h | reversion | 55.39 | -44.61 | 492 | 39.8 | -46.00 | -7.08 | -52.53 | 490 |
| 56 | VWAP momentum · 1h | momentum | 53.57 | -46.43 | 1170 | 22.8 | -54.81 | -10.82 | -57.09 | 1168 |
| 57 | Bollinger reversion · 1h | reversion | 52.97 | -47.03 | 422 | 36.7 | -39.02 | -4.68 | -45.14 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.75 | -9.34 | -57.65 | 681 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.63 | -8.55 | -58.73 | 573 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.88 | -39.63 | -98.89 | 5244 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.76 | -29.34 | -82.28 | 1361 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.19 | -40.78 | -93.22 | 2346 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.13 | -28.51 | -89.20 | 1829 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.00 | -30.30 | -89.39 | 2182 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.98 | -25.06 | -87.28 | 1887 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -44.81 | -97.91 | 3311 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.14 | -43.41 | -96.18 | 3274 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.64 | -33.60 | -92.66 | 2103 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.77 | -29.73 | -80.61 | 1532 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.67 | -57.26 | -99.67 | 6116 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.75 | -32.46 | -91.87 | 2433 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.00 | -35.42 | -94.04 | 3096 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -63.68 | -99.78 | 5938 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.45 | -40.30 | -92.48 | 2173 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.45 | -18.09 | -49.43 | 649 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -75.99 | -21.51 | -76.23 | 1593 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.11 | -48.08 | -97.12 | 3190 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -59.28 | -99.03 | 4993 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.34 | -21.43 | -68.05 | 1199 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.80 | -39.53 | -93.80 | 2618 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.05 | -5.34 | -51.47 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.88 | -28.53 | -82.19 | 1633 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -68.55 | -99.71 | 6320 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.45 | -31.40 | -91.47 | 2433 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.54 | -20.55 | -83.58 | 1957 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.51 | -33.37 | -91.54 | 2114 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.01 | -46.75 | -98.04 | 3935 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.19 | -43.17 | -89.20 | 2147 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.75 | -28.02 | -66.75 | 774 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.53 | -23.06 | -70.14 | 1150 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.09 | -19.03 | -84.34 | 1797 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.92 | -49.97 | -97.92 | 4290 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -100.93 | -99.93 | 8147 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.27 | -5.98 | -52.60 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-01T19:30 | Agent (rotation) | sell | LABU | 2.27 | -0.04 | selected signal exited |
| 2026-12-01T19:30 | Connors RSI(2) · 1h | sell | AAPL | 18.91 | 0.06 | exit signal |
| 2026-12-01T19:30 | OBV trend · 1h | buy | AMZN | 3.94 | — | entry signal |
| 2026-12-01T19:30 | OBV trend · 1h | sell | DOGE-USD | 3.35 | 0.10 | rebalance down |
| 2026-12-01T19:30 | VWAP momentum · 1h | buy | XRP-USD | 1.06 | — | entry |
| 2026-12-01T19:30 | VWAP momentum · 1h | buy | AAPL | 3.15 | — | entry signal |
| 2026-12-01T19:30 | VWAP momentum · 1h | sell | TSLA | 4.21 | 0.12 | exit signal |
| 2026-12-01T19:30 | Heikin-Ashi · 1h | buy | AMZN | 1.22 | — | entry signal |
| 2026-12-01T19:30 | Heikin-Ashi · 1h | sell | NVDA | 1.22 | -0.01 | exit signal |
| 2026-12-01T19:30 | MACD cross · 1h | sell | LABU | 1.58 | -0.03 | exit signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | TQQQ | 2.54 | — | entry |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | TECL | 3.81 | — | entry signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | buy | AMZN | 3.81 | — | entry signal |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | sell | QQQ | 3.36 | 0.06 | rebalance down |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | sell | META | 3.48 | 0.09 | rebalance down |
| 2026-12-01T19:30 | EMA 20/50 cross · 1h | sell | IWM | 3.32 | 0.02 | rebalance down |
| 2026-12-01T19:30 | Opening range 15m | buy | SPY | 1.51 | — | entry |
| 2026-12-01T19:30 | Opening range 15m | sell | LABU | 1.51 | -0.02 | exit signal |
| 2026-12-01T19:20 | Volume breakout · 1h | buy | MSTR | 11.33 | — | entry |
| 2026-12-01T19:20 | Volume breakout · 1h | sell | TQQQ | 3.32 | 0.02 | target is flat |
| 2026-12-01T19:20 | Volume breakout · 1h | sell | NVDA | 8.76 | -0.01 | target is flat |
| 2026-12-01T19:20 | Volume breakout · 1h | sell | AMD | 8.85 | 0.08 | target is flat |
| 2026-12-01T19:10 | Agent (aggressive) | buy | LABU | 38.88 | — | following Stochastic reversion, Triple EMA stack, VWAP momentum |
| 2026-12-01T19:10 | Agent | buy | LABU | 15.22 | — | rebalance up |
| 2026-12-01T19:00 | Stochastic reversion · 1h | buy | ETH-USD | 16.77 | — | entry signal |
| 2026-12-01T19:00 | VWAP momentum · 1h | buy | SOL-USD | 1.72 | — | entry signal |
| 2026-12-01T18:55 | Agent (ML meta-label) | sell | UPRO | 14.01 | -0.02 | selected signal exited |
| 2026-12-01T18:50 | Agent (ML meta-label) | buy | UPRO | 14.03 | — | entry |
| 2026-12-01T18:30 | Agent | sell | LABU | 15.12 | 0.22 | rebalance down |
| 2026-12-01T18:30 | Bollinger reversion · 1h | buy | MSFT | 13.23 | — | entry signal |
| 2026-12-01T18:30 | VWAP momentum · 1h | buy | UPRO | 3.56 | — | entry |
| 2026-12-01T18:30 | VWAP momentum · 1h | sell | MSTR | 2.14 | 0.00 | exit signal |
| 2026-12-01T18:30 | VWAP momentum · 1h | sell | COIN | 3.14 | -0.00 | exit signal |
| 2026-12-01T18:30 | Heikin-Ashi · 1h | buy | IWM | 3.20 | — | entry signal |
| 2026-12-01T18:30 | Heikin-Ashi · 1h | sell | TQQQ | 3.20 | 0.26 | rebalance down |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | TQQQ | 3.29 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | NVDA | 8.77 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | buy | AMD | 8.77 | — | entry |
| 2026-12-01T18:20 | Volume breakout · 1h | sell | IWM | 4.38 | -0.01 | rebalance down |
| 2026-12-01T18:10 | Agent | buy | IWM | 15.22 | — | following CCI reversion |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-03 19:46:05.000167+00:00 -> 2026-12-01 19:56:05.000167+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

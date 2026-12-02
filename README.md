# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-02T17:39:05.000134+00:00 · 81836 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.84 (-24.16%)

Closed trades 271, win rate 36.5%, fees £7.27, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-02 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, BORR 12%, ET 12%, BH 12%, HOOD 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-01)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 27.26 · VIX 19.26 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, LABU 5.2, AAPL 3.9, META 3.9, SQQQ 3.8, PLTR 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 24786 decisions in 2739 calls, $0.3157 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-02T17:39 | 5 / 17 / 8 | cash |  |
| Breezy | 2026-12-02T17:39 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-02T17:39 | 7 / 22 / 1 | COIN 74% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.07 | +1.46% | 10 |
| Stochastic reversion | LABU | 2.98 | +12.75% | 7 |
| CCI reversion | TNA | 2.86 | +6.36% | 10 |
| OBV trend | QQQ | 2.81 | +1.95% | 8 |
| Triple EMA stack | LABU | 2.79 | +10.65% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 23.33 | 3.48 | -6.78 | 27 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.77 | 15.77 | 0 | — | 14.98 | 4.87 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 2.53 | 0.60 | -9.11 | 29 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.86 | 4.86 | 0 | — | 6.74 | 1.77 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.25 | 4.25 | 70 | 45.7 | 11.50 | 1.77 | -16.77 | 63 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 99.87 | -0.13 | 0 | — | 1.36 | 0.42 | -12.24 | 1 |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 2.62 | 0.92 | -5.59 | 226 |
| 10 | Agent (rotation) | meta | 98.54 | -1.46 | 266 | 33.8 | 6.14 | 2.02 | -4.98 | 186 |
| 11 | Hold SPY | benchmark | 97.97 | -2.03 | 0 | — | -3.24 | -0.71 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.35 | -2.65 | 26 | 19.2 | -1.31 | -0.90 | -6.05 | 24 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.05 | -3.12 | -7.38 | 1 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 94.95 | -5.05 | 184 | 33.2 | -1.64 | -1.74 | -4.17 | 50 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.87 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.29 | -6.71 | 0 | — | -9.53 | -1.97 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.16 | -9.84 | 526 | 36.3 | -3.11 | -0.84 | -11.85 | 538 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.44 | -7.46 | -11.18 | 22 |
| 19 | Trend pullback · 1h | trend | 89.12 | -10.88 | 125 | 23.2 | -3.99 | -3.28 | -5.44 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.92 | -3.18 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum ⏸ | meta | 85.58 | -14.42 | 29 | 41.4 | -42.29 | -1.63 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.56 | -16.44 | 22 | 18.2 | -16.60 | -3.75 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.45 | -0.82 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.33 | -17.67 | 195 | 40.5 | -16.05 | -3.14 | -20.11 | 147 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.80 | -5.98 | -16.71 | 61 |
| 26 | Opening range 15m | breakout | 80.29 | -19.71 | 683 | 32.7 | -15.12 | -4.00 | -21.32 | 697 |
| 27 | Parabolic SAR · 1h | trend | 78.79 | -21.21 | 234 | 29.1 | -25.31 | -5.92 | -28.41 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.22 | -21.78 | 208 | 33.7 | -19.05 | -8.55 | -20.42 | 59 |
| 29 | Agent (aggressive) | meta | 77.85 | -22.15 | 125 | 35.2 | -10.80 | -2.84 | -13.75 | 89 |
| 30 | Agent | meta | 75.84 | -24.16 | 271 | 36.5 | -24.68 | -5.42 | -26.40 | 203 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 75.75 | -24.25 | 3 | 0.0 | -16.49 | -1.68 | -33.66 | 1 |
| 32 | Keltner breakout · 1h | breakout | 75.73 | -24.27 | 152 | 23.0 | -22.19 | -5.52 | -24.55 | 145 |
| 33 | Max aggression: 1-day momentum | meta | 74.98 | -25.02 | 37 | 29.7 | -49.96 | -2.87 | -63.62 | 36 |
| 34 | Donchian 55/20 · 1h | breakout | 74.96 | -25.04 | 100 | 12.0 | -25.20 | -6.44 | -27.06 | 75 |
| 35 | Connors RSI(2) · 1h | reversion | 74.62 | -25.38 | 263 | 39.2 | -15.69 | -7.07 | -16.05 | 65 |
| 36 | ADX DI cross · 1h | trend | 74.44 | -25.56 | 280 | 20.0 | -34.04 | -6.00 | -38.29 | 289 |
| 37 | Ichimoku · 1h | trend | 73.51 | -26.49 | 127 | 15.0 | -25.56 | -6.27 | -27.28 | 97 |
| 38 | Daily: Momentum burst | daily | 73.11 | -26.89 | 32 | 18.8 | -30.40 | -4.08 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.88 | -29.12 | 228 | 18.4 | -33.34 | -6.05 | -38.95 | 216 |
| 40 | Hold BTC | benchmark | 69.34 | -30.66 | 3 | 0.0 | -30.35 | -5.39 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.90 | -31.10 | 227 | 23.3 | -30.16 | -7.90 | -31.87 | 194 |
| 42 | MACD zero-line · 1h | trend | 67.15 | -32.85 | 212 | 18.9 | -29.73 | -7.39 | -33.39 | 192 |
| 43 | OBV trend · 1h | momentum | 66.72 | -33.28 | 352 | 19.0 | -36.79 | -9.20 | -38.30 | 213 |
| 44 | Stochastic reversion · 1h | reversion | 66.58 | -33.41 | 437 | 40.3 | -34.29 | -3.61 | -42.57 | 418 |
| 45 | RSI momentum · 1h | momentum | 66.37 | -33.63 | 212 | 15.6 | -37.21 | -7.73 | -39.69 | 190 |
| 46 | Donchian 20/10 · 1h | breakout | 64.92 | -35.08 | 195 | 16.4 | -34.30 | -7.16 | -39.44 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.29 | -35.71 | 143 | 9.1 | -35.10 | -9.63 | -36.51 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.29 | -35.71 | 187 | 14.4 | -37.01 | -9.09 | -38.69 | 154 |
| 49 | ROC + volume · 1h | momentum | 63.59 | -36.41 | 495 | 26.9 | -33.68 | -6.15 | -36.73 | 313 |
| 50 | Heikin-Ashi · 1h | trend | 61.97 | -38.03 | 613 | 24.0 | -43.12 | -8.00 | -45.51 | 610 |
| 51 | MFI reversion · 1h | reversion | 61.79 | -38.21 | 575 | 32.7 | -35.27 | -5.11 | -39.17 | 191 |
| 52 | EMA 9/21 cross · 1h | trend | 61.47 | -38.53 | 327 | 12.5 | -39.93 | -8.27 | -44.99 | 297 |
| 53 | MACD cross · 1h | trend | 60.12 | -39.88 | 523 | 21.8 | -48.99 | -8.70 | -53.89 | 494 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -28.36 | -4.10 | -31.65 | 263 |
| 55 | CCI reversion · 1h | reversion | 55.24 | -44.76 | 494 | 39.9 | -46.70 | -7.24 | -52.61 | 493 |
| 56 | VWAP momentum · 1h | momentum | 52.73 | -47.27 | 1191 | 22.8 | -56.25 | -11.30 | -57.24 | 1154 |
| 57 | Bollinger reversion · 1h | reversion | 52.55 | -47.45 | 423 | 36.9 | -38.59 | -4.61 | -44.19 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.07 | -9.34 | -58.01 | 693 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.59 | -8.95 | -58.23 | 574 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.09 | -98.91 | 5319 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -81.61 | -29.84 | -82.08 | 1354 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.22 | -41.03 | -93.35 | 2340 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.46 | -28.96 | -89.64 | 1839 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -30.80 | -89.34 | 2181 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -86.54 | -24.53 | -86.63 | 1856 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -45.19 | -97.92 | 3313 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.09 | -43.24 | -96.17 | 3277 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.73 | -33.59 | -92.75 | 2133 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.53 | -30.02 | -79.77 | 1517 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.15 | -99.69 | 6144 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.06 | -33.03 | -92.18 | 2435 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.69 | -34.20 | -93.75 | 3082 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -62.43 | -99.78 | 5932 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.58 | -41.16 | -92.59 | 2162 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.56 | -18.23 | -48.56 | 651 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.73 | -21.66 | -76.79 | 1589 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.04 | -47.65 | -97.05 | 3179 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.07 | -59.24 | -99.07 | 5025 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.21 | -22.02 | -68.26 | 1193 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.01 | -40.41 | -94.02 | 2618 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.06 | -5.34 | -51.25 | 275 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.66 | -28.65 | -81.66 | 1608 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -69.76 | -99.72 | 6341 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.54 | -31.50 | -91.65 | 2460 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.28 | -20.29 | -83.59 | 1962 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.54 | -32.96 | -91.68 | 2125 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.09 | -48.72 | -98.10 | 3964 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.45 | -43.14 | -89.46 | 2152 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.26 | -27.34 | -66.29 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.45 | -22.72 | -70.02 | 1135 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.64 | -19.64 | -84.73 | 1793 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.02 | -51.09 | -98.04 | 4323 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -94.92 | -99.93 | 8129 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -45.14 | -6.29 | -53.41 | 298 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-02T17:31 | MFI reversion · 1h | buy | MSFT | 3.98 | — | entry signal |
| 2026-12-02T17:31 | MFI reversion · 1h | sell | ETH-USD | 3.98 | -0.04 | rebalance down |
| 2026-12-02T17:31 | CCI reversion · 1h | buy | MSFT | 5.46 | — | entry signal |
| 2026-12-02T17:31 | Connors RSI(2) · 1h | sell | META | 18.80 | 0.20 | exit signal |
| 2026-12-02T17:31 | Bollinger breakout · 1h | buy | LABU | 6.67 | — | entry signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | buy | SPY | 6.59 | — | entry signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | buy | PLTR | 6.59 | — | entry signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | sell | TSLA | 5.42 | -0.01 | exit signal |
| 2026-12-02T17:31 | VWAP momentum · 1h | sell | SQQQ | 8.70 | -0.16 | exit signal |
| 2026-12-02T17:31 | Heikin-Ashi · 1h | buy | LABU | 15.49 | — | entry signal |
| 2026-12-02T17:31 | Heikin-Ashi · 1h | sell | AMZN | 15.47 | -0.03 | exit signal |
| 2026-12-02T17:31 | MACD zero-line · 1h | buy | TQQQ | 3.68 | — | rebalance up |
| 2026-12-02T17:31 | MACD zero-line · 1h | buy | TECL | 4.37 | — | rebalance up |
| 2026-12-02T17:31 | MACD zero-line · 1h | buy | AMD | 3.75 | — | rebalance up |
| 2026-12-02T17:31 | MACD zero-line · 1h | sell | SPY | 6.02 | 0.14 | exit signal |
| 2026-12-02T17:31 | MACD zero-line · 1h | sell | QQQ | 6.04 | 0.11 | exit signal |
| 2026-12-02T17:31 | MACD cross · 1h | buy | LABU | 4.29 | — | entry signal |
| 2026-12-02T17:31 | MACD cross · 1h | sell | SPY | 3.10 | 0.10 | exit signal |
| 2026-12-02T17:31 | MACD cross · 1h | sell | QQQ | 2.90 | 0.14 | exit signal |
| 2026-12-02T17:31 | Opening range 15m | buy | TECL | 4.72 | — | entry signal |
| 2026-12-02T17:25 | Agent (ML meta-label) | sell | AMZN | 14.00 | -0.01 | selected signal exited |
| 2026-12-02T17:20 | Agent (ML meta-label) | buy | AMZN | 14.01 | — | entry |
| 2026-12-02T17:20 | Agent (ML meta-label) | sell | SQQQ | 14.02 | -0.00 | selected signal exited |
| 2026-12-02T17:16 | Agent (ML meta-label) | sell | TSLA | 13.99 | -0.03 | selected signal exited |
| 2026-12-02T17:16 | Opening range 15m | buy | UPRO | 5.88 | — | rebalance up |
| 2026-12-02T17:16 | Opening range 15m | sell | MSTR | 10.60 | -0.14 | exit signal |
| 2026-12-02T17:11 | Agent (ML meta-label) | buy | TSLA | 14.02 | — | entry |
| 2026-12-02T17:11 | Agent (ML meta-label) | buy | SQQQ | 14.02 | — | entry |
| 2026-12-02T17:10 | ROC + volume · 1h | buy | COIN | 3.96 | — | entry |
| 2026-12-02T17:10 | Opening range 15m | buy | UPRO | 5.58 | — | entry |
| 2026-12-02T17:10 | Opening range 15m | buy | SPY | 10.02 | — | entry |
| 2026-12-02T17:10 | Opening range 15m | sell | ETHU | 4.20 | -0.06 | stop-loss |
| 2026-12-02T17:10 | Opening range 15m | sell | BITX | 11.40 | -0.08 | exit signal |
| 2026-12-02T17:00 | VWAP momentum · 1h | buy | SOL-USD | 6.08 | — | entry signal |
| 2026-12-02T17:00 | VWAP momentum · 1h | sell | LABU | 3.10 | 0.06 | rebalance down |
| 2026-12-02T17:00 | VWAP momentum · 1h | sell | AAPL | 2.98 | -0.00 | rebalance down |
| 2026-12-02T17:00 | Triple EMA stack · 1h | sell | DOGE-USD | 5.77 | -0.07 | exit signal |
| 2026-12-02T17:00 | EMA 9/21 cross · 1h | buy | COIN | 2.90 | — | entry |
| 2026-12-02T17:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.90 | -0.03 | exit signal |
| 2026-12-02T16:50 | Opening range 15m | buy | ETHU | 4.25 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-04 17:39:05.000134+00:00 -> 2026-12-02 17:49:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

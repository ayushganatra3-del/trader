# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T21:20:05.000133+00:00 · 79542 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.57 (-25.43%)

Closed trades 264, win rate 35.2%, fees £7.08, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-11-30 | SHMD 12%, PLTR 12%, COHR 12%, KNOP 12%, BORR 12%, BH 12%, PAM 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-11-30)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 33.34 · VIX 21.52 · last follow-through day 2026-11-11

Best bullish scores: TSLA 6.6, AAPL 6.1, LABU 5.2, SQQQ 4.3, META 3.8, AMZN 3.2

### AI bees (Jev: typesafe/jev-1.13)

Today: 40134 decisions in 3273 calls, $0.4949 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T21:20 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-11-30T21:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-30T21:20 | 2 / 3 / 0 | ETH-USD 61% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | MSFT | 2.00 | +0.70% | 5 |
| Triple EMA stack | TNA | 1.94 | +3.37% | 4 |
| Parabolic SAR | MSFT | 1.93 | +0.89% | 3 |
| Triple EMA stack | LABU | 1.93 | +7.62% | 4 |
| ROC + volume | UPRO | 1.87 | +9.02% | 5 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 123.12 | 23.12 | 28 | 64.3 | 25.72 | 3.83 | -5.42 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.91 | 15.91 | 0 | — | 15.00 | 5.05 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.78 | 4.78 | 0 | — | 6.11 | 1.70 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.54 | -0.46 | 232 | 32.3 | 1.84 | 0.67 | -6.92 | 213 |
| 8 | Copy: Insider buying | copy | 98.66 | -1.34 | 67 | 43.3 | 6.32 | 1.30 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.27 | -2.73 | 0 | — | -2.19 | -0.33 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.68 | -3.32 | 242 | 29.8 | 4.02 | 1.34 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.67 | -3.33 | 0 | — | -4.68 | -1.13 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.97 | -4.03 | 26 | 19.2 | -2.78 | -2.09 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.07 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.61 | -2.88 | -3.53 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.17 | -7.83 | 0 | — | -9.52 | -1.98 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.26 | -9.74 | 118 | 23.7 | -3.86 | -3.34 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -4.11 | -1.14 | -12.92 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.14 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.34 | -16.66 | 20 | 20.0 | -17.02 | -3.81 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.31 | -17.69 | 193 | 40.4 | -14.64 | -2.79 | -20.49 | 151 |
| 24 | Opening range 15m | breakout | 81.30 | -18.70 | 642 | 33.2 | -13.98 | -3.73 | -22.07 | 660 |
| 25 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.56 | -6.29 | -17.52 | 68 |
| 26 | Max aggression: 5-day momentum | meta | 79.20 | -20.80 | 28 | 39.3 | -49.57 | -2.35 | -67.33 | 22 |
| 27 | Volume breakout · 1h | breakout | 77.30 | -22.70 | 185 | 30.8 | -18.93 | -8.35 | -20.17 | 62 |
| 28 | Parabolic SAR · 1h | trend | 77.11 | -22.89 | 224 | 27.2 | -28.93 | -7.15 | -30.61 | 184 |
| 29 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.85 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.63 | -6.53 | -14.82 | 61 |
| 31 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -26.13 | -5.89 | -26.71 | 192 |
| 32 | Keltner breakout · 1h | breakout | 74.02 | -25.98 | 147 | 23.8 | -22.98 | -5.72 | -25.12 | 141 |
| 33 | Donchian 55/20 · 1h | breakout | 73.63 | -26.37 | 93 | 12.9 | -28.29 | -7.48 | -29.23 | 75 |
| 34 | Ichimoku · 1h | trend | 73.52 | -26.48 | 121 | 14.9 | -26.27 | -6.47 | -28.66 | 97 |
| 35 | Daily: Momentum burst | daily | 72.57 | -27.43 | 31 | 16.1 | -30.80 | -4.16 | -35.32 | 25 |
| 36 | Copy: Cathie Wood (ARKK) | copy | 72.53 | -27.47 | 3 | 0.0 | -20.20 | -2.31 | -33.66 | 1 |
| 37 | ADX DI cross · 1h | trend | 71.64 | -28.36 | 276 | 19.6 | -37.14 | -6.96 | -39.60 | 287 |
| 38 | Max aggression: 1-day momentum | meta | 71.52 | -28.48 | 35 | 28.6 | -51.69 | -3.06 | -63.62 | 36 |
| 39 | Supertrend · 1h | trend | 68.56 | -31.44 | 225 | 18.7 | -35.93 | -6.82 | -39.67 | 213 |
| 40 | Hold BTC | benchmark | 68.19 | -31.81 | 3 | 0.0 | -30.07 | -5.31 | -36.10 | 1 |
| 41 | Stochastic reversion · 1h | reversion | 67.99 | -32.01 | 429 | 40.3 | -30.05 | -3.03 | -41.91 | 417 |
| 42 | Bollinger breakout · 1h | breakout | 67.95 | -32.05 | 221 | 23.1 | -30.46 | -8.14 | -32.08 | 199 |
| 43 | OBV trend · 1h | momentum | 65.53 | -34.47 | 342 | 19.3 | -36.23 | -9.10 | -37.88 | 204 |
| 44 | MACD zero-line · 1h | trend | 65.25 | -34.75 | 206 | 16.5 | -31.55 | -8.25 | -33.66 | 188 |
| 45 | RSI momentum · 1h | momentum | 64.44 | -35.56 | 208 | 15.4 | -39.14 | -8.43 | -41.02 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 63.67 | -36.33 | 188 | 17.0 | -35.89 | -7.74 | -39.81 | 195 |
| 47 | EMA 20/50 cross · 1h | trend | 63.50 | -36.50 | 138 | 9.4 | -35.20 | -10.02 | -36.09 | 114 |
| 48 | Triple EMA stack · 1h | trend | 63.37 | -36.63 | 181 | 14.9 | -37.90 | -9.45 | -39.22 | 152 |
| 49 | ROC + volume · 1h | momentum | 62.43 | -37.56 | 479 | 26.7 | -35.31 | -6.68 | -37.33 | 330 |
| 50 | Heikin-Ashi · 1h | trend | 62.31 | -37.69 | 591 | 23.2 | -43.74 | -8.30 | -47.38 | 613 |
| 51 | MFI reversion · 1h | reversion | 61.78 | -38.22 | 544 | 34.0 | -37.42 | -5.84 | -39.22 | 188 |
| 52 | EMA 9/21 cross · 1h | trend | 59.46 | -40.54 | 323 | 12.7 | -41.01 | -8.90 | -44.77 | 303 |
| 53 | MACD cross · 1h | trend | 58.84 | -41.16 | 506 | 21.1 | -48.85 | -9.13 | -52.91 | 492 |
| 54 | Agent (ML meta-label) | meta | 54.87 | -45.13 | 2090 | 25.6 | -27.86 | -3.78 | -32.62 | 303 |
| 55 | CCI reversion · 1h | reversion | 53.86 | -46.14 | 485 | 39.2 | -49.90 | -7.91 | -54.35 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.85 | -47.15 | 1149 | 22.2 | -56.42 | -11.39 | -57.99 | 1145 |
| 57 | Bollinger reversion · 1h | reversion | 51.65 | -48.35 | 419 | 36.3 | -40.10 | -4.90 | -44.76 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.18 | -9.35 | -57.57 | 683 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.92 | -8.96 | -58.80 | 576 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -40.68 | -98.92 | 5287 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.07 | -31.67 | -83.11 | 1380 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.51 | -42.12 | -93.54 | 2345 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.45 | -29.04 | -89.49 | 1839 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.62 | -32.66 | -89.83 | 2173 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.15 | -24.97 | -87.23 | 1881 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -98.01 | -46.41 | -98.01 | 3331 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.42 | -46.18 | -96.43 | 3300 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.64 | -32.58 | -92.68 | 2085 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.64 | -32.26 | -81.16 | 1520 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.68 | -58.34 | -99.68 | 6166 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.98 | -33.79 | -92.11 | 2426 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -94.03 | -35.68 | -94.06 | 3073 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.85 | -99.79 | 5987 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.95 | -42.06 | -92.96 | 2194 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.92 | -18.61 | -49.82 | 646 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.87 | -22.22 | -77.21 | 1595 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.15 | -48.20 | -97.18 | 3170 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.03 | -59.49 | -99.04 | 5015 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.87 | -23.10 | -68.99 | 1193 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.00 | -41.28 | -94.10 | 2615 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.51 | -5.67 | -51.47 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.31 | -29.66 | -82.76 | 1606 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -69.84 | -99.72 | 6369 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.60 | -31.66 | -91.65 | 2449 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.64 | -20.63 | -83.73 | 1966 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.69 | -33.79 | -91.74 | 2127 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.10 | -48.96 | -98.11 | 3970 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.35 | -43.41 | -89.39 | 2157 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.78 | -28.26 | -66.87 | 767 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.87 | -23.55 | -70.83 | 1133 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.31 | -19.30 | -84.48 | 1806 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -49.27 | -97.90 | 4296 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -106.69 | -99.93 | 8136 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.74 | -6.13 | -53.24 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T21:15 | MFI reversion · 1h | buy | BTC-USD | 15.46 | — | entry |
| 2026-11-30T21:05 | MFI reversion · 1h | sell | BTC-USD | 15.43 | -0.03 | target is flat |
| 2026-11-30T21:00 | VWAP reversion · 1h | buy | BTC-USD | 20.56 | — | entry signal |
| 2026-11-30T21:00 | Bollinger reversion · 1h | buy | BTC-USD | 12.88 | — | entry signal |
| 2026-11-30T20:55 | Agent (ML meta-label) | buy | SOXL | 13.79 | — | entry |
| 2026-11-30T20:55 | Agent (aggressive) | sell | TNA | 37.90 | 0.19 | selected signal exited |
| 2026-11-30T20:55 | Agent | sell | TNA | 14.92 | 0.08 | selected signal exited |
| 2026-11-30T20:55 | Agent | sell | LABU | 15.22 | 0.39 | selected signal exited |
| 2026-11-30T20:55 | MFI reversion · 1h | buy | ETHU | 3.11 | — | rebalance up |
| 2026-11-30T20:55 | MFI reversion · 1h | buy | BTC-USD | 15.47 | — | entry |
| 2026-11-30T20:55 | MFI reversion · 1h | sell | AMZN | 12.38 | 0.09 | target is flat |
| 2026-11-30T20:55 | Volume breakout · 1h | sell | SOXL | 18.57 | 0.10 | target is flat |
| 2026-11-30T20:55 | VWAP momentum · 1h | buy | SOXL | 2.58 | — | entry |
| 2026-11-30T20:55 | Opening range 30m | sell | TQQQ | 11.98 | 0.05 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 30m | sell | TECL | 14.84 | -0.04 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 30m | sell | SPY | 6.76 | -0.01 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 30m | sell | SOXL | 14.74 | -0.02 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 30m | sell | QQQ | 14.95 | -0.00 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 30m | sell | NVDA | 15.06 | 0.21 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 30m | sell | GOOGL | 11.28 | 0.35 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 15m | sell | TQQQ | 13.60 | 0.05 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 15m | sell | TECL | 13.46 | 0.01 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 15m | sell | SOXL | 13.37 | 0.04 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 15m | sell | QQQ | 13.56 | -0.00 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 15m | sell | NVDA | 13.66 | 0.19 | end-of-day flatten |
| 2026-11-30T20:55 | Opening range 15m | sell | GOOGL | 13.65 | 0.34 | end-of-day flatten |
| 2026-11-30T20:55 | Gap and go | sell | GOOGL | 25.76 | 0.90 | end-of-day flatten |
| 2026-11-30T20:51 | Agent (ML meta-label) | sell | SOXL | 13.69 | -0.12 | selected signal exited |
| 2026-11-30T20:50 | MFI reversion · 1h | buy | MSTR | 3.13 | — | rebalance up |
| 2026-11-30T20:50 | MFI reversion · 1h | sell | BTC-USD | 9.45 | -0.04 | target is flat |
| 2026-11-30T20:45 | Agent (ML meta-label) | buy | SOXL | 13.82 | — | entry |
| 2026-11-30T20:45 | MFI reversion · 1h | buy | BTC-USD | 3.11 | — | rebalance up |
| 2026-11-30T20:45 | MFI reversion · 1h | sell | ETHU | 3.11 | -0.16 | rebalance down |
| 2026-11-30T20:30 | Connors RSI(2) · 1h | sell | SQQQ | 18.92 | 0.12 | exit signal |
| 2026-11-30T20:30 | ROC + volume · 1h | buy | IWM | 3.36 | — | entry |
| 2026-11-30T20:30 | ROC + volume · 1h | buy | GOOGL | 4.16 | — | entry |
| 2026-11-30T20:30 | ROC + volume · 1h | buy | AMZN | 4.16 | — | entry |
| 2026-11-30T20:30 | ROC + volume · 1h | sell | MSTR | 5.80 | -0.18 | exit signal |
| 2026-11-30T20:30 | ROC + volume · 1h | sell | COIN | 5.88 | -0.11 | exit signal |
| 2026-11-30T20:30 | VWAP momentum · 1h | buy | LABU | 4.41 | — | entry signal |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 21:20:05.000133+00:00 -> 2026-11-30 21:30:05.000133+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

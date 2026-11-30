# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-11-30T23:20:05.000169+00:00 · 79650 ticks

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

Today: 41754 decisions in 3597 calls, $0.5175 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-11-30T23:20 | 1 / 4 / 0 | DOGE-USD 17% |  |
| Breezy | 2026-11-30T23:20 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-11-30T23:20 | 3 / 2 / 0 | BTC-USD 57% |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 115.56 | 15.56 | 0 | — | 14.64 | 4.89 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.27 | 9.27 | 42 | 42.9 | 2.33 | 0.57 | -9.11 | 31 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.78 | 4.78 | 0 | — | 6.11 | 1.70 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.54 | -0.46 | 232 | 32.3 | 1.84 | 0.67 | -6.92 | 213 |
| 8 | Copy: Insider buying | copy | 98.64 | -1.36 | 67 | 43.3 | 6.30 | 1.30 | -14.79 | 64 |
| 9 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 97.75 | -2.25 | 45 | 26.7 | -5.67 | -0.67 | -17.64 | 43 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 97.35 | -2.65 | 0 | — | -2.10 | -0.31 | -12.24 | 1 |
| 11 | Agent (rotation) | meta | 96.68 | -3.32 | 242 | 29.8 | 4.02 | 1.34 | -4.98 | 162 |
| 12 | Hold SPY | benchmark | 96.65 | -3.35 | 0 | — | -4.69 | -1.14 | -11.71 | 1 |
| 13 | Three white soldiers · 1h | momentum | 95.98 | -4.02 | 26 | 19.2 | -2.77 | -2.08 | -6.24 | 24 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.80 | -3.07 | -7.38 | 1 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 95.05 | -4.95 | 177 | 32.8 | -2.61 | -2.88 | -3.53 | 52 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.52 | -7.48 | 0 | — | -9.18 | -1.89 | -17.03 | 1 |
| 17 | Trend pullback · 1h | trend | 90.83 | -9.17 | 118 | 23.7 | -3.26 | -2.72 | -6.01 | 17 |
| 18 | Opening range 30m | breakout | 89.62 | -10.38 | 514 | 35.2 | -4.11 | -1.15 | -12.92 | 539 |
| 19 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.28 | -10.72 | 29 | 17.2 | -10.40 | -7.42 | -11.13 | 21 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -14.27 | -3.14 | -20.94 | 1 |
| 21 | Daily: Bullish score | daily | 83.34 | -16.66 | 20 | 20.0 | -17.02 | -3.81 | -19.62 | 16 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.04 | -0.88 | -26.65 | 6 |
| 23 | VWAP reversion · 1h | reversion | 82.46 | -17.54 | 194 | 40.7 | -14.48 | -2.76 | -20.49 | 151 |
| 24 | Opening range 15m | breakout | 81.30 | -18.70 | 642 | 33.2 | -13.99 | -3.73 | -22.07 | 660 |
| 25 | Squeeze breakout · 1h | breakout | 81.26 | -18.74 | 87 | 18.4 | -16.56 | -6.29 | -17.52 | 68 |
| 26 | Max aggression: 5-day momentum | meta | 79.14 | -20.86 | 28 | 39.3 | -49.61 | -2.35 | -67.33 | 22 |
| 27 | Volume breakout · 1h | breakout | 77.30 | -22.70 | 185 | 30.8 | -18.93 | -8.35 | -20.17 | 62 |
| 28 | Parabolic SAR · 1h | trend | 77.25 | -22.75 | 224 | 27.2 | -28.78 | -7.10 | -30.61 | 186 |
| 29 | Agent (aggressive) | meta | 75.61 | -24.39 | 120 | 33.3 | -13.52 | -3.85 | -14.14 | 84 |
| 30 | Connors RSI(2) · 1h | reversion | 75.31 | -24.69 | 256 | 39.5 | -14.63 | -6.53 | -14.83 | 61 |
| 31 | Agent | meta | 74.57 | -25.43 | 264 | 35.2 | -26.13 | -5.89 | -26.71 | 192 |
| 32 | Keltner breakout · 1h | breakout | 73.96 | -26.04 | 147 | 23.8 | -23.03 | -5.73 | -25.12 | 141 |
| 33 | Donchian 55/20 · 1h | breakout | 73.56 | -26.44 | 93 | 12.9 | -27.55 | -7.29 | -28.52 | 74 |
| 34 | Ichimoku · 1h | trend | 73.48 | -26.52 | 121 | 14.9 | -26.13 | -6.43 | -27.71 | 96 |
| 35 | Copy: Cathie Wood (ARKK) | copy | 72.47 | -27.53 | 3 | 0.0 | -20.26 | -2.32 | -33.66 | 1 |
| 36 | Daily: Momentum burst | daily | 72.47 | -27.53 | 31 | 16.1 | -30.89 | -4.17 | -35.32 | 25 |
| 37 | ADX DI cross · 1h | trend | 71.61 | -28.39 | 276 | 19.6 | -37.85 | -7.11 | -40.10 | 293 |
| 38 | Max aggression: 1-day momentum | meta | 71.47 | -28.54 | 35 | 28.6 | -51.72 | -3.07 | -63.62 | 36 |
| 39 | Hold BTC | benchmark | 69.35 | -30.65 | 3 | 0.0 | -28.73 | -5.09 | -36.10 | 1 |
| 40 | Supertrend · 1h | trend | 68.56 | -31.44 | 225 | 18.7 | -35.88 | -6.80 | -39.67 | 213 |
| 41 | Stochastic reversion · 1h | reversion | 68.44 | -31.56 | 431 | 40.4 | -29.46 | -2.95 | -41.91 | 417 |
| 42 | Bollinger breakout · 1h | breakout | 68.01 | -31.99 | 221 | 23.1 | -30.41 | -8.12 | -32.08 | 200 |
| 43 | OBV trend · 1h | momentum | 65.80 | -34.20 | 342 | 19.3 | -36.00 | -9.02 | -37.88 | 204 |
| 44 | MACD zero-line · 1h | trend | 65.24 | -34.76 | 206 | 16.5 | -31.12 | -8.10 | -33.66 | 187 |
| 45 | RSI momentum · 1h | momentum | 64.55 | -35.45 | 208 | 15.4 | -39.20 | -8.43 | -41.02 | 193 |
| 46 | Donchian 20/10 · 1h | breakout | 63.64 | -36.36 | 188 | 17.0 | -35.89 | -7.74 | -39.81 | 196 |
| 47 | EMA 20/50 cross · 1h | trend | 63.50 | -36.50 | 138 | 9.4 | -35.59 | -10.08 | -36.55 | 115 |
| 48 | Triple EMA stack · 1h | trend | 63.37 | -36.63 | 181 | 14.9 | -38.02 | -9.48 | -39.15 | 152 |
| 49 | ROC + volume · 1h | momentum | 62.40 | -37.60 | 479 | 26.7 | -35.26 | -6.67 | -37.33 | 331 |
| 50 | Heikin-Ashi · 1h | trend | 62.34 | -37.66 | 591 | 23.2 | -42.85 | -8.06 | -45.73 | 609 |
| 51 | MFI reversion · 1h | reversion | 61.44 | -38.55 | 551 | 33.8 | -37.48 | -5.85 | -39.22 | 187 |
| 52 | EMA 9/21 cross · 1h | trend | 59.43 | -40.57 | 323 | 12.7 | -40.89 | -8.88 | -44.77 | 302 |
| 53 | MACD cross · 1h | trend | 58.85 | -41.15 | 506 | 21.1 | -48.74 | -9.10 | -52.91 | 494 |
| 54 | Agent (ML meta-label) | meta | 54.86 | -45.14 | 2090 | 25.6 | -27.79 | -3.81 | -30.55 | 296 |
| 55 | CCI reversion · 1h | reversion | 54.36 | -45.64 | 485 | 39.2 | -49.50 | -7.80 | -54.35 | 492 |
| 56 | VWAP momentum · 1h | momentum | 52.82 | -47.18 | 1149 | 22.2 | -56.33 | -11.35 | -57.99 | 1150 |
| 57 | Bollinger reversion · 1h | reversion | 51.83 | -48.17 | 421 | 36.6 | -39.88 | -4.86 | -44.76 | 429 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.00 | -9.01 | -57.64 | 685 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.45 | -8.80 | -58.80 | 577 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.89 | -40.31 | -98.90 | 5286 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.65 | -31.47 | -83.12 | 1379 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.32 | -40.72 | -93.54 | 2342 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.16 | -28.71 | -89.49 | 1836 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.32 | -31.23 | -89.78 | 2169 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -87.16 | -24.97 | -87.24 | 1881 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.96 | -45.72 | -98.01 | 3328 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.32 | -44.64 | -96.39 | 3297 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.84 | -32.63 | -92.87 | 2108 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -80.56 | -31.84 | -81.15 | 1520 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.69 | -58.63 | -99.69 | 6164 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.85 | -32.76 | -92.11 | 2427 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.92 | -35.06 | -93.94 | 3067 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -64.05 | -99.79 | 5986 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.83 | -42.13 | -92.92 | 2191 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.68 | -18.43 | -49.82 | 646 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.48 | -21.48 | -77.22 | 1596 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.11 | -47.57 | -97.16 | 3170 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.02 | -59.08 | -99.02 | 5009 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.43 | -22.59 | -68.88 | 1191 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.88 | -39.73 | -94.06 | 2613 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.37 | -5.64 | -51.47 | 279 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.10 | -28.79 | -82.76 | 1609 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.71 | -69.95 | -99.71 | 6366 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.60 | -31.65 | -91.64 | 2448 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.69 | -20.84 | -83.78 | 1967 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.68 | -33.75 | -91.74 | 2126 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.08 | -48.67 | -98.09 | 3964 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.28 | -43.31 | -89.43 | 2159 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.77 | -28.24 | -66.98 | 770 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.50 | -22.94 | -70.83 | 1137 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.29 | -19.28 | -84.48 | 1806 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.88 | -49.07 | -97.89 | 4292 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.93 | -106.95 | -99.93 | 8141 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -44.74 | -6.13 | -53.24 | 282 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-11-30T23:20 | MFI reversion · 1h | sell | BTC-USD | 12.30 | 0.01 | target is flat |
| 2026-11-30T23:20 | Stochastic reversion · 1h | sell | ETH-USD | 13.62 | -0.08 | target is flat |
| 2026-11-30T23:15 | Stochastic reversion · 1h | buy | ETH-USD | 13.70 | — | entry |
| 2026-11-30T23:00 | MFI reversion · 1h | buy | BTC-USD | 12.29 | — | entry |
| 2026-11-30T23:00 | Stochastic reversion · 1h | sell | ETH-USD | 10.44 | 0.09 | exit signal |
| 2026-11-30T23:00 | VWAP reversion · 1h | sell | BTC-USD | 20.79 | 0.24 | exit signal |
| 2026-11-30T23:00 | Bollinger reversion · 1h | sell | XRP-USD | 13.00 | 0.07 | exit signal |
| 2026-11-30T23:00 | Bollinger reversion · 1h | sell | BTC-USD | 13.03 | 0.15 | exit signal |
| 2026-11-30T23:00 | Bollinger breakout · 1h | buy | DOGE-USD | 9.58 | — | entry signal |
| 2026-11-30T23:00 | Heikin-Ashi · 1h | buy | SOL-USD | 6.92 | — | entry signal |
| 2026-11-30T23:00 | Ichimoku · 1h | buy | SOL-USD | 17.06 | — | entry signal |
| 2026-11-30T23:00 | MACD cross · 1h | buy | DOGE-USD | 3.27 | — | entry signal |
| 2026-11-30T22:55 | MFI reversion · 1h | sell | BTC-USD | 12.25 | -0.04 | target is flat |
| 2026-11-30T22:50 | MFI reversion · 1h | buy | BTC-USD | 12.30 | — | entry |
| 2026-11-30T22:45 | MFI reversion · 1h | sell | BTC-USD | 12.25 | -0.06 | target is flat |
| 2026-11-30T22:40 | MFI reversion · 1h | buy | BTC-USD | 12.31 | — | entry |
| 2026-11-30T22:30 | MFI reversion · 1h | sell | BTC-USD | 12.23 | -0.09 | target is flat |
| 2026-11-30T22:25 | MFI reversion · 1h | buy | BTC-USD | 12.33 | — | entry |
| 2026-11-30T22:15 | MFI reversion · 1h | sell | BTC-USD | 12.31 | -0.02 | target is flat |
| 2026-11-30T21:55 | MFI reversion · 1h | buy | BTC-USD | 12.33 | — | entry |
| 2026-11-30T21:50 | MFI reversion · 1h | sell | BTC-USD | 12.27 | -0.07 | target is flat |
| 2026-11-30T21:45 | MFI reversion · 1h | buy | BTC-USD | 12.35 | — | entry |
| 2026-11-30T21:25 | MFI reversion · 1h | sell | BTC-USD | 15.34 | -0.12 | target is flat |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-02 23:20:05.000169+00:00 -> 2026-11-30 23:30:05.000169+00:00); yahoo: cooling down after a rate limit
- PORT-: yfinance: $PORT-: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-08T23:00:05.000182+00:00 · 89495 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.10 (-24.90%)

Closed trades 306, win rate 37.6%, fees £7.92, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-08 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, HOOD 12%, TEAM 12%, LRN 12%, JBS 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-08)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 32.44 · VIX 21.59 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.4, META 6.1, SQQQ 5.5, LABU 4.8, AAPL 4.6, AMZN 4.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 29667 decisions in 1278 calls, $0.3500 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-08T23:00 | 0 / 5 / 0 | cash |  |
| Breezy | 2026-12-08T23:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-08T23:00 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.37 | +1.83% | 10 |
| Z-score reversion | NVDA | 2.36 | +4.63% | 5 |
| Z-score reversion | TSLA | 2.32 | +2.38% | 6 |
| MFI reversion | QQQ | 2.28 | +0.87% | 4 |
| Bollinger reversion | TSLA | 2.22 | +2.46% | 9 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 117.94 | 17.95 | 32 | 59.4 | 19.45 | 2.95 | -8.32 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.43 | 16.43 | 0 | — | 14.10 | 4.63 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.41 | 7.41 | 45 | 42.2 | 2.05 | 0.52 | -9.11 | 24 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 105.48 | 5.48 | 0 | — | 5.18 | 1.45 | -6.60 | 0 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Gap and go | momentum | 99.34 | -0.66 | 261 | 31.8 | 7.62 | 2.51 | -4.07 | 202 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.17 | -2.83 | 0 | — | -2.81 | -0.46 | -12.24 | 1 |
| 9 | Copy: Insider buying | copy | 96.77 | -3.23 | 75 | 49.3 | 4.46 | 0.89 | -13.09 | 69 |
| 10 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -1.60 | -1.13 | -5.48 | 23 |
| 11 | Hold SPY | benchmark | 95.83 | -4.17 | 0 | — | -6.72 | -1.67 | -11.46 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.45 | -4.84 | -6.66 | 1 |
| 13 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.29 | -5.71 | 51 | 25.5 | -6.76 | -0.82 | -20.53 | 43 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 93.46 | -6.54 | 199 | 32.7 | -4.74 | -5.13 | -5.09 | 44 |
| 15 | Agent (rotation) | meta | 92.23 | -7.76 | 309 | 34.6 | -1.62 | -0.35 | -7.23 | 222 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.02 | -7.98 | 0 | — | -10.50 | -2.15 | -16.29 | 1 |
| 17 | Opening range 30m | breakout | 88.46 | -11.54 | 562 | 35.9 | -0.72 | -0.13 | -10.11 | 499 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 19 | Trend pullback · 1h | trend | 87.34 | -12.66 | 128 | 22.7 | -4.01 | -3.16 | -6.72 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -18.41 | -4.84 | -19.05 | 1 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 82.46 | -17.54 | 92 | 21.7 | -13.94 | -4.98 | -15.85 | 57 |
| 23 | Daily: Bullish score | daily | 80.20 | -19.80 | 25 | 20.0 | -17.83 | -4.34 | -17.79 | 17 |
| 24 | Agent (aggressive) | meta | 78.65 | -21.35 | 142 | 38.0 | -9.01 | -2.33 | -12.95 | 92 |
| 25 | Opening range 15m | breakout | 78.03 | -21.97 | 739 | 33.4 | -13.54 | -3.57 | -17.29 | 667 |
| 26 | Max aggression: 5-day momentum | meta | 76.12 | -23.88 | 30 | 40.0 | -52.25 | -2.15 | -67.33 | 21 |
| 27 | VWAP reversion · 1h | reversion | 75.40 | -24.60 | 209 | 39.7 | -24.34 | -4.44 | -25.44 | 151 |
| 28 | Agent | meta | 75.10 | -24.90 | 306 | 37.6 | -22.01 | -4.70 | -23.50 | 214 |
| 29 | Volume breakout · 1h | breakout | 74.30 | -25.70 | 229 | 34.5 | -18.23 | -8.02 | -19.74 | 57 |
| 30 | Parabolic SAR · 1h | trend | 72.93 | -27.07 | 261 | 29.9 | -26.72 | -5.53 | -27.68 | 195 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 72.07 | -27.93 | 3 | 0.0 | -19.65 | -2.22 | -30.17 | 1 |
| 32 | Connors RSI(2) · 1h | reversion | 72.04 | -27.96 | 274 | 39.4 | -17.70 | -7.40 | -17.95 | 71 |
| 33 | ADX DI cross · 1h | trend | 71.36 | -28.64 | 312 | 21.8 | -36.96 | -6.32 | -38.16 | 290 |
| 34 | Ichimoku · 1h | trend | 71.26 | -28.75 | 133 | 15.8 | -26.33 | -6.52 | -26.54 | 102 |
| 35 | Keltner breakout · 1h | breakout | 71.22 | -28.78 | 170 | 25.3 | -28.26 | -6.40 | -28.56 | 140 |
| 36 | Donchian 55/20 · 1h | breakout | 69.94 | -30.06 | 112 | 13.4 | -32.55 | -7.93 | -32.80 | 81 |
| 37 | Max aggression: 1-day momentum ⏸ | meta | 69.78 | -30.22 | 40 | 27.5 | -55.93 | -3.36 | -63.62 | 35 |
| 38 | Daily: Momentum burst | daily | 67.11 | -32.89 | 35 | 17.1 | -34.14 | -4.57 | -34.95 | 28 |
| 39 | Supertrend · 1h | trend | 65.93 | -34.07 | 254 | 21.7 | -37.65 | -6.45 | -38.81 | 212 |
| 40 | Bollinger breakout · 1h | breakout | 65.40 | -34.60 | 245 | 25.7 | -32.51 | -8.01 | -33.58 | 190 |
| 41 | MACD zero-line · 1h | trend | 63.13 | -36.87 | 230 | 22.2 | -32.52 | -7.67 | -33.74 | 190 |
| 42 | RSI momentum · 1h | momentum | 62.99 | -37.01 | 232 | 17.7 | -39.58 | -7.94 | -39.66 | 187 |
| 43 | Donchian 20/10 · 1h | breakout | 62.37 | -37.63 | 216 | 19.9 | -36.08 | -7.04 | -37.12 | 181 |
| 44 | EMA 20/50 cross · 1h | trend | 61.04 | -38.96 | 159 | 8.8 | -36.45 | -10.28 | -36.65 | 122 |
| 45 | Heikin-Ashi · 1h | trend | 60.36 | -39.64 | 660 | 24.5 | -43.45 | -7.51 | -45.40 | 607 |
| 46 | Hold BTC | benchmark | 60.19 | -39.81 | 6 | 0.0 | -43.15 | -5.26 | -51.56 | 1 |
| 47 | OBV trend · 1h | momentum | 60.16 | -39.84 | 393 | 19.6 | -40.78 | -9.36 | -40.85 | 202 |
| 48 | Stochastic reversion · 1h | reversion | 60.05 | -39.95 | 499 | 36.7 | -39.66 | -4.18 | -42.98 | 436 |
| 49 | ROC + volume · 1h | momentum | 59.74 | -40.26 | 530 | 27.7 | -36.53 | -6.52 | -36.78 | 305 |
| 50 | Triple EMA stack · 1h | trend | 59.14 | -40.86 | 206 | 14.6 | -39.54 | -9.43 | -39.74 | 146 |
| 51 | EMA 9/21 cross · 1h | trend | 57.72 | -42.28 | 356 | 14.0 | -40.41 | -8.20 | -41.07 | 292 |
| 52 | MACD cross · 1h | trend | 53.92 | -46.08 | 569 | 22.3 | -52.23 | -8.45 | -56.11 | 496 |
| 53 | MFI reversion · 1h | reversion | 53.13 | -46.87 | 640 | 32.0 | -40.74 | -5.72 | -45.33 | 193 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.48 | -9.11 | -58.82 | 687 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -58.22 | -9.59 | -59.16 | 592 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.96 | -37.41 | -98.96 | 5320 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.76 | -29.10 | -82.78 | 1369 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.03 | -40.53 | -93.03 | 2316 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.94 | -26.90 | -90.95 | 1855 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.21 | -29.26 | -89.21 | 2173 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.78 | -24.86 | -85.80 | 1804 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.80 | -42.08 | -97.81 | 3318 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.75 | -41.39 | -95.76 | 3204 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.79 | -34.70 | -92.79 | 2187 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.02 | -28.69 | -79.05 | 1494 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -56.25 | -99.74 | 6233 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.33 | -31.69 | -92.36 | 2438 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -33.90 | -93.64 | 2981 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.58 | -99.78 | 5904 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.21 | -36.91 | -92.27 | 2141 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.22 | -18.69 | -50.67 | 657 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -79.95 | -21.65 | -80.35 | 1715 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -60.12 | -11.64 | -60.76 | 1143 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.67 | -47.54 | -96.67 | 3071 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.05 | -4.58 | -46.12 | 219 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.72 | -7.73 | -51.60 | 499 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -55.55 | -99.22 | 5076 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.58 | -21.03 | -69.59 | 1196 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.73 | -37.89 | -93.75 | 2618 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.14 | -4.83 | -47.73 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -43.01 | -4.97 | -44.72 | 449 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.91 | -27.90 | -82.01 | 1583 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -62.06 | -99.76 | 6401 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.87 | -29.13 | -93.02 | 2482 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.11 | -21.03 | -86.29 | 2045 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.04 | -28.06 | -92.19 | 2124 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.54 | -98.38 | 3996 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.18 | -41.37 | -90.18 | 2193 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.01 | -27.04 | -66.13 | 761 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.73 | -19.44 | -67.86 | 1090 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.06 | -16.99 | -86.87 | 1830 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.25 | -48.21 | -98.25 | 4382 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -93.58 | -99.91 | 8032 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -42.02 | -5.53 | -48.30 | 294 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-08T23:00 | Heikin-Ashi · 1h | sell | BTC-USD | 2.29 | -0.03 | exit signal |
| 2026-12-08T21:20 | OBV trend · 1h | sell | BTC-USD | 3.01 | -0.03 | rebalance down |
| 2026-12-08T21:00 | OBV trend · 1h | buy | DOGE-USD | 12.07 | — | entry signal |
| 2026-12-08T21:00 | OBV trend · 1h | sell | XRP-USD | 15.03 | -0.20 | exit signal |
| 2026-12-08T21:00 | ROC + volume · 1h | sell | SOL-USD | 7.85 | -0.15 | exit signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 3.73 | — | entry signal |
| 2026-12-08T21:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 3.73 | 0.06 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | buy | META | 6.08 | — | entry |
| 2026-12-08T20:55 | OBV trend · 1h | sell | PLTR | 3.03 | -0.00 | rebalance down |
| 2026-12-08T20:55 | OBV trend · 1h | sell | AMZN | 3.05 | -0.01 | rebalance down |
| 2026-12-08T20:55 | Opening range 30m | sell | COIN | 22.06 | -0.08 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | MSFT | 19.59 | 0.09 | end-of-day flatten |
| 2026-12-08T20:55 | Opening range 15m | sell | COIN | 19.50 | -0.07 | end-of-day flatten |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | TNA | 5.90 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | QQQ | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | buy | IWM | 5.92 | — | entry |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TSLA | 2.94 | 0.01 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | TQQQ | 2.99 | 0.05 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | SOL-USD | 2.90 | -0.02 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | MSTR | 2.94 | -0.03 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | BITX | 2.97 | 0.12 | rebalance down |
| 2026-12-08T20:50 | MFI reversion · 1h | sell | AMD | 2.97 | 0.00 | rebalance down |
| 2026-12-08T20:50 | VWAP reversion · 1h | buy | LABU | 18.87 | — | entry |
| 2026-12-08T20:35 | MFI reversion · 1h | buy | AMD | 8.88 | — | entry |
| 2026-12-08T20:35 | MFI reversion · 1h | sell | LABU | 8.90 | 0.06 | target is flat |
| 2026-12-08T20:30 | OBV trend · 1h | buy | XRP-USD | 5.13 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | PLTR | 4.95 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | BTC-USD | 5.04 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | buy | AMZN | 5.02 | — | rebalance up |
| 2026-12-08T20:30 | OBV trend · 1h | sell | SQQQ | 10.04 | -0.30 | exit signal |
| 2026-12-08T20:30 | ROC + volume · 1h | sell | SQQQ | 8.50 | -0.23 | exit signal |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | buy | BTC-USD | 2.31 | — | entry |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | buy | BITX | 3.18 | — | entry signal |
| 2026-12-08T20:30 | Heikin-Ashi · 1h | sell | META | 5.50 | 0.02 | exit signal |
| 2026-12-08T20:30 | ADX DI cross · 1h | buy | COIN | 11.88 | — | entry signal |
| 2026-12-08T20:05 | MFI reversion · 1h | buy | TSLA | 8.82 | — | entry |
| 2026-12-08T20:05 | MFI reversion · 1h | sell | AMD | 8.82 | -0.07 | target is flat |
| 2026-12-08T20:00 | MACD cross · 1h | buy | SPY | 3.18 | — | entry |
| 2026-12-08T20:00 | MACD cross · 1h | buy | DOGE-USD | 3.18 | — | entry signal |
| 2026-12-08T20:00 | MACD cross · 1h | sell | PLTR | 2.76 | 0.02 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-10 23:00:05.000182+00:00 -> 2026-12-08 23:10:05.000182+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

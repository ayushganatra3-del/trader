# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T23:02:05.000172+00:00 · 99328 ticks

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
| Copy: Insider buying | 2026-12-15 | UTI 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12%, BPRE 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.75 · VIX 24.89 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 49608 decisions in 4110 calls, $0.6138 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T23:02 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-15T23:02 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-15T23:02 | 1 / 4 / 0 | ETH-USD 65% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | BITX | 1.74 | +3.29% | 4 |
| Candlestick reversal | SQQQ | 1.65 | +9.21% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.32 | 13.32 | 0 | — | 4.63 | 1.59 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 11.32 | 3.45 | -4.07 | 201 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 98.93 | -1.07 | 0 | — | -5.60 | -1.27 | -9.02 | 0 |
| 8 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 95.87 | -4.13 | 0 | — | -3.75 | -0.62 | -11.91 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.36 | -2.04 | -3.80 | 1 |
| 11 | Copy: Insider buying | copy | 94.61 | -5.39 | 82 | 45.1 | -1.74 | -0.10 | -13.58 | 64 |
| 12 | Hold SPY | benchmark | 92.32 | -7.68 | 0 | — | -10.41 | -2.57 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.60 | -9.40 | 343 | 32.1 | -3.82 | -1.02 | -8.97 | 218 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.06 | -9.94 | 56 | 25.0 | -11.84 | -1.53 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 17 | Copy: Congress Democrats (NANC) | copy | 88.41 | -11.59 | 0 | — | -13.08 | -2.67 | -14.29 | 1 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.96 | -1.98 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.74 | -14.26 | 606 | 35.0 | -3.58 | -0.99 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 85.60 | -14.40 | 133 | 21.8 | -8.56 | -6.61 | -10.67 | 22 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -18.25 | -5.58 | -18.25 | 65 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.69 | -20.31 | 27 | 22.2 | -13.56 | -3.43 | -15.43 | 19 |
| 25 | Opening range 15m | breakout | 75.19 | -24.81 | 794 | 32.6 | -14.10 | -3.76 | -17.90 | 639 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.43 | -3.83 | -23.45 | 212 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -23.12 | -4.14 | -24.36 | 134 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.52 | -28.48 | 3 | 0.0 | -16.59 | -1.77 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.53 | -30.47 | 286 | 29.0 | -29.27 | -6.11 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.40 | -31.60 | 120 | 13.3 | -31.42 | -7.89 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -30.37 | -7.13 | -30.68 | 133 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | Max aggression: 1-day momentum | meta | 66.87 | -33.13 | 43 | 27.9 | -57.20 | -3.37 | -61.17 | 35 |
| 36 | Daily: Momentum burst | daily | 65.77 | -34.23 | 40 | 15.0 | -36.44 | -4.92 | -37.87 | 32 |
| 37 | ADX DI cross · 1h | trend | 65.04 | -34.96 | 343 | 20.4 | -42.18 | -7.39 | -42.44 | 294 |
| 38 | Max aggression: 5-day momentum | meta | 63.63 | -36.37 | 34 | 35.3 | -65.24 | -3.35 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 63.22 | -36.78 | 272 | 21.7 | -33.89 | -5.77 | -36.99 | 188 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -35.97 | -8.89 | -37.11 | 192 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -30.23 | -7.02 | -30.23 | 171 |
| 42 | RSI momentum · 1h | momentum | 59.82 | -40.18 | 250 | 16.8 | -37.82 | -7.67 | -38.33 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 58.71 | -41.29 | 172 | 9.9 | -37.62 | -9.01 | -37.65 | 110 |
| 44 | Donchian 20/10 · 1h | breakout | 58.54 | -41.46 | 236 | 19.5 | -37.76 | -7.34 | -38.53 | 177 |
| 45 | Stochastic reversion · 1h | reversion | 57.78 | -42.22 | 561 | 36.0 | -38.36 | -4.01 | -40.25 | 438 |
| 46 | Hold BTC | benchmark | 57.57 | -42.43 | 7 | 14.3 | -45.08 | -5.18 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 55.77 | -44.23 | 729 | 24.4 | -43.86 | -7.60 | -44.14 | 615 |
| 48 | Triple EMA stack · 1h | trend | 55.38 | -44.62 | 225 | 13.8 | -38.28 | -8.28 | -38.28 | 149 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -45.27 | -9.75 | -45.44 | 204 |
| 50 | ROC + volume · 1h | momentum | 53.81 | -46.19 | 576 | 26.7 | -41.29 | -7.40 | -41.34 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.32 | -46.68 | 381 | 13.4 | -40.00 | -8.14 | -40.94 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.26 | -10.20 | -61.32 | 646 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.22 | -9.03 | -56.29 | 592 |
| 54 | MFI reversion · 1h | reversion | 50.66 | -49.34 | 709 | 32.4 | -36.89 | -5.32 | -41.02 | 189 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.80 | -99.16 | 5449 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.67 | -29.45 | -83.72 | 1361 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.97 | -40.14 | -93.00 | 2291 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.38 | -26.73 | -90.39 | 1826 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.56 | -30.57 | -89.56 | 2140 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.14 | -25.36 | -85.19 | 1777 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.76 | -42.91 | -97.76 | 3297 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -41.67 | -95.97 | 3188 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.04 | -31.36 | -92.07 | 2066 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.21 | -29.11 | -79.51 | 1479 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -54.10 | -99.75 | 6201 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.30 | -8.53 | -54.46 | 494 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.47 | -32.15 | -92.47 | 2407 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.45 | -34.49 | -93.45 | 2964 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.02 | -99.78 | 5839 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.12 | -35.54 | -92.19 | 2106 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.83 | -19.95 | -51.45 | 629 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.01 | -23.95 | -83.15 | 1780 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.97 | -11.42 | -59.44 | 1153 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.82 | -48.49 | -96.82 | 3040 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.30 | -4.18 | -43.90 | 260 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.90 | -7.11 | -47.18 | 476 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.45 | -99.23 | 5071 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.35 | -21.42 | -70.44 | 1191 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.28 | -37.73 | -94.28 | 2611 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.95 | -4.69 | -40.44 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.25 | -5.11 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.43 | -28.69 | -82.58 | 1532 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.13 | -99.76 | 6355 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.86 | -28.91 | -92.94 | 2526 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.60 | -21.86 | -86.77 | 1991 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.79 | -29.70 | -91.80 | 2086 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.90 | -98.38 | 4011 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.60 | -41.74 | -90.63 | 2204 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.73 | -28.01 | -66.86 | 763 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.86 | -19.72 | -67.35 | 1067 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.66 | -16.66 | -86.72 | 1869 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -45.48 | -98.33 | 4393 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -95.38 | -99.92 | 7859 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.08 | -5.60 | -42.67 | 255 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-15T20:30 | ROC + volume · 1h | buy | SOL-USD | 5.31 | — | rebalance up |
| 2026-12-15T20:30 | ROC + volume · 1h | sell | AMZN | 13.37 | -0.15 | exit signal |
| 2026-12-15T20:30 | Heikin-Ashi · 1h | buy | ETHU | 14.05 | — | entry signal |
| 2026-12-15T20:30 | EMA 9/21 cross · 1h | sell | AMZN | 13.22 | -0.13 | exit signal |
| 2026-12-15T20:30 | Opening range 30m | buy | BITX | 4.28 | — | rebalance up |
| 2026-12-15T20:30 | Opening range 15m | buy | BITX | 3.77 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 30m | buy | ETHU | 8.32 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 30m | buy | AMD | 4.35 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 30m | sell | PLTR | 16.79 | -0.23 | stop-loss |
| 2026-12-15T20:25 | Opening range 15m | buy | AMD | 3.82 | — | rebalance up |
| 2026-12-15T20:25 | Opening range 15m | sell | PLTR | 14.71 | -0.20 | stop-loss |
| 2026-12-15T20:15 | Stochastic reversion · 1h | buy | COIN | 2.92 | — | entry |
| 2026-12-15T20:15 | Stochastic reversion · 1h | sell | SPY | 2.93 | -0.01 | rebalance down |
| 2026-12-15T20:10 | MFI reversion · 1h | buy | MSTR | 7.26 | — | entry |
| 2026-12-15T20:10 | MFI reversion · 1h | sell | TSLA | 5.66 | -0.01 | target is flat |
| 2026-12-15T20:10 | MFI reversion · 1h | sell | TNA | 5.63 | -0.04 | target is flat |
| 2026-12-15T20:10 | MFI reversion · 1h | sell | GOOGL | 5.66 | -0.01 | target is flat |
| 2026-12-15T20:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.07 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 23:02:05.000172+00:00 -> 2026-12-15 23:12:05.000172+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-16T02:57:05.000127+00:00 · 99560 ticks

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
| Copy: Insider buying | 2026-12-16 | FLG 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-15)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 32.04 · VIX 25.40 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.3, META 5.4, PLTR 4.6, LABU 0.5, ETHU 0.5, MSTR 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 2640 decisions in 528 calls, $0.0368 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-16T02:57 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-16T02:57 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-16T02:57 | 2 / 3 / 0 | ETH-USD 68% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| CCI reversion | SQQQ | 2.44 | +9.20% | 12 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| RSI(14) reversion | ETHU | 1.93 | +7.47% | 7 |
| Z-score reversion | ETHU | 1.93 | +8.36% | 8 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.40 | 13.40 | 0 | — | 4.63 | 1.84 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 11.37 | 3.47 | -4.07 | 203 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.00 | -1.00 | 0 | — | -5.60 | -0.93 | -9.02 | 0 |
| 8 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 9 | Copy: Hedge-fund gurus (GURU) | copy | 95.94 | -4.06 | 0 | — | -3.75 | -0.62 | -11.91 | 1 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.36 | -2.75 | -3.80 | 1 |
| 11 | Copy: Insider buying | copy | 94.68 | -5.33 | 82 | 45.1 | -1.74 | -0.10 | -13.58 | 64 |
| 12 | Hold SPY | benchmark | 92.38 | -7.62 | 0 | — | -10.41 | -2.67 | -11.08 | 1 |
| 13 | Agent (rotation) | meta | 90.62 | -9.38 | 343 | 32.1 | -3.16 | -0.82 | -8.96 | 208 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.06 | -9.94 | 56 | 25.0 | -11.84 | -1.38 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 16 | Copy: Congress Democrats (NANC) | copy | 88.47 | -11.53 | 0 | — | -13.08 | -2.74 | -14.29 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.96 | -2.71 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.74 | -14.26 | 606 | 35.0 | -3.58 | -1.48 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 85.63 | -14.37 | 133 | 21.8 | -9.62 | -6.75 | -10.68 | 24 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -1.28 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -18.25 | -5.58 | -18.25 | 65 |
| 23 | Daily: Bullish score | daily | 79.72 | -20.28 | 27 | 22.2 | -13.56 | -3.56 | -15.43 | 19 |
| 24 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 25 | Opening range 15m | breakout | 75.19 | -24.81 | 794 | 32.6 | -14.10 | -4.29 | -17.90 | 639 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.43 | -3.83 | -23.45 | 212 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -22.89 | -4.09 | -24.36 | 134 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.18 | -8.33 | -19.42 | 53 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.57 | -28.43 | 3 | 0.0 | -16.59 | -2.12 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.56 | -30.44 | 286 | 29.0 | -29.53 | -6.18 | -31.10 | 198 |
| 32 | Donchian 55/20 · 1h | breakout | 68.42 | -31.58 | 120 | 13.3 | -31.42 | -7.89 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -30.37 | -7.13 | -30.68 | 133 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | Max aggression: 1-day momentum | meta | 66.91 | -33.09 | 43 | 27.9 | -57.20 | -3.37 | -61.17 | 35 |
| 36 | Daily: Momentum burst | daily | 65.78 | -34.22 | 40 | 15.0 | -36.44 | -4.80 | -37.87 | 32 |
| 37 | ADX DI cross · 1h | trend | 64.78 | -35.22 | 344 | 20.3 | -41.73 | -7.29 | -42.26 | 291 |
| 38 | Max aggression: 5-day momentum | meta | 63.68 | -36.32 | 34 | 35.3 | -65.24 | -3.35 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 63.08 | -36.92 | 272 | 21.7 | -34.10 | -5.81 | -36.99 | 188 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -35.98 | -8.89 | -37.11 | 192 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -30.27 | -7.03 | -30.27 | 171 |
| 42 | RSI momentum · 1h | momentum | 59.85 | -40.15 | 250 | 16.8 | -37.82 | -7.67 | -38.33 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 58.72 | -41.28 | 172 | 9.9 | -37.34 | -8.91 | -37.37 | 109 |
| 44 | Donchian 20/10 · 1h | breakout | 58.56 | -41.44 | 236 | 19.5 | -37.77 | -7.35 | -38.53 | 177 |
| 45 | Stochastic reversion · 1h | reversion | 57.82 | -42.18 | 561 | 36.0 | -38.32 | -4.00 | -40.29 | 441 |
| 46 | Hold BTC | benchmark | 57.42 | -42.58 | 7 | 14.3 | -44.65 | -5.18 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 55.79 | -44.21 | 729 | 24.4 | -43.86 | -7.51 | -44.14 | 615 |
| 48 | Triple EMA stack · 1h | trend | 55.39 | -44.61 | 225 | 13.8 | -38.36 | -8.29 | -38.36 | 149 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -46.06 | -9.94 | -46.06 | 207 |
| 50 | ROC + volume · 1h | momentum | 53.57 | -46.43 | 577 | 26.7 | -41.99 | -7.52 | -41.99 | 315 |
| 51 | EMA 9/21 cross · 1h | trend | 53.35 | -46.65 | 381 | 13.4 | -39.70 | -8.05 | -40.45 | 281 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.33 | -10.26 | -61.44 | 647 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.53 | -9.13 | -56.35 | 593 |
| 54 | MFI reversion · 1h | reversion | 50.67 | -49.33 | 709 | 32.4 | -37.99 | -5.52 | -41.02 | 186 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -38.20 | -99.14 | 5435 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.71 | -29.06 | -83.74 | 1363 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.97 | -38.66 | -93.00 | 2291 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.23 | -26.17 | -90.38 | 1827 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.47 | -30.01 | -89.58 | 2142 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.20 | -24.83 | -85.20 | 1776 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.72 | -41.01 | -97.74 | 3296 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.98 | -40.33 | -95.98 | 3202 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.02 | -31.38 | -92.02 | 2061 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.21 | -28.44 | -79.51 | 1479 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -50.95 | -99.75 | 6206 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.21 | -8.49 | -54.38 | 491 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.47 | -31.23 | -92.48 | 2412 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.42 | -33.27 | -93.42 | 2956 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -54.23 | -99.78 | 5838 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.99 | -35.48 | -92.22 | 2106 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.13 | -20.96 | -51.74 | 631 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.91 | -23.64 | -83.08 | 1783 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.48 | -11.53 | -59.53 | 1151 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.81 | -45.59 | -96.83 | 3043 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.31 | -4.45 | -43.20 | 252 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.91 | -7.11 | -47.32 | 477 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -49.92 | -99.22 | 5061 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.37 | -21.32 | -70.48 | 1195 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.25 | -36.53 | -94.29 | 2614 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.95 | -4.69 | -40.44 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -44.32 | -5.11 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.46 | -28.71 | -82.61 | 1535 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -54.75 | -99.76 | 6348 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.90 | -28.24 | -92.95 | 2527 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.73 | -21.81 | -86.87 | 1994 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.03 | -28.94 | -92.07 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -44.95 | -98.37 | 4005 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -41.94 | -90.74 | 2208 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.88 | -27.64 | -67.04 | 766 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.86 | -19.83 | -67.35 | 1067 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.66 | -16.39 | -86.66 | 1868 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.29 | -43.04 | -98.30 | 4394 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -86.31 | -99.92 | 7867 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.99 | -5.76 | -42.92 | 253 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-16T00:00 | ROC + volume · 1h | sell | ETH-USD | 13.18 | -0.29 | exit signal |
| 2026-12-16T00:00 | ADX DI cross · 1h | sell | XRP-USD | 15.51 | -0.30 | exit signal |
| 2026-12-15T23:15 | MFI reversion · 1h | buy | SOL-USD | 2.85 | — | rebalance up |
| 2026-12-15T23:15 | MFI reversion · 1h | buy | BTC-USD | 2.87 | — | rebalance up |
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

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-18 02:57:05.000127+00:00 -> 2026-12-16 03:07:05.000127+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

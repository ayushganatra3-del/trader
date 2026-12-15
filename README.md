# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T20:05:05.000188+00:00 · 99152 ticks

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

### Market regime (QQQ, 2026-12-14)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.72 · VIX 24.61 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 7.2, META 5.4, PLTR 4.6, QQQ 0.7, LABU 0.6, ETHU 0.5

### AI bees (Jev: typesafe/jev-1.13)

Today: 42888 decisions in 3582 calls, $0.5310 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T20:05 | 5 / 18 / 7 | AMD 17%, TECL 14%, SOXL 14% |  |
| Breezy | 2026-12-15T20:05 | 0 / 29 / 1 | cash |  |
| Boozy | 2026-12-15T20:05 | 8 / 21 / 1 | MSTR 70% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.42 | 13.42 | 0 | — | 4.60 | 1.58 | -7.18 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 6.26 | 1.24 | -9.11 | 25 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 3.67 | 0.72 | -17.99 | 25 |
| 4 | Gap and go | momentum | 101.77 | 1.77 | 278 | 32.7 | 11.32 | 3.45 | -4.07 | 201 |
| 5 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 6 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 7 | Daily: SMA 20/50 cross · AAPL | daily | 99.53 | -0.47 | 0 | — | -4.98 | -1.12 | -8.82 | 0 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.30 | -2.70 | 0 | — | -2.27 | -0.32 | -11.91 | 1 |
| 9 | Copy: Insider buying | copy | 96.22 | -3.78 | 82 | 45.1 | -0.16 | 0.16 | -13.58 | 64 |
| 10 | Three white soldiers · 1h | momentum | 96.08 | -3.92 | 34 | 23.5 | -0.05 | 0.00 | -4.14 | 20 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.36 | -2.04 | -3.80 | 1 |
| 12 | Hold SPY | benchmark | 92.99 | -7.01 | 0 | — | -9.72 | -2.40 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.16 | -8.84 | 343 | 32.1 | -3.30 | -0.87 | -8.94 | 218 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.58 | -7.21 | -8.58 | 45 |
| 15 | Copy: Congress Democrats (NANC) | copy | 88.84 | -11.16 | 0 | — | -12.62 | -2.58 | -14.29 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 88.76 | -11.24 | 55 | 23.6 | -13.13 | -1.77 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.66 | -11.31 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.96 | -1.98 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.82 | -14.18 | 601 | 34.9 | -3.53 | -0.97 | -10.11 | 487 |
| 20 | Trend pullback · 1h | trend | 85.23 | -14.77 | 133 | 21.8 | -8.91 | -6.94 | -10.67 | 22 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -18.25 | -5.58 | -18.25 | 65 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.93 | -1.03 | -11.99 | 90 |
| 24 | Daily: Bullish score | daily | 79.33 | -20.67 | 27 | 22.2 | -13.90 | -3.54 | -15.43 | 19 |
| 25 | Opening range 15m | breakout | 75.23 | -24.77 | 789 | 32.4 | -14.05 | -3.75 | -17.90 | 639 |
| 26 | Agent | meta | 74.79 | -25.21 | 344 | 39.0 | -18.43 | -3.83 | -23.45 | 212 |
| 27 | VWAP reversion · 1h | reversion | 73.56 | -26.43 | 235 | 39.6 | -22.89 | -4.09 | -24.36 | 134 |
| 28 | Connors RSI(2) · 1h | reversion | 73.01 | -26.99 | 293 | 39.6 | -12.74 | -6.48 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.25 | -27.75 | 237 | 34.2 | -19.26 | -8.41 | -19.37 | 52 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.76 | -28.24 | 3 | 0.0 | -15.79 | -1.65 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.19 | -30.81 | 286 | 29.0 | -29.58 | -6.20 | -31.10 | 197 |
| 32 | Donchian 55/20 · 1h | breakout | 68.08 | -31.92 | 120 | 13.3 | -31.69 | -8.00 | -32.74 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -30.37 | -7.13 | -30.68 | 133 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.58 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.55 | -34.45 | 342 | 20.5 | -41.58 | -7.24 | -42.06 | 293 |
| 36 | Daily: Momentum burst | daily | 65.19 | -34.81 | 40 | 15.0 | -36.92 | -5.02 | -37.87 | 32 |
| 37 | Max aggression: 1-day momentum | meta | 64.84 | -35.16 | 43 | 27.9 | -58.48 | -3.56 | -61.17 | 35 |
| 38 | Max aggression: 5-day momentum | meta | 63.84 | -36.16 | 34 | 35.3 | -65.11 | -3.33 | -69.97 | 24 |
| 39 | Supertrend · 1h | trend | 62.95 | -37.05 | 272 | 21.7 | -34.12 | -5.82 | -36.99 | 188 |
| 40 | Bollinger breakout · 1h | breakout | 61.25 | -38.75 | 266 | 24.8 | -35.98 | -8.89 | -37.11 | 192 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -30.23 | -7.02 | -30.23 | 171 |
| 42 | RSI momentum · 1h | momentum | 59.62 | -40.38 | 250 | 16.8 | -38.00 | -7.73 | -38.33 | 176 |
| 43 | EMA 20/50 cross · 1h | trend | 58.92 | -41.08 | 172 | 9.9 | -37.32 | -8.90 | -37.57 | 110 |
| 44 | Donchian 20/10 · 1h | breakout | 58.80 | -41.20 | 236 | 19.5 | -37.49 | -7.26 | -38.53 | 177 |
| 45 | Stochastic reversion · 1h | reversion | 58.72 | -41.28 | 561 | 36.0 | -37.38 | -3.88 | -39.79 | 438 |
| 46 | Hold BTC | benchmark | 58.10 | -41.90 | 7 | 14.3 | -44.47 | -5.04 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.35 | -43.65 | 727 | 24.5 | -43.23 | -7.47 | -43.68 | 614 |
| 48 | Triple EMA stack · 1h | trend | 55.57 | -44.43 | 225 | 13.8 | -38.06 | -8.20 | -38.27 | 149 |
| 49 | OBV trend · 1h | momentum | 54.37 | -45.63 | 438 | 18.9 | -45.26 | -9.74 | -45.43 | 204 |
| 50 | ROC + volume · 1h | momentum | 53.93 | -46.07 | 573 | 26.9 | -41.10 | -7.34 | -41.35 | 310 |
| 51 | EMA 9/21 cross · 1h | trend | 53.23 | -46.77 | 380 | 13.4 | -40.07 | -8.17 | -40.94 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.24 | -9.92 | -60.86 | 644 |
| 53 | MFI reversion · 1h | reversion | 50.92 | -49.08 | 704 | 32.5 | -36.59 | -5.26 | -41.02 | 189 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.44 | -8.84 | -55.93 | 591 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.17 | -39.88 | -99.17 | 5458 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.60 | -29.37 | -83.67 | 1364 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.02 | -40.07 | -93.03 | 2295 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.23 | -26.32 | -90.32 | 1827 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.45 | -30.29 | -89.50 | 2141 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.96 | -25.23 | -85.01 | 1774 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.77 | -42.65 | -97.78 | 3301 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -41.02 | -95.94 | 3186 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.06 | -31.49 | -92.08 | 2065 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.20 | -29.10 | -79.46 | 1479 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -54.47 | -99.74 | 6192 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -54.04 | -8.47 | -54.66 | 493 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.46 | -32.05 | -92.51 | 2410 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -34.26 | -93.39 | 2955 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.21 | -99.78 | 5838 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.20 | -36.23 | -92.22 | 2113 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.86 | -19.79 | -51.33 | 629 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.88 | -23.99 | -83.06 | 1776 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.03 | -11.51 | -59.21 | 1158 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.82 | -48.57 | -96.82 | 3041 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -41.23 | -4.44 | -45.72 | 254 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -45.98 | -6.93 | -46.87 | 475 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.22 | -54.59 | -99.23 | 5067 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.54 | -21.56 | -70.54 | 1194 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.30 | -37.82 | -94.31 | 2614 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.16 | -4.56 | -40.44 | 428 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.60 | -5.01 | -45.76 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.35 | -28.62 | -82.53 | 1532 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -60.07 | -99.76 | 6350 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -93.11 | -29.25 | -93.19 | 2532 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.54 | -21.77 | -86.77 | 1990 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.76 | -29.44 | -91.87 | 2105 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -47.75 | -98.39 | 4006 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.63 | -41.78 | -90.69 | 2207 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.77 | -28.05 | -66.89 | 765 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.83 | -19.70 | -67.35 | 1067 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.57 | -16.62 | -86.74 | 1870 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -45.28 | -98.31 | 4385 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -94.33 | -99.92 | 7861 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.50 | -5.51 | -42.67 | 251 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T20:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.07 | — | entry signal |
| 2026-12-15T20:00 | Heikin-Ashi · 1h | buy | ETH-USD | 14.07 | — | entry signal |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | TSLA | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | TNA | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | GOOGL | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | buy | AMZN | 5.67 | — | entry |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | SOL-USD | 4.52 | 0.04 | rebalance down |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | ETH-USD | 7.02 | 0.09 | rebalance down |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | COIN | 4.55 | 0.04 | rebalance down |
| 2026-12-15T19:40 | MFI reversion · 1h | sell | BTC-USD | 7.03 | 0.08 | rebalance down |
| 2026-12-15T19:30 | MFI reversion · 1h | buy | SQQQ | 5.15 | — | entry |
| 2026-12-15T19:30 | MFI reversion · 1h | sell | SOL-USD | 2.55 | 0.03 | rebalance down |
| 2026-12-15T19:30 | MFI reversion · 1h | sell | COIN | 2.60 | 0.02 | rebalance down |
| 2026-12-15T19:30 | Trend pullback · 1h | buy | META | 21.32 | — | entry signal |
| 2026-12-15T19:30 | Heikin-Ashi · 1h | buy | AMD | 14.08 | — | entry signal |
| 2026-12-15T19:30 | Heikin-Ashi · 1h | sell | PLTR | 13.99 | -0.14 | exit signal |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | SOL-USD | 4.13 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | ETH-USD | 4.09 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | COIN | 4.23 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | buy | BTC-USD | 4.14 | — | rebalance up |
| 2026-12-15T19:15 | MFI reversion · 1h | sell | SQQQ | 8.44 | 0.03 | target is flat |
| 2026-12-15T19:15 | MFI reversion · 1h | sell | MSTR | 6.30 | -0.06 | target is flat |
| 2026-12-15T19:10 | MFI reversion · 1h | buy | COIN | 4.49 | — | rebalance up |
| 2026-12-15T19:10 | MFI reversion · 1h | sell | GOOGL | 6.35 | -0.13 | target is flat |
| 2026-12-15T19:00 | ROC + volume · 1h | buy | SOL-USD | 8.16 | — | entry signal |
| 2026-12-15T19:00 | ROC + volume · 1h | buy | ETH-USD | 10.78 | — | entry signal |
| 2026-12-15T19:00 | ROC + volume · 1h | sell | TSLA | 2.73 | 0.01 | rebalance down |
| 2026-12-15T19:00 | ROC + volume · 1h | sell | SQQQ | 2.87 | 0.03 | rebalance down |
| 2026-12-15T19:00 | ADX DI cross · 1h | buy | XRP-USD | 15.82 | — | entry signal |
| 2026-12-15T19:00 | ADX DI cross · 1h | buy | ETH-USD | 16.34 | — | entry signal |
| 2026-12-15T18:45 | MFI reversion · 1h | buy | COIN | 3.98 | — | entry |
| 2026-12-15T18:40 | Agent (rotation) | sell | LOMA | 4.38 | -0.09 | selected signal exited |
| 2026-12-15T18:40 | Copy: Insider buying | buy | GLXY | 1.23 | — | rebalance up |
| 2026-12-15T18:40 | Copy: Insider buying | buy | BPRE | 10.80 | — | rebalance up |
| 2026-12-15T18:40 | Copy: Insider buying | sell | LOMA | 12.03 | -0.26 | target is flat |
| 2026-12-15T18:40 | MFI reversion · 1h | buy | SQQQ | 3.42 | — | rebalance up |
| 2026-12-15T18:40 | MFI reversion · 1h | sell | TSLA | 6.35 | -0.06 | target is flat |
| 2026-12-15T18:40 | MFI reversion · 1h | sell | TNA | 1.05 | -0.00 | target is flat |
| 2026-12-15T18:35 | Agent | sell | SQQQ | 15.07 | 0.14 | selected signal exited |
| 2026-12-15T18:30 | MFI reversion · 1h | buy | TNA | 1.06 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 20:05:05.000188+00:00 -> 2026-12-15 20:15:05.000188+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

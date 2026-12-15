# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T14:35:05.000171+00:00 · 98825 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.42 (-25.58%)

Closed trades 341, win rate 38.4%, fees £8.58, max drawdown -26.28%.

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

Today: 13386 decisions in 2601 calls, $0.1861 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T14:35 | 8 / 10 / 12 | AMD 21%, SOXL 17%, TSLA 14%, AMZN 14% |  |
| Breezy | 2026-12-15T14:35 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-15T14:35 | 4 / 25 / 1 | COIN 52% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.96 | 14.96 | 0 | — | 8.08 | 2.66 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.42 | 1.09 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 5.26 | 0.93 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.00 | 3.33 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.40 | 0.40 | 0 | — | -4.29 | -0.95 | -7.98 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.19 | -2.81 | 0 | — | -4.19 | -0.70 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.39 | -3.61 | 33 | 24.2 | -0.08 | -0.02 | -4.14 | 21 |
| 10 | Copy: Insider buying | copy | 95.60 | -4.40 | 81 | 45.7 | -1.01 | 0.02 | -13.58 | 64 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.25 | -3.68 | -4.22 | 1 |
| 12 | Hold SPY | benchmark | 94.13 | -5.87 | 0 | — | -9.16 | -2.23 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.07 | -8.93 | 340 | 32.4 | -3.95 | -1.05 | -8.94 | 269 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -8.44 | -7.01 | -8.44 | 44 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.72 | -10.28 | 0 | — | -12.27 | -2.48 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.34 | -3.64 | -12.31 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.11 | -12.89 | 55 | 23.6 | -14.94 | -2.07 | -26.80 | 43 |
| 19 | Opening range 30m | breakout | 86.04 | -13.96 | 600 | 35.0 | -2.24 | -0.54 | -10.11 | 493 |
| 20 | Trend pullback · 1h | trend | 84.88 | -15.12 | 133 | 21.8 | -8.71 | -6.92 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.33 | -5.70 | -16.33 | 63 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.92 | -1.02 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 79.05 | -20.95 | 27 | 22.2 | -17.34 | -4.46 | -17.62 | 19 |
| 25 | Opening range 15m | breakout | 75.38 | -24.62 | 787 | 32.5 | -13.25 | -3.40 | -17.63 | 644 |
| 26 | Agent | meta | 74.42 | -25.58 | 341 | 38.4 | -20.29 | -4.24 | -23.45 | 211 |
| 27 | VWAP reversion · 1h | reversion | 73.54 | -26.46 | 234 | 39.3 | -21.35 | -3.65 | -24.16 | 145 |
| 28 | Connors RSI(2) · 1h | reversion | 73.06 | -26.94 | 292 | 39.4 | -12.70 | -6.40 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 72.04 | -27.96 | 236 | 33.9 | -18.71 | -8.06 | -19.45 | 54 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.29 | -28.71 | 3 | 0.0 | -19.11 | -2.11 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 68.97 | -31.03 | 286 | 29.0 | -29.88 | -6.23 | -31.10 | 196 |
| 32 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.51 | -6.78 | -29.96 | 138 |
| 33 | Donchian 55/20 · 1h | breakout | 67.83 | -32.17 | 120 | 13.3 | -31.88 | -7.93 | -32.60 | 80 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.52 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.88 | -34.12 | 341 | 20.5 | -41.76 | -6.97 | -43.37 | 298 |
| 36 | Max aggression: 5-day momentum | meta | 64.94 | -35.06 | 34 | 35.3 | -64.57 | -3.23 | -69.97 | 24 |
| 37 | Daily: Momentum burst | daily | 64.85 | -35.15 | 40 | 15.0 | -37.26 | -5.05 | -37.87 | 32 |
| 38 | Max aggression: 1-day momentum | meta | 63.64 | -36.36 | 43 | 27.9 | -59.34 | -3.65 | -61.17 | 35 |
| 39 | Supertrend · 1h | trend | 62.73 | -37.27 | 272 | 21.7 | -38.24 | -6.52 | -38.83 | 208 |
| 40 | Bollinger breakout · 1h | breakout | 61.51 | -38.49 | 265 | 24.5 | -36.04 | -8.80 | -37.18 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.42 | -7.45 | -32.42 | 181 |
| 42 | RSI momentum · 1h | momentum | 59.87 | -40.13 | 250 | 16.8 | -38.43 | -7.62 | -38.97 | 174 |
| 43 | Stochastic reversion · 1h | reversion | 59.43 | -40.57 | 558 | 36.2 | -35.22 | -3.52 | -39.24 | 437 |
| 44 | Donchian 20/10 · 1h | breakout | 59.12 | -40.88 | 236 | 19.5 | -37.28 | -7.13 | -38.47 | 179 |
| 45 | EMA 20/50 cross · 1h | trend | 58.99 | -41.01 | 172 | 9.9 | -41.82 | -8.03 | -42.08 | 112 |
| 46 | Hold BTC | benchmark | 57.67 | -42.33 | 7 | 14.3 | -45.16 | -5.14 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.95 | -43.05 | 720 | 24.7 | -43.17 | -7.38 | -43.55 | 611 |
| 48 | Triple EMA stack · 1h | trend | 55.64 | -44.36 | 225 | 13.8 | -35.81 | -8.07 | -36.06 | 144 |
| 49 | OBV trend · 1h | momentum | 54.27 | -45.73 | 436 | 18.8 | -47.17 | -9.54 | -47.17 | 207 |
| 50 | ROC + volume · 1h | momentum | 54.18 | -45.82 | 573 | 26.9 | -40.50 | -7.05 | -41.77 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.36 | -46.64 | 380 | 13.4 | -39.95 | -7.68 | -41.16 | 288 |
| 52 | MFI reversion · 1h | reversion | 51.38 | -48.62 | 692 | 32.8 | -37.06 | -5.27 | -41.02 | 186 |
| 53 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.94 | -9.81 | -61.80 | 668 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -54.11 | -8.74 | -55.51 | 588 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.11 | -38.77 | -99.11 | 5384 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.68 | -28.56 | -83.85 | 1391 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.02 | -38.67 | -93.06 | 2287 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.38 | -26.10 | -90.50 | 1829 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.45 | -29.49 | -89.51 | 2138 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.74 | -24.20 | -84.79 | 1738 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.81 | -41.69 | -97.84 | 3298 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -39.33 | -95.93 | 3189 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.21 | -31.22 | -92.29 | 2111 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.17 | -28.09 | -79.25 | 1488 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -53.04 | -99.74 | 6248 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -52.97 | -8.10 | -52.97 | 492 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.62 | -31.90 | -92.64 | 2414 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.37 | -32.70 | -93.37 | 2946 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -57.24 | -99.79 | 5828 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.29 | -35.56 | -92.34 | 2121 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.69 | -18.78 | -51.33 | 643 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.46 | -23.45 | -82.46 | 1768 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.82 | -11.28 | -58.82 | 1147 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.80 | -46.18 | -96.80 | 3042 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.46 | -4.13 | -46.43 | 238 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.51 | -6.98 | -47.07 | 490 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.21 | -52.51 | -99.21 | 5078 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.58 | -21.48 | -70.58 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.32 | -37.04 | -94.32 | 2615 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.38 | -4.55 | -41.21 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.59 | -4.96 | -45.75 | 257 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.24 | -27.89 | -82.24 | 1533 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -57.69 | -99.75 | 6378 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -28.33 | -92.98 | 2517 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.56 | -21.35 | -86.63 | 2038 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.87 | -29.02 | -91.95 | 2125 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -45.78 | -98.36 | 4034 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.38 | -39.93 | -90.47 | 2190 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.71 | -27.83 | -66.71 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.40 | -19.09 | -66.89 | 1069 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.85 | -16.59 | -87.02 | 1898 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.27 | -43.37 | -98.27 | 4408 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -81.73 | -99.91 | 7856 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.98 | -4.85 | -41.68 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T14:35 | Max aggression: 5-day momentum | buy | TSLA | 64.97 | — | entry |
| 2026-12-15T14:35 | Max aggression: 1-day momentum | buy | SQQQ | 63.67 | — | entry |
| 2026-12-15T14:35 | Max aggression: 1-day momentum | sell | TSLA | 63.67 | 1.59 | target is flat |
| 2026-12-15T14:35 | Day trade: ORB 5m · TQQQ/SQQQ | buy | SQQQ | 87.15 | — | entry |
| 2026-12-15T14:35 | Daily: Bullish score | buy | SQQQ | 19.76 | — | entry |
| 2026-12-15T14:35 | Daily: Momentum burst | sell | META | 15.77 | -0.35 | target is flat |
| 2026-12-15T14:35 | MFI reversion · 1h | buy | DOGE-USD | 3.70 | — | rebalance up |
| 2026-12-15T14:35 | MFI reversion · 1h | sell | TNA | 4.30 | -0.03 | target is flat |
| 2026-12-15T14:35 | MFI reversion · 1h | sell | TECL | 4.51 | -0.24 | target is flat |
| 2026-12-15T14:35 | MFI reversion · 1h | sell | MSTR | 3.83 | -0.18 | stop-loss |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | TSLA | 3.63 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | TECL | 3.79 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | PLTR | 3.27 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | MSFT | 6.61 | — | entry |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | LABU | 3.54 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | COIN | 3.12 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | BITX | 3.45 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | AMZN | 3.62 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | buy | AAPL | 3.07 | — | rebalance up |
| 2026-12-15T14:35 | Stochastic reversion · 1h | sell | UPRO | 3.29 | -0.02 | target is flat |
| 2026-12-15T14:35 | Stochastic reversion · 1h | sell | TNA | 3.27 | -0.06 | target is flat |
| 2026-12-15T14:35 | Stochastic reversion · 1h | sell | SPY | 2.89 | -0.00 | target is flat |
| 2026-12-15T14:35 | Stochastic reversion · 1h | sell | NVDA | 5.43 | -0.22 | target is flat |
| 2026-12-15T14:35 | Stochastic reversion · 1h | sell | MSTR | 3.03 | -0.17 | stop-loss |
| 2026-12-15T14:35 | Stochastic reversion · 1h | sell | IWM | 3.31 | -0.02 | target is flat |
| 2026-12-15T14:35 | VWAP reversion · 1h | buy | META | 18.39 | — | entry |
| 2026-12-15T14:35 | OBV trend · 1h | sell | SQQQ | 13.54 | -0.05 | target is flat |
| 2026-12-15T14:35 | ROC + volume · 1h | sell | AMZN | 13.65 | 0.18 | target is flat |
| 2026-12-15T14:35 | Heikin-Ashi · 1h | buy | XRP-USD | 11.40 | — | entry |
| 2026-12-15T14:35 | Heikin-Ashi · 1h | buy | SOL-USD | 2.94 | — | rebalance up |
| 2026-12-15T14:35 | Heikin-Ashi · 1h | sell | TSLA | 14.61 | 0.85 | target is flat |
| 2026-12-15T13:00 | MFI reversion · 1h | buy | DOGE-USD | 2.76 | — | entry signal |
| 2026-12-15T13:00 | Stochastic reversion · 1h | sell | SOL-USD | 4.64 | 0.09 | exit signal |
| 2026-12-15T13:00 | Stochastic reversion · 1h | sell | DOGE-USD | 4.03 | 0.10 | exit signal |
| 2026-12-15T13:00 | Stochastic reversion · 1h | sell | BTC-USD | 4.07 | 0.14 | exit signal |
| 2026-12-15T13:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.72 | 0.45 | exit signal |
| 2026-12-15T13:00 | ADX DI cross · 1h | buy | XRP-USD | 16.34 | — | entry signal |
| 2026-12-15T13:00 | Supertrend · 1h | buy | XRP-USD | 15.15 | — | entry signal |
| 2026-12-15T13:00 | Supertrend · 1h | buy | BTC-USD | 15.80 | — | entry signal |
| 2026-12-15T11:00 | Agent (rotation) | buy | XRP-USD | 7.58 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 14:35:05.000171+00:00 -> 2026-12-15 14:45:05.000171+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

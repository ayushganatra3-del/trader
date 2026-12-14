# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T05:55:05.000145+00:00 · 96886 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.65 (-25.35%)

Closed trades 336, win rate 38.4%, fees £8.44, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-11 | UTI 12%, LOMA 12%, SKYD 12%, BHVN 12%, TEAM 12%, CBIO 12%, GLXY 12%, MELI 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-11)

**Correction** since 2026-11-13 · level correction · 6 distribution days in 25 sessions · timing exposure 0% · VXN 31.02 · VIX 23.25 · last follow-through day 2026-11-11

Best bullish scores: META 6.2, SQQQ 5.5, PLTR 4.7, LABU 1.3, QQQ 0.8, SOXL 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 5310 decisions in 1062 calls, $0.0742 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T05:55 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-14T05:55 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T05:55 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.18% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| Candlestick reversal | SOXL | 1.71 | +9.58% | 11 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.95 | 13.95 | 0 | — | 8.45 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.02 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.66 | 3.59 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.59 | 1.59 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.81 | -3.19 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.24 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.01 | -5.99 | 0 | — | -9.37 | -2.28 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.30 | -7.70 | 80 | 46.2 | -2.13 | -0.17 | -13.58 | 63 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.47 | -7.88 | -8.88 | 51 |
| 14 | Agent (rotation) | meta | 90.34 | -9.66 | 331 | 32.6 | -1.96 | -0.44 | -9.34 | 243 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.88 | -10.12 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.58 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.19 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.81 | -0.20 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.72 | -6.40 | -8.89 | 19 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.19 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.42 | -1.15 | -11.99 | 91 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.65 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.46 | -3.37 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.33 | -3.86 | -24.41 | 156 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.46 | -4.30 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.93 | -27.07 | 291 | 39.5 | -16.75 | -6.70 | -17.82 | 79 |
| 29 | Volume breakout · 1h | breakout | 71.81 | -28.20 | 235 | 33.6 | -21.03 | -8.66 | -21.52 | 55 |
| 30 | Parabolic SAR · 1h | trend | 71.15 | -28.85 | 280 | 29.3 | -27.20 | -5.68 | -28.33 | 194 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.92 | -29.08 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.30 | -30.70 | 32 | 37.5 | -60.64 | -2.94 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.18 | -31.82 | 181 | 24.3 | -29.39 | -6.68 | -30.42 | 136 |
| 34 | Donchian 55/20 · 1h | breakout | 67.78 | -32.22 | 120 | 13.3 | -32.30 | -8.01 | -32.48 | 81 |
| 35 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -28.57 | -6.89 | -28.71 | 97 |
| 36 | ADX DI cross · 1h | trend | 67.17 | -32.83 | 339 | 20.6 | -40.45 | -6.80 | -41.79 | 304 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.01 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.45 | -36.55 | 269 | 21.6 | -38.16 | -6.33 | -39.00 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.33 | -36.67 | 41 | 26.8 | -63.66 | -4.13 | -64.47 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.38 | -38.62 | 264 | 24.2 | -36.61 | -9.01 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 60.66 | -39.34 | 249 | 16.5 | -40.60 | -8.17 | -40.90 | 188 |
| 42 | MACD zero-line · 1h | trend | 60.59 | -39.41 | 245 | 21.6 | -31.95 | -7.30 | -32.17 | 189 |
| 43 | Stochastic reversion · 1h | reversion | 60.20 | -39.80 | 531 | 36.7 | -38.54 | -3.97 | -40.01 | 442 |
| 44 | Hold BTC | benchmark | 60.14 | -39.86 | 7 | 14.3 | -43.64 | -4.93 | -51.56 | 1 |
| 45 | EMA 20/50 cross · 1h | trend | 59.85 | -40.15 | 169 | 9.5 | -37.05 | -9.12 | -37.73 | 119 |
| 46 | Donchian 20/10 · 1h | breakout | 59.53 | -40.47 | 235 | 19.1 | -38.01 | -7.35 | -38.01 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 57.22 | -42.78 | 711 | 24.8 | -42.84 | -7.21 | -43.46 | 614 |
| 48 | Triple EMA stack · 1h | trend | 56.35 | -43.65 | 223 | 13.9 | -39.68 | -9.02 | -39.70 | 151 |
| 49 | OBV trend · 1h | momentum | 55.76 | -44.24 | 427 | 19.0 | -43.70 | -9.96 | -43.78 | 216 |
| 50 | ROC + volume · 1h | momentum | 55.32 | -44.68 | 567 | 26.8 | -40.75 | -7.20 | -41.29 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 55.27 | -44.73 | 374 | 13.6 | -39.85 | -7.98 | -39.95 | 289 |
| 52 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -41.43 | -5.93 | -43.26 | 191 |
| 53 | MACD cross · 1h | trend | 51.34 | -48.66 | 615 | 22.4 | -53.67 | -8.23 | -53.67 | 508 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.66 | -9.63 | -60.95 | 682 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.69 | -9.13 | -57.06 | 594 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.16 | -39.48 | -99.16 | 5495 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.28 | -29.92 | -84.28 | 1408 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.45 | -41.76 | -93.46 | 2323 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.89 | -26.51 | -90.91 | 1865 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.91 | -30.31 | -89.91 | 2174 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.53 | -24.10 | -84.53 | 1743 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.95 | -42.78 | -97.95 | 3365 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.16 | -42.30 | -96.16 | 3233 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.29 | -31.05 | -92.32 | 2154 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.40 | -29.76 | -79.40 | 1509 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -51.09 | -99.73 | 6299 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -93.03 | -32.16 | -93.03 | 2449 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -32.53 | -93.40 | 2954 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -56.43 | -99.79 | 5948 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.69 | -36.82 | -92.70 | 2154 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.93 | -18.69 | -51.39 | 652 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.86 | -23.63 | -82.86 | 1777 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.64 | -11.41 | -59.64 | 1159 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.89 | -47.61 | -96.89 | 3072 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.10 | -4.30 | -44.31 | 223 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.24 | -7.30 | -50.05 | 509 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.18 | -51.31 | -99.18 | 5132 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.76 | -21.51 | -70.77 | 1209 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.49 | -37.38 | -94.49 | 2653 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -39.66 | -4.32 | -44.59 | 262 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.53 | -4.61 | -42.24 | 433 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.92 | -28.97 | -82.93 | 1561 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -58.00 | -99.75 | 6465 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.63 | -28.98 | -92.67 | 2543 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.53 | -20.68 | -85.58 | 2047 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.07 | -28.98 | -92.07 | 2146 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -45.65 | -98.35 | 4070 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.83 | -40.71 | -90.84 | 2224 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.92 | -27.58 | -66.93 | 758 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.19 | -19.70 | -67.19 | 1078 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.91 | -16.21 | -86.21 | 1863 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.26 | -98.25 | 4448 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -83.60 | -99.92 | 8004 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.20 | -5.21 | -44.09 | 287 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-14T05:00 | MACD cross · 1h | buy | SOL-USD | 4.67 | — | entry signal |
| 2026-12-14T04:00 | OBV trend · 1h | sell | XRP-USD | 13.83 | -0.17 | exit signal |
| 2026-12-14T03:01 | Connors RSI(2) · 1h | sell | BTC-USD | 18.20 | -0.07 | exit signal |
| 2026-12-14T03:01 | OBV trend · 1h | buy | XRP-USD | 14.00 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | XRP-USD | 17.49 | — | entry signal |
| 2026-12-14T03:01 | Parabolic SAR · 1h | buy | ETH-USD | 17.89 | — | entry signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | XRP-USD | 3.02 | -0.06 | stop-loss |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | ETH-USD | 13.98 | -0.18 | exit signal |
| 2026-12-14T02:00 | RSI momentum · 1h | sell | DOGE-USD | 12.06 | -0.20 | exit signal |
| 2026-12-14T02:00 | ROC + volume · 1h | sell | XRP-USD | 13.68 | -0.20 | exit signal |
| 2026-12-14T02:00 | Ichimoku · 1h | sell | XRP-USD | 16.70 | -0.30 | exit signal |
| 2026-12-14T02:00 | Parabolic SAR · 1h | sell | XRP-USD | 17.72 | -0.35 | stop-loss |
| 2026-12-14T02:00 | Parabolic SAR · 1h | sell | SOL-USD | 17.65 | -0.42 | stop-loss |
| 2026-12-14T02:00 | Supertrend · 1h | buy | XRP-USD | 10.23 | — | rebalance up |
| 2026-12-14T02:00 | Supertrend · 1h | buy | SOL-USD | 5.34 | — | rebalance up |
| 2026-12-14T02:00 | Supertrend · 1h | sell | ETH-USD | 8.57 | -0.22 | exit signal |
| 2026-12-14T02:00 | Supertrend · 1h | sell | BTC-USD | 8.88 | -0.19 | exit signal |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | buy | ETH-USD | 2.31 | — | rebalance up |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | buy | DOGE-USD | 7.46 | — | rebalance up |
| 2026-12-14T02:00 | EMA 20/50 cross · 1h | sell | BTC-USD | 9.77 | -0.21 | stop-loss |
| 2026-12-14T02:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 13.72 | -0.15 | exit signal |
| 2026-12-14T01:00 | Connors RSI(2) · 1h | sell | XRP-USD | 18.22 | -0.05 | exit signal |
| 2026-12-14T01:00 | Connors RSI(2) · 1h | sell | ETH-USD | 18.23 | -0.04 | exit signal |
| 2026-12-14T01:00 | Parabolic SAR · 1h | buy | DOGE-USD | 17.24 | — | entry signal |
| 2026-12-14T00:00 | Connors RSI(2) · 1h | buy | XRP-USD | 18.27 | — | entry signal |
| 2026-12-14T00:00 | Connors RSI(2) · 1h | buy | ETH-USD | 18.27 | — | entry signal |
| 2026-12-14T00:00 | Connors RSI(2) · 1h | buy | BTC-USD | 18.27 | — | entry signal |
| 2026-12-14T00:00 | OBV trend · 1h | sell | XRP-USD | 13.93 | -0.12 | exit signal |
| 2026-12-14T00:00 | MACD zero-line · 1h | sell | SOL-USD | 15.02 | -0.17 | exit signal |
| 2026-12-14T00:00 | MACD cross · 1h | sell | XRP-USD | 4.24 | -0.04 | exit signal |
| 2026-12-14T00:00 | MACD cross · 1h | sell | SOL-USD | 4.24 | -0.05 | exit signal |
| 2026-12-14T00:00 | Triple EMA stack · 1h | sell | ETH-USD | 14.13 | -0.04 | exit signal |
| 2026-12-14T00:00 | EMA 9/21 cross · 1h | buy | XRP-USD | 6.51 | — | rebalance up |
| 2026-12-14T00:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 2.79 | — | rebalance up |
| 2026-12-14T00:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 10.96 | -0.11 | exit signal |
| 2026-12-13T23:00 | ROC + volume · 1h | buy | XRP-USD | 13.88 | — | entry signal |
| 2026-12-13T23:00 | Heikin-Ashi · 1h | sell | XRP-USD | 13.90 | -0.13 | exit signal |
| 2026-12-13T23:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 6.08 | — | rebalance up |
| 2026-12-13T23:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 3.17 | — | rebalance up |
| 2026-12-13T23:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 9.24 | -0.08 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 05:55:05.000145+00:00 -> 2026-12-14 06:05:05.000145+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

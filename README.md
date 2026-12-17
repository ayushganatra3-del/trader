# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T20:40:05.000119+00:00 · 102040 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.73 (-25.27%)

Closed trades 352, win rate 39.5%, fees £8.83, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| BITX | 14.92 | -0.03 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-17 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, BHVN 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-16)

**Correction** since 2026-11-13 · level correction · 7 distribution days in 25 sessions · timing exposure 0% · VXN 30.50 · VIX 23.77 · last follow-through day 2026-11-11

Best bullish scores: SQQQ 6.8, PLTR 6.2, META 6.0, AMD 2.4, LABU 1.3, TQQQ 0.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 46062 decisions in 3687 calls, $0.5657 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T20:40 | 3 / 18 / 9 | XRP-USD 15% |  |
| Breezy | 2026-12-17T20:40 | 0 / 28 / 2 | cash |  |
| Boozy | 2026-12-17T20:40 | 5 / 22 / 3 | MSTR 68% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| VWAP reversion | BITX | 1.88 | +2.86% | 5 |
| Three white soldiers | BITX | 1.85 | +6.06% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.86 | 15.86 | 0 | — | 6.01 | 2.02 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.95 | 12.95 | 51 | 41.2 | 8.47 | 1.81 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.10 | 5.10 | 36 | 52.8 | -0.10 | 0.19 | -20.87 | 26 |
| 4 | Gap and go | momentum | 104.21 | 4.21 | 299 | 35.8 | 13.80 | 3.91 | -4.07 | 223 |
| 5 | Three white soldiers · 1h | momentum | 103.81 | 3.81 | 35 | 25.7 | 8.23 | 2.18 | -4.14 | 22 |
| 6 | Copy: Insider buying | copy | 101.40 | 1.40 | 86 | 45.3 | 2.95 | 0.63 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.12 | 0.12 | 0 | — | 1.32 | 0.40 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.42 | -0.58 | 0 | — | -4.61 | -1.03 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.56 | -3.44 | 0 | — | -6.55 | -1.45 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.00 | -4.00 | 369 | 35.0 | -7.76 | -1.22 | -12.88 | 246 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.50 | -6.50 | 57 | 24.6 | -12.29 | -1.63 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 93.06 | -6.94 | 225 | 32.4 | -3.30 | -1.79 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.64 | -7.36 | 0 | — | -8.60 | -1.61 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.69 | -12.31 | 34 | 17.6 | -9.74 | -7.75 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.06 | -13.94 | 619 | 35.2 | -4.01 | -1.11 | -10.11 | 497 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -8.83 | -5.95 | -9.98 | 23 |
| 21 | Squeeze breakout · 1h | breakout | 83.63 | -16.37 | 101 | 19.8 | -8.88 | -2.54 | -13.46 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.54 | -2.14 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 78.08 | -21.92 | 27 | 22.2 | -14.71 | -3.85 | -15.75 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.29 | -22.71 | 3 | 0.0 | -9.52 | -0.85 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.18 | -23.82 | 288 | 28.8 | -24.06 | -3.77 | -33.80 | 199 |
| 27 | Opening range 15m | breakout | 75.61 | -24.39 | 811 | 32.7 | -14.54 | -3.84 | -18.79 | 653 |
| 28 | Agent | meta | 74.73 | -25.27 | 352 | 39.5 | -20.23 | -4.32 | -23.53 | 220 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 74.06 | -25.94 | 240 | 34.2 | -16.15 | -6.86 | -18.08 | 65 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -13.01 | -6.71 | -13.01 | 69 |
| 32 | Keltner breakout · 1h | breakout | 71.38 | -28.62 | 183 | 24.6 | -25.27 | -5.31 | -29.44 | 152 |
| 33 | ADX DI cross · 1h | trend | 69.33 | -30.67 | 345 | 20.3 | -36.96 | -5.91 | -41.82 | 305 |
| 34 | Donchian 55/20 · 1h | breakout | 69.21 | -30.79 | 121 | 13.2 | -29.93 | -7.55 | -32.31 | 87 |
| 35 | Ichimoku · 1h | trend | 68.14 | -31.86 | 145 | 14.5 | -25.27 | -6.82 | -26.13 | 93 |
| 36 | Max aggression: 1-day momentum | meta | 67.09 | -32.91 | 45 | 28.9 | -41.18 | -1.61 | -57.01 | 34 |
| 37 | Bollinger breakout · 1h | breakout | 66.65 | -33.35 | 266 | 24.8 | -28.88 | -5.62 | -35.19 | 197 |
| 38 | MACD zero-line · 1h | trend | 66.59 | -33.41 | 246 | 21.5 | -24.03 | -4.46 | -30.20 | 187 |
| 39 | Daily: Momentum burst | daily | 66.28 | -33.72 | 41 | 14.6 | -34.50 | -4.52 | -38.38 | 31 |
| 40 | Supertrend · 1h | trend | 66.01 | -33.99 | 275 | 21.5 | -31.86 | -5.00 | -38.09 | 212 |
| 41 | RSI momentum · 1h | momentum | 64.85 | -35.15 | 252 | 16.7 | -36.87 | -6.61 | -41.62 | 188 |
| 42 | Donchian 20/10 · 1h | breakout | 64.55 | -35.45 | 237 | 19.4 | -30.16 | -5.18 | -36.38 | 179 |
| 43 | Max aggression: 5-day momentum | meta | 64.17 | -35.84 | 36 | 33.3 | -56.18 | -2.18 | -67.77 | 23 |
| 44 | EMA 20/50 cross · 1h | trend | 62.30 | -37.70 | 172 | 9.9 | -30.29 | -6.86 | -33.87 | 117 |
| 45 | Stochastic reversion · 1h | reversion | 62.07 | -37.94 | 595 | 37.8 | -35.36 | -3.48 | -41.54 | 443 |
| 46 | Heikin-Ashi · 1h | trend | 60.21 | -39.79 | 737 | 24.7 | -39.54 | -5.94 | -44.44 | 613 |
| 47 | Hold BTC | benchmark | 59.16 | -40.84 | 7 | 14.3 | -43.69 | -4.77 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.80 | -41.20 | 226 | 13.7 | -35.80 | -7.48 | -38.80 | 159 |
| 49 | ROC + volume · 1h | momentum | 58.44 | -41.56 | 586 | 27.1 | -38.43 | -6.47 | -42.15 | 323 |
| 50 | OBV trend · 1h | momentum | 57.07 | -42.93 | 439 | 18.9 | -44.98 | -8.94 | -47.33 | 216 |
| 51 | EMA 9/21 cross · 1h | trend | 56.42 | -43.58 | 384 | 13.5 | -35.34 | -6.29 | -40.50 | 288 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.40 | -8.36 | -61.45 | 656 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.93 | -8.22 | -58.09 | 593 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.02 | -35.09 | -99.07 | 5411 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.56 | -24.54 | -83.87 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.57 | -37.26 | -92.83 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.32 | -24.07 | -89.95 | 1807 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.17 | -28.83 | -89.57 | 2137 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.65 | -22.64 | -84.32 | 1734 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.56 | -39.39 | -97.65 | 3286 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.77 | -39.57 | -95.85 | 3156 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.21 | -31.32 | -92.28 | 2128 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.65 | -27.86 | -79.30 | 1499 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.15 | -99.73 | 6119 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.80 | -7.24 | -55.33 | 502 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.71 | -28.18 | -92.15 | 2409 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.13 | -32.38 | -93.14 | 2928 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.05 | -99.78 | 5798 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.13 | -35.96 | -92.15 | 2100 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.76 | -20.94 | -52.04 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.83 | -23.69 | -83.03 | 1799 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.39 | -9.69 | -61.98 | 1143 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.59 | -46.54 | -96.59 | 3063 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -35.39 | -3.58 | -40.91 | 224 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.38 | -5.42 | -48.15 | 491 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.74 | -99.15 | 4973 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.72 | -20.65 | -70.03 | 1223 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.21 | -37.36 | -94.21 | 2641 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.98 | -3.88 | -41.98 | 435 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.68 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.37 | -28.86 | -82.51 | 1556 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -56.55 | -99.75 | 6258 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.51 | -28.09 | -92.64 | 2485 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.45 | -21.99 | -86.64 | 1948 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.35 | -28.04 | -91.59 | 2066 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -46.05 | -98.34 | 3952 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.39 | -39.51 | -90.59 | 2220 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.13 | -28.26 | -67.13 | 791 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.39 | -16.34 | -66.50 | 1083 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.36 | -16.32 | -86.73 | 1796 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.90 | -98.25 | 4307 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -100.09 | -99.91 | 7899 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.75 | -4.24 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.82 | -4.83 | -45.01 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T20:40 | Agent (rotation) | buy | SOXL | 6.85 | — | rebalance up |
| 2026-12-17T20:40 | Agent (rotation) | buy | PLTR | 5.99 | — | rebalance up |
| 2026-12-17T20:40 | Agent (rotation) | sell | TECL | 4.07 | 0.20 | selected signal exited |
| 2026-12-17T20:40 | Agent (rotation) | sell | GOOGL | 2.25 | 0.04 | selected signal exited |
| 2026-12-17T20:40 | Agent (rotation) | sell | AMD | 2.28 | 0.07 | selected signal exited |
| 2026-12-17T20:40 | Gap and go | buy | SOXL | 8.54 | — | rebalance up |
| 2026-12-17T20:40 | Gap and go | buy | PLTR | 8.64 | — | rebalance up |
| 2026-12-17T20:40 | Gap and go | buy | NVDA | 8.74 | — | rebalance up |
| 2026-12-17T20:40 | Gap and go | sell | TECL | 17.35 | 0.41 | stop-loss |
| 2026-12-17T20:40 | Gap and go | sell | GOOGL | 17.26 | 0.09 | stop-loss |
| 2026-12-17T20:40 | Gap and go | sell | AMD | 17.34 | 0.26 | stop-loss |
| 2026-12-17T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | TQQQ | 88.23 | — | entry |
| 2026-12-17T20:30 | Heikin-Ashi · 1h | buy | MSFT | 1.21 | — | entry |
| 2026-12-17T20:30 | Heikin-Ashi · 1h | buy | ETH-USD | 3.78 | — | entry |
| 2026-12-17T20:30 | Heikin-Ashi · 1h | sell | LABU | 4.99 | 0.35 | exit signal |
| 2026-12-17T20:30 | Triple EMA stack · 1h | buy | AMZN | 3.07 | — | entry signal |
| 2026-12-17T20:30 | Triple EMA stack · 1h | sell | XRP-USD | 3.07 | 0.09 | rebalance down |
| 2026-12-17T20:25 | Agent | buy | BITX | 14.95 | — | following VWAP reversion, Three white soldiers |
| 2026-12-17T19:30 | Agent (rotation) | buy | NVDA | 4.89 | — | rebalance up |
| 2026-12-17T19:30 | Agent (rotation) | sell | TQQQ | 4.01 | 0.15 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | QQQ | 3.91 | 0.04 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | MSFT | 1.98 | -0.01 | selected signal exited |
| 2026-12-17T19:30 | Agent (rotation) | sell | COIN | 2.24 | 0.03 | selected signal exited |
| 2026-12-17T19:30 | OBV trend · 1h | buy | AMZN | 3.73 | — | entry signal |
| 2026-12-17T19:30 | OBV trend · 1h | sell | DOGE-USD | 3.19 | 0.08 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | TQQQ | 2.75 | — | entry signal |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | SOXL | 4.89 | — | entry |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | QQQ | 4.89 | — | entry |
| 2026-12-17T19:30 | Triple EMA stack · 1h | buy | LABU | 4.89 | — | entry signal |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | SOL-USD | 3.43 | 0.04 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | PLTR | 3.45 | 0.18 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | META | 3.43 | 0.15 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | DOGE-USD | 3.55 | 0.11 | rebalance down |
| 2026-12-17T19:30 | Triple EMA stack · 1h | sell | AMD | 3.55 | 0.29 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | TSLA | 4.44 | — | entry |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | TQQQ | 4.44 | — | entry |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | LABU | 4.44 | — | entry signal |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | buy | AMZN | 4.44 | — | entry signal |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | XRP-USD | 3.36 | 0.08 | rebalance down |
| 2026-12-17T19:30 | EMA 20/50 cross · 1h | sell | SOL-USD | 3.28 | 0.05 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 20:40:05.000119+00:00 -> 2026-12-17 20:50:05.000119+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

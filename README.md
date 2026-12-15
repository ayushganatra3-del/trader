# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T10:05:05.000112+00:00 · 98558 ticks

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

Today: 9000 decisions in 1800 calls, $0.1260 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T10:05 | 3 / 1 / 1 | BTC-USD 17% |  |
| Breezy | 2026-12-15T10:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-15T10:05 | 2 / 3 / 0 | BTC-USD 66% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.51 | +7.17% | 5 |
| RSI(14) reversion | SQQQ | 2.28 | +3.44% | 4 |
| CCI reversion | SQQQ | 1.96 | +7.17% | 10 |
| VWAP reversion | ETHU | 1.75 | +6.45% | 5 |
| Candlestick reversal | SQQQ | 1.65 | +9.21% | 10 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.82 | 14.82 | 0 | — | 8.08 | 2.66 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.42 | 1.09 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 4.53 | 0.83 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.00 | 3.33 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.48 | 0.48 | 0 | — | -3.81 | -0.83 | -7.98 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.07 | -2.93 | 0 | — | -4.19 | -0.70 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.48 | -4.52 | 81 | 45.7 | -0.97 | 0.03 | -13.58 | 63 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.36 | -3.74 | -4.54 | 1 |
| 12 | Hold SPY | benchmark | 93.56 | -6.44 | 0 | — | -9.74 | -2.39 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 91.01 | -8.99 | 340 | 32.4 | -3.95 | -1.05 | -8.94 | 267 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.60 | -10.40 | 0 | — | -12.27 | -2.48 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.64 | -3.69 | -13.22 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 86.04 | -13.96 | 600 | 35.0 | -1.63 | -0.36 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 85.39 | -14.61 | 133 | 21.8 | -8.14 | -6.52 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -17.05 | -5.01 | -17.21 | 67 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.92 | -1.02 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 78.75 | -21.25 | 27 | 22.2 | -18.06 | -4.65 | -18.59 | 18 |
| 25 | Opening range 15m | breakout | 75.38 | -24.62 | 787 | 32.5 | -12.71 | -3.23 | -17.63 | 645 |
| 26 | Agent | meta | 74.42 | -25.58 | 341 | 38.4 | -20.29 | -4.24 | -23.45 | 211 |
| 27 | VWAP reversion · 1h | reversion | 73.25 | -26.75 | 233 | 39.1 | -22.40 | -3.90 | -24.61 | 147 |
| 28 | Connors RSI(2) · 1h | reversion | 72.77 | -27.23 | 292 | 39.4 | -13.02 | -6.62 | -13.91 | 69 |
| 29 | Volume breakout · 1h | breakout | 71.49 | -28.51 | 236 | 33.9 | -19.30 | -8.46 | -19.45 | 54 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.20 | -28.80 | 3 | 0.0 | -19.11 | -2.11 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.39 | -30.61 | 286 | 29.0 | -29.29 | -6.07 | -31.10 | 195 |
| 32 | Donchian 55/20 · 1h | breakout | 67.98 | -32.02 | 120 | 13.3 | -31.71 | -7.87 | -32.60 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.14 | -6.84 | -29.57 | 135 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.52 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.30 | -34.70 | 341 | 20.5 | -42.98 | -7.19 | -43.54 | 299 |
| 36 | Daily: Momentum burst | daily | 65.05 | -34.95 | 39 | 15.4 | -37.10 | -5.01 | -37.87 | 32 |
| 37 | Max aggression: 5-day momentum | meta | 64.97 | -35.03 | 34 | 35.3 | -66.09 | -3.42 | -69.97 | 24 |
| 38 | Supertrend · 1h | trend | 63.15 | -36.85 | 272 | 21.7 | -37.70 | -6.40 | -38.82 | 204 |
| 39 | Max aggression: 1-day momentum | meta | 61.81 | -38.19 | 42 | 26.2 | -61.44 | -3.92 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.05 | -38.95 | 265 | 24.5 | -36.44 | -8.99 | -37.12 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.49 | -7.56 | -32.80 | 184 |
| 42 | RSI momentum · 1h | momentum | 59.63 | -40.37 | 250 | 16.8 | -38.68 | -7.70 | -38.99 | 174 |
| 43 | Stochastic reversion · 1h | reversion | 59.19 | -40.81 | 549 | 36.2 | -35.57 | -3.57 | -39.28 | 437 |
| 44 | EMA 20/50 cross · 1h | trend | 58.75 | -41.26 | 172 | 9.9 | -37.82 | -8.09 | -37.87 | 111 |
| 45 | Donchian 20/10 · 1h | breakout | 58.43 | -41.57 | 236 | 19.5 | -37.97 | -7.35 | -38.47 | 179 |
| 46 | Hold BTC | benchmark | 57.73 | -42.27 | 7 | 14.3 | -46.01 | -5.28 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.61 | -43.39 | 719 | 24.6 | -42.91 | -7.30 | -43.21 | 606 |
| 48 | Triple EMA stack · 1h | trend | 55.41 | -44.59 | 225 | 13.8 | -36.83 | -8.29 | -36.85 | 149 |
| 49 | OBV trend · 1h | momentum | 54.60 | -45.40 | 435 | 18.9 | -46.07 | -9.79 | -46.35 | 210 |
| 50 | ROC + volume · 1h | momentum | 53.59 | -46.41 | 572 | 26.7 | -40.94 | -7.17 | -41.77 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 53.03 | -46.97 | 380 | 13.4 | -40.30 | -7.78 | -41.09 | 288 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -61.39 | -10.08 | -61.67 | 670 |
| 53 | MFI reversion · 1h | reversion | 50.86 | -49.14 | 689 | 32.9 | -37.23 | -5.31 | -41.02 | 189 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.58 | -9.25 | -55.75 | 591 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.09 | -38.20 | -99.09 | 5364 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.61 | -28.44 | -83.72 | 1381 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.02 | -38.55 | -93.04 | 2277 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.45 | -26.27 | -90.55 | 1830 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.60 | -29.99 | -89.64 | 2142 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.52 | -23.86 | -84.62 | 1732 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.83 | -41.99 | -97.85 | 3300 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.90 | -39.28 | -95.92 | 3183 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.04 | -30.79 | -92.17 | 2096 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.10 | -28.07 | -79.16 | 1487 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.75 | -53.99 | -99.75 | 6255 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -52.61 | -8.01 | -52.61 | 487 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.70 | -32.05 | -92.75 | 2416 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.27 | -32.06 | -93.27 | 2935 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -57.97 | -99.79 | 5844 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.36 | -35.90 | -92.39 | 2123 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.70 | -18.79 | -51.33 | 642 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.42 | -23.39 | -82.45 | 1759 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.14 | -11.33 | -59.29 | 1144 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -44.84 | -96.73 | 3023 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -45.60 | -4.79 | -51.37 | 243 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -46.18 | -6.91 | -47.14 | 491 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.23 | -54.06 | -99.24 | 5095 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.96 | -21.35 | -71.03 | 1199 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.35 | -37.02 | -94.38 | 2613 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -39.64 | -4.59 | -40.98 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.11 | -4.89 | -45.60 | 260 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.23 | -27.73 | -82.32 | 1527 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.76 | -58.30 | -99.76 | 6390 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.98 | -28.56 | -93.02 | 2524 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.71 | -21.47 | -86.86 | 2023 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.12 | -29.16 | -92.20 | 2140 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.41 | -47.28 | -98.41 | 4047 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.60 | -41.06 | -90.65 | 2200 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.70 | -27.77 | -66.70 | 756 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.51 | -19.21 | -66.85 | 1069 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -87.05 | -16.78 | -87.19 | 1892 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.32 | -44.53 | -98.32 | 4420 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -84.61 | -99.92 | 7871 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.31 | -4.80 | -41.47 | 275 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-15T08:00 | MFI reversion · 1h | buy | SOL-USD | 5.07 | — | entry signal |
| 2026-12-15T08:00 | MFI reversion · 1h | buy | ETH-USD | 5.07 | — | entry signal |
| 2026-12-15T08:00 | MFI reversion · 1h | buy | BTC-USD | 5.07 | — | entry signal |
| 2026-12-15T08:00 | Stochastic reversion · 1h | buy | DOGE-USD | 3.94 | — | entry signal |
| 2026-12-15T08:00 | Stochastic reversion · 1h | buy | BTC-USD | 3.94 | — | entry signal |
| 2026-12-15T08:00 | VWAP reversion · 1h | buy | DOGE-USD | 18.28 | — | entry signal |
| 2026-12-15T06:55 | Stochastic reversion · 1h | sell | XRP-USD | 4.82 | -0.13 | stop-loss |
| 2026-12-15T06:50 | Stochastic reversion · 1h | sell | BTC-USD | 2.50 | -0.08 | stop-loss |
| 2026-12-15T05:50 | Stochastic reversion · 1h | buy | SOL-USD | 4.55 | — | entry |
| 2026-12-15T05:50 | Stochastic reversion · 1h | sell | DOGE-USD | 5.25 | -0.15 | stop-loss |
| 2026-12-15T05:00 | Stochastic reversion · 1h | buy | BTC-USD | 2.58 | — | entry signal |
| 2026-12-15T05:00 | VWAP reversion · 1h | sell | SOL-USD | 18.30 | -0.23 | exit signal |
| 2026-12-15T04:10 | VWAP reversion · 1h | sell | BTC-USD | 18.02 | -0.49 | stop-loss |
| 2026-12-15T02:00 | VWAP reversion · 1h | sell | DOGE-USD | 18.42 | -0.11 | exit signal |
| 2026-12-15T01:00 | Stochastic reversion · 1h | buy | XRP-USD | 4.94 | — | entry signal |
| 2026-12-15T01:00 | VWAP reversion · 1h | buy | SOL-USD | 3.72 | — | rebalance up |
| 2026-12-15T01:00 | VWAP reversion · 1h | buy | DOGE-USD | 3.73 | — | rebalance up |
| 2026-12-15T01:00 | VWAP reversion · 1h | buy | BTC-USD | 3.71 | — | rebalance up |
| 2026-12-15T01:00 | VWAP reversion · 1h | sell | XRP-USD | 14.75 | -0.05 | exit signal |
| 2026-12-15T01:00 | VWAP reversion · 1h | sell | ETH-USD | 14.78 | -0.03 | exit signal |
| 2026-12-15T00:00 | Stochastic reversion · 1h | buy | DOGE-USD | 5.39 | — | entry signal |
| 2026-12-15T00:00 | VWAP reversion · 1h | buy | XRP-USD | 14.80 | — | entry signal |
| 2026-12-15T00:00 | VWAP reversion · 1h | buy | SOL-USD | 14.80 | — | entry signal |
| 2026-12-15T00:00 | VWAP reversion · 1h | buy | ETH-USD | 14.80 | — | entry signal |
| 2026-12-15T00:00 | VWAP reversion · 1h | buy | DOGE-USD | 14.80 | — | entry signal |
| 2026-12-15T00:00 | VWAP reversion · 1h | buy | BTC-USD | 14.80 | — | entry signal |
| 2026-12-14T22:35 | MFI reversion · 1h | sell | DOGE-USD | 8.26 | -0.28 | stop-loss |
| 2026-12-14T22:35 | Stochastic reversion · 1h | sell | XRP-USD | 3.67 | -0.12 | stop-loss |
| 2026-12-14T22:35 | Stochastic reversion · 1h | sell | ETH-USD | 3.31 | -0.10 | stop-loss |
| 2026-12-14T22:35 | Stochastic reversion · 1h | sell | DOGE-USD | 3.24 | -0.12 | stop-loss |
| 2026-12-14T22:35 | Stochastic reversion · 1h | sell | BTC-USD | 2.70 | -0.08 | stop-loss |
| 2026-12-14T22:35 | VWAP reversion · 1h | sell | BTC-USD | 18.30 | -0.53 | stop-loss |
| 2026-12-14T22:30 | VWAP reversion · 1h | sell | XRP-USD | 18.30 | -0.42 | stop-loss |
| 2026-12-14T22:00 | Stochastic reversion · 1h | buy | ETH-USD | 3.42 | — | entry signal |
| 2026-12-14T21:05 | Stochastic reversion · 1h | sell | ETH-USD | 3.12 | -0.12 | stop-loss |
| 2026-12-14T21:00 | MFI reversion · 1h | buy | DOGE-USD | 3.38 | — | rebalance up |
| 2026-12-14T20:55 | Agent (aggressive) | sell | SOXL | 39.41 | -0.87 | selected signal exited |
| 2026-12-14T20:55 | Agent | sell | SOXL | 29.39 | -0.77 | selected signal exited |
| 2026-12-14T20:55 | Opening range 30m | sell | SQQQ | 21.83 | 0.43 | end-of-day flatten |
| 2026-12-14T20:55 | Opening range 15m | sell | SQQQ | 19.13 | 0.38 | end-of-day flatten |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 10:05:05.000112+00:00 -> 2026-12-15 10:15:05.000112+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

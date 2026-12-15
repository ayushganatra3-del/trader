# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-15T02:10:05.000111+00:00 · 98087 ticks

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

Today: 1935 decisions in 387 calls, $0.0271 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-15T02:10 | 1 / 2 / 2 | XRP-USD 14% |  |
| Breezy | 2026-12-15T02:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-15T02:10 | 2 / 3 / 0 | ETH-USD 67% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.74 | 14.74 | 0 | — | 8.08 | 2.66 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 109.79 | 9.79 | 51 | 41.2 | 5.42 | 1.09 | -9.11 | 26 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.81 | 5.81 | 35 | 54.3 | 4.53 | 0.83 | -17.99 | 26 |
| 4 | Gap and go | momentum | 101.95 | 1.95 | 277 | 32.9 | 11.00 | 3.33 | -4.07 | 205 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 100.42 | 0.42 | 0 | — | -3.81 | -0.83 | -7.98 | 0 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 97.01 | -2.99 | 0 | — | -4.19 | -0.70 | -11.94 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Copy: Insider buying | copy | 95.42 | -4.58 | 81 | 45.7 | 0.29 | 0.23 | -13.58 | 65 |
| 11 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -4.36 | -3.74 | -4.54 | 1 |
| 12 | Hold SPY | benchmark | 93.49 | -6.51 | 0 | — | -9.74 | -2.39 | -10.90 | 1 |
| 13 | Agent (rotation) | meta | 90.99 | -9.01 | 340 | 32.4 | -4.80 | -1.30 | -8.94 | 265 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 90.03 | -9.97 | 218 | 31.7 | -10.50 | -7.42 | -10.50 | 47 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.55 | -10.45 | 0 | — | -12.27 | -2.48 | -14.29 | 1 |
| 16 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.17 | -7.13 | -11.21 | 19 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -12.64 | -3.69 | -13.22 | 1 |
| 18 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 87.15 | -12.85 | 55 | 23.6 | -15.21 | -2.11 | -26.76 | 43 |
| 19 | Opening range 30m | breakout | 86.04 | -13.96 | 600 | 35.0 | -1.63 | -0.36 | -10.11 | 494 |
| 20 | Trend pullback · 1h | trend | 85.38 | -14.62 | 133 | 21.8 | -8.14 | -6.52 | -10.09 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.83 | -4.93 | -16.94 | 66 |
| 23 | Agent (aggressive) | meta | 79.70 | -20.30 | 157 | 40.8 | -3.92 | -1.02 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 78.73 | -21.27 | 27 | 22.2 | -18.06 | -4.65 | -18.59 | 18 |
| 25 | Opening range 15m | breakout | 75.38 | -24.62 | 787 | 32.5 | -12.71 | -3.23 | -17.63 | 645 |
| 26 | Agent | meta | 74.42 | -25.58 | 341 | 38.4 | -20.29 | -4.24 | -23.45 | 211 |
| 27 | VWAP reversion · 1h | reversion | 73.65 | -26.35 | 231 | 39.4 | -23.51 | -4.11 | -23.97 | 148 |
| 28 | Connors RSI(2) · 1h | reversion | 72.76 | -27.24 | 292 | 39.4 | -13.11 | -6.67 | -14.05 | 70 |
| 29 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 236 | 33.9 | -19.30 | -8.46 | -19.45 | 54 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 71.15 | -28.84 | 3 | 0.0 | -19.11 | -2.11 | -27.46 | 1 |
| 31 | Parabolic SAR · 1h | trend | 69.38 | -30.62 | 286 | 29.0 | -29.65 | -6.17 | -31.10 | 196 |
| 32 | Donchian 55/20 · 1h | breakout | 67.95 | -32.05 | 120 | 13.3 | -31.71 | -7.87 | -32.60 | 80 |
| 33 | Keltner breakout · 1h | breakout | 67.89 | -32.11 | 182 | 24.7 | -29.14 | -6.84 | -29.57 | 135 |
| 34 | Ichimoku · 1h | trend | 67.68 | -32.32 | 145 | 14.5 | -26.86 | -6.52 | -27.01 | 98 |
| 35 | ADX DI cross · 1h | trend | 65.28 | -34.72 | 341 | 20.5 | -42.89 | -7.17 | -43.54 | 298 |
| 36 | Daily: Momentum burst | daily | 65.02 | -34.98 | 39 | 15.4 | -37.10 | -5.01 | -37.87 | 32 |
| 37 | Max aggression: 5-day momentum | meta | 64.97 | -35.03 | 34 | 35.3 | -66.09 | -3.42 | -69.97 | 24 |
| 38 | Supertrend · 1h | trend | 63.13 | -36.87 | 272 | 21.7 | -37.91 | -6.45 | -38.82 | 205 |
| 39 | Max aggression: 1-day momentum | meta | 61.77 | -38.23 | 42 | 26.2 | -61.44 | -3.92 | -61.76 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.04 | -38.96 | 265 | 24.5 | -36.44 | -8.99 | -37.12 | 195 |
| 41 | MACD zero-line · 1h | trend | 60.39 | -39.61 | 246 | 21.5 | -32.86 | -7.67 | -33.05 | 185 |
| 42 | RSI momentum · 1h | momentum | 59.62 | -40.38 | 250 | 16.8 | -39.33 | -7.88 | -39.58 | 176 |
| 43 | Stochastic reversion · 1h | reversion | 59.35 | -40.65 | 546 | 36.4 | -37.56 | -3.83 | -38.71 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 58.74 | -41.27 | 172 | 9.9 | -38.56 | -8.30 | -38.80 | 113 |
| 45 | Donchian 20/10 · 1h | breakout | 58.41 | -41.59 | 236 | 19.5 | -37.97 | -7.35 | -38.47 | 179 |
| 46 | Hold BTC | benchmark | 58.35 | -41.65 | 7 | 14.3 | -45.62 | -5.20 | -51.56 | 1 |
| 47 | Heikin-Ashi · 1h | trend | 56.60 | -43.40 | 719 | 24.6 | -42.91 | -7.30 | -43.21 | 606 |
| 48 | Triple EMA stack · 1h | trend | 55.40 | -44.60 | 225 | 13.8 | -37.37 | -8.44 | -37.40 | 150 |
| 49 | OBV trend · 1h | momentum | 54.59 | -45.41 | 435 | 18.9 | -46.05 | -9.78 | -46.49 | 210 |
| 50 | ROC + volume · 1h | momentum | 53.57 | -46.43 | 572 | 26.7 | -40.78 | -7.16 | -41.62 | 312 |
| 51 | EMA 9/21 cross · 1h | trend | 53.00 | -47.00 | 380 | 13.4 | -40.35 | -7.79 | -41.17 | 288 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -63.11 | -10.37 | -63.11 | 675 |
| 53 | MFI reversion · 1h | reversion | 50.67 | -49.33 | 689 | 32.9 | -39.76 | -5.75 | -41.13 | 190 |
| 54 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.71 | -9.53 | -56.76 | 591 |
| 55 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.10 | -38.29 | -99.11 | 5377 |
| 56 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.12 | -29.35 | -84.20 | 1387 |
| 57 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.24 | -39.85 | -93.25 | 2284 |
| 58 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.69 | -26.61 | -90.71 | 1834 |
| 59 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.79 | -29.99 | -89.83 | 2145 |
| 60 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.52 | -23.86 | -84.62 | 1732 |
| 61 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -41.84 | -97.87 | 3303 |
| 62 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.02 | -40.68 | -96.02 | 3185 |
| 63 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.20 | -31.35 | -92.31 | 2102 |
| 64 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.11 | -28.09 | -79.16 | 1485 |
| 65 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -50.95 | -99.74 | 6253 |
| 66 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -52.47 | -7.97 | -53.21 | 491 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.72 | -31.71 | -92.72 | 2415 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.27 | -32.06 | -93.27 | 2935 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -55.16 | -99.78 | 5830 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -35.91 | -92.52 | 2126 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.78 | -18.81 | -51.33 | 643 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.54 | -23.34 | -82.57 | 1763 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.96 | -11.26 | -59.29 | 1140 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.72 | -44.74 | -96.73 | 3020 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.72 | -4.23 | -47.84 | 239 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.91 | -7.48 | -48.91 | 491 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -51.15 | -99.21 | 5090 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.74 | -21.28 | -70.74 | 1196 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.36 | -36.76 | -94.37 | 2614 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.20 | -4.69 | -40.35 | 423 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -43.19 | -4.90 | -45.59 | 255 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.48 | -27.97 | -82.48 | 1531 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -55.47 | -99.75 | 6385 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.93 | -28.35 | -92.96 | 2520 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.41 | -20.99 | -86.46 | 2017 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -92.10 | -28.35 | -92.12 | 2137 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -45.44 | -98.38 | 4034 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.55 | -40.35 | -90.55 | 2195 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.80 | -27.73 | -66.87 | 757 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -66.81 | -19.44 | -66.98 | 1070 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.95 | -16.56 | -87.04 | 1887 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.33 | -43.09 | -98.34 | 4428 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -80.47 | -99.92 | 7879 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.77 | -5.00 | -41.48 | 274 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-14T20:45 | MFI reversion · 1h | buy | TSLA | 6.40 | — | entry |
| 2026-12-14T20:45 | MFI reversion · 1h | sell | BITX | 6.37 | -0.07 | target is flat |
| 2026-12-14T20:45 | OBV trend · 1h | sell | META | 13.54 | -0.05 | target is flat |
| 2026-12-14T20:30 | Agent | buy | SOXL | 15.14 | — | rebalance up |
| 2026-12-14T20:30 | OBV trend · 1h | buy | SQQQ | 13.59 | — | entry signal |
| 2026-12-14T20:30 | EMA 20/50 cross · 1h | sell | PLTR | 14.50 | -0.13 | exit signal |
| 2026-12-14T20:28 | Agent (rotation) | sell | LRN | 4.22 | -0.11 | selected signal exited |
| 2026-12-14T20:28 | Copy: Insider buying | buy | MELI | 11.92 | — | entry |
| 2026-12-14T20:28 | Copy: Insider buying | sell | LRN | 13.14 | -0.35 | target is flat |
| 2026-12-14T20:10 | Agent | sell | SQQQ | 15.18 | 0.12 | selected signal exited |
| 2026-12-14T20:05 | Agent | sell | SOXL | 14.89 | 0.01 | rebalance down |
| 2026-12-14T19:50 | Agent | buy | SOXL | 15.15 | — | rebalance up |
| 2026-12-14T19:45 | MFI reversion · 1h | buy | BITX | 6.44 | — | entry |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-17 02:10:05.000111+00:00 -> 2026-12-15 02:20:05.000111+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

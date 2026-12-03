# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T04:05:05.000151+00:00 · 82374 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.18 (-23.82%)

Closed trades 275, win rate 36.7%, fees £7.34, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-03 | SHMD 12%, KYMR 12%, PLTR 12%, COHR 12%, ET 12%, BH 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: The read operation timed out |

### Market regime (QQQ, 2026-12-02)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 26.46 · VIX 18.38 · last follow-through day 2026-11-11

Best bullish scores: TSLA 7.0, PLTR 6.4, AMZN 6.2, LABU 5.3, IWM 4.0, META 3.7

### AI bees (Jev: typesafe/jev-1.13)

Today: 3240 decisions in 648 calls, $0.0452 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T04:05 | 2 / 2 / 1 | cash |  |
| Breezy | 2026-12-03T04:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T04:05 | 3 / 2 / 0 | ETH-USD 72% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | IWM | 3.76 | +1.70% | 11 |
| CCI reversion | TNA | 3.50 | +7.76% | 12 |
| Stochastic reversion | LABU | 3.33 | +13.59% | 8 |
| Triple EMA stack | LABU | 3.27 | +11.89% | 9 |
| Williams %R | TNA | 3.13 | +6.80% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 119.91 | 19.91 | 29 | 62.1 | 24.69 | 3.64 | -6.78 | 26 |
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.52 | 16.52 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.82 | 4.82 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.11 | 4.11 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.21 | 0.21 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.32 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.56 | -1.44 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 97.96 | -2.04 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.32 | -2.68 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.11 | -1.10 | -4.17 | 49 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.76 | -6.24 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.71 | -16.29 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.22 | -17.78 | 196 | 40.3 | -16.93 | -3.31 | -20.11 | 153 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -16.08 | -6.00 | -17.06 | 63 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.76 | -21.24 | 235 | 29.4 | -25.50 | -5.92 | -28.40 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.47 | -21.53 | 208 | 33.7 | -18.02 | -7.79 | -20.33 | 61 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 76.20 | -23.80 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 31 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.29 | -5.26 | -26.41 | 209 |
| 32 | Keltner breakout · 1h | breakout | 75.70 | -24.30 | 154 | 22.7 | -21.87 | -5.38 | -23.85 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 74.98 | -25.02 | 101 | 11.9 | -25.30 | -6.42 | -27.06 | 75 |
| 34 | Max aggression: 1-day momentum | meta | 74.51 | -25.49 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 35 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.09 | -6.66 | -15.31 | 66 |
| 36 | ADX DI cross · 1h | trend | 74.18 | -25.82 | 281 | 19.9 | -34.04 | -5.97 | -37.73 | 277 |
| 37 | Ichimoku · 1h | trend | 73.66 | -26.34 | 127 | 15.0 | -25.49 | -6.23 | -27.02 | 96 |
| 38 | Daily: Momentum burst | daily | 72.91 | -27.09 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.85 | -29.15 | 230 | 18.3 | -34.60 | -6.16 | -39.95 | 211 |
| 40 | Hold BTC | benchmark | 69.29 | -30.71 | 3 | 0.0 | -31.64 | -5.65 | -36.10 | 1 |
| 41 | Bollinger breakout · 1h | breakout | 68.96 | -31.04 | 228 | 23.2 | -29.53 | -7.64 | -31.32 | 193 |
| 42 | MACD zero-line · 1h | trend | 67.19 | -32.81 | 218 | 20.6 | -31.88 | -7.87 | -35.12 | 193 |
| 43 | OBV trend · 1h | momentum | 66.60 | -33.40 | 352 | 19.0 | -37.54 | -9.46 | -38.50 | 210 |
| 44 | Stochastic reversion · 1h | reversion | 66.47 | -33.52 | 439 | 40.1 | -34.44 | -3.60 | -42.29 | 416 |
| 45 | RSI momentum · 1h | momentum | 66.40 | -33.60 | 212 | 15.6 | -39.73 | -8.38 | -41.72 | 191 |
| 46 | Donchian 20/10 · 1h | breakout | 64.72 | -35.28 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.19 | -35.81 | 145 | 9.7 | -35.69 | -9.92 | -36.49 | 120 |
| 48 | Triple EMA stack · 1h | trend | 64.16 | -35.84 | 187 | 14.4 | -37.60 | -9.04 | -38.52 | 157 |
| 49 | ROC + volume · 1h | momentum | 63.47 | -36.52 | 501 | 26.7 | -32.05 | -5.72 | -35.57 | 310 |
| 50 | MFI reversion · 1h | reversion | 62.01 | -37.99 | 579 | 32.6 | -35.32 | -5.06 | -39.37 | 191 |
| 51 | Heikin-Ashi · 1h | trend | 61.72 | -38.28 | 614 | 24.1 | -42.86 | -7.82 | -44.93 | 609 |
| 52 | EMA 9/21 cross · 1h | trend | 61.40 | -38.60 | 328 | 12.5 | -36.83 | -7.54 | -42.00 | 298 |
| 53 | MACD cross · 1h | trend | 60.25 | -39.75 | 531 | 22.6 | -48.61 | -8.83 | -52.35 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -12.60 | -1.24 | -21.16 | 244 |
| 55 | CCI reversion · 1h | reversion | 54.93 | -45.07 | 497 | 39.6 | -47.67 | -7.33 | -52.97 | 491 |
| 56 | Bollinger reversion · 1h | reversion | 52.46 | -47.54 | 425 | 36.7 | -37.56 | -4.40 | -42.95 | 433 |
| 57 | VWAP momentum · 1h | momentum | 52.40 | -47.60 | 1197 | 22.6 | -56.90 | -11.28 | -57.23 | 1162 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.70 | -9.17 | -56.30 | 708 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.16 | -8.97 | -58.50 | 577 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.91 | -39.55 | -98.91 | 5303 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.28 | -29.94 | -82.28 | 1373 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.34 | -39.94 | -93.34 | 2343 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.72 | -28.46 | -89.79 | 1853 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.35 | -30.38 | -89.36 | 2188 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.83 | -23.34 | -85.87 | 1827 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.94 | -44.02 | -97.94 | 3334 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.10 | -41.83 | -96.12 | 3290 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.29 | -31.83 | -92.29 | 2126 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.64 | -29.25 | -79.64 | 1524 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.70 | -55.21 | -99.70 | 6185 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.21 | -32.51 | -92.24 | 2444 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -32.69 | -93.62 | 3059 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.25 | -99.78 | 5941 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.62 | -39.58 | -92.64 | 2170 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.71 | -17.82 | -48.78 | 656 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.63 | -21.24 | -76.64 | 1587 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.00 | -45.06 | -97.00 | 3163 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.08 | -55.75 | -99.08 | 5035 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -67.94 | -21.56 | -68.08 | 1191 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.96 | -39.48 | -93.99 | 2630 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.56 | -5.19 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.56 | -28.34 | -81.61 | 1603 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -64.13 | -99.72 | 6352 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.60 | -30.72 | -91.64 | 2463 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.43 | -20.30 | -83.46 | 1978 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.65 | -32.46 | -91.69 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.14 | -46.68 | -98.14 | 3978 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.57 | -42.84 | -89.57 | 2152 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.66 | -26.49 | -65.70 | 753 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.59 | -22.48 | -69.71 | 1134 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.78 | -19.55 | -84.79 | 1800 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.04 | -48.75 | -98.04 | 4330 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -85.78 | -99.92 | 8122 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.14 | -5.90 | -51.63 | 309 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T04:00 | CCI reversion · 1h | buy | SOL-USD | 6.35 | — | entry signal |
| 2026-12-03T04:00 | CCI reversion · 1h | sell | XRP-USD | 3.13 | -0.02 | rebalance down |
| 2026-12-03T04:00 | CCI reversion · 1h | sell | ETH-USD | 3.22 | -0.01 | rebalance down |
| 2026-12-03T04:00 | VWAP momentum · 1h | buy | BTC-USD | 2.82 | — | entry signal |
| 2026-12-03T03:01 | VWAP momentum · 1h | sell | BTC-USD | 2.82 | -0.03 | exit signal |
| 2026-12-03T02:00 | CCI reversion · 1h | buy | BTC-USD | 8.94 | — | entry signal |
| 2026-12-03T02:00 | Bollinger reversion · 1h | buy | SOL-USD | 4.20 | — | entry signal |
| 2026-12-03T02:00 | Bollinger reversion · 1h | buy | DOGE-USD | 8.76 | — | entry signal |
| 2026-12-03T02:00 | Bollinger reversion · 1h | sell | XRP-USD | 4.21 | -0.01 | rebalance down |
| 2026-12-03T02:00 | Bollinger reversion · 1h | sell | ETH-USD | 4.40 | 0.00 | rebalance down |
| 2026-12-03T02:00 | Bollinger reversion · 1h | sell | BTC-USD | 4.35 | -0.05 | rebalance down |
| 2026-12-03T02:00 | Connors RSI(2) · 1h | sell | DOGE-USD | 18.55 | -0.11 | exit signal |
| 2026-12-03T02:00 | VWAP momentum · 1h | buy | BTC-USD | 2.85 | — | entry signal |
| 2026-12-03T01:00 | Stochastic reversion · 1h | buy | SOL-USD | 8.28 | — | entry signal |
| 2026-12-03T01:00 | Stochastic reversion · 1h | buy | DOGE-USD | 8.28 | — | entry signal |
| 2026-12-03T01:00 | VWAP reversion · 1h | sell | BTC-USD | 20.48 | -0.11 | exit signal |
| 2026-12-03T01:00 | Bollinger reversion · 1h | buy | XRP-USD | 12.97 | — | entry signal |
| 2026-12-03T00:00 | Donchian 55/20 · 1h | sell | DOGE-USD | 8.03 | -0.19 | exit signal |
| 2026-12-03T00:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.47 | -0.08 | exit signal |
| 2026-12-02T23:25 | CCI reversion · 1h | buy | XRP-USD | 3.15 | — | rebalance up |
| 2026-12-02T23:25 | CCI reversion · 1h | buy | ETH-USD | 4.16 | — | rebalance up |
| 2026-12-02T23:25 | CCI reversion · 1h | sell | DOGE-USD | 6.75 | -0.18 | stop-loss |
| 2026-12-02T23:15 | Stochastic reversion · 1h | sell | XRP-USD | 7.81 | -0.12 | stop-loss |
| 2026-12-02T23:15 | Bollinger reversion · 1h | sell | XRP-USD | 12.93 | -0.32 | stop-loss |
| 2026-12-02T23:05 | Stochastic reversion · 1h | sell | SOL-USD | 9.34 | -0.18 | stop-loss |
| 2026-12-02T23:00 | VWAP reversion · 1h | buy | BTC-USD | 20.58 | — | entry signal |
| 2026-12-02T23:00 | Bollinger reversion · 1h | buy | ETH-USD | 13.12 | — | entry signal |
| 2026-12-02T23:00 | Connors RSI(2) · 1h | buy | DOGE-USD | 18.65 | — | entry signal |
| 2026-12-02T23:00 | Supertrend · 1h | sell | DOGE-USD | 1.00 | -0.02 | exit signal |
| 2026-12-02T22:00 | VWAP momentum · 1h | sell | ETH-USD | 2.85 | -0.04 | exit signal |
| 2026-12-02T22:00 | MACD cross · 1h | sell | ETH-USD | 7.35 | -0.13 | exit signal |
| 2026-12-02T22:00 | EMA 20/50 cross · 1h | sell | SOL-USD | 4.79 | -0.13 | exit signal |
| 2026-12-02T21:55 | CCI reversion · 1h | sell | SOL-USD | 9.05 | -0.19 | stop-loss |
| 2026-12-02T21:55 | Trend pullback · 1h | sell | SOL-USD | 21.76 | -0.52 | stop-loss |
| 2026-12-02T21:35 | CCI reversion · 1h | buy | XRP-USD | 6.38 | — | rebalance up |
| 2026-12-02T21:35 | CCI reversion · 1h | sell | BTC-USD | 6.83 | -0.13 | stop-loss |
| 2026-12-02T21:01 | VWAP momentum · 1h | buy | ETH-USD | 2.89 | — | entry |
| 2026-12-02T21:01 | VWAP momentum · 1h | sell | BTC-USD | 2.49 | -0.02 | exit signal |
| 2026-12-02T20:55 | Agent (rotation) | sell | TSLA | 8.26 | 0.07 | selected signal exited |
| 2026-12-02T20:55 | Day trade: Stocks in Play ORB | sell | LABU | 24.03 | 0.25 | target is flat |

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 04:05:05.000151+00:00 -> 2026-12-03 04:15:05.000151+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-03T05:05:05.000162+00:00 · 82425 ticks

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

Today: 4005 decisions in 801 calls, $0.0559 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-03T05:05 | 0 / 0 / 5 | cash |  |
| Breezy | 2026-12-03T05:05 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-03T05:05 | 3 / 2 / 0 | cash |  |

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
| 2 | Copy: Warren Buffett (BRK-B) | copy | 116.66 | 16.66 | 0 | — | 14.76 | 4.92 | -4.89 | 1 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 107.13 | 7.13 | 43 | 41.9 | 3.79 | 0.82 | -9.11 | 28 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 104.94 | 4.94 | 0 | — | 5.55 | 1.56 | -6.60 | 0 |
| 5 | Copy: Insider buying | copy | 104.23 | 4.23 | 70 | 45.7 | 11.27 | 1.73 | -16.77 | 63 |
| 6 | Copy: Hedge-fund gurus (GURU) | copy | 100.32 | 0.32 | 0 | — | 1.56 | 0.46 | -12.24 | 1 |
| 7 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 8 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 9 | Gap and go | momentum | 99.04 | -0.96 | 253 | 32.0 | 4.32 | 1.46 | -4.78 | 208 |
| 10 | Agent (rotation) | meta | 98.63 | -1.37 | 267 | 34.1 | 6.78 | 2.21 | -4.98 | 183 |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -4.35 | -1.03 | -11.71 | 1 |
| 12 | Three white soldiers · 1h | momentum | 97.39 | -2.61 | 26 | 19.2 | -1.49 | -1.02 | -6.05 | 24 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.21 | -4.79 | 185 | 33.5 | -1.11 | -1.10 | -4.17 | 49 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -6.00 | -4.06 | -7.38 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.85 | -5.15 | 47 | 25.5 | -7.02 | -0.86 | -20.08 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.87 | -6.13 | 0 | — | -8.56 | -1.73 | -17.03 | 1 |
| 17 | Opening range 30m | breakout | 90.14 | -9.86 | 528 | 36.4 | -2.66 | -0.71 | -11.39 | 532 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 89.24 | -10.76 | 30 | 16.7 | -10.77 | -7.71 | -10.91 | 21 |
| 19 | Trend pullback · 1h | trend | 88.61 | -11.39 | 126 | 23.0 | -4.31 | -3.36 | -5.90 | 19 |
| 20 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -17.37 | -4.09 | -20.94 | 1 |
| 21 | Max aggression: 5-day momentum | meta | 85.58 | -14.42 | 29 | 41.4 | -43.99 | -1.73 | -67.33 | 21 |
| 22 | Daily: Bullish score | daily | 83.73 | -16.27 | 22 | 18.2 | -19.15 | -4.19 | -19.62 | 15 |
| 23 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -16.33 | -1.10 | -26.65 | 5 |
| 24 | VWAP reversion · 1h | reversion | 82.22 | -17.78 | 196 | 40.3 | -16.75 | -3.27 | -20.11 | 152 |
| 25 | Squeeze breakout · 1h | breakout | 81.20 | -18.80 | 89 | 19.1 | -15.99 | -5.95 | -17.06 | 63 |
| 26 | Opening range 15m | breakout | 80.21 | -19.79 | 696 | 33.2 | -15.41 | -4.02 | -21.01 | 692 |
| 27 | Parabolic SAR · 1h | trend | 78.83 | -21.17 | 235 | 29.4 | -25.50 | -5.92 | -28.40 | 183 |
| 28 | Volume breakout · 1h | breakout | 78.52 | -21.48 | 208 | 33.7 | -18.02 | -7.79 | -20.33 | 61 |
| 29 | Agent (aggressive) | meta | 78.22 | -21.78 | 126 | 35.7 | -10.43 | -2.70 | -13.75 | 90 |
| 30 | Copy: Cathie Wood (ARKK) | copy | 76.29 | -23.71 | 3 | 0.0 | -17.71 | -1.91 | -33.66 | 1 |
| 31 | Agent | meta | 76.18 | -23.82 | 275 | 36.7 | -24.29 | -5.26 | -26.41 | 209 |
| 32 | Keltner breakout · 1h | breakout | 75.78 | -24.22 | 154 | 22.7 | -21.69 | -5.32 | -23.85 | 139 |
| 33 | Donchian 55/20 · 1h | breakout | 75.05 | -24.95 | 101 | 11.9 | -25.30 | -6.42 | -27.06 | 75 |
| 34 | Max aggression: 1-day momentum | meta | 74.60 | -25.40 | 37 | 29.7 | -50.35 | -2.88 | -63.62 | 36 |
| 35 | Connors RSI(2) · 1h | reversion | 74.51 | -25.49 | 264 | 39.0 | -15.09 | -6.66 | -15.31 | 66 |
| 36 | ADX DI cross · 1h | trend | 74.26 | -25.74 | 281 | 19.9 | -33.96 | -5.89 | -38.42 | 281 |
| 37 | Ichimoku · 1h | trend | 73.73 | -26.27 | 127 | 15.0 | -25.60 | -6.28 | -26.48 | 95 |
| 38 | Daily: Momentum burst | daily | 72.95 | -27.05 | 32 | 18.8 | -30.64 | -4.09 | -35.32 | 27 |
| 39 | Supertrend · 1h | trend | 70.93 | -29.07 | 230 | 18.3 | -34.28 | -6.10 | -39.44 | 209 |
| 40 | Bollinger breakout · 1h | breakout | 69.03 | -30.97 | 228 | 23.2 | -29.53 | -7.64 | -31.32 | 193 |
| 41 | Hold BTC | benchmark | 68.38 | -31.62 | 3 | 0.0 | -32.09 | -5.82 | -36.10 | 1 |
| 42 | MACD zero-line · 1h | trend | 67.26 | -32.74 | 218 | 20.6 | -31.81 | -7.83 | -35.12 | 193 |
| 43 | OBV trend · 1h | momentum | 66.68 | -33.32 | 352 | 19.0 | -37.31 | -9.39 | -38.43 | 210 |
| 44 | RSI momentum · 1h | momentum | 66.48 | -33.52 | 212 | 15.6 | -39.54 | -8.28 | -41.75 | 191 |
| 45 | Stochastic reversion · 1h | reversion | 66.05 | -33.95 | 440 | 40.0 | -34.92 | -3.67 | -42.29 | 416 |
| 46 | Donchian 20/10 · 1h | breakout | 64.78 | -35.22 | 196 | 16.3 | -34.56 | -7.17 | -39.38 | 187 |
| 47 | EMA 20/50 cross · 1h | trend | 64.25 | -35.75 | 145 | 9.7 | -35.50 | -9.90 | -36.47 | 119 |
| 48 | Triple EMA stack · 1h | trend | 64.23 | -35.77 | 187 | 14.4 | -37.27 | -8.91 | -38.44 | 157 |
| 49 | ROC + volume · 1h | momentum | 63.52 | -36.48 | 501 | 26.7 | -32.05 | -5.71 | -35.57 | 310 |
| 50 | MFI reversion · 1h | reversion | 61.86 | -38.14 | 580 | 32.6 | -35.52 | -5.10 | -39.37 | 191 |
| 51 | Heikin-Ashi · 1h | trend | 61.79 | -38.21 | 614 | 24.1 | -43.02 | -7.87 | -44.93 | 609 |
| 52 | EMA 9/21 cross · 1h | trend | 61.47 | -38.53 | 328 | 12.5 | -36.79 | -7.52 | -41.99 | 298 |
| 53 | MACD cross · 1h | trend | 60.31 | -39.69 | 531 | 22.6 | -48.59 | -8.82 | -52.34 | 492 |
| 54 | Agent (ML meta-label) | meta | 56.04 | -43.96 | 2109 | 25.8 | -16.88 | -1.97 | -21.65 | 253 |
| 55 | CCI reversion · 1h | reversion | 54.48 | -45.52 | 500 | 39.4 | -48.18 | -7.46 | -52.97 | 491 |
| 56 | VWAP momentum · 1h | momentum | 52.42 | -47.59 | 1198 | 22.6 | -57.04 | -11.33 | -57.23 | 1162 |
| 57 | Bollinger reversion · 1h | reversion | 51.93 | -48.07 | 426 | 36.6 | -38.34 | -4.53 | -42.95 | 433 |
| 58 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -54.45 | -9.10 | -56.05 | 702 |
| 59 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -55.47 | -9.07 | -58.50 | 577 |
| 60 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -39.86 | -98.92 | 5305 |
| 61 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.28 | -29.94 | -82.28 | 1373 |
| 62 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.34 | -40.08 | -93.34 | 2342 |
| 63 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.72 | -28.51 | -89.74 | 1848 |
| 64 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.34 | -30.40 | -89.34 | 2187 |
| 65 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.80 | -23.34 | -85.83 | 1825 |
| 66 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.94 | -44.23 | -97.95 | 3332 |
| 67 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.12 | -42.06 | -96.12 | 3288 |
| 68 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.44 | -32.06 | -92.44 | 2138 |
| 69 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.46 | -29.20 | -79.46 | 1520 |
| 70 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.70 | -56.63 | -99.70 | 6189 |
| 71 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.25 | -32.69 | -92.29 | 2444 |
| 72 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.62 | -32.69 | -93.62 | 3059 |
| 73 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.00 | -99.78 | 5939 |
| 74 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.66 | -39.88 | -92.68 | 2173 |
| 75 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -48.71 | -17.82 | -48.78 | 656 |
| 76 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -76.63 | -21.24 | -76.64 | 1587 |
| 77 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -97.01 | -45.35 | -97.01 | 3163 |
| 78 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.08 | -56.78 | -99.08 | 5037 |
| 79 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 80 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.05 | -21.70 | -68.19 | 1191 |
| 81 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.00 | -39.74 | -94.02 | 2630 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -42.20 | -5.30 | -50.76 | 278 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.61 | -28.37 | -81.61 | 1603 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -66.33 | -99.72 | 6355 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -91.65 | -30.99 | -91.65 | 2465 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -83.46 | -20.32 | -83.47 | 1978 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.70 | -32.87 | -91.70 | 2117 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.16 | -47.59 | -98.16 | 3982 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.58 | -42.87 | -89.65 | 2154 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.66 | -26.49 | -65.70 | 753 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -69.59 | -22.48 | -69.71 | 1134 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -84.78 | -19.55 | -84.79 | 1802 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.05 | -49.48 | -98.05 | 4329 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -86.38 | -99.92 | 8122 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -43.11 | -5.90 | -51.64 | 307 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-03T05:05 | MFI reversion · 1h | sell | ETH-USD | 12.12 | -0.29 | stop-loss |
| 2026-12-03T05:05 | CCI reversion · 1h | buy | SOL-USD | 4.59 | — | rebalance up |
| 2026-12-03T05:05 | CCI reversion · 1h | sell | ETH-USD | 7.73 | -0.11 | stop-loss |
| 2026-12-03T05:05 | CCI reversion · 1h | sell | BTC-USD | 8.77 | -0.17 | stop-loss |
| 2026-12-03T05:00 | VWAP momentum · 1h | sell | BTC-USD | 2.78 | -0.05 | exit signal |
| 2026-12-03T04:45 | CCI reversion · 1h | buy | SOL-USD | 2.82 | — | rebalance up |
| 2026-12-03T04:45 | CCI reversion · 1h | sell | XRP-USD | 7.79 | -0.08 | stop-loss |
| 2026-12-03T04:45 | Stochastic reversion · 1h | sell | BTC-USD | 9.40 | -0.16 | stop-loss |
| 2026-12-03T04:45 | Bollinger reversion · 1h | buy | SOL-USD | 6.27 | — | rebalance up |
| 2026-12-03T04:45 | Bollinger reversion · 1h | sell | BTC-USD | 8.66 | -0.18 | stop-loss |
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

## Data problems on the last tick

- AXIA: yfinance: $AXIA: possibly delisted; no price data found  (5m 2026-10-05 05:05:05.000162+00:00 -> 2026-12-03 05:15:05.000162+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

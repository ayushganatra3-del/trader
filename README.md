# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-14T01:00:05.000104+00:00 · 96592 ticks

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

Today: 900 decisions in 180 calls, $0.0126 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-14T01:00 | 1 / 2 / 2 | cash |  |
| Breezy | 2026-12-14T01:00 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-14T01:00 | 2 / 3 / 0 | ETH-USD 64% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 2.03 | +5.21% | 4 |
| Z-score reversion | SOXL | 2.03 | +13.14% | 5 |
| CCI reversion | SQQQ | 1.94 | +6.97% | 10 |
| RSI(14) reversion | SQQQ | 1.82 | +2.37% | 3 |
| RSI(14) reversion | ETHU | 1.64 | +6.40% | 6 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 113.97 | 13.97 | 0 | — | 8.46 | 2.73 | -5.83 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 110.97 | 10.97 | 49 | 42.9 | 4.99 | 1.02 | -9.11 | 28 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.81 | -14.37 | 27 |
| 4 | Gap and go | momentum | 103.15 | 3.15 | 269 | 33.1 | 11.67 | 3.59 | -4.07 | 201 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 101.60 | 1.60 | 0 | — | -1.01 | -0.08 | -6.60 | 1 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 96.83 | -3.17 | 0 | — | -3.61 | -0.58 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.32 | -3.68 | 33 | 24.2 | -0.11 | -0.04 | -4.14 | 20 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.24 | -5.73 | 2 |
| 11 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.37 | -2.28 | -11.43 | 1 |
| 12 | Copy: Insider buying | copy | 92.31 | -7.69 | 80 | 46.2 | -2.16 | -0.18 | -13.58 | 65 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 91.74 | -8.26 | 213 | 31.9 | -8.42 | -7.91 | -8.83 | 51 |
| 14 | Agent (rotation) | meta | 90.34 | -9.66 | 331 | 32.6 | -1.96 | -0.44 | -9.34 | 243 |
| 15 | Copy: Congress Democrats (NANC) | copy | 89.89 | -10.11 | 0 | — | -13.32 | -2.66 | -16.07 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 89.47 | -10.53 | 54 | 24.1 | -11.30 | -1.58 | -24.67 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.43 | -11.57 | 33 | 18.2 | -10.39 | -7.30 | -11.58 | 20 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.19 | -16.43 | 2 |
| 19 | Opening range 30m | breakout | 86.87 | -13.13 | 595 | 35.1 | -1.98 | -0.25 | -10.11 | 506 |
| 20 | Trend pullback · 1h | trend | 86.10 | -13.90 | 131 | 22.1 | -7.04 | -5.69 | -8.89 | 20 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 80.15 | -19.85 | 101 | 19.8 | -16.15 | -5.19 | -16.48 | 63 |
| 23 | Agent (aggressive) | meta | 79.71 | -20.29 | 155 | 40.6 | -4.13 | -1.08 | -11.99 | 93 |
| 24 | Daily: Bullish score | daily | 79.47 | -20.53 | 27 | 22.2 | -18.09 | -4.65 | -18.69 | 22 |
| 25 | Opening range 15m | breakout | 77.02 | -22.98 | 774 | 32.9 | -13.45 | -3.36 | -17.13 | 668 |
| 26 | VWAP reversion · 1h | reversion | 75.35 | -24.65 | 225 | 40.4 | -22.29 | -3.85 | -24.36 | 155 |
| 27 | Agent | meta | 74.65 | -25.35 | 336 | 38.4 | -20.87 | -4.39 | -23.45 | 214 |
| 28 | Connors RSI(2) · 1h | reversion | 72.99 | -27.01 | 290 | 39.7 | -16.67 | -6.66 | -17.82 | 79 |
| 29 | Parabolic SAR · 1h | trend | 71.95 | -28.05 | 278 | 29.5 | -26.86 | -5.60 | -27.58 | 194 |
| 30 | Volume breakout · 1h | breakout | 71.81 | -28.19 | 235 | 33.6 | -21.03 | -8.66 | -21.52 | 55 |
| 31 | Copy: Cathie Wood (ARKK) | copy | 70.93 | -29.07 | 3 | 0.0 | -21.83 | -2.39 | -29.13 | 1 |
| 32 | Max aggression: 5-day momentum | meta | 69.31 | -30.69 | 32 | 37.5 | -60.64 | -2.94 | -67.33 | 23 |
| 33 | Keltner breakout · 1h | breakout | 68.19 | -31.82 | 181 | 24.3 | -29.39 | -6.68 | -30.42 | 136 |
| 34 | Ichimoku · 1h | trend | 67.91 | -32.09 | 144 | 14.6 | -28.32 | -6.81 | -28.58 | 97 |
| 35 | Donchian 55/20 · 1h | breakout | 67.79 | -32.21 | 120 | 13.3 | -32.30 | -8.01 | -32.48 | 81 |
| 36 | ADX DI cross · 1h | trend | 67.17 | -32.83 | 339 | 20.6 | -40.45 | -6.80 | -41.79 | 304 |
| 37 | Daily: Momentum burst | daily | 64.80 | -35.20 | 39 | 15.4 | -37.10 | -5.01 | -37.54 | 31 |
| 38 | Supertrend · 1h | trend | 63.63 | -36.37 | 267 | 21.7 | -37.92 | -6.27 | -38.63 | 212 |
| 39 | Max aggression: 1-day momentum | meta | 63.34 | -36.66 | 41 | 26.8 | -63.66 | -4.13 | -64.47 | 35 |
| 40 | Bollinger breakout · 1h | breakout | 61.39 | -38.61 | 264 | 24.2 | -36.61 | -9.01 | -36.73 | 195 |
| 41 | RSI momentum · 1h | momentum | 61.06 | -38.94 | 246 | 16.7 | -40.86 | -8.19 | -41.50 | 190 |
| 42 | Hold BTC | benchmark | 60.65 | -39.35 | 7 | 14.3 | -42.29 | -4.70 | -51.56 | 1 |
| 43 | MACD zero-line · 1h | trend | 60.59 | -39.41 | 245 | 21.6 | -31.95 | -7.30 | -32.17 | 189 |
| 44 | Stochastic reversion · 1h | reversion | 60.21 | -39.79 | 531 | 36.7 | -38.54 | -3.97 | -40.01 | 442 |
| 45 | EMA 20/50 cross · 1h | trend | 59.96 | -40.04 | 168 | 9.5 | -37.77 | -9.24 | -38.99 | 122 |
| 46 | Donchian 20/10 · 1h | breakout | 59.53 | -40.47 | 235 | 19.1 | -38.01 | -7.35 | -38.01 | 181 |
| 47 | Heikin-Ashi · 1h | trend | 57.22 | -42.78 | 711 | 24.8 | -42.80 | -7.20 | -43.42 | 614 |
| 48 | Triple EMA stack · 1h | trend | 56.35 | -43.65 | 223 | 13.9 | -40.27 | -9.15 | -40.61 | 153 |
| 49 | OBV trend · 1h | momentum | 55.93 | -44.07 | 426 | 19.0 | -44.04 | -9.96 | -44.53 | 218 |
| 50 | EMA 9/21 cross · 1h | trend | 55.55 | -44.45 | 373 | 13.7 | -38.50 | -7.62 | -38.99 | 284 |
| 51 | ROC + volume · 1h | momentum | 55.52 | -44.48 | 566 | 26.9 | -40.66 | -7.18 | -41.13 | 313 |
| 52 | MFI reversion · 1h | reversion | 51.77 | -48.23 | 675 | 32.7 | -40.84 | -5.83 | -42.76 | 191 |
| 53 | MACD cross · 1h | trend | 51.37 | -48.63 | 615 | 22.4 | -53.14 | -8.12 | -53.19 | 505 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -60.30 | -9.54 | -60.58 | 678 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.76 | -9.14 | -57.18 | 592 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.13 | -38.23 | -99.13 | 5461 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -84.00 | -29.34 | -84.02 | 1402 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.35 | -40.38 | -93.36 | 2318 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.73 | -26.05 | -90.74 | 1859 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.82 | -30.05 | -89.82 | 2173 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -84.76 | -24.34 | -84.78 | 1752 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.88 | -41.36 | -97.88 | 3349 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -96.17 | -41.20 | -96.17 | 3236 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.27 | -30.89 | -92.32 | 2155 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.29 | -29.46 | -79.29 | 1507 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.98 | -99.73 | 6288 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.87 | -31.55 | -92.88 | 2445 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.40 | -32.44 | -93.40 | 2954 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.79 | -54.68 | -99.79 | 5946 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.56 | -36.07 | -92.57 | 2146 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.99 | -18.76 | -51.39 | 653 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.64 | -23.36 | -82.69 | 1777 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.39 | -11.31 | -59.56 | 1156 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.93 | -46.71 | -96.93 | 3077 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.08 | -2.69 | -36.50 | 214 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -49.36 | -7.32 | -50.22 | 507 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -50.86 | -99.18 | 5124 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.81 | -21.49 | -70.82 | 1210 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.47 | -37.04 | -94.47 | 2655 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.50 | -4.61 | -42.31 | 430 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.09 | -4.53 | -45.18 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.67 | -28.59 | -82.82 | 1561 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.62 | -99.74 | 6448 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.62 | -28.72 | -92.65 | 2539 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -85.54 | -20.69 | -85.58 | 2046 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.93 | -28.46 | -91.94 | 2135 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.03 | -98.33 | 4061 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.78 | -40.08 | -90.79 | 2222 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.16 | -27.79 | -67.17 | 759 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -67.45 | -19.65 | -67.45 | 1081 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -85.58 | -15.98 | -85.85 | 1845 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.22 | -42.40 | -98.23 | 4437 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -80.66 | -99.92 | 8017 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.91 | -4.83 | -42.39 | 277 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-13T22:20 | OBV trend · 1h | buy | XRP-USD | 2.81 | — | rebalance up |
| 2026-12-13T22:00 | OBV trend · 1h | buy | DOGE-USD | 6.25 | — | rebalance up |
| 2026-12-13T22:00 | OBV trend · 1h | sell | ETH-USD | 11.19 | -0.09 | exit signal |
| 2026-12-13T22:00 | OBV trend · 1h | sell | BTC-USD | 11.15 | -0.09 | exit signal |
| 2026-12-13T22:00 | Supertrend · 1h | buy | XRP-USD | 5.67 | — | entry |
| 2026-12-13T22:00 | Supertrend · 1h | buy | SOL-USD | 3.26 | — | rebalance up |
| 2026-12-13T22:00 | Supertrend · 1h | sell | DOGE-USD | 8.93 | -0.11 | exit signal |
| 2026-12-13T22:00 | Triple EMA stack · 1h | sell | DOGE-USD | 13.72 | -0.16 | exit signal |
| 2026-12-13T22:00 | Triple EMA stack · 1h | sell | BTC-USD | 14.08 | -0.11 | exit signal |
| 2026-12-13T22:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 4.99 | — | entry |
| 2026-12-13T22:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 2.92 | — | rebalance up |
| 2026-12-13T22:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 7.91 | -0.01 | exit signal |
| 2026-12-13T21:00 | RSI momentum · 1h | buy | XRP-USD | 3.07 | — | entry signal |
| 2026-12-13T21:00 | RSI momentum · 1h | sell | DOGE-USD | 3.07 | -0.02 | rebalance down |
| 2026-12-13T21:00 | Parabolic SAR · 1h | buy | XRP-USD | 18.07 | — | entry signal |
| 2026-12-13T21:00 | Parabolic SAR · 1h | buy | SOL-USD | 18.07 | — | entry signal |
| 2026-12-13T21:00 | Triple EMA stack · 1h | buy | DOGE-USD | 13.88 | — | entry signal |
| 2026-12-13T20:00 | OBV trend · 1h | buy | DOGE-USD | 7.83 | — | entry signal |
| 2026-12-13T20:00 | Heikin-Ashi · 1h | buy | XRP-USD | 14.03 | — | entry signal |
| 2026-12-13T20:00 | Triple EMA stack · 1h | buy | BTC-USD | 14.18 | — | entry signal |
| 2026-12-13T20:00 | EMA 9/21 cross · 1h | buy | BTC-USD | 6.40 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-16 01:00:05.000104+00:00 -> 2026-12-14 01:10:05.000104+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

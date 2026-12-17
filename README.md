# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T21:10:05.000134+00:00 · 102070 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.69 (-25.31%)

Closed trades 353, win rate 39.4%, fees £8.83, max drawdown -26.28%.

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

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.38 · VIX 20.32 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.5, META 6.3, AMD 4.3, LABU 4.2, QQQ 3.4, AMZN 3.4

### AI bees (Jev: typesafe/jev-1.13)

Today: 47964 decisions in 3777 calls, $0.5882 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T21:10 | 1 / 1 / 3 | cash |  |
| Breezy | 2026-12-17T21:10 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-17T21:10 | 1 / 3 / 1 | ETH-USD 71% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 116.38 | 16.38 | 0 | — | 6.48 | 2.15 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.97 | 12.97 | 52 | 42.3 | 8.49 | 1.82 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 37 | 54.1 | -0.08 | 0.19 | -20.87 | 26 |
| 4 | Three white soldiers · 1h | momentum | 104.51 | 4.51 | 35 | 25.7 | 8.88 | 2.20 | -4.14 | 22 |
| 5 | Gap and go | momentum | 103.91 | 3.91 | 302 | 36.1 | 13.48 | 3.87 | -4.07 | 223 |
| 6 | Copy: Insider buying | copy | 101.89 | 1.89 | 86 | 45.3 | 3.38 | 0.69 | -13.58 | 68 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.12 | 0.12 | 0 | — | 1.32 | 0.40 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.63 | -0.37 | 0 | — | -4.41 | -0.98 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.77 | -3.23 | 0 | — | -6.34 | -1.39 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.27 | -3.73 | 370 | 35.1 | -7.54 | -1.17 | -12.88 | 246 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.62 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.51 | -6.49 | 58 | 25.9 | -12.27 | -1.62 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 92.84 | -7.16 | 229 | 33.6 | -3.53 | -2.01 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.72 | -7.28 | 0 | — | -8.54 | -1.59 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.56 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.91 | -14.09 | 636 | 36.2 | -4.18 | -1.17 | -10.11 | 497 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -8.83 | -5.95 | -9.98 | 23 |
| 21 | Squeeze breakout · 1h | breakout | 83.68 | -16.32 | 101 | 19.8 | -8.85 | -2.53 | -13.46 | 63 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.08 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.54 | -2.14 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 77.83 | -22.17 | 27 | 22.2 | -15.01 | -3.92 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.28 | -22.72 | 3 | 0.0 | -9.53 | -0.85 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 76.46 | -23.54 | 288 | 28.8 | -23.78 | -3.66 | -33.80 | 199 |
| 27 | Opening range 15m | breakout | 75.45 | -24.55 | 829 | 33.8 | -14.71 | -3.91 | -18.79 | 653 |
| 28 | Agent | meta | 74.69 | -25.31 | 353 | 39.4 | -20.27 | -4.33 | -23.53 | 220 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 74.40 | -25.60 | 240 | 34.2 | -15.78 | -6.51 | -18.08 | 65 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -13.01 | -6.71 | -13.01 | 69 |
| 32 | Keltner breakout · 1h | breakout | 71.59 | -28.41 | 183 | 24.6 | -25.05 | -5.21 | -29.44 | 152 |
| 33 | Donchian 55/20 · 1h | breakout | 69.53 | -30.47 | 121 | 13.2 | -29.64 | -7.38 | -32.31 | 87 |
| 34 | ADX DI cross · 1h | trend | 69.41 | -30.59 | 345 | 20.3 | -36.89 | -5.88 | -41.82 | 305 |
| 35 | Max aggression: 1-day momentum | meta | 68.67 | -31.33 | 45 | 28.9 | -39.80 | -1.45 | -57.01 | 34 |
| 36 | Ichimoku · 1h | trend | 68.64 | -31.36 | 145 | 14.5 | -24.77 | -6.58 | -26.13 | 93 |
| 37 | Daily: Momentum burst | daily | 67.09 | -32.91 | 41 | 14.6 | -33.72 | -4.34 | -38.38 | 31 |
| 38 | Bollinger breakout · 1h | breakout | 66.88 | -33.12 | 266 | 24.8 | -28.63 | -5.47 | -35.19 | 197 |
| 39 | MACD zero-line · 1h | trend | 66.83 | -33.17 | 246 | 21.5 | -23.81 | -4.36 | -30.20 | 187 |
| 40 | Supertrend · 1h | trend | 66.17 | -33.83 | 275 | 21.5 | -31.69 | -4.94 | -38.09 | 212 |
| 41 | Max aggression: 5-day momentum | meta | 65.67 | -34.33 | 36 | 33.3 | -55.15 | -2.04 | -67.77 | 23 |
| 42 | RSI momentum · 1h | momentum | 65.03 | -34.97 | 252 | 16.7 | -36.51 | -6.46 | -41.62 | 188 |
| 43 | Donchian 20/10 · 1h | breakout | 64.78 | -35.22 | 237 | 19.4 | -29.96 | -5.09 | -36.38 | 179 |
| 44 | EMA 20/50 cross · 1h | trend | 62.40 | -37.60 | 172 | 9.9 | -29.89 | -6.71 | -33.87 | 116 |
| 45 | Stochastic reversion · 1h | reversion | 61.87 | -38.13 | 595 | 37.8 | -35.56 | -3.52 | -41.54 | 443 |
| 46 | Heikin-Ashi · 1h | trend | 60.61 | -39.39 | 738 | 24.7 | -39.27 | -5.82 | -44.44 | 613 |
| 47 | Hold BTC | benchmark | 59.11 | -40.89 | 7 | 14.3 | -43.78 | -4.78 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.95 | -41.05 | 226 | 13.7 | -35.59 | -7.38 | -38.79 | 159 |
| 49 | ROC + volume · 1h | momentum | 58.59 | -41.41 | 586 | 27.1 | -38.27 | -6.40 | -42.15 | 323 |
| 50 | OBV trend · 1h | momentum | 57.11 | -42.88 | 439 | 18.9 | -44.65 | -8.82 | -47.17 | 215 |
| 51 | EMA 9/21 cross · 1h | trend | 56.56 | -43.44 | 384 | 13.5 | -35.18 | -6.20 | -40.50 | 288 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.82 | -8.20 | -61.08 | 652 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.67 | -8.17 | -57.85 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.03 | -35.31 | -99.08 | 5412 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.59 | -24.67 | -83.87 | 1349 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.59 | -37.57 | -92.83 | 2247 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.34 | -24.18 | -89.95 | 1807 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.22 | -29.04 | -89.59 | 2138 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.71 | -22.77 | -84.32 | 1735 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.57 | -39.67 | -97.66 | 3288 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.80 | -40.01 | -95.85 | 3158 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.20 | -31.21 | -92.24 | 2127 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.74 | -28.08 | -79.30 | 1499 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -50.39 | -99.73 | 6118 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.47 | -7.14 | -55.14 | 501 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.73 | -28.44 | -92.13 | 2408 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.13 | -32.38 | -93.14 | 2928 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -59.21 | -99.78 | 5799 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.16 | -36.07 | -92.16 | 2102 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.79 | -20.99 | -52.04 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.88 | -23.78 | -83.03 | 1801 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.33 | -9.64 | -61.98 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.62 | -46.87 | -96.62 | 3065 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.36 | -4.26 | -44.54 | 227 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.40 | -5.41 | -48.15 | 491 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -51.00 | -99.15 | 4973 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.88 | -20.81 | -70.09 | 1224 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.23 | -37.45 | -94.23 | 2641 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.18 | -3.92 | -41.98 | 435 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.66 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.41 | -28.95 | -82.51 | 1556 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -56.55 | -99.75 | 6260 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.50 | -28.07 | -92.63 | 2484 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.44 | -21.97 | -86.62 | 1948 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.35 | -28.07 | -91.58 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.34 | -46.09 | -98.34 | 3952 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.52 | -40.05 | -90.68 | 2225 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.85 | -28.13 | -66.91 | 800 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.49 | -16.54 | -66.50 | 1083 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.37 | -16.33 | -86.73 | 1796 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.91 | -98.25 | 4307 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -100.23 | -99.91 | 7900 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -32.58 | -4.19 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.49 | -4.78 | -45.01 | 271 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T21:00 | Heikin-Ashi · 1h | buy | XRP-USD | 1.50 | — | entry |
| 2026-12-17T21:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 1.50 | -0.01 | exit signal |
| 2026-12-17T20:55 | Agent (rotation) | sell | PLTR | 7.98 | 0.02 | selected signal exited |
| 2026-12-17T20:55 | Agent (rotation) | sell | NVDA | 5.29 | 0.32 | rebalance down |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | TNA | 23.10 | 0.23 | target is flat |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | TECL | 23.87 | 1.16 | target is flat |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | SPY | 22.93 | 0.22 | target is flat |
| 2026-12-17T20:55 | Day trade: Stocks in Play ORB | sell | IWM | 22.93 | 0.01 | target is flat |
| 2026-12-17T20:55 | Day trade: Noise-area momentum · TQQQ/SQQQ | sell | TQQQ | 112.97 | 3.18 | target is flat |
| 2026-12-17T20:55 | Day trade: Open breakout · TQQQ/SQQQ | sell | TQQQ | 105.12 | 2.68 | target is flat |
| 2026-12-17T20:55 | Day trade: Last half hour · TQQQ/SQQQ | sell | TQQQ | 87.71 | -0.53 | target is flat |
| 2026-12-17T20:55 | Day trade: ORB 5m · TQQQ/SQQQ | sell | TQQQ | 93.51 | 4.43 | target is flat |
| 2026-12-17T20:55 | Agent | sell | BITX | 14.88 | -0.07 | selected signal exited |
| 2026-12-17T20:55 | Opening range 30m | sell | UPRO | 5.07 | 0.10 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | TQQQ | 5.09 | 0.13 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | TNA | 5.02 | 0.05 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | TECL | 5.08 | 0.07 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | SPY | 5.03 | 0.02 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | SOXL | 5.13 | 0.10 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | QQQ | 5.04 | 0.03 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | PLTR | 5.11 | 0.08 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | NVDA | 5.09 | 0.06 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | MSFT | 5.00 | -0.03 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | LABU | 5.00 | -0.03 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | IWM | 5.01 | 0.00 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | GOOGL | 5.01 | -0.02 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | COIN | 5.07 | 0.00 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | AMZN | 5.04 | 0.02 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | AMD | 5.09 | 0.06 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 30m | sell | AAPL | 5.02 | -0.01 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | UPRO | 4.23 | 0.11 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | TQQQ | 4.26 | 0.13 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | TNA | 4.19 | 0.06 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | TECL | 4.29 | 0.16 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | SPY | 4.15 | 0.03 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | SOXL | 4.37 | 0.24 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | QQQ | 4.16 | 0.04 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | PLTR | 4.22 | 0.09 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | MSTR | 4.19 | 0.06 | end-of-day flatten |
| 2026-12-17T20:55 | Opening range 15m | sell | LABU | 4.08 | -0.06 | end-of-day flatten |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 21:10:05.000134+00:00 -> 2026-12-17 21:20:05.000134+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

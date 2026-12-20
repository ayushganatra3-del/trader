# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-20T14:13:05.000135+00:00 · 105924 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.69 (-24.31%)

Closed trades 356, win rate 39.9%, fees £8.89, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, BHVN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-18)

**Correction** since 2026-11-13 · level correction · 4 distribution days in 25 sessions · timing exposure 0% · VXN 23.53 · VIX 17.39 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.1, META 5.8, AMD 5.2, LABU 4.0, TECL 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 12690 decisions in 2538 calls, $0.1771 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-20T14:13 | 0 / 4 / 1 | cash |  |
| Breezy | 2026-12-20T14:13 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-20T14:13 | 0 / 5 / 0 | cash |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 3.11 | +15.08% | 8 |
| RSI(14) reversion | ETHU | 2.73 | +9.64% | 5 |
| VWAP momentum | TNA | 2.56 | +4.24% | 6 |
| RSI(14) reversion | BITX | 2.20 | +8.00% | 5 |
| EMA 9/21 cross | AMD | 1.99 | +8.96% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 118.62 | 18.62 | 0 | — | 8.32 | 2.66 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 114.35 | 14.35 | 53 | 43.4 | 9.89 | 2.07 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.15 | 6.15 | 38 | 55.3 | 0.97 | 0.34 | -20.87 | 27 |
| 4 | Gap and go | momentum | 104.01 | 4.01 | 303 | 36.3 | 14.01 | 4.04 | -4.07 | 224 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 102.65 | 2.65 | 0 | — | -1.70 | -0.22 | -10.18 | 1 |
| 6 | Three white soldiers · 1h | momentum | 102.60 | 2.60 | 36 | 27.8 | 6.86 | 1.72 | -3.43 | 20 |
| 7 | Copy: Insider buying | copy | 102.34 | 2.34 | 86 | 45.3 | 7.88 | 1.34 | -13.58 | 66 |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 100.95 | 0.95 | 0 | — | 1.47 | 0.43 | -11.91 | 1 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 98.07 | -1.93 | 0 | — | -5.27 | -1.08 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.31 | -3.69 | 382 | 36.1 | 2.99 | 0.82 | -9.46 | 232 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 95.80 | -4.20 | 233 | 34.8 | -0.34 | -0.10 | -7.18 | 53 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 94.40 | -5.60 | 0 | — | -7.07 | -1.25 | -14.21 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.98 | -7.02 | 59 | 25.4 | -12.77 | -1.64 | -27.00 | 44 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.74 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 86.71 | -13.29 | 648 | 36.7 | -2.88 | -0.48 | -10.11 | 517 |
| 20 | Squeeze breakout · 1h | breakout | 84.97 | -15.03 | 103 | 20.4 | -7.42 | -2.04 | -13.26 | 63 |
| 21 | Trend pullback · 1h | trend | 83.51 | -16.49 | 140 | 22.1 | -11.30 | -6.72 | -11.46 | 32 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.04 | -26.65 | 5 |
| 23 | Agent (aggressive) | meta | 80.45 | -19.55 | 163 | 41.1 | -5.76 | -1.53 | -11.73 | 84 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.49 | -20.52 | 3 | 0.0 | -7.13 | -0.51 | -27.46 | 1 |
| 25 | Daily: Bullish score | daily | 79.35 | -20.65 | 28 | 21.4 | -13.45 | -3.49 | -15.90 | 22 |
| 26 | Opening range 15m | breakout | 76.65 | -23.35 | 841 | 34.6 | -13.29 | -3.21 | -18.78 | 675 |
| 27 | Parabolic SAR · 1h | trend | 76.50 | -23.50 | 296 | 29.4 | -24.87 | -4.10 | -32.64 | 196 |
| 28 | Agent | meta | 75.69 | -24.31 | 356 | 39.9 | -19.30 | -4.07 | -23.53 | 207 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -22.18 | -3.93 | -24.16 | 130 |
| 30 | Volume breakout · 1h | breakout | 73.31 | -26.69 | 256 | 35.5 | -15.46 | -6.12 | -18.33 | 68 |
| 31 | Keltner breakout · 1h | breakout | 72.15 | -27.85 | 194 | 25.3 | -24.03 | -4.96 | -29.36 | 155 |
| 32 | Connors RSI(2) · 1h | reversion | 70.63 | -29.37 | 306 | 39.5 | -14.71 | -7.17 | -14.92 | 82 |
| 33 | ADX DI cross · 1h | trend | 70.40 | -29.60 | 359 | 21.7 | -35.18 | -5.55 | -40.34 | 309 |
| 34 | Donchian 55/20 · 1h | breakout | 70.16 | -29.84 | 125 | 13.6 | -26.49 | -6.56 | -29.60 | 88 |
| 35 | Ichimoku · 1h | trend | 69.96 | -30.04 | 146 | 15.1 | -20.21 | -5.12 | -23.10 | 93 |
| 36 | Daily: Momentum burst | daily | 68.40 | -31.60 | 41 | 14.6 | -32.49 | -3.91 | -38.38 | 41 |
| 37 | Bollinger breakout · 1h | breakout | 67.87 | -32.13 | 275 | 26.2 | -27.49 | -5.22 | -35.27 | 204 |
| 38 | MACD zero-line · 1h | trend | 67.81 | -32.19 | 253 | 23.3 | -20.63 | -3.77 | -29.06 | 182 |
| 39 | Supertrend · 1h | trend | 67.06 | -32.94 | 280 | 22.1 | -31.04 | -4.87 | -36.37 | 210 |
| 40 | RSI momentum · 1h | momentum | 66.00 | -34.00 | 259 | 17.4 | -34.69 | -6.14 | -40.21 | 184 |
| 41 | Donchian 20/10 · 1h | breakout | 65.26 | -34.74 | 246 | 19.9 | -31.16 | -5.44 | -36.71 | 188 |
| 42 | Max aggression: 1-day momentum | meta | 64.23 | -35.77 | 46 | 30.4 | -37.78 | -1.31 | -55.55 | 34 |
| 43 | EMA 20/50 cross · 1h | trend | 63.42 | -36.58 | 175 | 10.3 | -26.11 | -5.98 | -31.57 | 113 |
| 44 | Stochastic reversion · 1h | reversion | 62.31 | -37.69 | 600 | 38.3 | -34.62 | -3.39 | -40.59 | 438 |
| 45 | Max aggression: 5-day momentum | meta | 61.43 | -38.57 | 37 | 35.1 | -55.38 | -2.06 | -67.77 | 23 |
| 46 | Heikin-Ashi · 1h | trend | 60.97 | -39.02 | 757 | 25.5 | -36.53 | -5.31 | -42.39 | 617 |
| 47 | Hold BTC | benchmark | 59.78 | -40.22 | 7 | 14.3 | -43.58 | -4.75 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 59.73 | -40.27 | 234 | 15.4 | -32.99 | -6.93 | -36.80 | 163 |
| 49 | ROC + volume · 1h | momentum | 59.59 | -40.41 | 608 | 28.5 | -34.61 | -5.32 | -42.01 | 328 |
| 50 | OBV trend · 1h | momentum | 57.45 | -42.55 | 456 | 20.0 | -43.31 | -8.64 | -45.92 | 221 |
| 51 | EMA 9/21 cross · 1h | trend | 57.45 | -42.55 | 394 | 14.2 | -32.47 | -5.70 | -38.76 | 286 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.56 | -7.89 | -60.84 | 652 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.22 | -8.09 | -57.13 | 589 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.92 | -34.21 | -98.92 | 5438 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.51 | -25.15 | -83.03 | 1363 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.45 | -37.00 | -92.45 | 2287 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.01 | -24.08 | -89.23 | 1814 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.92 | -28.41 | -88.94 | 2157 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.05 | -22.05 | -83.23 | 1787 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.47 | -38.72 | -97.47 | 3308 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.93 | -40.87 | -95.93 | 3273 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.28 | -32.64 | -92.30 | 2185 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.18 | -27.27 | -78.29 | 1529 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -48.24 | -99.71 | 6129 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.14 | -6.66 | -54.68 | 492 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.52 | -28.69 | -91.56 | 2429 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.22 | -31.92 | -93.22 | 2999 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.29 | -99.77 | 5841 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.22 | -36.22 | -92.23 | 2116 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.74 | -20.98 | -52.59 | 648 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -84.37 | -25.28 | -84.37 | 1886 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -55.16 | -8.91 | -60.09 | 1142 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.44 | -45.92 | -96.44 | 3115 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -38.08 | -4.06 | -41.78 | 205 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.29 | -5.02 | -48.15 | 487 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.12 | -49.84 | -99.12 | 4996 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.09 | -20.69 | -70.12 | 1241 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.07 | -37.72 | -94.07 | 2662 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.28 | -3.79 | -41.29 | 423 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.70 | -3.66 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.76 | -29.61 | -82.94 | 1582 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -53.68 | -99.72 | 6282 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.23 | -27.52 | -92.27 | 2474 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.09 | -21.56 | -86.23 | 1947 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -90.58 | -26.42 | -90.65 | 2074 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.30 | -45.41 | -98.31 | 3983 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.63 | -40.79 | -90.63 | 2247 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -68.34 | -28.95 | -68.78 | 817 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.66 | -16.66 | -65.27 | 1109 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.54 | -16.29 | -86.75 | 1780 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.20 | -43.48 | -98.20 | 4322 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -97.61 | -99.91 | 7962 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.95 | -4.36 | -42.94 | 196 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -38.95 | -4.87 | -44.98 | 272 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-20T14:00 | Agent (rotation) | buy | DOGE-USD | 8.04 | — | entry |
| 2026-12-20T14:00 | Squeeze breakout · 1h | buy | DOGE-USD | 19.78 | — | entry signal |
| 2026-12-20T14:00 | Keltner breakout · 1h | buy | SOL-USD | 4.01 | — | entry signal |
| 2026-12-20T14:00 | Bollinger breakout · 1h | buy | SOL-USD | 3.78 | — | entry signal |
| 2026-12-20T14:00 | Bollinger breakout · 1h | buy | DOGE-USD | 3.78 | — | entry signal |
| 2026-12-20T14:00 | Donchian 55/20 · 1h | buy | DOGE-USD | 3.64 | — | entry signal |
| 2026-12-20T14:00 | Donchian 20/10 · 1h | buy | DOGE-USD | 3.44 | — | entry signal |
| 2026-12-20T14:00 | OBV trend · 1h | buy | XRP-USD | 1.59 | — | entry signal |
| 2026-12-20T14:00 | OBV trend · 1h | buy | BTC-USD | 3.39 | — | entry signal |
| 2026-12-20T14:00 | ROC + volume · 1h | buy | XRP-USD | 2.72 | — | entry signal |
| 2026-12-20T14:00 | ROC + volume · 1h | buy | SOL-USD | 2.72 | — | entry signal |
| 2026-12-20T14:00 | ROC + volume · 1h | buy | DOGE-USD | 2.72 | — | entry signal |
| 2026-12-20T14:00 | Trend pullback · 1h | buy | XRP-USD | 16.90 | — | entry signal |
| 2026-12-20T14:00 | Trend pullback · 1h | buy | BTC-USD | 16.97 | — | entry signal |
| 2026-12-20T14:00 | Trend pullback · 1h | sell | SOL-USD | 4.70 | 0.09 | rebalance down |
| 2026-12-20T14:00 | Trend pullback · 1h | sell | DOGE-USD | 4.30 | 0.05 | rebalance down |
| 2026-12-20T14:00 | Heikin-Ashi · 1h | buy | SOL-USD | 5.09 | — | entry signal |
| 2026-12-20T14:00 | ADX DI cross · 1h | buy | XRP-USD | 4.16 | — | entry signal |
| 2026-12-20T14:00 | ADX DI cross · 1h | buy | BTC-USD | 4.16 | — | entry signal |
| 2026-12-20T14:00 | Parabolic SAR · 1h | buy | BTC-USD | 5.20 | — | entry signal |
| 2026-12-20T14:00 | Parabolic SAR · 1h | sell | DOGE-USD | 5.20 | 0.04 | rebalance down |
| 2026-12-20T13:00 | Ichimoku · 1h | buy | DOGE-USD | 7.76 | — | entry signal |
| 2026-12-20T13:00 | Parabolic SAR · 1h | buy | SOL-USD | 9.50 | — | entry signal |
| 2026-12-20T13:00 | Parabolic SAR · 1h | buy | ETH-USD | 9.58 | — | entry signal |
| 2026-12-20T13:00 | Triple EMA stack · 1h | buy | ETH-USD | 3.51 | — | entry signal |
| 2026-12-20T13:00 | EMA 9/21 cross · 1h | buy | ETH-USD | 1.25 | — | entry signal |
| 2026-12-20T12:00 | OBV trend · 1h | buy | ETH-USD | 3.84 | — | entry signal |
| 2026-12-20T12:00 | ADX DI cross · 1h | buy | SOL-USD | 4.70 | — | entry signal |
| 2026-12-20T12:00 | Triple EMA stack · 1h | buy | SOL-USD | 3.74 | — | entry signal |
| 2026-12-20T12:00 | EMA 9/21 cross · 1h | buy | SOL-USD | 2.87 | — | entry signal |
| 2026-12-20T11:00 | OBV trend · 1h | sell | ETH-USD | 3.80 | -0.04 | exit signal |
| 2026-12-20T11:00 | Heikin-Ashi · 1h | sell | DOGE-USD | 5.04 | -0.06 | exit signal |
| 2026-12-20T11:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 3.10 | 0.16 | exit signal |
| 2026-12-20T10:00 | Heikin-Ashi · 1h | buy | DOGE-USD | 5.09 | — | entry signal |
| 2026-12-20T09:00 | OBV trend · 1h | buy | SOL-USD | 3.84 | — | entry signal |
| 2026-12-20T09:00 | OBV trend · 1h | buy | ETH-USD | 3.84 | — | entry signal |
| 2026-12-20T09:00 | ADX DI cross · 1h | buy | DOGE-USD | 5.04 | — | entry signal |
| 2026-12-20T09:00 | Parabolic SAR · 1h | buy | DOGE-USD | 12.78 | — | entry signal |
| 2026-12-20T08:00 | OBV trend · 1h | buy | DOGE-USD | 4.43 | — | entry signal |
| 2026-12-20T08:00 | Trend pullback · 1h | buy | DOGE-USD | 20.95 | — | entry signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-22 14:13:05.000135+00:00 -> 2026-12-20 14:23:05.000135+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

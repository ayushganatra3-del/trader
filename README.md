# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-17T16:40:05.000152+00:00 · 101801 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.62 (-25.38%)

Closed trades 350, win rate 39.1%, fees £8.79, max drawdown -26.28%.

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

Today: 24537 decisions in 2970 calls, $0.3151 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-17T16:40 | 2 / 18 / 10 | cash |  |
| Breezy | 2026-12-17T16:40 | 0 / 27 / 3 | cash |  |
| Boozy | 2026-12-17T16:40 | 5 / 24 / 1 | COIN 73% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Z-score reversion | SQQQ | 3.06 | +9.21% | 8 |
| RSI(14) reversion | ETHU | 2.32 | +8.82% | 8 |
| Z-score reversion | ETHU | 2.17 | +9.17% | 9 |
| VWAP reversion | BITX | 1.91 | +1.61% | 5 |
| Three white soldiers | BITX | 1.85 | +6.06% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 115.43 | 15.43 | 0 | — | 5.85 | 1.83 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.07 | 12.07 | 51 | 41.2 | 7.45 | 1.65 | -9.11 | 24 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 104.28 | 4.28 | 36 | 52.8 | -1.24 | 0.02 | -20.87 | 26 |
| 4 | Gap and go | momentum | 103.56 | 3.56 | 284 | 33.1 | 13.06 | 3.83 | -4.07 | 229 |
| 5 | Three white soldiers · 1h | momentum | 102.68 | 2.68 | 35 | 25.7 | 6.94 | 2.11 | -4.14 | 22 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Daily: SMA 20/50 cross · AAPL | daily | 99.90 | -0.10 | 0 | — | -4.56 | -0.98 | -10.18 | 0 |
| 9 | Copy: Insider buying | copy | 99.64 | -0.36 | 85 | 44.7 | 1.37 | 0.40 | -13.58 | 68 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 99.13 | -0.87 | 0 | — | -0.05 | 0.14 | -11.91 | 1 |
| 11 | Hold SPY | benchmark | 96.55 | -3.45 | 0 | — | -6.63 | -1.42 | -11.08 | 1 |
| 12 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.23 | -1.81 | -3.80 | 1 |
| 13 | Agent (rotation) | meta | 94.86 | -5.14 | 353 | 32.6 | -8.84 | -1.49 | -12.84 | 235 |
| 14 | Day trade: Stocks in Play ORB | daytrade | 92.76 | -7.24 | 225 | 32.4 | -3.79 | -2.28 | -7.39 | 49 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 92.76 | -7.24 | 57 | 24.6 | -13.29 | -1.83 | -27.00 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.53 | -7.47 | 0 | — | -8.27 | -1.54 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.23 | -11.77 | 34 | 17.6 | -9.18 | -7.35 | -10.02 | 17 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -6.57 | -1.75 | -11.12 | 1 |
| 19 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -9.41 | -6.19 | -10.56 | 24 |
| 20 | Opening range 30m | breakout | 85.65 | -14.35 | 619 | 35.2 | -4.51 | -1.29 | -10.11 | 501 |
| 21 | Squeeze breakout · 1h | breakout | 83.31 | -16.69 | 101 | 19.8 | -11.69 | -3.62 | -15.53 | 65 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -14.90 | -0.83 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -8.11 | -2.31 | -11.73 | 90 |
| 24 | Daily: Bullish score | daily | 78.14 | -21.86 | 27 | 22.2 | -14.26 | -3.63 | -15.74 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.93 | -23.07 | 3 | 0.0 | -9.56 | -0.82 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 75.29 | -24.71 | 288 | 28.8 | -24.69 | -4.30 | -33.29 | 201 |
| 27 | Opening range 15m | breakout | 75.23 | -24.77 | 810 | 32.7 | -15.15 | -4.10 | -18.79 | 661 |
| 28 | Agent | meta | 74.62 | -25.38 | 350 | 39.1 | -20.26 | -4.33 | -23.45 | 212 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.64 | -3.80 | -24.36 | 136 |
| 30 | Volume breakout · 1h | breakout | 73.57 | -26.43 | 240 | 34.2 | -17.38 | -7.77 | -18.50 | 65 |
| 31 | Connors RSI(2) · 1h | reversion | 71.86 | -28.14 | 294 | 39.5 | -14.08 | -6.95 | -14.08 | 70 |
| 32 | Keltner breakout · 1h | breakout | 70.80 | -29.20 | 183 | 24.6 | -25.52 | -5.51 | -29.36 | 151 |
| 33 | ADX DI cross · 1h | trend | 68.88 | -31.12 | 345 | 20.3 | -38.16 | -6.24 | -42.34 | 304 |
| 34 | Donchian 55/20 · 1h | breakout | 68.54 | -31.45 | 121 | 13.2 | -30.90 | -8.01 | -32.45 | 87 |
| 35 | Ichimoku · 1h | trend | 67.64 | -32.36 | 145 | 14.5 | -26.01 | -7.13 | -26.13 | 91 |
| 36 | Bollinger breakout · 1h | breakout | 66.29 | -33.71 | 266 | 24.8 | -31.39 | -6.40 | -36.79 | 203 |
| 37 | MACD zero-line · 1h | trend | 65.84 | -34.16 | 246 | 21.5 | -25.44 | -5.08 | -30.35 | 179 |
| 38 | Supertrend · 1h | trend | 65.57 | -34.43 | 275 | 21.5 | -32.05 | -5.12 | -37.86 | 211 |
| 39 | Daily: Momentum burst | daily | 65.45 | -34.55 | 41 | 14.6 | -34.59 | -4.53 | -38.38 | 31 |
| 40 | Max aggression: 1-day momentum | meta | 65.40 | -34.60 | 45 | 28.9 | -48.15 | -2.20 | -61.17 | 35 |
| 41 | RSI momentum · 1h | momentum | 64.33 | -35.67 | 252 | 16.7 | -37.00 | -6.89 | -41.38 | 188 |
| 42 | Donchian 20/10 · 1h | breakout | 64.02 | -35.98 | 237 | 19.4 | -32.61 | -5.74 | -37.92 | 187 |
| 43 | Max aggression: 5-day momentum | meta | 62.54 | -37.46 | 36 | 33.3 | -58.88 | -2.48 | -70.02 | 24 |
| 44 | Stochastic reversion · 1h | reversion | 62.24 | -37.76 | 594 | 37.7 | -35.75 | -3.51 | -42.01 | 445 |
| 45 | EMA 20/50 cross · 1h | trend | 61.74 | -38.26 | 172 | 9.9 | -34.42 | -7.41 | -37.17 | 113 |
| 46 | Heikin-Ashi · 1h | trend | 59.92 | -40.08 | 735 | 24.5 | -40.43 | -6.20 | -44.90 | 618 |
| 47 | Hold BTC | benchmark | 58.78 | -41.22 | 7 | 14.3 | -44.13 | -4.90 | -51.56 | 1 |
| 48 | Triple EMA stack · 1h | trend | 58.20 | -41.80 | 226 | 13.7 | -38.03 | -7.68 | -40.15 | 157 |
| 49 | ROC + volume · 1h | momentum | 58.05 | -41.95 | 586 | 27.1 | -37.97 | -5.70 | -43.57 | 327 |
| 50 | OBV trend · 1h | momentum | 56.54 | -43.46 | 439 | 18.9 | -45.15 | -8.97 | -46.95 | 216 |
| 51 | EMA 9/21 cross · 1h | trend | 56.00 | -43.99 | 384 | 13.5 | -35.65 | -6.53 | -40.26 | 282 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.60 | -8.47 | -61.57 | 668 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.81 | -8.21 | -57.95 | 592 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.05 | -35.58 | -99.10 | 5480 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.05 | -25.80 | -84.17 | 1359 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.65 | -37.25 | -92.92 | 2263 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.42 | -24.36 | -89.99 | 1812 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.21 | -28.93 | -89.60 | 2130 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.63 | -23.11 | -84.22 | 1724 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.61 | -39.68 | -97.69 | 3286 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.88 | -39.86 | -95.94 | 3190 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.25 | -32.00 | -92.28 | 2123 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.64 | -27.74 | -79.34 | 1479 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.98 | -99.73 | 6141 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.98 | -7.29 | -55.10 | 512 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.74 | -28.59 | -92.14 | 2400 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.03 | -32.60 | -93.05 | 2905 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -58.45 | -99.77 | 5784 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.16 | -35.94 | -92.17 | 2109 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.92 | -21.03 | -52.28 | 646 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -82.37 | -23.06 | -82.71 | 1824 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -59.08 | -10.12 | -62.31 | 1156 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.66 | -46.09 | -96.66 | 3038 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -34.47 | -3.64 | -38.49 | 221 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -42.26 | -5.66 | -48.15 | 492 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.15 | -50.26 | -99.16 | 4982 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.72 | -20.58 | -70.10 | 1217 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.23 | -37.36 | -94.23 | 2623 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -36.67 | -3.96 | -42.59 | 436 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.88 | -3.74 | -45.17 | 268 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.46 | -28.91 | -82.59 | 1551 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.74 | -55.79 | -99.74 | 6267 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.57 | -28.26 | -92.69 | 2485 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.34 | -21.60 | -86.59 | 1958 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.59 | -28.50 | -91.67 | 2082 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.33 | -45.72 | -98.33 | 3954 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.42 | -39.69 | -90.62 | 2199 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.39 | -28.41 | -67.46 | 800 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -65.01 | -16.93 | -66.90 | 1089 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.33 | -16.23 | -86.73 | 1821 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -43.65 | -98.24 | 4315 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -96.76 | -99.92 | 7887 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.95 | -4.58 | -42.06 | 199 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.96 | -5.06 | -46.48 | 288 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-17T16:40 | Volume breakout · 1h | buy | UPRO | 5.23 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | SPY | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | QQQ | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | PLTR | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | MSFT | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | buy | GOOGL | 5.26 | — | entry |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | TQQQ | 3.95 | 0.05 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | TECL | 4.02 | 0.07 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | SOXL | 3.97 | 0.05 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | NVDA | 4.00 | 0.06 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | META | 3.90 | 0.02 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | LABU | 3.84 | -0.01 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | ETH-USD | 3.86 | -0.05 | rebalance down |
| 2026-12-17T16:40 | Volume breakout · 1h | sell | AMD | 3.99 | 0.06 | rebalance down |
| 2026-12-17T16:35 | Agent (aggressive) | sell | SQQQ | 38.69 | -0.94 | selected signal exited |
| 2026-12-17T16:35 | Agent | sell | SQQQ | 14.64 | -0.36 | selected signal exited |
| 2026-12-17T16:30 | Agent | sell | BITX | 14.95 | 0.01 | selected signal exited |
| 2026-12-17T16:30 | Stochastic reversion · 1h | sell | MSTR | 15.69 | 0.66 | exit signal |
| 2026-12-17T16:30 | Stochastic reversion · 1h | sell | COIN | 15.56 | 0.32 | exit signal |
| 2026-12-17T16:30 | Stochastic reversion · 1h | sell | BITX | 15.57 | 0.42 | exit signal |
| 2026-12-17T16:30 | Ichimoku · 1h | buy | TQQQ | 16.89 | — | entry signal |
| 2026-12-17T16:30 | Ichimoku · 1h | buy | SOXL | 16.94 | — | entry signal |
| 2026-12-17T16:30 | Ichimoku · 1h | buy | QQQ | 16.94 | — | entry signal |
| 2026-12-17T16:30 | MACD zero-line · 1h | buy | LABU | 3.46 | — | rebalance up |
| 2026-12-17T16:30 | MACD zero-line · 1h | sell | SOXL | 3.46 | 0.60 | rebalance down |
| 2026-12-17T16:30 | Triple EMA stack · 1h | buy | BTC-USD | 3.00 | — | entry |
| 2026-12-17T16:30 | Triple EMA stack · 1h | sell | ETH-USD | 3.00 | 0.06 | rebalance down |
| 2026-12-17T16:30 | EMA 20/50 cross · 1h | buy | SOXL | 1.44 | — | entry signal |
| 2026-12-17T16:25 | Agent | buy | BITX | 14.94 | — | following MFI reversion, Three white soldiers |
| 2026-12-17T16:25 | Opening range 30m | buy | TECL | 5.01 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | SOXL | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | PLTR | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | NVDA | 5.03 | — | entry signal |
| 2026-12-17T16:25 | Opening range 30m | buy | MSFT | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | GOOGL | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | AMD | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | buy | AAPL | 5.03 | — | entry |
| 2026-12-17T16:25 | Opening range 30m | sell | UPRO | 4.53 | 0.05 | rebalance down |
| 2026-12-17T16:25 | Opening range 30m | sell | TQQQ | 4.56 | 0.06 | rebalance down |
| 2026-12-17T16:25 | Opening range 30m | sell | TNA | 4.54 | 0.06 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-19 16:40:05.000152+00:00 -> 2026-12-17 16:50:05.000152+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

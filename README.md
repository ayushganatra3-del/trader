# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T19:25:05.000142+00:00 · 121912 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.21 (-24.79%)

Closed trades 397, win rate 40.1%, fees £9.57, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.09 | +0.03 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-30 | NNI 12%, KOD 12%, KNOP 12%, UTI 12%, BORR 12%, KYMR 12%, PRLD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-30)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 23.05 · VIX 16.82 · last follow-through day 2026-11-11

Best bullish scores: META 6.4, AMZN 6.0, TSLA 5.5, PLTR 5.2, QQQ 5.0, SPY 3.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 39279 decisions in 3465 calls, $0.4890 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T19:25 | 10 / 13 / 7 | cash |  |
| Breezy | 2026-12-31T19:25 | 0 / 24 / 6 | cash |  |
| Boozy | 2026-12-31T19:25 | 7 / 22 / 1 | BITX 70% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Ichimoku | TSLA | 2.23 | +0.95% | 5 |
| Z-score reversion | TSLA | 2.16 | +1.06% | 5 |
| Stochastic reversion · 1h | MSFT | 2.08 | +2.67% | 3 |
| Bollinger reversion | ETHU | 1.98 | +2.81% | 10 |
| RSI(14) reversion | ETHU | 1.94 | +3.33% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.46 | 21.46 | 0 | — | 6.94 | 2.42 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 115.49 | 15.49 | 54 | 42.6 | 14.43 | 3.14 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.12 | 6.12 | 42 | 54.8 | -0.88 | 0.08 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.89 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.20 | 3.21 | -3.76 | 193 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Insider buying | copy | 98.99 | -1.01 | 98 | 44.9 | 13.99 | 2.19 | -12.34 | 76 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 98.78 | -1.22 | 0 | — | 2.62 | 0.69 | -11.14 | 1 |
| 11 | Hold SPY | benchmark | 97.97 | -2.03 | 0 | — | -5.19 | -1.11 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Agent (rotation) | meta | 95.23 | -4.77 | 420 | 35.7 | 2.61 | 0.82 | -8.71 | 222 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 93.86 | -6.14 | 0 | — | -7.08 | -1.31 | -12.89 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.45 | -6.55 | 66 | 25.8 | -6.20 | -0.66 | -27.00 | 42 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.79 | -16.21 | 720 | 36.0 | -5.98 | -1.69 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.38 | -19.62 | 184 | 42.4 | -5.14 | -1.63 | -7.68 | 90 |
| 23 | Daily: Bullish score | daily | 79.68 | -20.32 | 28 | 21.4 | -11.10 | -2.94 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.84 | -21.16 | 171 | 21.1 | -13.42 | -4.94 | -14.27 | 61 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.74 | -23.26 | 3 | 0.0 | -9.26 | -0.90 | -23.39 | 1 |
| 26 | Agent | meta | 75.21 | -24.79 | 397 | 40.1 | -16.87 | -3.54 | -18.72 | 206 |
| 27 | Parabolic SAR · 1h | trend | 73.36 | -26.64 | 348 | 29.9 | -20.55 | -3.42 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.04 | -27.95 | 270 | 40.0 | -22.78 | -4.13 | -23.38 | 132 |
| 29 | Opening range 15m | breakout | 71.58 | -28.42 | 930 | 33.8 | -15.42 | -4.21 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -17.60 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.91 | -31.09 | 396 | 23.2 | -25.22 | -4.24 | -30.08 | 280 |
| 32 | Volume breakout · 1h | breakout | 68.17 | -31.83 | 294 | 33.7 | -17.74 | -6.22 | -19.06 | 61 |
| 33 | Keltner breakout · 1h | breakout | 67.90 | -32.10 | 244 | 28.7 | -25.93 | -5.74 | -27.28 | 159 |
| 34 | RSI momentum · 1h | momentum | 65.79 | -34.21 | 299 | 22.1 | -27.62 | -5.24 | -30.79 | 173 |
| 35 | Supertrend · 1h | trend | 64.96 | -35.04 | 329 | 27.1 | -23.01 | -3.98 | -26.55 | 187 |
| 36 | Bollinger breakout · 1h | breakout | 64.14 | -35.86 | 341 | 27.9 | -24.63 | -4.68 | -26.52 | 202 |
| 37 | Hold BTC | benchmark | 63.69 | -36.31 | 7 | 14.3 | -36.22 | -3.48 | -49.18 | 1 |
| 38 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.24 | -24.01 | 94 |
| 39 | Donchian 55/20 · 1h | breakout | 63.17 | -36.83 | 159 | 15.7 | -27.95 | -6.64 | -29.48 | 99 |
| 40 | Connors RSI(2) · 1h | reversion | 63.14 | -36.86 | 391 | 37.9 | -19.03 | -10.39 | -19.39 | 139 |
| 41 | MACD zero-line · 1h | trend | 61.76 | -38.24 | 291 | 25.8 | -22.29 | -4.79 | -24.08 | 160 |
| 42 | Max aggression: 1-day momentum | meta | 61.32 | -38.68 | 53 | 30.2 | -30.61 | -0.97 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 60.75 | -39.25 | 299 | 23.4 | -26.08 | -4.88 | -26.80 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 59.80 | -40.20 | 672 | 39.1 | -33.26 | -3.45 | -36.39 | 451 |
| 45 | EMA 20/50 cross · 1h | trend | 59.23 | -40.77 | 202 | 11.9 | -28.12 | -6.49 | -28.75 | 117 |
| 46 | Heikin-Ashi · 1h | trend | 58.51 | -41.49 | 849 | 26.7 | -38.42 | -6.01 | -38.80 | 593 |
| 47 | EMA 9/21 cross · 1h | trend | 56.59 | -43.41 | 443 | 17.8 | -24.45 | -4.53 | -28.34 | 245 |
| 48 | ROC + volume · 1h | momentum | 56.35 | -43.65 | 715 | 29.2 | -30.39 | -4.78 | -33.95 | 307 |
| 49 | Triple EMA stack · 1h | trend | 56.32 | -43.68 | 282 | 17.0 | -34.54 | -7.92 | -34.84 | 166 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.47 | -44.53 | 42 | 35.7 | -48.22 | -1.75 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 54.84 | -45.16 | 555 | 21.4 | -35.55 | -7.73 | -36.56 | 245 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.22 | -8.46 | -57.76 | 610 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -52.12 | -8.13 | -52.36 | 583 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.61 | -31.98 | -98.61 | 5255 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.88 | -25.44 | -83.01 | 1324 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.36 | -37.42 | -92.41 | 2229 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.24 | -22.90 | -88.30 | 1764 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.02 | -26.32 | -88.22 | 2128 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.97 | -23.21 | -82.97 | 1772 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.27 | -37.08 | -97.28 | 3198 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.58 | -37.28 | -95.59 | 3184 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.64 | -30.58 | -91.64 | 2252 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.23 | -28.26 | -79.32 | 1484 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.64 | -46.51 | -99.64 | 5963 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.11 | -5.28 | -44.58 | 467 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.89 | -26.00 | -90.05 | 2310 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.53 | -35.68 | -93.55 | 2970 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.84 | -99.68 | 5675 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.38 | -33.06 | -91.43 | 2081 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.97 | -23.41 | -53.97 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.51 | -24.04 | -83.52 | 1882 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.06 | -9.14 | -54.17 | 1106 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.48 | -42.29 | -95.49 | 2987 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -40.28 | -5.12 | -42.49 | 197 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.96 | -5.50 | -45.54 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.63 | -99.00 | 4848 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.22 | -19.46 | -68.30 | 1214 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.66 | -33.44 | -92.70 | 2583 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -32.93 | -3.57 | -39.51 | 407 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.02 | -4.73 | -44.10 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.79 | -25.14 | -80.45 | 1535 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.83 | -99.63 | 6066 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.54 | -92.63 | 2403 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.34 | -23.08 | -86.38 | 1934 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.22 | -27.95 | -91.24 | 2052 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.99 | -41.60 | -98.00 | 3848 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.74 | -35.89 | -89.91 | 2204 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.38 | -21.65 | -63.42 | 812 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.64 | -14.39 | -60.39 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.06 | -16.19 | -86.11 | 1864 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.96 | -42.75 | -97.96 | 4221 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.09 | -99.89 | 7686 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.23 | -5.50 | -39.49 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -30.44 | -4.23 | -35.58 | 222 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-31T18:35 | OBV trend · 1h | buy | BITX | 2.74 | — | rebalance up |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | ETH-USD | 2.15 | — | entry |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | DOGE-USD | 2.39 | — | entry |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | AMZN | 2.39 | — | entry signal |
| 2026-12-31T18:30 | Stochastic reversion · 1h | buy | AAPL | 2.39 | — | entry signal |
| 2026-12-31T18:30 | Stochastic reversion · 1h | sell | MSTR | 3.22 | 0.01 | rebalance down |
| 2026-12-31T18:30 | Stochastic reversion · 1h | sell | LABU | 3.05 | -0.04 | rebalance down |
| 2026-12-31T18:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.03 | -0.02 | rebalance down |
| 2026-12-31T18:30 | Connors RSI(2) · 1h | buy | META | 5.02 | — | entry signal |
| 2026-12-31T18:30 | Connors RSI(2) · 1h | sell | ETH-USD | 5.02 | -0.11 | rebalance down |
| 2026-12-31T18:30 | Bollinger breakout · 1h | sell | TSLA | 15.97 | -0.16 | exit signal |
| 2026-12-31T18:30 | ROC + volume · 1h | buy | ETHU | 14.05 | — | entry |
| 2026-12-31T18:30 | Trend pullback · 1h | sell | TSLA | 19.55 | -0.20 | exit signal |
| 2026-12-31T18:30 | Triple EMA stack · 1h | sell | TSLA | 13.98 | -0.14 | exit signal |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | TSLA | 3.41 | — | rebalance up |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | SPY | 3.37 | — | rebalance up |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | PLTR | 3.34 | — | rebalance up |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | BTC-USD | 3.39 | — | rebalance up |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | buy | AMZN | 3.35 | — | rebalance up |
| 2026-12-31T18:30 | EMA 20/50 cross · 1h | sell | QQQ | 9.84 | -0.03 | exit signal |
| 2026-12-31T18:15 | Volume breakout · 1h | sell | MSTR | 16.40 | -0.76 | stop-loss |
| 2026-12-31T18:15 | Keltner breakout · 1h | sell | MSTR | 16.63 | -0.72 | stop-loss |
| 2026-12-31T18:15 | Bollinger breakout · 1h | sell | MSTR | 15.86 | -0.69 | stop-loss |
| 2026-12-31T18:15 | Donchian 55/20 · 1h | sell | MSTR | 15.54 | -0.61 | stop-loss |
| 2026-12-31T18:15 | Donchian 20/10 · 1h | sell | MSTR | 14.97 | -0.48 | stop-loss |
| 2026-12-31T18:15 | OBV trend · 1h | buy | TSLA | 5.39 | — | rebalance up |
| 2026-12-31T18:15 | OBV trend · 1h | sell | MSTR | 13.46 | -0.46 | stop-loss |
| 2026-12-31T18:15 | RSI momentum · 1h | buy | ETHU | 3.32 | — | rebalance up |
| 2026-12-31T18:15 | RSI momentum · 1h | sell | MSTR | 10.77 | -0.44 | stop-loss |
| 2026-12-31T18:15 | ROC + volume · 1h | sell | MSTR | 13.90 | -0.57 | stop-loss |
| 2026-12-31T18:12 | Copy: Insider buying | buy | KYMR | 12.07 | — | entry |
| 2026-12-31T18:12 | Copy: Insider buying | sell | DMRA | 12.07 | -0.77 | target is flat |
| 2026-12-31T18:10 | VWAP reversion · 1h | sell | COIN | 18.05 | -0.03 | target is flat |
| 2026-12-31T18:00 | VWAP reversion · 1h | buy | XRP-USD | 18.06 | — | entry signal |
| 2026-12-31T18:00 | VWAP reversion · 1h | buy | SOL-USD | 18.06 | — | entry signal |
| 2026-12-31T18:00 | Connors RSI(2) · 1h | buy | BTC-USD | 3.16 | — | rebalance up |
| 2026-12-31T18:00 | Connors RSI(2) · 1h | sell | AMD | 3.16 | -0.05 | rebalance down |
| 2026-12-31T18:00 | Parabolic SAR · 1h | buy | MSTR | 3.69 | — | rebalance up |
| 2026-12-31T18:00 | Triple EMA stack · 1h | sell | BTC-USD | 14.09 | -0.26 | exit signal |
| 2026-12-31T18:00 | EMA 9/21 cross · 1h | buy | SQQQ | 4.47 | — | rebalance up |

## Data problems on the last tick

- LBTY: yfinance: $LBTY: possibly delisted; no timezone found; yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

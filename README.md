# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-31T18:55:05.000153+00:00 · 121882 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £75.20 (-24.80%)

Closed trades 397, win rate 40.1%, fees £9.57, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| MSFT | 15.08 | +0.02 |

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

Today: 36585 decisions in 3375 calls, $0.4576 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-31T18:55 | 2 / 19 / 9 | cash |  |
| Breezy | 2026-12-31T18:55 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-31T18:55 | 4 / 23 / 3 | COIN 59% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 121.43 | 21.43 | 0 | — | 7.90 | 2.64 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 116.01 | 16.01 | 54 | 42.6 | 15.69 | 3.37 | -4.02 | 16 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.60 | 6.60 | 42 | 54.8 | 4.78 | 0.85 | -20.87 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -0.69 | -0.21 | -10.18 | 0 |
| 5 | Gap and go | momentum | 102.28 | 2.28 | 319 | 36.1 | 11.47 | 3.30 | -3.76 | 196 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Three white soldiers · 1h | momentum | 99.90 | -0.10 | 40 | 27.5 | 5.17 | 1.32 | -4.17 | 20 |
| 9 | Copy: Insider buying | copy | 98.76 | -1.24 | 98 | 44.9 | 13.72 | 2.15 | -12.34 | 76 |
| 10 | Copy: Hedge-fund gurus (GURU) | copy | 98.55 | -1.45 | 0 | — | -2.75 | -0.39 | -11.14 | 1 |
| 11 | Hold SPY | benchmark | 97.88 | -2.12 | 0 | — | -4.69 | -0.97 | -10.45 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 95.98 | -4.02 | 263 | 34.2 | -6.19 | -5.74 | -6.43 | 41 |
| 13 | Agent (rotation) | meta | 95.38 | -4.62 | 420 | 35.7 | 2.57 | 0.81 | -8.90 | 220 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.87 | -6.13 | 66 | 25.8 | -5.77 | -0.60 | -27.00 | 42 |
| 16 | Copy: Congress Democrats (NANC) | copy | 93.86 | -6.14 | 0 | — | -7.08 | -1.31 | -12.89 | 1 |
| 17 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 18 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 86.67 | -13.33 | 37 | 16.2 | -5.76 | -5.62 | -6.08 | 13 |
| 19 | Opening range 30m | breakout | 83.88 | -16.12 | 720 | 36.0 | -5.81 | -1.63 | -11.06 | 458 |
| 20 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 21 | Squeeze breakout · 1h | breakout | 82.66 | -17.34 | 125 | 24.8 | -8.06 | -2.11 | -11.85 | 68 |
| 22 | Agent (aggressive) | meta | 80.38 | -19.62 | 184 | 42.4 | -5.14 | -1.63 | -7.68 | 90 |
| 23 | Daily: Bullish score | daily | 79.48 | -20.52 | 28 | 21.4 | -11.18 | -2.99 | -13.60 | 16 |
| 24 | Trend pullback · 1h | trend | 78.79 | -21.21 | 171 | 21.1 | -13.48 | -4.96 | -14.27 | 61 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 76.59 | -23.41 | 3 | 0.0 | -9.20 | -0.89 | -23.39 | 1 |
| 26 | Agent | meta | 75.20 | -24.80 | 397 | 40.1 | -16.88 | -3.54 | -18.72 | 206 |
| 27 | Parabolic SAR · 1h | trend | 73.35 | -26.65 | 348 | 29.9 | -20.55 | -3.42 | -26.56 | 199 |
| 28 | VWAP reversion · 1h | reversion | 72.05 | -27.95 | 270 | 40.0 | -21.59 | -3.87 | -22.60 | 131 |
| 29 | Opening range 15m | breakout | 71.66 | -28.34 | 930 | 33.8 | -15.17 | -4.14 | -16.40 | 603 |
| 30 | Daily: Momentum burst | daily | 69.41 | -30.59 | 54 | 33.3 | -15.97 | -2.86 | -27.14 | 31 |
| 31 | ADX DI cross · 1h | trend | 68.94 | -31.06 | 396 | 23.2 | -25.36 | -4.26 | -30.08 | 281 |
| 32 | Volume breakout · 1h | breakout | 68.25 | -31.75 | 294 | 33.7 | -17.65 | -6.19 | -19.03 | 61 |
| 33 | Keltner breakout · 1h | breakout | 67.96 | -32.04 | 244 | 28.7 | -26.18 | -5.79 | -27.36 | 160 |
| 34 | RSI momentum · 1h | momentum | 65.71 | -34.29 | 299 | 22.1 | -27.68 | -5.25 | -30.75 | 173 |
| 35 | Supertrend · 1h | trend | 64.94 | -35.06 | 329 | 27.1 | -23.09 | -3.99 | -26.60 | 186 |
| 36 | Bollinger breakout · 1h | breakout | 64.21 | -35.80 | 341 | 27.9 | -24.59 | -4.68 | -26.57 | 202 |
| 37 | Ichimoku · 1h | trend | 63.67 | -36.33 | 177 | 16.9 | -18.25 | -4.24 | -24.01 | 94 |
| 38 | Hold BTC | benchmark | 63.61 | -36.40 | 7 | 14.3 | -36.20 | -3.49 | -49.18 | 1 |
| 39 | Donchian 55/20 · 1h | breakout | 63.11 | -36.89 | 159 | 15.7 | -28.01 | -6.64 | -29.48 | 99 |
| 40 | Connors RSI(2) · 1h | reversion | 63.02 | -36.98 | 391 | 37.9 | -19.17 | -10.37 | -19.39 | 139 |
| 41 | MACD zero-line · 1h | trend | 61.84 | -38.16 | 291 | 25.8 | -22.26 | -4.78 | -24.08 | 160 |
| 42 | Max aggression: 1-day momentum | meta | 61.09 | -38.91 | 53 | 30.2 | -30.87 | -0.98 | -55.29 | 36 |
| 43 | Donchian 20/10 · 1h | breakout | 60.77 | -39.23 | 299 | 23.4 | -26.07 | -4.88 | -26.82 | 185 |
| 44 | Stochastic reversion · 1h | reversion | 59.68 | -40.32 | 672 | 39.1 | -33.25 | -3.45 | -36.33 | 450 |
| 45 | EMA 20/50 cross · 1h | trend | 59.09 | -40.91 | 202 | 11.9 | -27.61 | -6.31 | -28.80 | 115 |
| 46 | Heikin-Ashi · 1h | trend | 58.58 | -41.42 | 849 | 26.7 | -38.40 | -6.00 | -38.85 | 593 |
| 47 | EMA 9/21 cross · 1h | trend | 56.62 | -43.38 | 443 | 17.8 | -23.81 | -4.39 | -28.40 | 242 |
| 48 | ROC + volume · 1h | momentum | 56.25 | -43.75 | 715 | 29.2 | -30.57 | -4.80 | -33.95 | 307 |
| 49 | Triple EMA stack · 1h | trend | 56.23 | -43.77 | 282 | 17.0 | -34.33 | -7.87 | -34.81 | 166 |
| 50 | Max aggression: 5-day momentum ⏸ | meta | 55.47 | -44.53 | 42 | 35.7 | -48.42 | -1.76 | -58.72 | 24 |
| 51 | OBV trend · 1h | momentum | 54.68 | -45.32 | 555 | 21.4 | -35.75 | -7.75 | -36.68 | 246 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.17 | -8.47 | -57.70 | 607 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -51.92 | -8.03 | -52.07 | 581 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.60 | -31.98 | -98.61 | 5250 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.74 | -25.38 | -82.85 | 1327 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.35 | -37.44 | -92.43 | 2228 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -88.32 | -22.94 | -88.36 | 1760 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -87.99 | -26.27 | -88.23 | 2126 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.94 | -23.21 | -82.94 | 1776 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.29 | -37.08 | -97.29 | 3191 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.57 | -37.32 | -95.58 | 3183 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.69 | -30.85 | -91.69 | 2251 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -79.27 | -28.26 | -79.35 | 1485 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.63 | -46.53 | -99.63 | 5948 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -39.30 | -5.31 | -44.57 | 469 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -89.99 | -26.01 | -90.14 | 2318 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.53 | -35.68 | -93.55 | 2973 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.68 | -50.81 | -99.68 | 5669 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.32 | -33.13 | -91.38 | 2071 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.97 | -23.41 | -53.97 | 643 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.64 | -24.06 | -83.65 | 1880 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -54.20 | -9.18 | -54.37 | 1106 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -95.48 | -42.34 | -95.48 | 2987 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -44.01 | -5.60 | -45.99 | 194 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -41.96 | -5.50 | -45.54 | 461 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.00 | -47.60 | -99.00 | 4848 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.37 | -19.50 | -68.42 | 1216 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -92.75 | -33.42 | -92.79 | 2583 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -33.38 | -3.63 | -39.68 | 406 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -40.14 | -4.75 | -44.10 | 230 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -79.77 | -25.13 | -80.44 | 1539 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.63 | -47.81 | -99.63 | 6066 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.61 | -28.54 | -92.62 | 2405 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.33 | -23.08 | -86.36 | 1924 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.24 | -27.98 | -91.24 | 2058 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -97.99 | -41.59 | -98.00 | 3846 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -89.81 | -35.95 | -89.97 | 2203 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -63.40 | -21.63 | -63.40 | 808 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -59.51 | -14.33 | -60.31 | 1055 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.07 | -16.20 | -86.11 | 1858 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -97.97 | -42.70 | -97.97 | 4222 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.89 | -101.08 | -99.89 | 7687 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -36.24 | -5.50 | -39.50 | 186 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -30.61 | -4.25 | -35.58 | 222 |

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

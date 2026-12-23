# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-23T20:50:05.000175+00:00 · 110590 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £76.79 (-23.21%)

Closed trades 371, win rate 40.4%, fees £9.14, max drawdown -26.28%.

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-23 | NNI 12%, KOD 12%, KNOP 12%, FLG 12%, RBCAA 12%, PROK 12%, HOOD 12%, TEAM 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-21)

**Correction** since 2026-11-13 · level correction · 3 distribution days in 25 sessions · timing exposure 0% · VXN 22.70 · VIX 17.00 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.6, AMZN 6.3, META 5.9, QQQ 5.5, AMD 5.0, TSLA 4.9

### AI bees (Jev: typesafe/jev-1.13)

Today: 46389 decisions in 3717 calls, $0.5712 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-23T20:50 | 5 / 11 / 14 | cash |  |
| Breezy | 2026-12-23T20:50 | 0 / 26 / 4 | cash |  |
| Boozy | 2026-12-23T20:50 | 6 / 19 / 5 | COIN 79% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| CCI reversion | SOXL | 3.16 | +16.17% | 12 |
| Z-score reversion | ETHU | 2.43 | +5.82% | 6 |
| CCI reversion | AMZN | 2.38 | +1.99% | 9 |
| RSI(14) reversion | BITX | 2.25 | +7.92% | 4 |
| RSI(14) reversion | ETHU | 2.25 | +6.09% | 4 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 120.77 | 20.77 | 0 | — | 7.57 | 2.48 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 113.47 | 13.47 | 54 | 42.6 | 8.72 | 1.91 | -9.11 | 22 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 106.28 | 6.28 | 39 | 53.8 | 2.06 | 0.49 | -20.87 | 27 |
| 4 | Copy: Insider buying | copy | 103.46 | 3.46 | 91 | 45.1 | 17.60 | 2.39 | -13.58 | 69 |
| 5 | Daily: SMA 20/50 cross · AAPL | daily | 103.16 | 3.16 | 1 | 100.0 | -3.07 | -0.61 | -10.18 | 0 |
| 6 | Gap and go | momentum | 102.99 | 2.99 | 312 | 35.9 | 12.44 | 3.56 | -4.07 | 216 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 101.70 | 1.70 | 0 | — | 1.36 | 0.41 | -11.91 | 1 |
| 8 | Three white soldiers · 1h | momentum | 100.54 | 0.54 | 39 | 28.2 | 4.86 | 1.25 | -3.51 | 22 |
| 9 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 10 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 11 | Hold SPY | benchmark | 99.10 | -0.90 | 0 | — | -3.56 | -0.71 | -10.89 | 1 |
| 12 | Day trade: Stocks in Play ORB | daytrade | 96.64 | -3.36 | 247 | 35.2 | -5.52 | -4.72 | -7.14 | 36 |
| 13 | Agent (rotation) | meta | 95.86 | -4.14 | 398 | 35.9 | -1.95 | -0.41 | -9.40 | 248 |
| 14 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.40 | -2.59 | -3.80 | 1 |
| 15 | Copy: Congress Democrats (NANC) | copy | 95.06 | -4.94 | 0 | — | -5.39 | -0.93 | -14.03 | 1 |
| 16 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 94.76 | -5.24 | 61 | 26.2 | -9.27 | -1.12 | -27.00 | 43 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.43 | -12.57 | 36 | 16.7 | -7.75 | -6.89 | -7.82 | 16 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.09 | -2.55 | -11.12 | 1 |
| 19 | Squeeze breakout · 1h | breakout | 85.55 | -14.45 | 110 | 24.5 | -5.95 | -1.62 | -12.87 | 58 |
| 20 | Opening range 30m | breakout | 84.30 | -15.70 | 671 | 35.9 | -7.72 | -2.17 | -10.29 | 505 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -13.21 | -0.88 | -26.65 | 3 |
| 22 | Agent (aggressive) | meta | 81.79 | -18.21 | 174 | 42.0 | -8.93 | -2.11 | -14.62 | 89 |
| 23 | Daily: Bullish score | daily | 80.54 | -19.46 | 28 | 21.4 | -10.12 | -2.54 | -15.17 | 18 |
| 24 | Copy: Cathie Wood (ARKK) | copy | 79.50 | -20.50 | 3 | 0.0 | -6.09 | -0.45 | -27.46 | 1 |
| 25 | Trend pullback · 1h | trend | 79.45 | -20.55 | 154 | 20.1 | -13.71 | -5.32 | -14.50 | 44 |
| 26 | Agent | meta | 76.79 | -23.21 | 371 | 40.4 | -17.75 | -3.69 | -22.73 | 199 |
| 27 | Parabolic SAR · 1h | trend | 74.74 | -25.26 | 305 | 29.5 | -29.65 | -5.18 | -34.88 | 201 |
| 28 | Opening range 15m | breakout | 73.64 | -26.36 | 870 | 33.8 | -16.56 | -4.44 | -18.78 | 647 |
| 29 | VWAP reversion · 1h | reversion | 73.00 | -27.00 | 245 | 40.0 | -21.76 | -3.84 | -22.84 | 127 |
| 30 | Volume breakout · 1h | breakout | 71.58 | -28.42 | 279 | 35.1 | -16.63 | -6.49 | -16.69 | 60 |
| 31 | Keltner breakout · 1h | breakout | 71.11 | -28.89 | 212 | 28.8 | -24.49 | -5.45 | -28.77 | 148 |
| 32 | ADX DI cross · 1h | trend | 70.13 | -29.87 | 372 | 21.8 | -31.31 | -4.83 | -36.22 | 302 |
| 33 | Connors RSI(2) · 1h | reversion | 69.47 | -30.53 | 333 | 40.5 | -14.15 | -6.73 | -15.37 | 96 |
| 34 | Ichimoku · 1h | trend | 68.40 | -31.60 | 150 | 16.0 | -22.39 | -5.39 | -23.71 | 96 |
| 35 | Bollinger breakout · 1h | breakout | 68.00 | -32.00 | 296 | 29.1 | -28.63 | -5.51 | -35.74 | 191 |
| 36 | Donchian 55/20 · 1h | breakout | 67.78 | -32.22 | 133 | 13.5 | -27.20 | -6.59 | -28.55 | 91 |
| 37 | Daily: Momentum burst | daily | 67.56 | -32.44 | 41 | 14.6 | -31.43 | -3.95 | -37.58 | 34 |
| 38 | Supertrend · 1h | trend | 65.92 | -34.08 | 298 | 24.8 | -29.43 | -4.71 | -33.75 | 201 |
| 39 | MACD zero-line · 1h | trend | 65.23 | -34.77 | 276 | 27.2 | -23.78 | -4.65 | -28.23 | 174 |
| 40 | RSI momentum · 1h | momentum | 64.85 | -35.15 | 270 | 18.9 | -30.19 | -5.62 | -35.58 | 186 |
| 41 | Donchian 20/10 · 1h | breakout | 64.52 | -35.48 | 259 | 23.6 | -32.12 | -5.53 | -37.29 | 176 |
| 42 | Max aggression: 1-day momentum | meta | 63.06 | -36.94 | 48 | 29.2 | -23.56 | -0.51 | -55.29 | 34 |
| 43 | Stochastic reversion · 1h | reversion | 62.73 | -37.27 | 622 | 38.7 | -35.41 | -3.44 | -41.55 | 436 |
| 44 | EMA 20/50 cross · 1h | trend | 61.39 | -38.61 | 185 | 10.8 | -25.19 | -5.23 | -27.76 | 118 |
| 45 | Hold BTC | benchmark | 60.74 | -39.26 | 7 | 14.3 | -42.24 | -4.40 | -49.83 | 1 |
| 46 | Heikin-Ashi · 1h | trend | 60.06 | -39.94 | 790 | 25.9 | -36.09 | -5.35 | -39.48 | 613 |
| 47 | ROC + volume · 1h | momentum | 58.84 | -41.16 | 639 | 29.4 | -33.47 | -5.18 | -40.62 | 317 |
| 48 | Max aggression: 5-day momentum | meta | 58.01 | -41.99 | 38 | 34.2 | -58.08 | -2.25 | -67.77 | 24 |
| 49 | Triple EMA stack · 1h | trend | 57.58 | -42.42 | 251 | 15.1 | -28.14 | -5.56 | -30.71 | 160 |
| 50 | EMA 9/21 cross · 1h | trend | 56.51 | -43.49 | 407 | 15.2 | -29.40 | -5.05 | -34.78 | 275 |
| 51 | OBV trend · 1h | momentum | 55.34 | -44.66 | 478 | 20.1 | -39.64 | -8.20 | -40.84 | 227 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -55.36 | -7.78 | -59.56 | 628 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.61 | -8.80 | -58.27 | 594 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.94 | -34.32 | -98.95 | 5397 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.45 | -25.94 | -83.64 | 1350 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.18 | -36.43 | -92.33 | 2258 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.08 | -24.06 | -89.35 | 1800 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -88.31 | -27.36 | -88.51 | 2140 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -82.36 | -22.54 | -82.65 | 1738 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.43 | -37.34 | -97.46 | 3262 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.56 | -38.83 | -95.62 | 3221 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -91.46 | -30.35 | -91.50 | 2198 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -76.49 | -25.86 | -77.08 | 1478 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.71 | -51.42 | -99.71 | 6034 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -48.13 | -6.61 | -54.04 | 481 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -90.50 | -26.85 | -90.67 | 2370 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.19 | -32.89 | -93.19 | 2935 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.74 | -53.03 | -99.74 | 5756 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -91.84 | -33.11 | -92.03 | 2098 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -53.77 | -23.15 | -53.81 | 668 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.66 | -23.90 | -84.25 | 1884 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.96 | -9.90 | -60.10 | 1137 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.00 | -42.80 | -96.06 | 3080 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -42.96 | -5.40 | -44.52 | 204 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -43.64 | -5.76 | -49.90 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -51.79 | -99.17 | 4909 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -68.00 | -18.90 | -68.53 | 1232 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -93.22 | -33.99 | -93.38 | 2631 |
| 80 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.58 | -3.79 | -42.49 | 247 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -38.07 | -4.14 | -42.17 | 420 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -81.27 | -26.53 | -82.19 | 1576 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.72 | -56.18 | -99.72 | 6170 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.47 | -28.28 | -92.51 | 2421 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.38 | -22.62 | -86.43 | 1910 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.43 | -28.31 | -91.54 | 2067 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -46.32 | -98.36 | 3907 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.50 | -40.71 | -90.55 | 2229 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -65.15 | -23.44 | -66.05 | 821 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -63.17 | -16.14 | -64.42 | 1093 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.62 | -16.74 | -86.75 | 1795 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.24 | -44.89 | -98.24 | 4247 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.90 | -99.15 | -99.90 | 7841 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -33.19 | -4.37 | -42.06 | 190 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -35.68 | -4.44 | -44.18 | 242 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-23T20:40 | Day trade: Stocks in Play ORB | sell | LABU | 24.02 | -0.19 | target is flat |
| 2026-12-23T20:30 | Stochastic reversion · 1h | buy | SQQQ | 5.22 | — | entry signal |
| 2026-12-23T20:30 | OBV trend · 1h | buy | AMD | 2.51 | — | entry signal |
| 2026-12-23T20:30 | OBV trend · 1h | sell | AAPL | 3.00 | 0.00 | rebalance down |
| 2026-12-23T20:30 | RSI momentum · 1h | buy | NVDA | 2.54 | — | entry signal |
| 2026-12-23T20:30 | ROC + volume · 1h | buy | NVDA | 8.96 | — | entry signal |
| 2026-12-23T20:30 | ROC + volume · 1h | buy | AMD | 11.75 | — | entry signal |
| 2026-12-23T20:30 | ROC + volume · 1h | sell | ETHU | 2.96 | 0.10 | rebalance down |
| 2026-12-23T20:30 | ROC + volume · 1h | sell | BITX | 3.19 | 0.11 | rebalance down |
| 2026-12-23T20:30 | ROC + volume · 1h | sell | AAPL | 14.55 | 0.11 | exit signal |
| 2026-12-23T20:30 | ADX DI cross · 1h | buy | AMD | 3.55 | — | entry signal |
| 2026-12-23T20:30 | ADX DI cross · 1h | sell | UPRO | 3.55 | 0.20 | rebalance down |
| 2026-12-23T20:00 | VWAP reversion · 1h | sell | BTC-USD | 18.16 | 0.03 | exit signal |
| 2026-12-23T19:30 | EMA 9/21 cross · 1h | buy | TECL | 1.82 | — | entry signal |
| 2026-12-23T19:25 | Day trade: Stocks in Play ORB | buy | QQQ | 24.22 | — | entry |
| 2026-12-23T19:25 | Day trade: Stocks in Play ORB | sell | TECL | 24.18 | -0.03 | target is flat |
| 2026-12-23T19:10 | Day trade: Stocks in Play ORB | buy | LABU | 24.21 | — | entry |
| 2026-12-23T19:00 | Stochastic reversion · 1h | buy | MSFT | 5.68 | — | entry |
| 2026-12-23T19:00 | Stochastic reversion · 1h | sell | XRP-USD | 5.19 | 0.08 | exit signal |
| 2026-12-23T19:00 | Stochastic reversion · 1h | sell | SOL-USD | 6.20 | 0.02 | exit signal |
| 2026-12-23T19:00 | OBV trend · 1h | buy | DOGE-USD | 2.76 | — | entry signal |
| 2026-12-23T19:00 | OBV trend · 1h | sell | TQQQ | 2.79 | 0.03 | rebalance down |
| 2026-12-23T18:55 | Day trade: Stocks in Play ORB | buy | TECL | 24.21 | — | entry |
| 2026-12-23T18:55 | Day trade: Stocks in Play ORB | sell | QQQ | 24.24 | 0.04 | target is flat |
| 2026-12-23T18:32 | Copy: Insider buying | buy | KOD | 5.68 | — | rebalance up |
| 2026-12-23T18:32 | Copy: Insider buying | sell | JUSH | 11.14 | -1.64 | target is flat |
| 2026-12-23T18:30 | Stochastic reversion · 1h | buy | LABU | 4.80 | — | entry |
| 2026-12-23T18:30 | Stochastic reversion · 1h | sell | COIN | 5.31 | 0.22 | exit signal |
| 2026-12-23T18:30 | RSI momentum · 1h | buy | COIN | 3.59 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | XRP-USD | 4.25 | — | entry |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | UPRO | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | TSLA | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | TECL | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | SOXL | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | NVDA | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | MSFT | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | buy | ETHU | 4.27 | — | entry signal |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | TQQQ | 5.73 | 0.04 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | SPY | 5.67 | 0.01 | rebalance down |
| 2026-12-23T18:30 | Heikin-Ashi · 1h | sell | QQQ | 5.68 | 0.01 | rebalance down |

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T20:50:05.000138+00:00 · 92058 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.51 (-25.49%)

Closed trades 327, win rate 38.2%, fees £8.32, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| AMZN | 14.87 | -0.00 |
| PLTR | 29.78 | -0.13 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | Refresh failed: OpenInsider unreachable: GET https://openinsider.com/screener: <urlopen error [Errno 111] Connection refused> | GET http://openinsider.com/screener: timed out |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 46476 decisions in 3690 calls, $0.5734 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T20:50 | 3 / 8 / 20 | TSLA 15% |  |
| Breezy | 2026-12-10T20:50 | 0 / 25 / 6 | cash |  |
| Boozy | 2026-12-10T20:50 | 5 / 20 / 6 | COIN 71% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| Bollinger reversion | SQQQ | 2.33 | +5.13% | 14 |
| Stochastic reversion | AMZN | 2.27 | +1.11% | 13 |
| Stochastic reversion | LABU | 2.24 | +11.27% | 13 |
| Z-score reversion | PLTR | 2.24 | +2.24% | 5 |
| Stochastic reversion | PLTR | 2.10 | +3.94% | 15 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.80 | 14.80 | 0 | — | 9.21 | 3.06 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.72 | 1.83 | -14.37 | 27 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 108.89 | 8.89 | 47 | 40.4 | 3.09 | 0.70 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.58 | 2.58 | 0 | — | -0.09 | 0.10 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.71 | 1.71 | 266 | 32.3 | 10.03 | 3.19 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.84 | -1.16 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.53 | -4.43 | -5.73 | 1 |
| 11 | Copy: Insider buying | copy | 94.89 | -5.11 | 77 | 48.1 | 1.42 | 0.41 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 94.03 | -5.97 | 0 | — | -9.39 | -2.33 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -6.77 | -7.83 | -7.17 | 44 |
| 14 | Agent (rotation) | meta | 91.04 | -8.96 | 325 | 32.9 | -2.59 | -0.62 | -8.79 | 250 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.62 | -10.38 | 0 | — | -13.61 | -2.79 | -16.07 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.89 | -12.11 | 32 | 15.6 | -10.93 | -7.85 | -11.58 | 20 |
| 18 | Trend pullback · 1h | trend | 87.45 | -12.55 | 130 | 22.3 | -6.07 | -5.92 | -7.44 | 20 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -15.85 | -4.39 | -16.43 | 1 |
| 20 | Opening range 30m | breakout | 86.77 | -13.23 | 577 | 35.0 | -1.83 | -0.43 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -15.30 | -4.98 | -15.90 | 60 |
| 23 | Daily: Bullish score | daily | 80.17 | -19.83 | 26 | 23.1 | -17.42 | -4.44 | -18.07 | 18 |
| 24 | Agent (aggressive) | meta | 79.85 | -20.15 | 149 | 39.6 | -5.24 | -1.42 | -11.99 | 96 |
| 25 | Opening range 15m | breakout | 76.80 | -23.20 | 755 | 32.8 | -13.45 | -3.55 | -17.13 | 648 |
| 26 | VWAP reversion · 1h | reversion | 75.86 | -24.14 | 214 | 40.2 | -23.02 | -4.06 | -24.93 | 158 |
| 27 | Agent | meta | 74.51 | -25.49 | 327 | 38.2 | -21.49 | -4.59 | -23.45 | 224 |
| 28 | Connors RSI(2) · 1h | reversion | 73.07 | -26.93 | 278 | 39.6 | -16.85 | -6.83 | -18.07 | 73 |
| 29 | Parabolic SAR · 1h | trend | 72.28 | -27.71 | 273 | 30.0 | -27.10 | -5.73 | -27.37 | 189 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 31 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -58.80 | -2.79 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 71.03 | -28.97 | 3 | 0.0 | -21.75 | -2.50 | -29.13 | 1 |
| 33 | Keltner breakout · 1h | breakout | 69.04 | -30.96 | 178 | 24.7 | -30.91 | -7.12 | -31.02 | 145 |
| 34 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.71 | -6.73 | -27.79 | 95 |
| 35 | Donchian 55/20 · 1h | breakout | 68.90 | -31.10 | 115 | 13.0 | -32.00 | -7.98 | -32.26 | 79 |
| 36 | ADX DI cross · 1h | trend | 67.56 | -32.44 | 330 | 21.2 | -42.14 | -7.28 | -42.24 | 308 |
| 37 | Daily: Momentum burst | daily | 66.52 | -33.48 | 36 | 16.7 | -35.59 | -4.82 | -36.22 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -61.04 | -3.86 | -62.43 | 35 |
| 39 | Supertrend · 1h | trend | 64.85 | -35.15 | 264 | 22.0 | -40.19 | -6.81 | -40.39 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 62.21 | -37.79 | 258 | 24.8 | -36.51 | -8.97 | -36.62 | 194 |
| 41 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -32.76 | -7.59 | -32.76 | 189 |
| 42 | RSI momentum · 1h | momentum | 61.41 | -38.59 | 243 | 16.9 | -40.66 | -8.21 | -41.62 | 186 |
| 43 | Donchian 20/10 · 1h | breakout | 60.70 | -39.30 | 227 | 19.4 | -38.27 | -7.46 | -39.07 | 180 |
| 44 | Hold BTC | benchmark | 60.58 | -39.42 | 6 | 0.0 | -42.71 | -4.82 | -51.56 | 1 |
| 45 | Stochastic reversion · 1h | reversion | 60.54 | -39.46 | 516 | 37.2 | -38.67 | -3.97 | -40.32 | 443 |
| 46 | EMA 20/50 cross · 1h | trend | 59.48 | -40.52 | 166 | 9.0 | -37.54 | -9.66 | -37.63 | 116 |
| 47 | Heikin-Ashi · 1h | trend | 59.45 | -40.55 | 687 | 25.2 | -42.10 | -7.19 | -43.50 | 598 |
| 48 | OBV trend · 1h | momentum | 57.73 | -42.27 | 412 | 19.2 | -41.20 | -9.30 | -41.86 | 203 |
| 49 | ROC + volume · 1h | momentum | 57.20 | -42.80 | 557 | 27.1 | -39.19 | -7.00 | -39.61 | 309 |
| 50 | Triple EMA stack · 1h | trend | 57.16 | -42.84 | 216 | 14.4 | -40.54 | -9.38 | -40.96 | 150 |
| 51 | EMA 9/21 cross · 1h | trend | 56.30 | -43.70 | 367 | 13.9 | -40.43 | -8.18 | -40.52 | 288 |
| 52 | MACD cross · 1h | trend | 53.17 | -46.83 | 591 | 22.5 | -53.42 | -8.33 | -55.27 | 492 |
| 53 | MFI reversion · 1h | reversion | 52.69 | -47.31 | 655 | 32.5 | -38.77 | -5.39 | -43.41 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -59.53 | -9.55 | -59.66 | 664 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.75 | -9.17 | -57.80 | 578 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.00 | -37.46 | -99.00 | 5329 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.89 | -29.79 | -83.99 | 1377 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.40 | -41.61 | -93.44 | 2309 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.62 | -26.24 | -90.66 | 1844 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.66 | -30.16 | -89.71 | 2158 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.51 | -25.80 | -85.52 | 1771 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.90 | -42.83 | -97.90 | 3333 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.99 | -42.76 | -95.99 | 3188 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.48 | -32.96 | -92.60 | 2149 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.66 | -29.12 | -78.84 | 1484 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.18 | -99.74 | 6260 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.87 | -32.37 | -92.87 | 2434 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.64 | -35.28 | -93.67 | 2978 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.34 | -99.78 | 5887 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.49 | -37.12 | -92.49 | 2132 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.10 | -18.52 | -50.10 | 649 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.55 | -22.71 | -81.66 | 1734 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.46 | -11.13 | -58.98 | 1119 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.32 | -96.71 | 3040 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -28.03 | -3.51 | -35.80 | 197 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -48.04 | -7.14 | -50.83 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -55.10 | -99.20 | 5098 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.48 | -21.63 | -70.49 | 1199 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.22 | -37.95 | -94.22 | 2625 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.93 | -4.68 | -47.98 | 261 |
| 82 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -41.99 | -4.86 | -44.00 | 436 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.65 | -28.81 | -82.72 | 1563 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.76 | -99.75 | 6409 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.97 | -29.67 | -93.00 | 2510 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.18 | -21.66 | -86.22 | 2027 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.96 | -28.62 | -91.98 | 2117 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.38 | -48.08 | -98.38 | 4017 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.70 | -42.41 | -90.70 | 2213 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.29 | -27.30 | -66.29 | 754 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.42 | -20.16 | -68.70 | 1086 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.54 | -16.74 | -86.56 | 1839 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -47.01 | -98.31 | 4416 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.06 | -99.92 | 7925 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -40.14 | -5.09 | -44.92 | 283 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-10T20:35 | Agent | sell | LABU | 15.08 | 0.20 | selected signal exited |
| 2026-12-10T20:30 | Day trade: Last half hour · TQQQ/SQQQ | buy | SQQQ | 88.15 | — | entry |
| 2026-12-10T20:30 | Agent (aggressive) | buy | AMZN | 39.93 | — | following Stochastic reversion |
| 2026-12-10T20:30 | Agent | buy | PLTR | 14.94 | — | rebalance up |
| 2026-12-10T20:30 | Agent | buy | AMZN | 14.87 | — | following Stochastic reversion |
| 2026-12-10T20:30 | MFI reversion · 1h | buy | NVDA | 13.15 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | SOXL | 7.49 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | MSTR | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | LABU | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | COIN | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | BITX | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | buy | AMD | 7.60 | — | entry signal |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | SOL-USD | 11.32 | -0.21 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | META | 11.41 | -0.01 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | ETH-USD | 11.67 | 0.01 | rebalance down |
| 2026-12-10T20:30 | VWAP reversion · 1h | sell | BTC-USD | 10.84 | -0.05 | rebalance down |
| 2026-12-10T20:30 | RSI momentum · 1h | sell | PLTR | 14.65 | -0.35 | exit signal |
| 2026-12-10T20:20 | Agent (aggressive) | sell | NVDA | 39.98 | 0.11 | selected signal exited |
| 2026-12-10T20:20 | Agent | sell | NVDA | 14.93 | 0.04 | selected signal exited |
| 2026-12-10T20:20 | VWAP reversion · 1h | buy | META | 19.01 | — | entry |
| 2026-12-10T20:00 | Agent (aggressive) | buy | NVDA | 39.88 | — | following MFI reversion |
| 2026-12-10T20:00 | Agent | buy | NVDA | 14.89 | — | following MFI reversion |
| 2026-12-10T20:00 | Agent | sell | PLTR | 14.81 | -0.09 | rebalance down |
| 2026-12-10T19:45 | Agent | buy | PLTR | 14.88 | — | rebalance up |
| 2026-12-10T19:45 | Agent | sell | NVDA | 14.85 | -0.07 | selected signal exited |
| 2026-12-10T19:40 | Agent | buy | NVDA | 14.91 | — | following MFI reversion |
| 2026-12-10T19:40 | Agent | sell | PLTR | 14.92 | -0.08 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | TECL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | SPY | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | SOXL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | QQQ | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | MSFT | 2.89 | — | entry |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | GOOGL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | AMZN | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | AMD | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | buy | AAPL | 2.89 | — | entry signal |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | TNA | 3.79 | -0.05 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | SOL-USD | 3.87 | -0.05 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | META | 3.87 | 0.00 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | IWM | 3.85 | -0.01 | rebalance down |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 20:50:05.000138+00:00 -> 2026-12-10 21:00:05.000138+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

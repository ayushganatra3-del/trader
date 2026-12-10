# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-10T19:50:05.000154+00:00 · 92000 ticks

> Paper money unless the broker mode says otherwise. Backtests use the last ~60 days of 5-minute bars with modelled costs; past results do not predict future returns, and most day-trading strategies lose money after costs.

## Agent: £74.54 (-25.46%)

Closed trades 325, win rate 37.8%, fees £8.27, max drawdown -26.28%.

| Holding | Value £ | P/L £ |
|---|---:|---:|
| LABU | 15.03 | +0.15 |
| PLTR | 29.76 | -0.10 |

### Copy trading: what famous investors and insiders disclosed

| Book | Latest disclosure | Holdings copied (weight) | Status |
|---|---|---|---|
| Copy: Buffett (Berkshire) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Burry (Scion) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Ackman (Pershing Square) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Druckenmiller (Duquesne) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Tepper (Appaloosa) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Cathie Wood (ARK) 13F | — | — | Refresh failed: SEC refused the request (HTTP 403): set the repository variable SEC_USER_AGENT to 'Your Name your@email.com' |
| Copy: Insider buying | 2026-12-10 | KYMR 12%, LOMA 12%, NTZ 12%, ET 12%, BHVN 12%, TEAM 12%, HOOD 12%, CBIO 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-09)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 28.87 · VIX 20.73 · last follow-through day 2026-11-11

Best bullish scores: PLTR 6.7, LABU 5.2, AAPL 4.4, SQQQ 4.2, META 4.1, AMZN 3.1

### AI bees (Jev: typesafe/jev-1.13)

Today: 41220 decisions in 3516 calls, $0.5119 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-10T19:50 | 6 / 18 / 5 | cash |  |
| Breezy | 2026-12-10T19:50 | 0 / 27 / 2 | cash |  |
| Boozy | 2026-12-10T19:50 | 9 / 19 / 1 | COIN 75% |  |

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
| 1 | Copy: Warren Buffett (BRK-B) | copy | 114.71 | 14.71 | 0 | — | 9.13 | 3.04 | -5.59 | 1 |
| 2 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 110.27 | 10.27 | 34 | 55.9 | 11.56 | 1.81 | -14.37 | 28 |
| 3 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 108.49 | 8.49 | 47 | 40.4 | 2.82 | 0.66 | -9.11 | 27 |
| 4 | Daily: SMA 20/50 cross · AAPL | daily | 102.91 | 2.92 | 0 | — | 1.82 | 0.60 | -6.60 | 0 |
| 5 | Gap and go | momentum | 101.61 | 1.61 | 266 | 32.3 | 9.96 | 3.18 | -4.07 | 199 |
| 6 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 7 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 8 | Copy: Hedge-fund gurus (GURU) | copy | 98.73 | -1.27 | 0 | — | -1.72 | -0.22 | -12.24 | 1 |
| 9 | Three white soldiers · 1h | momentum | 96.52 | -3.48 | 31 | 25.8 | -0.57 | -0.39 | -4.56 | 21 |
| 10 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -5.96 | -4.73 | -5.96 | 1 |
| 11 | Copy: Insider buying | copy | 94.61 | -5.39 | 77 | 48.1 | 1.19 | 0.37 | -13.09 | 71 |
| 12 | Hold SPY | benchmark | 94.05 | -5.95 | 0 | — | -9.26 | -2.31 | -11.43 | 1 |
| 13 | Day trade: Stocks in Play ORB | daytrade | 92.19 | -7.82 | 209 | 32.5 | -7.80 | -7.03 | -8.19 | 45 |
| 14 | Agent (rotation) | meta | 90.92 | -9.08 | 325 | 32.9 | -1.42 | -0.30 | -8.79 | 250 |
| 15 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 90.14 | -9.86 | 53 | 24.5 | -10.64 | -1.41 | -24.11 | 43 |
| 16 | Copy: Congress Democrats (NANC) | copy | 89.71 | -10.29 | 0 | — | -13.45 | -2.76 | -16.09 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 88.15 | -11.85 | 32 | 15.6 | -11.07 | -7.94 | -11.31 | 20 |
| 18 | Trend pullback · 1h | trend | 87.51 | -12.49 | 130 | 22.3 | -3.14 | -2.23 | -7.44 | 21 |
| 19 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -16.96 | -4.68 | -17.03 | 1 |
| 20 | Opening range 30m | breakout | 86.68 | -13.32 | 577 | 35.0 | -1.90 | -0.45 | -10.11 | 487 |
| 21 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.09 | -0.99 | -26.65 | 5 |
| 22 | Squeeze breakout · 1h | breakout | 81.18 | -18.82 | 97 | 20.6 | -13.88 | -5.00 | -14.50 | 57 |
| 23 | Daily: Bullish score | daily | 80.30 | -19.70 | 26 | 23.1 | -17.34 | -4.45 | -18.05 | 18 |
| 24 | Agent (aggressive) | meta | 79.75 | -20.25 | 148 | 39.2 | -5.24 | -1.41 | -11.99 | 95 |
| 25 | Opening range 15m | breakout | 76.72 | -23.28 | 755 | 32.8 | -13.74 | -3.63 | -17.13 | 649 |
| 26 | VWAP reversion · 1h | reversion | 76.10 | -23.90 | 214 | 40.2 | -23.21 | -4.15 | -25.02 | 151 |
| 27 | Agent | meta | 74.54 | -25.46 | 325 | 37.8 | -21.82 | -4.67 | -23.45 | 224 |
| 28 | Connors RSI(2) · 1h | reversion | 73.17 | -26.83 | 278 | 39.6 | -16.69 | -6.74 | -18.07 | 73 |
| 29 | Parabolic SAR · 1h | trend | 72.19 | -27.81 | 273 | 30.0 | -28.00 | -5.97 | -28.66 | 190 |
| 30 | Volume breakout · 1h | breakout | 71.48 | -28.52 | 235 | 33.6 | -20.49 | -9.00 | -20.60 | 56 |
| 31 | Max aggression: 5-day momentum ⏸ | meta | 71.16 | -28.84 | 32 | 37.5 | -59.46 | -2.80 | -67.33 | 22 |
| 32 | Copy: Cathie Wood (ARKK) | copy | 70.73 | -29.27 | 3 | 0.0 | -22.25 | -2.56 | -29.36 | 1 |
| 33 | Keltner breakout · 1h | breakout | 68.98 | -31.02 | 178 | 24.7 | -30.48 | -6.99 | -30.55 | 146 |
| 34 | Donchian 55/20 · 1h | breakout | 68.95 | -31.05 | 115 | 13.0 | -31.92 | -7.96 | -32.26 | 79 |
| 35 | Ichimoku · 1h | trend | 68.91 | -31.09 | 141 | 14.9 | -27.68 | -6.73 | -27.76 | 95 |
| 36 | ADX DI cross · 1h | trend | 67.64 | -32.36 | 330 | 21.2 | -42.29 | -7.34 | -42.43 | 309 |
| 37 | Daily: Momentum burst | daily | 66.32 | -33.68 | 36 | 16.7 | -35.71 | -4.83 | -36.22 | 31 |
| 38 | Max aggression: 1-day momentum ⏸ | meta | 65.03 | -34.97 | 41 | 26.8 | -61.43 | -3.92 | -63.11 | 36 |
| 39 | Supertrend · 1h | trend | 64.99 | -35.01 | 264 | 22.0 | -38.55 | -6.56 | -38.81 | 215 |
| 40 | Bollinger breakout · 1h | breakout | 62.15 | -37.85 | 258 | 24.8 | -36.55 | -8.97 | -36.61 | 195 |
| 41 | RSI momentum · 1h | momentum | 61.47 | -38.53 | 242 | 16.9 | -40.03 | -8.13 | -40.99 | 187 |
| 42 | MACD zero-line · 1h | trend | 61.41 | -38.59 | 238 | 21.8 | -33.00 | -7.78 | -33.01 | 188 |
| 43 | Hold BTC | benchmark | 60.68 | -39.31 | 6 | 0.0 | -42.51 | -4.81 | -51.56 | 1 |
| 44 | Donchian 20/10 · 1h | breakout | 60.64 | -39.36 | 227 | 19.4 | -38.34 | -7.47 | -39.10 | 180 |
| 45 | Stochastic reversion · 1h | reversion | 60.63 | -39.37 | 516 | 37.2 | -38.44 | -3.92 | -40.28 | 443 |
| 46 | EMA 20/50 cross · 1h | trend | 59.69 | -40.31 | 166 | 9.0 | -35.52 | -8.41 | -35.86 | 115 |
| 47 | Heikin-Ashi · 1h | trend | 59.39 | -40.61 | 687 | 25.2 | -41.98 | -7.18 | -43.34 | 598 |
| 48 | OBV trend · 1h | momentum | 57.66 | -42.34 | 412 | 19.2 | -40.59 | -9.15 | -41.02 | 202 |
| 49 | Triple EMA stack · 1h | trend | 57.25 | -42.75 | 216 | 14.4 | -40.21 | -9.43 | -40.81 | 150 |
| 50 | ROC + volume · 1h | momentum | 57.15 | -42.85 | 557 | 27.1 | -38.83 | -6.95 | -39.21 | 311 |
| 51 | EMA 9/21 cross · 1h | trend | 56.34 | -43.66 | 367 | 13.9 | -40.33 | -8.16 | -40.35 | 287 |
| 52 | MACD cross · 1h | trend | 53.14 | -46.85 | 591 | 22.5 | -53.33 | -8.30 | -55.18 | 493 |
| 53 | MFI reversion · 1h | reversion | 52.68 | -47.32 | 655 | 32.5 | -39.70 | -5.63 | -43.17 | 184 |
| 54 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -57.15 | -9.10 | -57.26 | 666 |
| 55 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -56.75 | -9.18 | -57.90 | 579 |
| 56 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -98.99 | -37.45 | -99.00 | 5331 |
| 57 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -83.85 | -29.74 | -83.95 | 1378 |
| 58 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -93.36 | -41.34 | -93.39 | 2311 |
| 59 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -90.59 | -26.18 | -90.68 | 1841 |
| 60 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.58 | -30.17 | -89.67 | 2153 |
| 61 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -85.56 | -25.79 | -85.56 | 1776 |
| 62 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.87 | -42.73 | -97.87 | 3322 |
| 63 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.97 | -42.72 | -95.97 | 3192 |
| 64 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.49 | -32.51 | -92.62 | 2151 |
| 65 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.66 | -29.13 | -78.89 | 1486 |
| 66 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.74 | -55.16 | -99.74 | 6276 |
| 67 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -92.84 | -32.38 | -92.84 | 2432 |
| 68 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.67 | -35.39 | -93.71 | 2982 |
| 69 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.78 | -58.23 | -99.78 | 5886 |
| 70 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.43 | -37.09 | -92.43 | 2127 |
| 71 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -50.06 | -18.50 | -50.06 | 650 |
| 72 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -81.54 | -22.65 | -81.66 | 1735 |
| 73 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -58.66 | -11.21 | -59.23 | 1121 |
| 74 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.71 | -47.10 | -96.71 | 3039 |
| 75 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.21 | -3.83 | -37.20 | 205 |
| 76 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -47.78 | -7.11 | -50.72 | 492 |
| 77 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.20 | -55.03 | -99.20 | 5102 |
| 78 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 79 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -70.34 | -21.55 | -70.37 | 1193 |
| 80 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.20 | -38.13 | -94.20 | 2623 |
| 81 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -40.09 | -4.55 | -42.37 | 442 |
| 82 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -41.68 | -4.66 | -47.98 | 261 |
| 83 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.69 | -28.80 | -82.81 | 1565 |
| 84 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -60.78 | -99.75 | 6407 |
| 85 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.96 | -29.67 | -92.99 | 2508 |
| 86 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -86.11 | -21.68 | -86.15 | 2033 |
| 87 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.90 | -28.48 | -91.93 | 2118 |
| 88 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.37 | -48.14 | -98.37 | 4010 |
| 89 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.74 | -42.62 | -90.74 | 2215 |
| 90 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -66.20 | -27.23 | -66.20 | 752 |
| 91 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -68.40 | -20.15 | -68.66 | 1086 |
| 92 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.51 | -16.76 | -86.55 | 1836 |
| 93 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.30 | -47.17 | -98.31 | 4410 |
| 94 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.92 | -93.44 | -99.92 | 7922 |
| 95 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -41.55 | -5.30 | -46.27 | 276 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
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
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | ETH-USD | 3.86 | 0.01 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | DOGE-USD | 3.88 | -0.02 | rebalance down |
| 2026-12-10T19:30 | Stochastic reversion · 1h | sell | BTC-USD | 3.85 | -0.04 | rebalance down |
| 2026-12-10T19:30 | Connors RSI(2) · 1h | buy | PLTR | 18.26 | — | entry signal |
| 2026-12-10T19:30 | Connors RSI(2) · 1h | buy | LABU | 18.26 | — | entry signal |
| 2026-12-10T19:30 | Ichimoku · 1h | sell | PLTR | 17.46 | -0.07 | exit signal |
| 2026-12-10T19:30 | Parabolic SAR · 1h | sell | PLTR | 17.85 | -0.18 | exit signal |
| 2026-12-10T19:30 | MACD cross · 1h | buy | NVDA | 3.02 | — | rebalance up |
| 2026-12-10T19:30 | MACD cross · 1h | buy | ETHU | 3.04 | — | rebalance up |
| 2026-12-10T19:30 | MACD cross · 1h | buy | BITX | 3.04 | — | rebalance up |
| 2026-12-10T19:30 | MACD cross · 1h | sell | MSTR | 7.52 | -0.08 | exit signal |
| 2026-12-10T19:25 | Agent (aggressive) | sell | AMZN | 39.93 | 0.10 | selected signal exited |
| 2026-12-10T19:25 | Agent | buy | PLTR | 14.89 | — | rebalance up |
| 2026-12-10T19:25 | Agent | sell | TSLA | 14.89 | 0.01 | selected signal exited |
| 2026-12-10T19:25 | Agent | sell | AMZN | 14.99 | 0.04 | selected signal exited |
| 2026-12-10T19:25 | Supertrend · 1h | buy | SQQQ | 3.25 | — | rebalance up |
| 2026-12-10T19:20 | Agent | buy | TSLA | 14.88 | — | following MFI reversion |
| 2026-12-10T19:20 | Agent | buy | LABU | 14.88 | — | following Stochastic reversion |
| 2026-12-10T19:15 | Agent | sell | LABU | 14.67 | -0.29 | selected signal exited |
| 2026-12-10T19:10 | ADX DI cross · 1h | buy | PLTR | 3.38 | — | rebalance up |
| 2026-12-10T19:05 | Agent | sell | PLTR | 14.88 | -0.18 | rebalance down |
| 2026-12-10T19:00 | Supertrend · 1h | buy | PLTR | 3.28 | — | rebalance up |
| 2026-12-10T19:00 | Supertrend · 1h | buy | ETHU | 5.43 | — | rebalance up |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-12 19:50:05.000154+00:00 -> 2026-12-10 20:00:05.000154+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.

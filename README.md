# Trading agent — live leaderboard

Mode: **paper** · started 2026-09-24T19:49:18.203581Z · updated 2026-12-18T08:35:05.000128+00:00 · 102745 ticks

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
| Copy: Insider buying | 2026-12-18 | FLG 12%, RBCAA 12%, UTI 12%, PROK 12%, SKYD 12%, HOOD 12%, TEAM 12%, BHVN 12% | ok |
| Copy: AI-Trader top agents | — | — | Refresh failed: GET https://ai4trade.ai/api/leaderboard/position-pnl: <urlopen error timed out> |

### Market regime (QQQ, 2026-12-17)

**Correction** since 2026-11-13 · level correction · 5 distribution days in 25 sessions · timing exposure 0% · VXN 27.11 · VIX 20.38 · last follow-through day 2026-11-11

Best bullish scores: AMD 4.3, QQQ 3.4, AMZN 3.4, TQQQ 2.2, SOXL 1.8, TECL 1.8

### AI bees (Jev: typesafe/jev-1.13)

Today: 7620 decisions in 1524 calls, $0.1065 spent.

| Bee | Last decided (UTC) | Buy / hold / sell | Holding | Problem |
|---|---|---|---|---|
| Bizzy | 2026-12-18T08:35 | 0 / 2 / 3 | cash |  |
| Breezy | 2026-12-18T08:35 | 0 / 5 / 0 | cash |  |
| Boozy | 2026-12-18T08:35 | 1 / 4 / 0 | ETH-USD 57% |  |

### Today's picks (walk-forward)

| Strategy | Symbol | Score | Look-back return | Trades |
|---|---|---:|---:|---:|
| MFI reversion | BITX | 2.48 | +12.44% | 9 |
| RSI(14) reversion | ETHU | 2.03 | +7.95% | 7 |
| VWAP reversion | BITX | 1.96 | +2.65% | 4 |
| Z-score reversion | ETHU | 1.92 | +8.30% | 8 |
| Squeeze breakout | ETHU | 1.90 | +10.00% | 3 |

## Every sleeve (each started with £100)

| # | Sleeve | Style | Live £ | Live % | Trades | Win % | Backtest % | Sharpe | Max DD % | BT trades |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Copy: Warren Buffett (BRK-B) | copy | 116.40 | 16.40 | 0 | — | 6.48 | 2.13 | -7.50 | 1 |
| 2 | Day trade: Noise-area momentum · TQQQ/SQQQ | daytrade | 112.97 | 12.97 | 52 | 42.3 | 8.49 | 1.80 | -9.11 | 23 |
| 3 | Day trade: Open breakout · TQQQ/SQQQ | daytrade | 105.12 | 5.12 | 37 | 54.1 | -0.08 | 0.19 | -20.87 | 26 |
| 4 | Three white soldiers · 1h | momentum | 104.51 | 4.51 | 35 | 25.7 | 8.77 | 2.16 | -4.14 | 23 |
| 5 | Gap and go | momentum | 103.91 | 3.91 | 302 | 36.1 | 13.42 | 3.83 | -4.07 | 223 |
| 6 | Copy: Insider buying | copy | 101.90 | 1.90 | 86 | 45.3 | 9.91 | 1.62 | -13.58 | 66 |
| 7 | Copy: Hedge-fund gurus (GURU) | copy | 100.18 | 0.18 | 0 | — | 1.36 | 0.41 | -11.91 | 1 |
| 8 | Daily: Exhaustion hammer | daily | 100.00 | 0.00 | 0 | — | 0.00 | 0.00 | 0.00 | 0 |
| 9 | AI bee: Breezy | ai | 100.00 | 0.00 | 0 | — | — | — | — | — |
| 10 | Daily: SMA 20/50 cross · AAPL | daily | 99.65 | -0.35 | 0 | — | -4.41 | -0.97 | -10.18 | 0 |
| 11 | Hold SPY | benchmark | 96.80 | -3.20 | 0 | — | -6.34 | -1.38 | -11.08 | 1 |
| 12 | Agent (rotation) | meta | 96.27 | -3.73 | 370 | 35.1 | -9.28 | -1.41 | -14.47 | 262 |
| 13 | Timing: Nasdaq FTD · QQQ | daily | 95.20 | -4.80 | 2 | 0.0 | -2.45 | -2.60 | -3.80 | 1 |
| 14 | Day trade: ORB 5m · TQQQ/SQQQ | daytrade | 93.51 | -6.49 | 58 | 25.9 | -12.27 | -1.61 | -27.00 | 43 |
| 15 | Day trade: Stocks in Play ORB | daytrade | 92.84 | -7.16 | 229 | 33.6 | -3.54 | -1.99 | -7.39 | 49 |
| 16 | Copy: Congress Democrats (NANC) | copy | 92.75 | -7.25 | 0 | — | -8.53 | -1.58 | -14.21 | 1 |
| 17 | Day trade: Last half hour · TQQQ/SQQQ | daytrade | 87.71 | -12.29 | 35 | 17.1 | -9.72 | -7.67 | -10.02 | 18 |
| 18 | Timing: Nasdaq FTD · TQQQ | daily | 87.28 | -12.72 | 2 | 0.0 | -7.13 | -2.54 | -11.12 | 1 |
| 19 | Opening range 30m | breakout | 85.91 | -14.09 | 636 | 36.2 | -4.19 | -1.16 | -10.11 | 497 |
| 20 | Trend pullback · 1h | trend | 85.84 | -14.16 | 136 | 22.8 | -8.83 | -5.90 | -9.98 | 23 |
| 21 | Squeeze breakout · 1h | breakout | 83.71 | -16.29 | 101 | 19.8 | -8.66 | -2.44 | -13.28 | 62 |
| 22 | Daily: Connors RSI(2) · 3x ETFs | daily | 83.13 | -16.87 | 10 | 40.0 | -15.47 | -1.07 | -26.65 | 3 |
| 23 | Agent (aggressive) | meta | 78.31 | -21.68 | 161 | 40.4 | -7.54 | -2.12 | -11.73 | 86 |
| 24 | Daily: Bullish score | daily | 77.84 | -22.16 | 27 | 22.2 | -15.01 | -3.89 | -15.90 | 19 |
| 25 | Copy: Cathie Wood (ARKK) | copy | 77.45 | -22.55 | 3 | 0.0 | -9.35 | -0.82 | -27.46 | 1 |
| 26 | Parabolic SAR · 1h | trend | 75.54 | -24.45 | 291 | 28.5 | -24.76 | -4.05 | -33.80 | 195 |
| 27 | Opening range 15m | breakout | 75.45 | -24.55 | 829 | 33.8 | -14.71 | -3.88 | -18.79 | 653 |
| 28 | Agent | meta | 74.69 | -25.31 | 353 | 39.4 | -19.75 | -4.17 | -23.53 | 220 |
| 29 | VWAP reversion · 1h | reversion | 74.48 | -25.52 | 239 | 40.6 | -21.87 | -3.82 | -24.36 | 137 |
| 30 | Volume breakout · 1h | breakout | 74.33 | -25.67 | 241 | 34.0 | -15.57 | -6.26 | -18.18 | 58 |
| 31 | Keltner breakout · 1h | breakout | 71.31 | -28.69 | 187 | 25.7 | -25.24 | -5.28 | -29.44 | 152 |
| 32 | Connors RSI(2) · 1h | reversion | 71.27 | -28.73 | 295 | 39.3 | -13.76 | -6.65 | -13.76 | 70 |
| 33 | ADX DI cross · 1h | trend | 68.78 | -31.22 | 350 | 20.6 | -37.60 | -6.10 | -41.89 | 306 |
| 34 | Max aggression: 1-day momentum | meta | 68.67 | -31.33 | 45 | 28.9 | -39.81 | -1.44 | -57.01 | 34 |
| 35 | Ichimoku · 1h | trend | 68.66 | -31.34 | 145 | 14.5 | -23.34 | -6.16 | -24.63 | 88 |
| 36 | Donchian 55/20 · 1h | breakout | 68.13 | -31.86 | 123 | 13.0 | -30.73 | -7.87 | -32.31 | 87 |
| 37 | Daily: Momentum burst | daily | 67.10 | -32.90 | 41 | 14.6 | -33.72 | -4.30 | -38.38 | 31 |
| 38 | Bollinger breakout · 1h | breakout | 66.65 | -33.35 | 269 | 25.3 | -28.96 | -5.59 | -35.19 | 197 |
| 39 | MACD zero-line · 1h | trend | 66.24 | -33.76 | 251 | 23.1 | -24.48 | -4.63 | -30.20 | 187 |
| 40 | Supertrend · 1h | trend | 65.68 | -34.32 | 279 | 21.9 | -32.24 | -5.08 | -38.09 | 212 |
| 41 | Max aggression: 5-day momentum | meta | 65.67 | -34.33 | 36 | 33.3 | -55.16 | -2.03 | -67.77 | 23 |
| 42 | RSI momentum · 1h | momentum | 64.47 | -35.53 | 255 | 16.5 | -36.14 | -6.48 | -41.62 | 183 |
| 43 | Donchian 20/10 · 1h | breakout | 64.08 | -35.92 | 241 | 19.5 | -30.62 | -5.33 | -36.38 | 179 |
| 44 | Stochastic reversion · 1h | reversion | 61.71 | -38.29 | 595 | 37.8 | -34.79 | -3.39 | -40.68 | 445 |
| 45 | EMA 20/50 cross · 1h | trend | 61.54 | -38.46 | 174 | 9.8 | -29.37 | -6.77 | -33.87 | 112 |
| 46 | Heikin-Ashi · 1h | trend | 60.54 | -39.46 | 740 | 24.6 | -38.25 | -5.61 | -43.61 | 608 |
| 47 | ROC + volume · 1h | momentum | 58.30 | -41.70 | 591 | 27.1 | -36.52 | -5.71 | -42.43 | 322 |
| 48 | Triple EMA stack · 1h | trend | 58.06 | -41.94 | 231 | 14.7 | -36.06 | -7.71 | -38.29 | 159 |
| 49 | Hold BTC | benchmark | 57.27 | -42.73 | 7 | 14.3 | -45.48 | -5.16 | -51.56 | 1 |
| 50 | EMA 9/21 cross · 1h | trend | 56.11 | -43.89 | 388 | 13.9 | -35.16 | -6.29 | -40.07 | 286 |
| 51 | OBV trend · 1h | momentum | 55.83 | -44.16 | 444 | 19.1 | -45.50 | -9.12 | -47.10 | 217 |
| 52 | Candlestick reversal · 1h ⛔ | reversion | 50.96 | -49.04 | 604 | 25.7 | -56.95 | -8.21 | -61.09 | 654 |
| 53 | Williams %R · 1h ⛔ | reversion | 50.67 | -49.33 | 518 | 37.1 | -53.34 | -8.03 | -57.27 | 591 |
| 54 | VWAP momentum ⛔ | momentum | 50.61 | -49.39 | 716 | 8.7 | -99.04 | -36.16 | -99.04 | 5431 |
| 55 | EMA 20/50 cross ⛔ | trend | 50.58 | -49.42 | 644 | 20.0 | -82.75 | -25.35 | -83.75 | 1347 |
| 56 | Triple EMA stack ⛔ | trend | 50.49 | -49.51 | 666 | 15.5 | -92.47 | -36.20 | -92.64 | 2235 |
| 57 | Supertrend ⛔ | trend | 50.43 | -49.57 | 642 | 19.5 | -89.66 | -24.72 | -89.83 | 1812 |
| 58 | RSI momentum ⛔ | momentum | 50.40 | -49.60 | 658 | 16.7 | -89.18 | -28.50 | -89.43 | 2133 |
| 59 | Trend pullback ⛔ | trend | 50.40 | -49.60 | 637 | 14.1 | -83.76 | -22.50 | -84.29 | 1734 |
| 60 | EMA 9/21 cross ⛔ | trend | 50.39 | -49.61 | 736 | 15.9 | -97.60 | -39.42 | -97.60 | 3287 |
| 61 | OBV trend ⛔ | momentum | 50.37 | -49.63 | 760 | 14.6 | -95.76 | -38.30 | -95.76 | 3176 |
| 62 | Consensus ⛔ | meta | 50.34 | -49.66 | 619 | 9.9 | -92.46 | -30.32 | -92.46 | 2139 |
| 63 | Ichimoku ⛔ | trend | 50.30 | -49.70 | 572 | 11.4 | -78.33 | -26.82 | -78.83 | 1488 |
| 64 | Candlestick reversal ⛔ | reversion | 50.30 | -49.70 | 807 | 14.9 | -99.73 | -49.32 | -99.73 | 6137 |
| 65 | MACD cross · 1h ⛔ | trend | 50.27 | -49.73 | 631 | 22.2 | -50.22 | -7.11 | -55.12 | 499 |
| 66 | Donchian 20/10 ⛔ | breakout | 50.25 | -49.75 | 739 | 17.2 | -91.68 | -28.06 | -91.97 | 2402 |
| 67 | Connors RSI(2) ⛔ | reversion | 50.25 | -49.75 | 752 | 20.2 | -93.38 | -31.58 | -93.38 | 2943 |
| 68 | MACD cross ⛔ | trend | 50.17 | -49.83 | 660 | 12.9 | -99.77 | -54.96 | -99.77 | 5778 |
| 69 | MACD zero-line ⛔ | trend | 50.15 | -49.85 | 682 | 14.8 | -92.16 | -35.20 | -92.16 | 2099 |
| 70 | Three white soldiers ⛔ | momentum | 50.14 | -49.86 | 639 | 14.2 | -51.79 | -20.66 | -51.90 | 644 |
| 71 | ROC + volume ⛔ | momentum | 50.11 | -49.89 | 880 | 21.7 | -83.20 | -23.94 | -83.20 | 1829 |
| 72 | VWAP momentum · 1h ⛔ | momentum | 50.11 | -49.89 | 1243 | 23.1 | -57.88 | -9.61 | -61.55 | 1141 |
| 73 | Parabolic SAR ⛔ | trend | 50.11 | -49.89 | 673 | 14.4 | -96.48 | -42.92 | -96.48 | 3040 |
| 74 | Agent (ML meta-label) ⛔ | meta | 50.06 | -49.94 | 2210 | 25.3 | -30.11 | -3.18 | -38.90 | 223 |
| 75 | CCI reversion · 1h ⛔ | reversion | 50.05 | -49.95 | 528 | 38.4 | -39.12 | -4.95 | -48.15 | 484 |
| 76 | CCI reversion ⛔ | reversion | 50.01 | -49.99 | 719 | 16.8 | -99.17 | -49.98 | -99.17 | 4980 |
| 77 | AI bee: Boozy ⛔ | ai | 49.97 | -50.03 | 347 | 5.8 | — | — | — | — |
| 78 | Squeeze breakout ⛔ | breakout | 49.93 | -50.07 | 610 | 14.1 | -69.72 | -20.31 | -69.82 | 1219 |
| 79 | Bollinger breakout ⛔ | breakout | 49.93 | -50.07 | 685 | 14.5 | -94.17 | -36.27 | -94.17 | 2631 |
| 80 | Bollinger reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 435 | 35.9 | -35.79 | -3.84 | -41.30 | 428 |
| 81 | Z-score reversion · 1h ⛔ | reversion | 49.92 | -50.08 | 247 | 32.4 | -36.66 | -3.63 | -45.17 | 262 |
| 82 | Keltner breakout ⛔ | breakout | 49.91 | -50.09 | 708 | 16.7 | -82.25 | -28.10 | -82.28 | 1550 |
| 83 | Williams %R ⛔ | reversion | 49.91 | -50.09 | 708 | 18.9 | -99.75 | -55.39 | -99.75 | 6265 |
| 84 | Z-score reversion ⛔ | reversion | 49.91 | -50.09 | 678 | 22.0 | -92.56 | -27.97 | -92.59 | 2488 |
| 85 | RSI(14) reversion ⛔ | reversion | 49.88 | -50.12 | 865 | 25.9 | -87.02 | -22.46 | -87.05 | 1969 |
| 86 | MFI reversion ⛔ | reversion | 49.87 | -50.12 | 749 | 19.8 | -91.19 | -27.45 | -91.44 | 2070 |
| 87 | Bollinger reversion ⛔ | reversion | 49.86 | -50.14 | 775 | 17.4 | -98.36 | -45.08 | -98.36 | 3964 |
| 88 | ADX DI cross ⛔ | trend | 49.84 | -50.16 | 668 | 10.2 | -90.67 | -40.52 | -90.67 | 2229 |
| 89 | Volume breakout ⛔ | breakout | 49.84 | -50.16 | 526 | 12.5 | -67.71 | -27.25 | -67.71 | 798 |
| 90 | Donchian 55/20 ⛔ | breakout | 49.83 | -50.17 | 629 | 19.2 | -64.41 | -16.49 | -66.25 | 1080 |
| 91 | VWAP reversion ⛔ | reversion | 49.77 | -50.23 | 825 | 24.8 | -86.89 | -16.50 | -87.02 | 1804 |
| 92 | Stochastic reversion ⛔ | reversion | 49.77 | -50.23 | 881 | 22.8 | -98.31 | -44.07 | -98.31 | 4318 |
| 93 | Heikin-Ashi ⛔ | trend | 49.77 | -50.23 | 605 | 8.3 | -99.91 | -85.46 | -99.91 | 7881 |
| 94 | AI bee: Bizzy ⛔ | ai | 49.68 | -50.32 | 1067 | 8.9 | — | — | — | — |
| 95 | MFI reversion · 1h ⛔ | reversion | 49.66 | -50.34 | 717 | 32.2 | -31.89 | -3.94 | -42.25 | 200 |
| 96 | RSI(14) reversion · 1h ⛔ | reversion | 49.47 | -50.53 | 256 | 30.1 | -39.21 | -4.89 | -45.00 | 274 |

## Recent trades

| Time (UTC) | Sleeve | Side | Symbol | £ | P/L £ | Why |
|---|---|---|---|---:|---:|---|
| 2026-12-18T08:00 | Triple EMA stack · 1h | sell | XRP-USD | 4.05 | -0.02 | exit signal |
| 2026-12-18T07:00 | Stochastic reversion · 1h | buy | XRP-USD | 5.41 | — | entry signal |
| 2026-12-18T07:00 | Stochastic reversion · 1h | buy | DOGE-USD | 10.31 | — | entry signal |
| 2026-12-18T07:00 | Stochastic reversion · 1h | sell | SOL-USD | 5.15 | -0.01 | rebalance down |
| 2026-12-18T07:00 | Stochastic reversion · 1h | sell | ETH-USD | 5.10 | -0.03 | rebalance down |
| 2026-12-18T07:00 | Stochastic reversion · 1h | sell | BTC-USD | 5.15 | -0.01 | rebalance down |
| 2026-12-18T07:00 | EMA 9/21 cross · 1h | sell | ETH-USD | 2.33 | -0.04 | exit signal |
| 2026-12-18T06:00 | Triple EMA stack · 1h | sell | ETH-USD | 6.26 | -0.05 | exit signal |
| 2026-12-18T06:00 | EMA 9/21 cross · 1h | sell | DOGE-USD | 2.34 | -0.02 | exit signal |
| 2026-12-18T05:00 | Stochastic reversion · 1h | buy | ETH-USD | 15.46 | — | entry signal |
| 2026-12-18T05:00 | Stochastic reversion · 1h | buy | BTC-USD | 15.46 | — | entry signal |
| 2026-12-18T05:00 | Triple EMA stack · 1h | sell | DOGE-USD | 4.67 | -0.05 | exit signal |
| 2026-12-18T04:00 | Stochastic reversion · 1h | buy | SOL-USD | 15.47 | — | entry signal |
| 2026-12-18T03:00 | Donchian 20/10 · 1h | sell | ETH-USD | 3.61 | -0.08 | exit signal |
| 2026-12-18T03:00 | OBV trend · 1h | sell | XRP-USD | 5.49 | -0.11 | exit signal |
| 2026-12-18T03:00 | RSI momentum · 1h | sell | ETH-USD | 3.09 | -0.07 | exit signal |
| 2026-12-18T03:00 | ADX DI cross · 1h | sell | ETH-USD | 3.30 | -0.07 | exit signal |
| 2026-12-18T03:00 | Supertrend · 1h | sell | SOL-USD | 2.41 | -0.08 | exit signal |
| 2026-12-18T03:00 | Supertrend · 1h | sell | BTC-USD | 2.44 | -0.06 | exit signal |
| 2026-12-18T03:00 | EMA 9/21 cross · 1h | sell | SOL-USD | 2.32 | -0.08 | exit signal |
| 2026-12-18T03:00 | EMA 9/21 cross · 1h | sell | BTC-USD | 2.35 | -0.06 | exit signal |
| 2026-12-18T02:20 | Donchian 55/20 · 1h | sell | SOL-USD | 8.23 | -0.23 | stop-loss |
| 2026-12-18T01:00 | OBV trend · 1h | buy | XRP-USD | 5.60 | — | entry signal |
| 2026-12-18T00:00 | Donchian 20/10 · 1h | sell | SOL-USD | 3.64 | -0.06 | exit signal |
| 2026-12-18T00:00 | Donchian 20/10 · 1h | sell | DOGE-USD | 3.64 | -0.04 | exit signal |
| 2026-12-18T00:00 | Donchian 20/10 · 1h | sell | BTC-USD | 3.67 | -0.06 | exit signal |
| 2026-12-18T00:00 | OBV trend · 1h | sell | XRP-USD | 6.95 | 0.00 | exit signal |
| 2026-12-18T00:00 | OBV trend · 1h | sell | DOGE-USD | 4.54 | -0.07 | exit signal |
| 2026-12-18T00:00 | RSI momentum · 1h | sell | SOL-USD | 3.12 | -0.05 | exit signal |
| 2026-12-18T00:00 | RSI momentum · 1h | sell | BTC-USD | 3.14 | -0.05 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | XRP-USD | 3.37 | 0.00 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | SOL-USD | 3.33 | -0.06 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | DOGE-USD | 3.33 | -0.03 | exit signal |
| 2026-12-18T00:00 | ADX DI cross · 1h | sell | BTC-USD | 3.36 | -0.05 | exit signal |
| 2026-12-18T00:00 | Parabolic SAR · 1h | sell | XRP-USD | 10.79 | -0.14 | exit signal |
| 2026-12-18T00:00 | Parabolic SAR · 1h | sell | BTC-USD | 9.14 | -0.23 | exit signal |
| 2026-12-18T00:00 | Supertrend · 1h | sell | ETH-USD | 2.45 | -0.02 | exit signal |
| 2026-12-18T00:00 | Supertrend · 1h | sell | DOGE-USD | 2.44 | -0.03 | exit signal |
| 2026-12-18T00:00 | MACD zero-line · 1h | sell | XRP-USD | 3.82 | 0.00 | exit signal |
| 2026-12-18T00:00 | MACD zero-line · 1h | sell | SOL-USD | 3.75 | -0.07 | exit signal |

## Data problems on the last tick

- NTZ: yfinance: $NTZ: possibly delisted; no price data found  (5m 2026-10-20 08:35:05.000128+00:00 -> 2026-12-18 08:45:05.000128+00:00); yahoo: cooling down after a rate limit

Open `dashboard.html` (download it or use a raw HTML viewer) for charts.
